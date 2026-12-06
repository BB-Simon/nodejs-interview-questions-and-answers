# Question 13: Explain horizontal vs vertical scaling and load balancing strategies for Node.js applications.

**Difficulty:** Advanced

---

## Answer

### Vertical scaling (scale up)

Give one machine **more resources**: more CPU cores, RAM, faster disks.

- ✅ Simple; no architecture changes; no distributed-system problems.
- ❌ Hard upper limit; expensive at the top end; single point of failure; downtime to resize (often).
- **Node-specific catch:** a single Node.js process uses ~**one core** for JavaScript. Adding cores to the machine helps **only** if you run **more processes** (cluster/PM2/multiple containers) or worker threads. More RAM helps only if you also raise `--max-old-space-size` and actually need it.

### Horizontal scaling (scale out)

Run **more instances** behind a **load balancer**.

- ✅ Near-linear capacity growth for stateless services; fault tolerance (one instance can die); rolling deployments; autoscaling.
- ❌ Requires **stateless** application design; shared state moves to external systems (Redis, DB); more operational complexity; the **database often becomes the bottleneck**.

### Making Node.js services horizontally scalable

| State | Where it should live |
| --- | --- |
| Sessions | Redis / DB, or stateless JWTs |
| Caches | Redis (shared), plus small per-instance LRU with short TTL |
| Rate-limit counters | Redis |
| File uploads | Object storage (S3), not local disk |
| Scheduled jobs (cron) | A single scheduler or a distributed lock / job queue (avoid running the cron on every instance) |
| WebSocket connections | Sticky sessions or a pub/sub adapter (Redis) to broadcast across instances |
| In-memory queues | A real broker (RabbitMQ, Kafka, SQS, BullMQ on Redis) |

### Load balancing

**Layers:**

- **L4 (transport):** balances TCP connections (AWS NLB, HAProxy TCP mode). Fast; unaware of HTTP.
- **L7 (application):** understands HTTP: path-based routing, headers, cookies, retries, TLS termination (AWS ALB, NGINX, Envoy, Traefik, Kubernetes Ingress/Gateway).

**Algorithms:**

| Algorithm | Behavior | Good for |
| --- | --- | --- |
| **Round robin** | Each instance in turn | Uniform requests |
| **Least connections / least outstanding requests** | Instance with fewest active requests | Requests with varying duration — often best for Node |
| **Weighted** | More traffic to bigger instances | Mixed instance sizes, canaries |
| **IP hash / consistent hashing** | Same client → same instance | Cache locality, sticky behavior without cookies |
| **Power of two random choices** | Pick 2 at random, choose the less loaded | Large fleets (used by Envoy, NGINX) |

**Health checks:** the LB routes only to instances passing **readiness** checks. Keep checks cheap and meaningful.

**Sticky sessions:** route a client to the same instance (cookie-based). Needed for some WebSocket/Socket.IO setups (polling transport), but reduce load-balancing evenness and complicate failover. Prefer stateless designs.

### Timeout alignment (a classic production bug)

Node's `server.keepAliveTimeout` (default 5 s) must be **greater** than the load balancer's idle timeout (e.g., AWS ALB 60 s); otherwise Node may close an idle keep-alive connection exactly when the LB sends a new request on it → intermittent **502s**. Also set `server.headersTimeout` > `keepAliveTimeout`.

---

## How it works

```mermaid
flowchart TB
    U["Users"] --> DNS["DNS / Global LB<br/>(multi-region optional)"]
    DNS --> LB["L7 Load Balancer<br/>TLS termination, health checks,<br/>least outstanding requests"]
    LB --> I1["Pod 1<br/>Node.js (stateless)"]
    LB --> I2["Pod 2<br/>Node.js (stateless)"]
    LB --> I3["Pod 3<br/>Node.js (stateless)"]
    HPA["Autoscaler<br/>(CPU / ELU / RPS)"] -.->|"add/remove pods"| I3
    I1 --> R[("Redis<br/>sessions, cache,<br/>rate limits, pub/sub")]
    I2 --> R
    I3 --> R
    I1 --> PGB["PgBouncer"]
    I2 --> PGB
    I3 --> PGB
    PGB --> DB[("PostgreSQL primary")]
    DB --> RR[("Read replica")]
    I1 --> S3[("Object storage")]
```

