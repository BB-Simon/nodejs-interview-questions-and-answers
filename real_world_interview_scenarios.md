# Real-World Node.js Interview Scenarios

These scenario questions are what Senior (and strong Mid-Level) interviews use to separate people who **know concepts** from people who have **operated production systems**. For each scenario you get:

- **The problem**
- **How to investigate**
- **A step-by-step solution**
- **Code or architecture examples**
- **Trade-offs and best practices**

> How to answer scenario questions in an interview: **clarify** (scale, constraints, what "slow" means), **mitigate first** if it's an incident, **investigate with data**, **fix the root cause**, then **prevent recurrence** (alerts, tests, guardrails). Say your assumptions out loud.

---

## Table of Contents

1. [The API becomes slow under thousands of concurrent requests](#scenario-1-the-api-becomes-slow-under-thousands-of-concurrent-requests)
2. [Memory usage grows continuously](#scenario-2-memory-usage-grows-continuously)
3. [A CPU-intensive operation blocks the API](#scenario-3-a-cpu-intensive-operation-blocks-the-api)
4. [Preventing duplicate payment requests](#scenario-4-preventing-duplicate-payment-requests)
5. [Designing a scalable notification system](#scenario-5-designing-a-scalable-notification-system)
6. [Graceful shutdown without losing active requests](#scenario-6-graceful-shutdown-without-losing-active-requests)
7. [Preventing database connection exhaustion](#scenario-7-preventing-database-connection-exhaustion)
8. [Designing a reliable background job processing system](#scenario-8-designing-a-reliable-background-job-processing-system)
9. [Handling failures between microservices](#scenario-9-handling-failures-between-microservices)
10. [The API works locally but fails in production](#scenario-10-the-api-works-locally-but-fails-in-production)
11. [Random 502 errors behind the load balancer](#scenario-11-random-502-errors-behind-the-load-balancer)
12. [Integrating with a third-party API that rate-limits you](#scenario-12-integrating-with-a-third-party-api-that-rate-limits-you)
13. [Importing a 10-million-row CSV uploaded by a customer](#scenario-13-importing-a-10-million-row-csv-uploaded-by-a-customer)
14. [Database overload right after every deployment](#scenario-14-database-overload-right-after-every-deployment)
15. [Guaranteeing tenant data isolation in a multi-tenant SaaS](#scenario-15-guaranteeing-tenant-data-isolation-in-a-multi-tenant-saas)
16. [Changing the schema of a 500-million-row table with zero downtime](#scenario-16-changing-the-schema-of-a-500-million-row-table-with-zero-downtime)
17. [A real-time dashboard for 100,000 concurrent users](#scenario-17-a-real-time-dashboard-for-100000-concurrent-users)
18. [Latency spikes every few minutes](#scenario-18-latency-spikes-every-few-minutes)
19. [Scheduled jobs run multiple times after scaling out](#scenario-19-scheduled-jobs-run-multiple-times-after-scaling-out)

---

## Scenario 1: The API becomes slow under thousands of concurrent requests

### The problem

At normal load, p95 latency is 80 ms. During peak traffic (3,000+ concurrent requests), p95 jumps to 4 seconds and some requests time out.

### How to investigate

1. **Is the event loop blocked or waiting?** Check **event loop delay** (`monitorEventLoopDelay`) and **event loop utilization**.
   - **High lag / ELU ≈ 1** → CPU-bound work on the main thread.
   - **Low lag** but high latency → requests are **waiting** on something (DB pool, external API, thread pool).
2. **Distributed traces** for slow requests: which span is slow?
3. **Dependency metrics:** DB pool `waitingCount`, slow query log / `pg_stat_statements`, Redis latency, upstream latency.
4. **Per-instance view:** are all instances slow (shared bottleneck) or a few (bad node, uneven balancing)?
5. **Load test** to reproduce (`autocannon`, `k6`).

### Step-by-step solution

1. **If CPU-bound:** CPU profile / flame graph → move heavy work to worker threads, stream large responses, fix regexes, cache computed results.
2. **If DB-bound:** optimize the top queries (indexes, N+1 fixes), right-size the pool, add caching, read replicas.
3. **If upstream-bound:** parallelize independent calls, keep-alive agents, timeouts, circuit breakers, caching.
4. **If thread-pool-bound** (fs/dns/crypto/zlib latency rising): raise `UV_THREADPOOL_SIZE`, reduce such work on hot paths.
5. **Scale horizontally** (more instances/cores) once per-request efficiency is reasonable.
6. **Protect under overload:** load shedding (503 when lag is high), rate limiting, bounded concurrency.

### Code example

```javascript
import { monitorEventLoopDelay, performance } from 'node:perf_hooks';

const lag = monitorEventLoopDelay({ resolution: 10 });
lag.enable();

setInterval(() => {
  const elu = performance.eventLoopUtilization();
  metrics.gauge('event_loop_lag_p99_ms', lag.percentile(99) / 1e6);
  metrics.gauge('event_loop_utilization', elu.utilization);
  metrics.gauge('db_pool_waiting', pool.waitingCount);
  lag.reset();
}, 10_000).unref();
```

### Trade-offs and best practices

- Scaling out before diagnosing can **hide** inefficiency or even **worsen** a DB bottleneck (more connections).
- Always measure **percentiles**, not averages.
- Keep a performance baseline in CI for critical endpoints.

---

## Scenario 2: Memory usage grows continuously

### The problem

Pods restart every ~18 hours with `OOMKilled`. Memory grows linearly with traffic.

### How to investigate

1. Which metric grows: **`heapUsed`** (JS objects) or **`rss` / `external`** (Buffers, native memory)?
2. Correlate with deploys and specific traffic (an endpoint, a customer, WebSocket connections).
3. On one instance **removed from rotation**: take **three heap snapshots** (after warm-up, after load, after more load) and use the **Comparison** view.
4. Follow the **retainers** of growing objects to a GC root.
5. Check active handles (`process.getActiveResourcesInfo()`): growing `Timeout` or socket counts indicate leaked timers/connections.

### Step-by-step solution

1. Identify the retaining structure — typical culprits: unbounded `Map` caches, listeners added per request, timers not cleared, closures capturing `req`/large buffers, promises that never settle, unconsumed `fetch` bodies.
2. Fix the root cause (bound caches with LRU + TTL, remove listeners, `clearTimeout` in `finally`, store only needed fields).
3. Set `--max-old-space-size` to ~75% of the container limit and enable `--heapsnapshot-near-heap-limit` for future evidence.
4. Load test and confirm a **flat** memory baseline after GC.
5. Add an alert on memory slope, not just a threshold.

### Code example

```javascript
// Before: leaks one entry per unique key forever
const cache = new Map();

// After: bounded and expiring
import { LRUCache } from 'lru-cache';
const cache2 = new LRUCache({ max: 20_000, ttl: 10 * 60 * 1000 });

// Leaked timeout pattern fixed with finally
async function callWithTimeout(promise, ms) {
  let timer;
  try {
    return await Promise.race([promise, new Promise((_, reject) => { timer = setTimeout(() => reject(new Error('timeout')), ms); })]);
  } finally {
    clearTimeout(timer); // without this, every successful call leaves a pending timer + closure
  }
}
```

### Trade-offs and best practices

- Heap snapshots **pause** the process and can double memory — never take them on an instance serving traffic.
- Snapshots contain user data — treat them as sensitive.
- "Restart nightly" is a workaround, not a fix.

---

## Scenario 3: A CPU-intensive operation blocks the API

### The problem

An endpoint generates a PDF report with charts. While it runs (~2 s), every other request on that instance stalls, including health checks.

### How to investigate

- Event loop lag spikes coincide with report requests.
- CPU profile shows time in PDF rendering / chart computation / `JSON.stringify`.

### Step-by-step solution

1. **Decide whether the user must wait:**
   - **Needs immediate result** → run it in a **worker thread pool** (piscina) with a bounded queue and timeouts.
   - **Can be asynchronous** → enqueue a job (BullMQ/RabbitMQ), return **202 Accepted** with a job ID, process in a separate worker service, notify by email/webhook/WebSocket or polling.
2. Keep the API process lean; scale worker services independently.
3. Add load shedding so a burst of reports can't exhaust the API.

### Code example

```javascript
import { Piscina } from 'piscina';
import os from 'node:os';

const pdfPool = new Piscina({
  filename: new URL('./render-pdf.worker.js', import.meta.url).href,
  maxThreads: Math.max(1, os.availableParallelism() - 1),
  maxQueue: 100, // reject when overloaded instead of queueing forever
});

app.post('/reports', async (req, res) => {
  if (req.query.async === 'true') {
    const job = await reportQueue.add('render', { userId: req.user.id, params: req.body }, { attempts: 3 });
    return res.status(202).location(`/jobs/${job.id}`).json({ jobId: job.id });
  }
  const pdf = await pdfPool.run({ params: req.body }, { signal: AbortSignal.timeout(15_000) });
  res.type('application/pdf').send(Buffer.from(pdf));
});
```

### Trade-offs and best practices

- Worker threads add serialization cost — **transfer** buffers instead of cloning large data.
- Queues add latency and complexity but give retries, persistence, and independent scaling.
- `async`/`await` alone does **not** make CPU work non-blocking.

---

## Scenario 4: Preventing duplicate payment requests

### The problem

Some customers are charged twice: mobile clients retry after timeouts, users double-click, and the load balancer retries on connection resets.

### How to investigate

- Find duplicate charges: same customer, same amount, seconds apart.
- Check client retry logic, gateway retry settings, and request logs for identical bodies.

### Step-by-step solution

1. **Client** generates an **Idempotency-Key** (UUID) per logical payment and reuses it on retries.
2. **Server** atomically claims the key (`INSERT ... ON CONFLICT DO NOTHING`), stores a request fingerprint and the final response, and **replays** the stored response for duplicates; concurrent duplicates get **409**.
3. **Database guard:** `UNIQUE(order_id)` on payments; conditional state transition `UPDATE orders SET status='PAID' WHERE id=$1 AND status='PENDING_PAYMENT'`.
4. **Payment provider:** pass an idempotency key (e.g., `payment:${orderId}`) so retries to Stripe/Adyen never double-charge.
5. **UI:** disable the button after click.

### Code example

```javascript
app.post('/payments', authenticate, async (req, res) => {
  const userId = req.user.id;
  const key = req.get('idempotency-key');
  const fingerprint = sha256(JSON.stringify(req.body));

  // 1. Atomically claim the key: only one concurrent request can win
  const claim = await pool.query(
    `INSERT INTO idempotency_keys (user_id, key, fingerprint, status) VALUES ($1, $2, $3, 'IN_PROGRESS')
     ON CONFLICT (user_id, key) DO NOTHING`,
    [userId, key, fingerprint],
  );
  if (claim.rowCount === 0) {
    const existing = await getKey(userId, key);
    if (existing.fingerprint !== fingerprint) return res.status(422).json({ error: 'Key reused with different body' });
    if (existing.status === 'COMPLETED') return res.status(existing.code).json(existing.body); // replay
    return res.status(409).set('Retry-After', '2').json({ error: 'Request in progress' });
  }

  // 2. Provider-level idempotency: retries never double-charge
  const { orderId } = req.body;
  const charge = await stripe.paymentIntents.create(
    await buildPaymentParams(orderId, userId),
    { idempotencyKey: `payment:${orderId}` },
  );

  // 3. Store the result so duplicates get the same response
  const body = { paymentId: charge.id, status: charge.status };
  await completeKey(userId, key, 201, body);
  res.status(201).json(body);
});
```

### Trade-offs and best practices

- Store keys for a bounded period (e.g., 24 h) and scope them per user.
- Delete the key on 5xx so clients can retry; keep it for 4xx/2xx.
- Idempotency must exist at **every layer** — API, DB constraints, provider, and message consumers.

---

## Scenario 5: Designing a scalable notification system

### The problem

Send email, SMS, and push notifications for many events (order placed, shipped, password reset, marketing) to millions of users, respecting user preferences, rate limits, and quiet hours.

### How to investigate (clarify)

- Volume and peaks (e.g., 5M/day, campaigns spike 100×)? Latency requirements (password reset in seconds vs marketing in hours)? Delivery guarantees? Per-provider rate limits?

### Step-by-step solution

1. **Producers** publish domain events (`order.shipped`) via the **outbox** pattern.
2. **Notification service** consumes events, loads user **preferences** and templates, decides channels, and creates **notification jobs**.
3. **Separate queues per channel and priority** (transactional vs marketing) so a marketing blast can't delay password resets.
4. **Channel workers** call providers (SES/SendGrid, Twilio, FCM/APNs) with **rate limiting**, **retries with backoff**, **circuit breakers**, and **idempotency** (dedupe by `notificationId`).
5. **Status tracking** (queued → sent → delivered/failed) via provider webhooks; DLQ for permanent failures.
6. **Scheduling** (quiet hours, time zones) with delayed jobs.

### Architecture

```mermaid
flowchart LR
    S1["Order service"] -->|"outbox -> order.shipped"| BUS{{"Kafka / RabbitMQ"}}
    S2["Auth service"] -->|"password.reset_requested"| BUS
    BUS --> NS["Notification service<br/>preferences, templates,<br/>dedupe, routing"]
    NS --> QH["Queue: transactional (high priority)"]
    NS --> QL["Queue: marketing (low priority)"]
    QH --> EW["Email workers<br/>rate limited"]
    QH --> SW["SMS workers"]
    QL --> EW
    QH --> PW["Push workers"]
    EW --> SES["Email provider"]
    SW --> TW["SMS provider"]
    PW --> FCM["FCM / APNs"]
    SES -->|"delivery webhooks"| NS
```

### Code example

```javascript
// Consumer: dedupe, preferences, priority routing
async function handleEvent(event) {
  await processOnce(event.id, async () => {
    const user = await users.get(event.data.userId);
    const prefs = await preferences.get(user.id);
    const priority = event.type === 'password.reset_requested' ? 'transactional' : 'marketing';

    for (const channel of selectChannels(event.type, prefs)) {
      await queues[priority].add(channel, {
        notificationId: `${event.id}:${channel}`, // idempotency key for workers/providers
        userId: user.id,
        template: event.type,
        data: event.data,
      }, { jobId: `${event.id}:${channel}`, attempts: 5, backoff: { type: 'exponential', delay: 5_000 } });
    }
  });
}
```

### Trade-offs and best practices

- At-least-once delivery means users may occasionally get duplicates — dedupe by `notificationId` and use provider idempotency where available.
- Separate queues by priority; apply per-provider rate limits (token bucket in Redis).
- Respect unsubscribe/consent regulations; store minimal personal data.

---

## Scenario 6: Graceful shutdown without losing active requests

### The problem

Every deployment produces a burst of 502/503 errors and some half-processed jobs.

### How to investigate

- Does the app handle `SIGTERM`? Does the Dockerfile use exec form (`CMD ["node", ...]`) so Node receives signals?
- Kubernetes `terminationGracePeriodSeconds`, readiness probes, `preStop` hooks.
- Load balancer idle timeout vs Node `keepAliveTimeout`.

### Step-by-step solution

1. On `SIGTERM`: mark **not ready** (readiness 503).
2. Wait a few seconds for endpoint removal to propagate.
3. `server.close()` + `server.closeIdleConnections()`; wait for in-flight requests.
4. Stop queue consumers (pause → finish in-flight → ack/commit → disconnect).
5. Close DB/Redis pools, flush logs/telemetry, exit.
6. Force exit before the grace period ends.
7. Make jobs/consumers **idempotent**, because SIGKILL can still happen.

### Code example

```javascript
let shuttingDown = false;
app.get('/health/ready', (req, res) => res.status(shuttingDown ? 503 : 200).end());

process.once('SIGTERM', async () => {
  shuttingDown = true;
  setTimeout(() => process.exit(1), 25_000).unref();     // safety net
  await new Promise((r) => setTimeout(r, 5_000));         // LB propagation
  await new Promise((r) => { server.close(r); server.closeIdleConnections(); });
  await consumer.disconnect();
  await Promise.allSettled([pool.end(), redis.quit()]);
  process.exit(0);
});
```

### Trade-offs and best practices

- A longer grace period = slower deploys; keep request timeouts shorter than the drain window.
- Set `server.keepAliveTimeout` above the LB idle timeout to avoid 502s on reused connections.

---

## Scenario 7: Preventing database connection exhaustion

### The problem

During traffic spikes, the database returns `FATAL: sorry, too many clients already` and requests hang.

### How to investigate

- `pg_stat_activity`: connections per `application_name` and state (`idle in transaction` = leaks/long transactions).
- App metrics: pool `totalCount`, `waitingCount`.
- Math: **pool max × number of instances** vs `max_connections`.
- Look for code paths that acquire clients without releasing them on errors.

### Step-by-step solution

1. **Fix leaks:** always `release()` in `finally` (or use `pool.query()` which auto-releases).
2. **Right-size pools:** `pool max × instances ≤ ~80% of max_connections`; smaller pools often give **better** throughput.
3. Add **timeouts:** `connectionTimeoutMillis` (fail fast), `statement_timeout`, `idle_in_transaction_session_timeout`.
4. Add an **external pooler** (PgBouncer in transaction mode, RDS Proxy) for many instances or serverless.
5. **Keep transactions short** — no external HTTP calls inside them.
6. Cache hot reads, use read replicas.
7. Alert on `waitingCount > 0` for sustained periods.

### Code example

```javascript
const pool = new pg.Pool({
  max: Number(process.env.DB_POOL_MAX ?? 10),
  connectionTimeoutMillis: 3_000,
  idleTimeoutMillis: 30_000,
  statement_timeout: 10_000,
  application_name: `orders-api-${process.env.HOSTNAME}`,
});

export async function withClient(fn) {
  const client = await pool.connect();
  try {
    return await fn(client);
  } finally {
    client.release(); // never leak, even on errors
  }
}
```

### Trade-offs and best practices

- PgBouncer transaction mode breaks session features (session-level prepared statements, `SET`, advisory session locks) — plan for that.
- Autoscaling app instances without capping total connections moves the bottleneck to the DB.

---

## Scenario 8: Designing a reliable background job processing system

### The problem

You need to process jobs like sending invoices, generating thumbnails, syncing with CRMs — reliably, with retries, without losing jobs on crashes, and with visibility.

### Step-by-step solution

1. **Durable queue:** BullMQ (Redis with AOF persistence), RabbitMQ (quorum queues), SQS, or a PostgreSQL table with `FOR UPDATE SKIP LOCKED` for moderate volumes.
2. **Enqueue reliably:** use the **outbox** pattern when the job is created as part of a DB transaction.
3. **Idempotent handlers:** jobs may run more than once.
4. **Retries with exponential backoff + jitter**; **DLQ** after N attempts; distinguish permanent vs transient errors.
5. **Concurrency control** per worker; **rate limits** per external API.
6. **Timeouts and stalled-job detection** (lock renewal/visibility timeout).
7. **Graceful shutdown** of workers.
8. **Observability:** queue depth, age of oldest job, failure rate, processing time; a dashboard (Bull Board) and alerts.
9. **Priorities and separate queues** for different workloads.

### Code example

```javascript
import { Queue, Worker, QueueEvents } from 'bullmq';

const connection = { url: process.env.REDIS_URL };
export const invoiceQueue = new Queue('invoices', {
  connection,
  defaultJobOptions: { attempts: 6, backoff: { type: 'exponential', delay: 2_000 }, removeOnComplete: 1_000, removeOnFail: false },
});

const worker = new Worker('invoices', async (job) => {
  // idempotent: the invoice number is derived from the order; provider call uses an idempotency key
  const invoice = await invoices.ensureCreated(job.data.orderId);
  await emailProvider.send({ to: invoice.email, template: 'invoice', idempotencyKey: `invoice-email:${invoice.id}` });
}, {
  connection,
  concurrency: 10,
  limiter: { max: 50, duration: 1_000 }, // respect provider rate limits
});

worker.on('failed', (job, error) => {
  if (job && job.attemptsMade >= job.opts.attempts) logger.error({ jobId: job.id, err: error }, 'Job moved to failed set (DLQ)');
});

process.once('SIGTERM', () => worker.close()); // finish active jobs
```

### Trade-offs and best practices

- Redis-based queues are fast and simple; for strict durability or very high volume, consider Kafka/RabbitMQ/SQS.
- Exactly-once is unrealistic — design for **at-least-once + idempotency**.
- Monitor the **oldest job age**, not just the count.

---

## Scenario 9: Handling failures between microservices

### The problem

When the Inventory service is slow, the Order service's threads pile up, latency explodes, and eventually the whole checkout flow and unrelated endpoints fail.

### How to investigate

- Traces show long waits on Inventory calls; Order service memory and sockets grow; no timeouts configured.

### Step-by-step solution

1. **Timeouts** on every outbound call (connect, headers, body), aligned with the caller's deadline.
2. **Retries** only for transient errors, with backoff + jitter and a **retry budget**; only for idempotent requests.
3. **Circuit breaker** per dependency; **fallbacks** (cached data, degraded feature, queue for later).
4. **Bulkheads:** cap concurrent calls per dependency so one slow service can't consume all resources.
5. **Asynchronous communication** where possible (events instead of synchronous chains).
6. **Sagas** with compensations for multi-service workflows.
7. **Observability:** distributed tracing, per-dependency RED metrics, alerts on circuit-open events.

### Code example

```javascript
import CircuitBreaker from 'opossum';
import pLimit from 'p-limit';

const inventoryBulkhead = pLimit(50); // bulkhead: max 50 in-flight calls

const checkStock = (items) =>
  inventoryBulkhead(() =>
    fetch('http://inventory/v1/stock/check', {
      method: 'POST',
      body: JSON.stringify({ items }),
      headers: { 'content-type': 'application/json' },
      signal: AbortSignal.timeout(800),
    }).then((r) => {
      if (!r.ok) throw Object.assign(new Error(`inventory ${r.status}`), { status: r.status });
      return r.json();
    }),
  );

const breaker = new CircuitBreaker(checkStock, { timeout: 1_000, errorThresholdPercentage: 50, volumeThreshold: 20, resetTimeout: 15_000 });
breaker.fallback(() => ({ available: true, optimistic: true })); // business decision: accept order, verify asynchronously
```

### Trade-offs and best practices

- Fallbacks are **business decisions** (e.g., accept orders optimistically and reconcile later vs reject them).
- Too-aggressive retries cause retry storms; too-long timeouts cause resource exhaustion.

---

## Scenario 10: The API works locally but fails in production

### The problem

A feature works perfectly on a developer laptop but fails in production with 500 errors or wrong behavior.

### How to investigate (checklist)

| Area | Typical cause |
| --- | --- |
| **Configuration** | Missing/different env vars, string `"false"` treated as truthy, wrong `NODE_ENV` |
| **Versions** | Different Node.js version (`.nvmrc` vs Docker image), lock file not used (`npm install` vs `npm ci`) |
| **Dependencies** | devDependency used at runtime but omitted in production install |
| **File system** | Relative paths resolved from `process.cwd()`, read-only root FS, case-sensitive file names on Linux (`User.js` vs `user.js`) |
| **Network** | DNS, firewall/security groups, TLS certificates (corporate CA locally, missing in container), IPv6 vs IPv4 |
| **Proxies** | `trust proxy` not set → wrong `req.ip`/protocol → rate limits or redirects break; `secure` cookies on HTTP |
| **Scale** | Multiple instances (in-memory sessions/caches), timeouts behind load balancers, concurrency races |
| **Data** | Production data volume/shape (nulls, Unicode, huge records) not present locally |
| **Permissions** | IAM roles, DB user privileges, non-root container user |
| **Time** | Time zones (server UTC vs local), clock skew |

### Step-by-step solution

1. Get the **exact error** with the request ID from logs/traces; compare with local behavior.
2. Reproduce in a **production-like environment** (same Docker image, same env var set from staging).
3. Diff configuration and versions (`process.versions`, `npm ls`).
4. Fix the root cause and add guardrails: **config validation at startup**, same image across environments, `npm ci`, integration tests in containers, case-sensitive CI (Linux).

### Code example

```javascript
// Fail fast on bad configuration instead of failing on the first request
const env = z.object({
  DATABASE_URL: z.string().url(),
  FEATURE_X: z.enum(['true', 'false']).transform((v) => v === 'true'),
  TRUST_PROXY_HOPS: z.coerce.number().int().min(0).default(1),
}).parse(process.env);

app.set('trust proxy', env.TRUST_PROXY_HOPS);
const templatePath = path.join(import.meta.dirname, 'templates', 'invoice.html'); // not relative to cwd
```

### Trade-offs and best practices

- "Works on my machine" is eliminated by **reproducible builds** (same image), **validated config**, and **production-like tests**.

---

## Scenario 11: Random 502 errors behind the load balancer

### The problem

About 0.1% of requests fail with 502 Bad Gateway, randomly, even at low traffic. Application logs show no errors for those requests.

### How to investigate

- LB logs show the backend **closed the connection** (`ECONNRESET` / "upstream prematurely closed").
- Compare timeouts: Node's default `server.keepAliveTimeout` is **5 s**; the LB idle timeout is e.g. **60 s** (AWS ALB). The LB reuses an idle connection that Node has just closed.

### Step-by-step solution

1. Set `server.keepAliveTimeout` **greater** than the LB idle timeout, and `headersTimeout` greater than `keepAliveTimeout`.
2. Confirm graceful shutdown isn't closing connections abruptly during deploys.
3. Check for crashes/restarts (exit code 137 = OOM kill) correlated with 502s.

### Code example

```javascript
const server = http.createServer(app);
server.keepAliveTimeout = 65_000; // > ALB idle timeout (60s)
server.headersTimeout = 66_000;   // must be > keepAliveTimeout
server.listen(3000);
```

### Trade-offs and best practices

- Longer keep-alive timeouts keep more idle sockets open (small memory cost) but avoid connection churn.
- Document timeout chains end to end: client → CDN → LB → Node → DB.

---

## Scenario 12: Integrating with a third-party API that rate-limits you

### The problem

Your sync job calls a CRM API limited to 100 requests/10 s per account. You get many `429` errors, and the sync takes hours or fails.

### Step-by-step solution

1. **Client-side rate limiting** (token bucket) shared across all instances (Redis) so the global rate stays under the limit.
2. **Respect `Retry-After`** and backoff with jitter on 429/503.
3. **Batch** operations (bulk endpoints) and **cache** reads.
4. **Queue** the work (BullMQ limiter) instead of bursting in request handlers.
5. Use **webhooks** from the provider instead of polling where possible.
6. Track remaining quota headers (`X-RateLimit-Remaining`) and slow down proactively.

### Code example

```javascript
const crmWorker = new Worker('crm-sync', async (job) => {
  const response = await fetch(`https://api.crm.example/contacts/${job.data.id}`, {
    headers: { authorization: `Bearer ${token}` },
    signal: AbortSignal.timeout(5_000),
  });
  if (response.status === 429) {
    const retryAfterMs = Number(response.headers.get('retry-after') ?? 10) * 1000;
    await crmWorker.rateLimit(retryAfterMs);            // pause the whole queue
    throw Worker.RateLimitError();                     // job is retried later without counting as a failure
  }
  if (!response.ok) throw new Error(`CRM ${response.status}`);
  await saveContact(await response.json());
}, { connection, limiter: { max: 90, duration: 10_000 } }); // stay under 100/10s across ALL workers
```

### Trade-offs and best practices

- Keep a safety margin under the provider's limit.
- Prioritize user-facing calls over background sync (separate queues/budgets).

---

## Scenario 13: Importing a 10-million-row CSV uploaded by a customer

### The problem

Customers upload large CSV files (2–5 GB) to import products. The current implementation reads the file into memory and crashes.

### Step-by-step solution

1. **Upload directly to object storage** with a pre-signed URL (the API never holds the bytes).
2. Create an **import job** (202 Accepted) and process it in a worker service.
3. **Stream** the file: S3 read stream → CSV parser (streaming) → validation → **batched inserts** (e.g., 1,000 rows) with backpressure.
4. **Checkpoint progress** (last processed line) so the job can resume after crashes; make inserts idempotent (`ON CONFLICT`).
5. Report progress and a **downloadable error report** of invalid rows.
6. Use `COPY` (PostgreSQL) for maximum speed when validation allows.

### Code example

```javascript
import { pipeline } from 'node:stream/promises';
import { parse } from 'csv-parse';
import { GetObjectCommand } from '@aws-sdk/client-s3';

async function runImport(job) {
  const { Body } = await s3.send(new GetObjectCommand({ Bucket: BUCKET, Key: job.data.key }));
  let batch = [];
  let line = 0;

  await pipeline(
    Body,                                            // Readable stream from S3
    parse({ columns: true, skip_empty_lines: true }),
    async function* (rows) {
      for await (const row of rows) {
        line++;
        if (line <= job.data.checkpoint) continue;   // resume support
        const result = productSchema.safeParse(row);
        if (!result.success) { await importErrors.add(job.id, line, result.error.issues); continue; }
        batch.push(result.data);
        if (batch.length === 1_000) {
          await products.upsertMany(batch);          // awaiting here = backpressure on the S3 stream
          batch = [];
          await job.updateProgress({ line });
          await job.updateData({ ...job.data, checkpoint: line });
        }
      }
      if (batch.length) await products.upsertMany(batch);
    },
  );
}
```

### Trade-offs and best practices

- Bigger batches = faster but longer transactions/locks; tune (500–5,000).
- Validate early, keep going on bad rows, and report them rather than failing the whole import.

---

## Scenario 14: Database overload right after every deployment

### The problem

For 2–3 minutes after each deploy, DB CPU hits 100% and latency spikes.

### How to investigate

- New pods start with **empty in-process caches** → all reads hit Redis/DB.
- If Redis keys were invalidated by a version bump, there's a **cache stampede** on hot keys.
- Connection storms: many pods opening `min` connections simultaneously, running startup queries.

### Step-by-step solution

1. **Rolling deploys** with small `maxSurge` so only a few pods are cold at once.
2. **Warm caches** in the readiness phase (preload hot keys before reporting ready).
3. **Stampede protection:** request coalescing, stale-while-revalidate, distributed locks for recomputation, TTL jitter.
4. Don't change cache key versions unless the data format actually changed.
5. Stagger connection pool initialization; lazy connections.

### Code example

```javascript
let ready = false;
app.get('/health/ready', (req, res) => res.status(ready ? 200 : 503).end());

server.listen(3000, async () => {
  await warmCache(['config:global', 'catalog:top-1000']); // load hot keys once, with jittered concurrency
  ready = true;
});
```

### Trade-offs and best practices

- Cache warming delays readiness — fine as long as the rolling update keeps enough ready pods.
- Measure cache hit ratio per pod after deploys.

---

## Scenario 15: Guaranteeing tenant data isolation in a multi-tenant SaaS

### The problem

A bug in one endpoint returned another tenant's invoices. How do you make cross-tenant leaks structurally impossible?

### Step-by-step solution

1. **Tenant identity from authentication**, never from client-controlled input alone.
2. **Request context** (`AsyncLocalStorage`) carries `tenantId`; repositories **automatically** scope queries.
3. **Database-level enforcement:** PostgreSQL **Row-Level Security (RLS)** policies using a session variable set per transaction.
4. **Composite keys/indexes** include `tenant_id`; unique constraints are per tenant.
5. **Tests:** automated cross-tenant access tests for every endpoint; static analysis for raw queries.
6. **Separate caches/keys per tenant** (`tenant:{id}:...`) and per-tenant rate limits.
7. For high-isolation customers: schema-per-tenant or database-per-tenant.

### Code example

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON invoices
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

```javascript
export async function withTenant(tenantId, work) {
  const client = await pool.connect(); // app DB role WITHOUT BYPASSRLS
  try {
    await client.query('BEGIN');
    await client.query("SELECT set_config('app.tenant_id', $1, true)", [tenantId]); // transaction-local
    const result = await work(client);
    await client.query('COMMIT');
    return result;
  } catch (error) {
    await client.query('ROLLBACK');
    throw error;
  } finally {
    client.release();
  }
}

// Even a buggy query without WHERE tenant_id = ... only sees the current tenant's rows
await withTenant(req.user.tenantId, (db) => db.query('SELECT * FROM invoices WHERE id = $1', [req.params.id]));
```

### Trade-offs and best practices

- RLS adds a small query overhead and requires care with connection poolers (use transaction-local settings).
- Defense in depth: app-level scoping **and** DB-level enforcement **and** tests.

---

## Scenario 16: Changing the schema of a 500-million-row table with zero downtime

### The problem

You need to change `orders.amount` from `INTEGER` (cents) to `BIGINT` and rename `amount` to `amount_cents`, on a table with 500M rows, without downtime.

### Step-by-step solution (expand/contract)

1. **Expand:** add `amount_cents BIGINT NULL` (metadata-only change, instant).
2. **Dual write:** deploy code that writes both `amount` and `amount_cents`.
3. **Backfill** in small batches by primary key ranges, throttled, during low traffic, monitoring replication lag.
4. **Verify** (counts/checksums of mismatches = 0).
5. **Switch reads** to `amount_cents`.
6. **Add constraints** safely: `ADD CONSTRAINT ... CHECK (amount_cents IS NOT NULL) NOT VALID`, then `VALIDATE CONSTRAINT` (doesn't block writes).
7. **Contract:** stop writing `amount`, then drop it in a later release.
8. Use `lock_timeout` on every migration statement; create indexes `CONCURRENTLY`.

### Code example

```javascript
// Throttled backfill by primary-key ranges.
// Rows created after this starts are already dual-written, so we only need to cover ids up to today's max.
import { setTimeout as sleep } from 'node:timers/promises';

const BATCH = 10_000n;
const { rows: [{ maxId }] } = await pool.query('SELECT max(id)::text AS "maxId" FROM orders');

for (let start = 0n; start < BigInt(maxId ?? 0); start += BATCH) {
  // Each statement is its own short transaction: small locks, easy to pause/resume
  await pool.query(
    `UPDATE orders SET amount_cents = amount
      WHERE id > $1 AND id <= $2 AND amount_cents IS NULL`,
    [start.toString(), (start + BATCH).toString()],
  );
  await saveCheckpoint('orders.amount_cents', start + BATCH);   // resume here after a crash
  if ((await replicationLagSeconds()) > 5) await sleep(5_000);  // protect replicas
}
```

### Trade-offs and best practices

- Each phase is a separate deploy; it takes days, not minutes — that's the price of zero downtime.
- Tools like **pgroll**, **gh-ost** (MySQL), or **pt-online-schema-change** automate parts of this.

---

## Scenario 17: A real-time dashboard for 100,000 concurrent users

### The problem

Build a live operations dashboard that shows metrics updating every second to 100k connected users.

### Step-by-step solution

1. **Choose transport:** data flows server → client only → **Server-Sent Events** are simpler than WebSockets (HTTP-friendly, auto-reconnect); use WebSockets if clients send frequent messages.
2. **Don't query the DB per user:** compute each update **once** (aggregator service) and **fan out** the same payload.
3. **Fan-out layer:** N stateless Node.js gateway instances, each holding ~10–20k connections, subscribed to Redis pub/sub / NATS for updates.
4. **Coalesce and throttle:** send at most 1 update/second per stream; send **deltas**; drop stale updates for slow clients (bounded buffers).
5. **Connection management:** heartbeats, LB idle timeouts, file descriptor limits, jittered reconnection, resume with `Last-Event-ID`.
6. **Autoscale** gateways on connection count and ELU.

### Code example (SSE gateway)

```javascript
const clients = new Set();

app.get('/stream/dashboard', authenticate, (req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache', Connection: 'keep-alive' });
  res.write('retry: 5000\n\n'); // client reconnect delay hint
  const client = { res, userId: req.user.id };
  clients.add(client);
  req.on('close', () => clients.delete(client));
});

// One Redis subscription per instance; the payload is serialized ONCE per update
await sub.subscribe('dashboard:updates', (message) => {
  const frame = `id: ${Date.now()}\nevent: metrics\ndata: ${message}\n\n`;
  for (const client of clients) {
    if (client.res.writableLength > 256 * 1024) continue; // slow client: skip this update
    client.res.write(frame);
  }
});

setInterval(() => { for (const c of clients) c.res.write(': ping\n\n'); }, 25_000).unref(); // keep-alive comments
```

### Trade-offs and best practices

- SSE over HTTP/1.1 is limited to ~6 connections per browser per domain (fine for one stream; use HTTP/2 otherwise).
- Fan-out cost is dominated by serialization — serialize once, write many.

---

## Scenario 18: Latency spikes every few minutes

### The problem

p99 latency spikes to 1–2 s every ~5 minutes, then returns to normal. Average latency looks fine.

### How to investigate

1. Check **event loop delay** spikes and correlate timestamps with:
   - **GC** (`--trace-gc`, GC metrics): long major GCs due to a large heap?
   - **Timers/cron jobs** in the process (cache refresh, metrics aggregation, report generation every 5 minutes).
   - **Log rotation / file operations** on the main thread.
   - **Token/certificate refresh**, DNS TTL expirations.
2. Check dependencies for periodic behavior (DB autovacuum, Redis `BGSAVE` fork, cache TTL expiring together).

### Step-by-step solution

- **In-process periodic job** blocking the loop → move it to a worker/separate service or chunk it with `setImmediate`.
- **GC pauses** → reduce heap size (move large caches out of the heap), reduce allocations, tune `--max-semi-space-size`.
- **Synchronized cache expiry** → TTL jitter, stale-while-revalidate.
- **Redis fork latency** → tune persistence, use replicas for backups.

### Code example

```javascript
// Before: refreshes and recomputes a 200k-entry map synchronously every 5 minutes
setInterval(() => { pricingTable = buildPricingTable(loadAllRulesSync()); }, 300_000);

// After: async load + compute in a worker + atomic swap
setInterval(async () => {
  try {
    const rules = await rulesRepository.loadAll();
    pricingTable = await pool.run({ rules }); // piscina worker builds the table
  } catch (error) {
    logger.warn({ err: error }, 'Pricing refresh failed; keeping previous table');
  }
}, 300_000 + Math.random() * 30_000).unref(); // jitter: instances don't refresh simultaneously
```

### Trade-offs and best practices

- Always look at **p99/max**, not averages — periodic stalls hide in averages.
- Correlate metrics on the same timeline (lag, GC, CPU, deploys, cron schedules).

---

## Scenario 19: Scheduled jobs run multiple times after scaling out

### The problem

After scaling from 1 to 8 instances, the nightly billing job runs 8 times, charging customers repeatedly.

### Step-by-step solution

1. **Never run cron in every web instance.** Options:
   - A dedicated **scheduler** (Kubernetes `CronJob`, cloud scheduler) that enqueues a job.
   - A **distributed queue scheduler** (BullMQ job schedulers store the schedule once).
   - **Leader election / advisory lock** (`pg_try_advisory_lock`) so only one instance runs it.
2. Make the job **idempotent**: per-customer, per-period idempotency keys (`billing:{customerId}:{2026-12}`), unique constraints on invoices per period.
3. Make it **resumable**: process in batches with checkpoints.

### Code example

```javascript
// Kubernetes CronJob triggers a one-off container, or enqueue once:
await billingQueue.upsertJobScheduler('monthly-billing', { pattern: '0 2 1 * *' }, { name: 'run-billing' });

// Inside the job: idempotent per customer + period
for await (const customer of customers.streamActive()) {
  await pool.query(
    `INSERT INTO invoices (customer_id, period, amount_cents) VALUES ($1, $2, $3)
     ON CONFLICT (customer_id, period) DO NOTHING`, // second run creates nothing
    [customer.id, '2026-12', customer.planPriceCents],
  );
  await payments.charge({ customerId: customer.id, amountCents: customer.planPriceCents, idempotencyKey: `billing:${customer.id}:2026-12` });
}
```

### Trade-offs and best practices

- Locks reduce duplicate work; **idempotency guarantees correctness** — use both.
- Kubernetes CronJob `concurrencyPolicy: Forbid` prevents overlapping runs of the same job.
