# Question 32: How do you implement logging and monitoring in a production Node.js application?

**Difficulty:** Intermediate

---

## Answer

In production you can't attach a debugger or watch `console.log`. You need **logs** to understand what happened and **metrics** to know how the system is behaving right now.

### Logging best practices

1. **Structured logs (JSON)**, not free text — searchable and filterable in tools like Elasticsearch/Kibana, Loki/Grafana, Datadog, CloudWatch.
2. **Use a fast logger:** **pino** (very low overhead, writes asynchronously) or winston. Avoid `console.log` in hot paths — it's synchronous when writing to files/terminals.
3. **Log levels:** `fatal`, `error`, `warn`, `info`, `debug`, `trace`. Production usually runs at `info`; you can raise verbosity temporarily.
4. **Correlation / request IDs** in every log line, propagated to downstream services, so you can follow one request across the system.
5. **Context, not noise:** log events with useful fields (`userId`, `orderId`, `durationMs`), not "entering function X".
6. **Never log secrets or sensitive data:** passwords, tokens, full credit card numbers, `Authorization` headers. Use **redaction**.
7. **Write to stdout**, and let the platform (Docker, Kubernetes, a log agent) collect and ship logs (Twelve-Factor principle).
8. **Log errors with stack traces** (`err` serializer).

### Monitoring: the key signals

- **RED metrics** for every service: **R**ate (requests/sec), **E**rrors (error rate), **D**uration (latency percentiles p50/p95/p99).
- **USE / runtime metrics:** CPU, memory (`rss`, heap), **event loop lag/utilization**, GC pauses, active handles.
- **Dependencies:** DB pool usage, query latency, Redis latency, external API error rates.
- **Business metrics:** orders/min, failed payments, signups.

### Tooling

- **Metrics:** Prometheus (`prom-client`) + Grafana, Datadog, New Relic, CloudWatch.
- **Tracing:** OpenTelemetry → Jaeger/Tempo/Datadog/Honeycomb (covered at the advanced level).
- **Errors:** Sentry, Rollbar.
- **Alerting:** on symptoms users feel (high error rate, high p99 latency), not on every CPU blip.
- **Health checks:** `/health/live` (process alive) and `/health/ready` (can serve traffic: DB reachable, etc.).

---

## How it works

```mermaid
flowchart LR
    subgraph Node["Node.js service"]
        A["pino logger<br/>JSON to stdout"]
        B["prom-client<br/>/metrics endpoint"]
        C["Sentry SDK<br/>exceptions"]
    end
    A --> D["Log agent<br/>(Fluent Bit / Vector)"]
    D --> E[("Log store<br/>Loki / Elasticsearch")]
    B -->|"scraped every 15s"| F[("Prometheus")]
    F --> G["Grafana dashboards"]
    F --> H["Alertmanager<br/>-> Slack / PagerDuty"]
    E --> G
    C --> I["Sentry<br/>error grouping"]
```

**How to read it:** the app only writes logs to stdout and exposes metrics on an HTTP endpoint. External agents collect and store them. Dashboards and alerts are built on top. The app stays simple and the infrastructure handles routing, retention, and querying.

---

## Code Example

```javascript
// logger.js
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  base: { service: 'orders-api', env: process.env.NODE_ENV, version: process.env.APP_VERSION },
  redact: {
    paths: ['req.headers.authorization', 'req.headers.cookie', '*.password', '*.token', '*.cardNumber'],
    censor: '[REDACTED]',
  },
  timestamp: pino.stdTimeFunctions.isoTime,
});
```

