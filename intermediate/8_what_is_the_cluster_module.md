# Question 8: What is the cluster module, and how does it help Node.js use multiple CPU cores?

**Difficulty:** Intermediate

---

## Answer

A single Node.js process runs JavaScript on one main thread, so it uses roughly **one CPU core** for application code. On an 8-core server, 7 cores would sit mostly idle.

The **`node:cluster`** module solves this by starting **multiple Node.js processes** (workers) that **share the same server port**:

- **Primary process** (formerly called "master") — forks workers, monitors them, and distributes incoming connections.
- **Worker processes** — each is a full Node.js process (own memory, own event loop) running your server code.

### How connections are distributed

- **Round-robin (default on all platforms except Windows):** the primary accepts connections and passes them to workers in turn.
- **OS-based (default on Windows):** workers accept connections directly from a shared socket; the OS decides. This can be unbalanced.

### Key points

- Workers **do not share memory**. In-memory sessions, caches, and rate-limit counters are **per worker** — use **Redis** or another external store for shared state.
- If a worker crashes, the primary can **restart** it, improving resilience.
- Communication between primary and workers uses **IPC messages** (`worker.send`, `process.send`).
- Zero-downtime reloads can be done by restarting workers one by one.

### Cluster vs modern alternatives

In **containerized/Kubernetes** deployments, the common practice is to run **one Node.js process per container** and scale with **more replicas**, letting the orchestrator and load balancer handle distribution and restarts. `cluster` (or **PM2 cluster mode**, which uses it internally) is still useful on **VMs/bare metal** or when you want to use all cores in a single container.

---

## How it works

```mermaid
flowchart TD
    C1["Client"] --> LB
    C2["Client"] --> LB
    C3["Client"] --> LB
    subgraph Host["Server with 4 CPU cores"]
        LB["Primary process<br/>listens on :3000<br/>round-robin distribution<br/>restarts dead workers"]
        LB -->|"connection handle via IPC"| W1["Worker 1<br/>own event loop + heap"]
        LB --> W2["Worker 2"]
        LB --> W3["Worker 3"]
        LB --> W4["Worker 4"]
    end
    W1 --> R[("Redis<br/>shared sessions / cache")]
    W2 --> R
    W3 --> R
    W4 --> R
```

### How to read this diagram

- Clients connect to port 3000, which is owned by the **primary**.
- The primary hands each new connection to a worker (round-robin).
- Each worker processes requests independently, in parallel on different cores.
- **Shared state** must live outside the processes (Redis), because workers can't see each other's memory.

---

## Code Example

```javascript
// cluster-server.js
import cluster from 'node:cluster';
import http from 'node:http';
import os from 'node:os';

const PORT = Number(process.env.PORT ?? 3000);
const WORKERS = Number(process.env.WEB_CONCURRENCY ?? os.availableParallelism());

if (cluster.isPrimary) {
  console.log(`Primary ${process.pid} starting ${WORKERS} workers`);

  for (let i = 0; i < WORKERS; i++) cluster.fork();

  // Restart crashed workers (with a simple guard against crash loops)
  let restarts = 0;
  cluster.on('exit', (worker, code, signal) => {
    if (worker.exitedAfterDisconnect) return; // intentional shutdown
    console.error(`Worker ${worker.process.pid} died (code=${code}, signal=${signal})`);
    if (++restarts > 10) {
      console.error('Too many restarts, giving up');
      process.exit(1);
    }
    cluster.fork();
  });

  // Graceful shutdown of the whole cluster
  process.on('SIGTERM', () => {
    console.log('Primary received SIGTERM, disconnecting workers...');
    for (const worker of Object.values(cluster.workers)) worker.disconnect();
  });
} else {
  const server = http.createServer((req, res) => {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ handledBy: process.pid }));
  });

  server.listen(PORT, () => console.log(`Worker ${process.pid} listening on ${PORT}`));

  // When the primary calls worker.disconnect(), stop accepting and finish in-flight requests
  process.on('disconnect', () => {
    server.close(() => process.exit(0));
  });
}
```

Test the distribution:

```bash
node cluster-server.js
for i in 1 2 3 4 5 6; do curl -s localhost:3000; echo; done
# {"handledBy":12001} {"handledBy":12002} {"handledBy":12003} ...
```

Load test before/after (using `autocannon`):

```bash
npx autocannon -c 100 -d 10 http://localhost:3000
```

## Code Explanation

- `cluster.isPrimary` is `true` in the first process. Calling `cluster.fork()` re-runs **the same file** in a new process where `isPrimary` is `false`.
- `os.availableParallelism()` gives the number of usable CPUs. `WEB_CONCURRENCY` lets you override it per environment (a convention used by Heroku and others).
- In workers, `server.listen(PORT)` doesn't actually bind the port; the call is intercepted and the **primary** owns the listening socket, distributing connections.
- The `'exit'` handler restarts workers that crashed. `worker.exitedAfterDisconnect` distinguishes crashes from intentional shutdowns. A restart limit prevents an infinite crash loop (e.g., if the database URL is wrong).
- On `SIGTERM`, the primary disconnects workers; each worker closes its server (finishing in-flight requests) and exits.
- The `curl` loop shows different PIDs, proving requests are spread across processes.

---

## Real-World Example

A company running Node.js on 16-core VMs used **PM2 in cluster mode** (`pm2 start app.js -i max`) to run 16 processes per VM. Throughput increased roughly 12× compared to a single process. They had to move **sessions** from in-memory storage to **Redis**, because a user logging in on worker 3 and then hitting worker 7 would appear logged out.

---

## Interview Tip

- Explain **why** cluster exists (one JS thread per process → use all cores).
- Mention **round-robin distribution**, **no shared memory**, and **external state (Redis)**.
- Compare with **worker threads** (threads for CPU tasks within one process) and with **container-level scaling** — interviewers like hearing that in Kubernetes you usually scale replicas instead of using cluster.
