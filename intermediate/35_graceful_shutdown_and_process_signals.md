# Question 35: What is graceful shutdown, and how do you handle process signals in Node.js?

**Difficulty:** Intermediate

---

## Answer

**Graceful shutdown** means stopping a server **without dropping in-flight work**: finish current requests, stop taking new ones, close resources cleanly, then exit.

Without it, every deploy, autoscaling event, or restart causes:

- Users receiving connection errors (`ECONNRESET`, 502/503).
- Half-finished operations (e.g., payment charged but order not saved).
- Lost log lines and metrics.
- Database connections left open until the server notices.

### Process signals

| Signal | Sent by | Can be handled? | Typical meaning |
| --- | --- | --- | --- |
| **`SIGTERM`** | Docker (`docker stop`), Kubernetes, systemd, PM2 | Yes | "Please shut down" — **the main one to handle** |
| **`SIGINT`** | Ctrl+C in a terminal | Yes | Interrupt (local development) |
| **`SIGKILL`** | `kill -9`, Kubernetes after the grace period, OOM killer | **No** | Immediate termination |
| `SIGHUP` | Terminal closed | Yes | Sometimes used to reload config |
| `SIGUSR1` | — | Reserved by Node for the inspector | Don't use |

**Kubernetes flow:** the pod is marked terminating → removed from Service endpoints (asynchronously) → `preStop` hook runs (if any) → **`SIGTERM`** → waits `terminationGracePeriodSeconds` (default **30 s**) → **`SIGKILL`**.

### Graceful shutdown steps

1. **Catch `SIGTERM`/`SIGINT`** (only once — ignore repeated signals).
2. **Fail readiness checks** so the load balancer stops sending new traffic; optionally wait a few seconds for routing updates to propagate.
3. **Stop accepting new connections:** `server.close()`.
4. **Close idle keep-alive connections** and wait for **in-flight requests** to complete (`server.closeIdleConnections()`, Node 18.2+).
5. **Stop background work:** queue consumers, cron jobs, intervals.
6. **Close resources:** DB pools, Redis, message broker connections; flush logs/metrics/traces.
7. **Exit** with code 0.
8. **Safety timeout:** if shutdown takes too long, force-exit (before the platform sends `SIGKILL`).

**Docker gotcha:** the Node process must be **PID 1** or receive signals properly. `CMD ["node", "server.js"]` (exec form) works; `CMD npm start` or `sh -c` wrappers may not forward `SIGTERM`. Use exec form or an init like `tini` (`docker run --init`).

---

## How it works

```mermaid
sequenceDiagram
    participant K8s as Kubernetes
    participant LB as Load balancer / Service
    participant App as Node.js process
    participant DB as DB / Redis / Queue

    K8s->>LB: remove pod from endpoints
    K8s->>App: SIGTERM
    App->>App: isShuttingDown = true (readiness -> 503)
    App->>App: wait ~5s for LB to stop routing
    App->>App: server.close() - no new connections
    App->>App: finish in-flight requests
    App->>DB: stop consumers, close pool and clients
    App->>App: flush logs, exit(0)
    Note over K8s,App: if still running after 30s -> SIGKILL
```

---

## Code Example