```javascript
// app.js
import express from 'express';
import { pinoHttp } from 'pino-http';
import { randomUUID } from 'node:crypto';
import client from 'prom-client';
import { monitorEventLoopDelay } from 'node:perf_hooks';
import { logger } from './logger.js';

const app = express();

// 1. Request logging with request IDs
app.use(
  pinoHttp({
    logger,
    genReqId: (req, res) => {
      const id = req.headers['x-request-id'] ?? randomUUID();
      res.setHeader('x-request-id', id);
      return id;
    },
    customLogLevel: (req, res, err) => (err || res.statusCode >= 500 ? 'error' : res.statusCode >= 400 ? 'warn' : 'info'),
    autoLogging: { ignore: (req) => req.url.startsWith('/health') || req.url === '/metrics' },
  }),
);

// 2. Metrics
const register = new client.Registry();
client.collectDefaultMetrics({ register }); // CPU, memory, GC, event loop lag, handles

const httpDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration in seconds',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [0.01, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
  registers: [register],
});

app.use((req, res, next) => {
  const end = httpDuration.startTimer();
  res.on('finish', () => {
    // Use the route PATTERN (/orders/:id), not the URL, to avoid unbounded label cardinality
    end({ method: req.method, route: req.route?.path ?? 'unmatched', status_code: res.statusCode });
  });
  next();
});

const loopDelay = monitorEventLoopDelay({ resolution: 20 });
loopDelay.enable();
new client.Gauge({
  name: 'event_loop_delay_p99_ms',
  help: 'p99 event loop delay in ms',
  registers: [register],
  collect() {
    this.set(loopDelay.percentile(99) / 1e6);
    loopDelay.reset();
  },
});

app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType).send(await register.metrics());
});

// 3. Health checks
app.get('/health/live', (req, res) => res.json({ status: 'ok' }));
app.get('/health/ready', async (req, res) => {
  try {
    await pool.query('SELECT 1');
    res.json({ status: 'ready' });
  } catch {
    res.status(503).json({ status: 'not ready' });
  }
});

// 4. Business logging with context
app.post('/orders', async (req, res) => {
  const order = await orderService.create(req.body);
  req.log.info({ orderId: order.id, totalCents: order.totalCents }, 'Order created');
  res.status(201).json(order);
});

// 5. Error logging
app.use((err, req, res, next) => {
  req.log.error({ err }, 'Request failed');
  res.status(500).json({ error: 'Internal Server Error', requestId: req.id });
});
```

Example log line:

```json
{"level":30,"time":"2026-12-06T10:15:02.123Z","service":"orders-api","env":"production","reqId":"5f0c...","orderId":"o-981","totalCents":4999,"msg":"Order created"}
```

## Code Explanation

- **`pino`** produces JSON lines. `base` fields are added to every line so logs can be filtered by service, environment, and version (useful after deploys).
- **`redact`** removes sensitive values before they're written — even if a developer logs a whole request accidentally.
- **`pino-http`** logs each request once when it completes (method, URL, status, response time) and attaches `req.log`, a child logger that automatically includes the request ID.
- **Request ID:** reused from an upstream proxy if present, otherwise generated; returned to the client so support teams can find logs for a specific user complaint.
- **`collectDefaultMetrics`** exposes process-level metrics (CPU, heap, GC, event loop lag).
- **Histogram** records request durations by method, **route pattern**, and status. Using `req.originalUrl` instead would create a new time series for every ID (`/orders/1`, `/orders/2`...) — **high cardinality** can overload Prometheus.
- **Event loop delay gauge** detects blocking code: if p99 delay rises to hundreds of milliseconds, something is hogging the main thread.
- **Liveness vs readiness:** liveness says "restart me if I fail"; readiness says "don't send me traffic right now" (e.g., DB unreachable). Mixing them up can cause cascading restarts.

---

## Real-World Example

An alert fired: "p99 latency > 1 s for 5 minutes on orders-api". The Grafana dashboard showed event loop delay spiking at the same time. Filtering logs by the slow time window and `responseTime > 1000` revealed all slow requests were `GET /reports/export`, which was serializing a 40 MB JSON response on the main thread. The fix (streaming the export) was identified within minutes because logs and metrics were correlated by time and route.

---

## Interview Tip

- Mention **structured JSON logs, log levels, request IDs, redaction, stdout**.
- Mention **RED metrics, event loop lag, percentiles (not averages)**, and **health checks (liveness vs readiness)**.
- Warn about **high-cardinality labels** and **logging sensitive data** — common production mistakes.