### How to read this diagram

- The LB spreads requests over identical, stateless pods and only sends traffic to healthy ones.
- The autoscaler adds pods when load rises. This only works because no pod holds unique state — shared state lives in Redis, the database, and object storage.
- A connection pooler (PgBouncer) protects the database from too many connections as the number of pods grows.

---

## Code Example

### Kubernetes: horizontal autoscaling + readiness + timeouts

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: orders-api }
spec:
  replicas: 3
  selector: { matchLabels: { app: orders-api } }
  template:
    metadata: { labels: { app: orders-api } }
    spec:
      containers:
        - name: api
          image: registry.example.com/orders-api:1.42.0
          resources:
            requests: { cpu: "500m", memory: "512Mi" }
            limits: { memory: "768Mi" }
          env:
            - name: NODE_OPTIONS
              value: "--max-old-space-size=512"
          readinessProbe:
            httpGet: { path: /health/ready, port: 3000 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /health/live, port: 3000 }
            periodSeconds: 10
            failureThreshold: 6
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: orders-api }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: orders-api }
  minReplicas: 3
  maxReplicas: 30
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 65 } }
```

### Node.js server settings for running behind a load balancer

```javascript
import http from 'node:http';
import app from './app.js';

const server = http.createServer(app);

// Must exceed the LB idle timeout (ALB default: 60s) to avoid 502s on reused connections
server.keepAliveTimeout = 65_000;
server.headersTimeout = 66_000;    // must be greater than keepAliveTimeout
server.requestTimeout = 30_000;    // protect against slow clients (slowloris)

server.listen(3000);
```

### Avoid duplicate cron jobs across instances

```javascript
import { Queue, Worker } from 'bullmq';

const connection = { url: process.env.REDIS_URL };
const maintenance = new Queue('maintenance', { connection });

// Repeatable job is stored ONCE in Redis even if every instance runs this line
await maintenance.upsertJobScheduler('nightly-cleanup', { pattern: '0 3 * * *' }, { name: 'cleanup' });

// Any instance can process it, but each run is processed by exactly one worker
new Worker('maintenance', async (job) => {
  if (job.name === 'cleanup') await cleanupExpiredSessions();
}, { connection });
```

## Code Explanation

- **Deployment + HPA:** three replicas minimum for availability; the HPA adds pods when average CPU exceeds 65% (custom metrics like event loop utilization or requests per second can be used via Prometheus Adapter/KEDA). `requests.cpu: 500m` matches Node's mostly single-threaded nature; scaling happens by adding pods rather than giving one pod many cores.
- **Memory:** the container limit is 768 Mi and the V8 old space is capped at 512 MB to leave headroom.
- **Readiness vs liveness:** readiness controls traffic routing; liveness restarts stuck processes (with a generous threshold to avoid restarting merely busy pods).
- **Server timeouts:** `keepAliveTimeout` > LB idle timeout prevents the 502 race; `headersTimeout` must exceed it; `requestTimeout` bounds slow request bodies.
- **BullMQ job scheduler:** cron-like jobs are stored once in Redis; with 30 replicas, the cleanup still runs once per night.

---

## Real-World Example

A team scaled from 2 to 20 pods for a launch, and suddenly: users were logged out randomly (in-memory sessions), the nightly billing email was sent 20 times (cron in every pod), uploaded avatars "disappeared" (local disk), and PostgreSQL hit `max_connections`. All four are classic **statefulness** problems. Moving sessions to Redis, cron to BullMQ, files to S3, and adding PgBouncer made horizontal scaling work.

---

## Interview Tip

- Compare **vertical vs horizontal** with trade-offs, and explain the **Node single-thread nuance** for vertical scaling.
- List **state that must be externalized** to scale horizontally — interviewers love this.
- Know **L4 vs L7**, **algorithms** (least connections is often best for Node), **health checks**, **sticky sessions** trade-offs.
- Mention the **keep-alive timeout vs LB idle timeout** 502 bug — a strong real-world signal.
