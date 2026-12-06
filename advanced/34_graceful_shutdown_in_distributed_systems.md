# Question 34: How do you implement graceful shutdown for a Node.js service that handles HTTP traffic, WebSockets, and message queue consumers in Kubernetes?

**Difficulty:** Advanced

---

## Answer

At the intermediate level, graceful shutdown means "stop the HTTP server and close the DB pool". In a real distributed system, a single Node.js process often has **several kinds of in-flight work**, and each needs a different drain strategy:

| Work type | Risk if killed abruptly | Drain strategy |
| --- | --- | --- |
| **HTTP requests** | Client errors (502/connection reset) | Fail readiness → wait for LB → `server.close()` → close idle keep-alive sockets → wait for in-flight |
| **Long-lived connections** (WebSocket, SSE, gRPC streams) | Mass reconnection storms; lost messages | Send close/"reconnect elsewhere" message (WS code 1012), stagger closes, clients reconnect with jittered backoff |
| **Queue consumers** (RabbitMQ, Kafka, SQS, BullMQ) | Messages processed twice or stuck; long rebalances | **Stop fetching new messages**, finish in-flight ones, ack/commit, then disconnect (leave consumer group cleanly) |
| **Background jobs / timers** | Half-finished batch jobs | Stop schedulers, checkpoint progress, make jobs resumable/idempotent |
| **Outgoing calls in progress** | Dangling operations | Propagate an `AbortSignal` with a deadline |
| **Telemetry** | Lost last logs/traces/metrics | Flush loggers and OpenTelemetry exporters |
| **Resources** | Leaked DB connections, unreleased locks | Close pools, Redis, broker connections; release distributed locks |

### Ordering principles

1. **Stop intake first** (readiness false, stop consuming, stop accepting connections).
2. **Drain in-flight work** with a **deadline** shorter than Kubernetes `terminationGracePeriodSeconds`.
3. **Close dependencies last** (in-flight work still needs them).
4. **Flush telemetry**, then **exit**.
5. **Force exit** if the deadline passes (better a controlled exit than `SIGKILL` mid-write).

Because **SIGKILL can always happen** (OOM, node failure, timeout), graceful shutdown is an optimization. **Correctness must rely on idempotency, at-least-once delivery, transactions, and resumable jobs** — not on shutdown hooks always running.

### Kubernetes timing

```text
Pod marked Terminating
 ├─ endpoints controller removes pod from Services (async, takes ~1-5 s to propagate to kube-proxy/LBs)
 ├─ preStop hook runs (e.g., sleep 5)
 ├─ SIGTERM sent to PID 1
 └─ after terminationGracePeriodSeconds (default 30 s, counted from the start of termination) → SIGKILL
```

Rule of thumb: `preStop delay + drain deadline + resource close time < terminationGracePeriodSeconds`.

---

## How it works

```mermaid
flowchart TD
    S["SIGTERM received"] --> A["1. Mark not ready<br/>(readiness 503)"]
    A --> B["2. Wait for LB/endpoint propagation<br/>(~5s, or preStop hook)"]
    B --> C1["3a. HTTP: server.close()<br/>closeIdleConnections()"]
    B --> C2["3b. Consumers: pause/stop fetching<br/>finish in-flight, ack/commit"]
    B --> C3["3c. WebSockets: send 1012 close<br/>in batches, stop accepting upgrades"]
    B --> C4["3d. Schedulers: stop timers,<br/>checkpoint running jobs"]
    C1 --> D{"All drained OR<br/>deadline reached?"}
    C2 --> D
    C3 --> D
    C4 --> D
    D -->|"drained"| E["4. Close DB pools, Redis,<br/>broker connections,<br/>release locks"]
    D -->|"deadline"| F["Abort remaining work<br/>(AbortSignal), log what was cut"]
    F --> E
    E --> G["5. Flush logs + OTel"]
    G --> H["exit(0) / exit(1)"]
```

---

## Code Example

A reusable shutdown manager with phases, deadlines, and per-component hooks:

```javascript
// lifecycle.js
import { setTimeout as sleep } from 'node:timers/promises';

export class Lifecycle {
  #hooks = { stopIntake: [], drain: [], closeResources: [], flush: [] };
  #shuttingDown = false;
  #abortController = new AbortController();

  get isShuttingDown() { return this.#shuttingDown; }
  /** Signal that aborts in-flight work when the drain deadline passes */
  get signal() { return this.#abortController.signal; }

  on(phase, name, fn) {
    this.#hooks[phase].push({ name, fn });
    return this;
  }

  async #runPhase(phase, { timeoutMs, logger }) {
    const results = await Promise.allSettled(
      this.#hooks[phase].map(({ name, fn }) =>
        Promise.race([
          Promise.resolve().then(fn),
          sleep(timeoutMs).then(() => { throw new Error(`${phase}:${name} timed out after ${timeoutMs}ms`); }),
        ]).then(() => logger.info(`${phase}:${name} done`)),
      ),
    );
    for (const r of results) if (r.status === 'rejected') logger.error(r.reason.message);
    return results.every((r) => r.status === 'fulfilled');
  }

  install({ logger, lbPropagationMs = 5_000, drainTimeoutMs = 20_000, totalTimeoutMs = 28_000 }) {
    const shutdown = async (signal) => {
      if (this.#shuttingDown) return;
      this.#shuttingDown = true;
      logger.info({ signal }, 'Graceful shutdown started');

      const hardExit = setTimeout(() => {
        logger.error('Shutdown exceeded total timeout; forcing exit');
        process.exit(1);
      }, totalTimeoutMs);
      hardExit.unref();

      await sleep(lbPropagationMs);                                     // readiness already failing
      await this.#runPhase('stopIntake', { timeoutMs: 2_000, logger });
      const drained = await this.#runPhase('drain', { timeoutMs: drainTimeoutMs, logger });
      if (!drained) this.#abortController.abort(new Error('Shutdown deadline reached'));
      await this.#runPhase('closeResources', { timeoutMs: 3_000, logger });
      await this.#runPhase('flush', { timeoutMs: 2_000, logger });

      logger.info('Shutdown complete');
      process.exit(drained ? 0 : 1);
    };

    process.once('SIGTERM', () => shutdown('SIGTERM'));
    process.once('SIGINT', () => shutdown('SIGINT'));
  }
}
```

Wiring HTTP, Kafka consumer, BullMQ worker, WebSockets, DB, Redis, and OpenTelemetry:

```javascript
// main.js
import http from 'node:http';
import { Lifecycle } from './lifecycle.js';

const lifecycle = new Lifecycle();

// ---- HTTP ----
const app = createApp({ isShuttingDown: () => lifecycle.isShuttingDown, signal: lifecycle.signal });
const server = http.createServer(app);
server.keepAliveTimeout = 65_000;
server.headersTimeout = 66_000;
server.listen(3000);

let serverClosed;
lifecycle
  .on('stopIntake', 'http', () => {
    serverClosed = new Promise((resolve) => server.close(resolve)); // stop accepting new connections
    server.closeIdleConnections();                                    // drop idle keep-alive sockets now
  })
  .on('drain', 'http', () => serverClosed);                           // wait for in-flight requests

// ---- Kafka consumer (kafkajs) ----
lifecycle
  .on('stopIntake', 'kafka', () => consumer.pause([{ topic: 'orders' }])) // no new batches
  .on('drain', 'kafka', () => consumer.disconnect());                     // waits for in-flight eachMessage, commits, leaves group

// ---- BullMQ worker ----
lifecycle.on('drain', 'bullmq', () => worker.close()); // waits for active jobs to finish; no new jobs fetched

// ---- WebSockets (ws, created with { noServer: true }) ----
let acceptingUpgrades = true;
server.on('upgrade', (req, socket, head) => {
  if (!acceptingUpgrades) {
    socket.end('HTTP/1.1 503 Service Unavailable\r\n\r\n'); // client reconnects to another pod
    return;
  }
  wss.handleUpgrade(req, socket, head, (ws) => wss.emit('connection', ws, req));
});

lifecycle
  .on('stopIntake', 'ws', () => { acceptingUpgrades = false; })
  .on('drain', 'ws', async () => {
    const clients = [...wss.clients];
    for (let i = 0; i < clients.length; i += 500) {               // close in batches to avoid a reconnect stampede
      for (const ws of clients.slice(i, i + 500)) ws.close(1012, 'Server restarting');
      await new Promise((r) => setTimeout(r, 200));
    }
  });

// ---- Scheduled jobs ----
lifecycle.on('stopIntake', 'scheduler', () => clearInterval(cleanupInterval));

// ---- Resources (closed after drain) ----
lifecycle
  .on('closeResources', 'postgres', () => pool.end())
  .on('closeResources', 'redis', () => redis.quit())
  .on('closeResources', 'locks', () => lockManager.releaseAll());

// ---- Telemetry ----
lifecycle
  .on('flush', 'otel', () => otelSdk.shutdown())
  .on('flush', 'logger', () => new Promise((resolve) => logger.flush(resolve)));

lifecycle.install({ logger, lbPropagationMs: 5_000, drainTimeoutMs: 20_000, totalTimeoutMs: 28_000 });
```