```javascript
// server.js
import http from 'node:http';
import { setTimeout as sleep } from 'node:timers/promises';
import express from 'express';
import pg from 'pg';
import { createClient } from 'redis';

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();

let isShuttingDown = false;
const app = express();

app.get('/health/ready', (req, res) => {
  if (isShuttingDown) return res.status(503).json({ status: 'shutting down' });
  res.json({ status: 'ready' });
});
app.get('/health/live', (req, res) => res.json({ status: 'alive' }));

app.get('/slow', async (req, res) => {
  await sleep(3_000); // simulate a slow request that must complete during shutdown
  res.json({ done: true });
});

// Tell keep-alive clients to close connections during shutdown
app.use((req, res, next) => {
  if (isShuttingDown) res.set('Connection', 'close');
  next();
});

const server = http.createServer(app);
server.keepAliveTimeout = 65_000; // longer than the load balancer's idle timeout (e.g. ALB 60s)
server.listen(process.env.PORT ?? 3000, () => console.log('Server started'));

const backgroundJob = setInterval(() => console.log('cleanup job tick'), 60_000);

async function shutdown(signal) {
  if (isShuttingDown) return; // ignore repeated signals
  isShuttingDown = true;
  console.log(`${signal} received: starting graceful shutdown`);

  // Force exit if something hangs (must be shorter than terminationGracePeriodSeconds)
  const forceExitTimer = setTimeout(() => {
    console.error('Graceful shutdown timed out, forcing exit');
    process.exit(1);
  }, 25_000);
  forceExitTimer.unref();

  try {
    // 1. Give the load balancer time to see readiness failing / endpoint removal
    await sleep(Number(process.env.SHUTDOWN_DELAY_MS ?? 5_000));

    // 2. Stop accepting new connections; resolves when all connections are closed
    const closed = new Promise((resolve, reject) => server.close((err) => (err ? reject(err) : resolve())));
    server.closeIdleConnections(); // close idle keep-alive sockets now (Node 18.2+)

    // 3. Stop background work
    clearInterval(backgroundJob);

    // 4. Wait for in-flight requests to finish
    await closed;
    console.log('HTTP server closed');

    // 5. Close resources (after requests finish, because they may still need them)
    await Promise.allSettled([pool.end(), redis.quit()]);
    console.log('Resources closed, exiting');

    process.exit(0);
  } catch (error) {
    console.error('Error during shutdown', error);
    process.exit(1);
  }
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

Dockerfile and Kubernetes snippets:

```dockerfile
# exec form: node is PID 1 and receives SIGTERM directly
CMD ["node", "server.js"]
```

```yaml
spec:
  terminationGracePeriodSeconds: 30
  containers:
    - name: api
      readinessProbe:
        httpGet: { path: /health/ready, port: 3000 }
        periodSeconds: 5
```

## Code Explanation

- **`isShuttingDown` flag:** makes the readiness probe return 503, so Kubernetes/the load balancer stops routing new requests. Repeated signals are ignored.
- **`forceExitTimer` with `.unref()`:** guarantees the process exits before `SIGKILL`, but doesn't keep the event loop alive by itself.
- **Shutdown delay:** endpoint removal in Kubernetes is asynchronous; for a few seconds after `SIGTERM`, traffic may still arrive. Continuing to serve during this window prevents errors.
- **`server.close(callback)`** stops accepting **new** connections; the callback fires only when **all existing connections** are closed. Without `closeIdleConnections()`, idle keep-alive connections could keep the server open until they time out. (`server.closeAllConnections()` force-closes active ones too — use it only at the timeout.)
- **`Connection: close`** header tells keep-alive clients not to reuse the connection.
- **`keepAliveTimeout` > load balancer idle timeout** avoids a race where Node closes a keep-alive socket at the same moment the LB sends a new request on it (a classic source of random 502s).
- **Resources are closed last**, because in-flight requests still need the DB and Redis.
- **`Promise.allSettled`** ensures one failing close doesn't prevent the others.

---

## Real-World Example

A team saw a burst of 502 errors during every deployment. Investigation showed: (1) the Dockerfile used `CMD npm start`, so `SIGTERM` went to npm, which didn't forward it promptly — Node was `SIGKILL`ed after 30 s with requests in flight; (2) there was no shutdown delay, so the LB kept sending traffic to closing pods. Switching to `CMD ["node", "server.js"]`, adding a 5-second readiness-fail delay, and draining connections reduced deploy errors to zero.

---

## Interview Tip

- List the **steps in order**: catch signal → fail readiness → stop accepting → drain → close resources → exit, with a **force timeout**.
- Know **`SIGTERM` vs `SIGINT` vs `SIGKILL`** and the **Kubernetes termination sequence**.
- Mention **keep-alive connections** and the **Docker PID 1 / exec form** issue — these details separate experienced engineers.