Readiness endpoint and propagating the shutdown signal into request work:

```javascript
// app.js (excerpt)
export function createApp({ isShuttingDown, signal: shutdownSignal }) {
  const app = express();

  app.get('/health/ready', (req, res) => res.status(isShuttingDown() ? 503 : 200).end());
  app.get('/health/live', (req, res) => res.status(200).end());

  app.use((req, res, next) => {
    // Each request gets a signal that aborts on client disconnect, request timeout, or shutdown deadline
    const requestController = new AbortController();
    req.on('close', () => requestController.abort());
    req.signal = AbortSignal.any([requestController.signal, shutdownSignal, AbortSignal.timeout(15_000)]);
    if (isShuttingDown()) res.set('Connection', 'close');
    next();
  });

  app.post('/reports', async (req, res) => {
    const report = await reportService.generate(req.body, { signal: req.signal }); // passes signal to DB/HTTP calls
    res.json(report);
  });

  return app;
}
```

## Code Explanation

- **`Lifecycle`** organizes shutdown into **phases**: stop intake → drain → close resources → flush. Each hook has a **timeout**, failures are logged but don't block other hooks, and a **hard exit** timer guarantees termination before Kubernetes sends SIGKILL (28 s < 30 s grace period).
- **LB propagation wait:** readiness already returns 503, but endpoint removal is asynchronous; serving normally for ~5 s avoids sending errors to requests still routed here.
- **HTTP:** `server.close()` stops accepting; `closeIdleConnections()` closes idle keep-alive sockets so they don't hold the server open; the drain phase waits for active requests.
- **Kafka:** `pause` stops fetching new batches; `disconnect` waits for the in-flight handler, commits offsets, and leaves the consumer group **cleanly**, triggering a fast rebalance instead of waiting for session timeouts.
- **BullMQ:** `worker.close()` stops taking new jobs and waits for active ones.
- **WebSockets:** clients receive close code **1012** ("service restart") in batches, spreading out the reconnection load; clients should reconnect with jittered backoff to other pods.
- **Abort propagation:** if draining exceeds the deadline, `lifecycle.signal` aborts, and every request's combined `AbortSignal` (`AbortSignal.any`) cancels outgoing calls promptly rather than being killed mid-operation.
- **Resources and telemetry last:** in-flight work needs DB/Redis until drained; OpenTelemetry and pino are flushed so the last logs/spans aren't lost.
- **Exit code** 1 when the drain was incomplete, making forced shutdowns visible in monitoring.

---

## Real-World Example

An events platform saw duplicate notifications after every deploy. Investigation showed Kafka consumers were SIGKILLed mid-batch: messages had been processed (notifications sent) but offsets weren't committed, so new pods re-processed them. Two changes fixed it: (1) graceful consumer shutdown (pause → finish → commit → disconnect) within the grace period, and (2) — because SIGKILL can still happen — **idempotent notification sending** keyed by event ID. Deploy-time duplicates went to zero, and even OOM-kills no longer caused duplicates.

---

## Interview Tip

- List **all types of in-flight work** (HTTP, long-lived connections, consumers, jobs, outgoing calls, telemetry) and the **drain strategy** for each.
- Emphasize **ordering** (stop intake → drain → close → flush → exit) and **deadlines aligned with Kubernetes timing**.
- Explain **AbortSignal propagation** for cancelling work at the deadline.
- State clearly that **correctness must not depend on graceful shutdown** — idempotency and at-least-once handling are still required.
