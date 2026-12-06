# Question 35: Walk through how you troubleshoot a Node.js production incident: high latency, high CPU, memory growth, or crashes.

**Difficulty:** Advanced

---

## Answer

Senior engineers troubleshoot **systematically**: stabilize first, gather evidence, form hypotheses, verify, fix, and prevent recurrence. Guessing and restarting blindly destroys evidence.

### General incident workflow

1. **Assess impact & stabilize:** Which users/endpoints are affected? Is it getting worse? Mitigate first: **roll back** the last deploy, scale out, enable a feature-flag kill switch, shed load, or fail over. Restoring service beats finding root cause in the first minutes.
2. **What changed?** Deploys, config/feature-flag changes, dependency upgrades, traffic patterns (marketing campaign, bot traffic), infrastructure events (DB failover, node pool changes), third-party incidents.
3. **Narrow down with telemetry:** dashboards (RED metrics, event loop delay/ELU, CPU, memory, GC), traces (where time is spent), logs (errors around the start time), dependency metrics (DB, Redis, queues).
4. **Collect runtime evidence before restarting** (on one instance removed from rotation): CPU profile, heap snapshot, diagnostic report, core dump.
5. **Hypothesize → verify → fix** (with a regression test).
6. **Post-incident review:** blameless, root causes and contributing factors, action items (alerts, tests, guardrails).

### Symptom-specific playbooks

#### A. High latency

| Check | Indicates |
| --- | --- |
| **Event loop delay high** (p99 > 100 ms), ELU ≈ 1 | **Main thread blocked** → CPU profile / flame graph |
| Event loop delay **low**, latency high | **Waiting on I/O**: slow DB queries, external APIs, pool exhaustion, thread-pool saturation |
| DB pool `waitingCount` > 0 | Pool too small, slow queries, or **leaked connections** |
| Traces show one slow span | That dependency (DB query, API, DNS) |
| Only some instances slow | Noisy neighbor, bad node, uneven load balancing, a stuck instance |
| Thread pool tasks queued (fs/crypto/dns latency up) | **libuv pool saturation** → `UV_THREADPOOL_SIZE`, reduce sync-ish load |

#### B. High CPU

1. Confirm **which** process/instance; is it user code, GC, or native?
2. Capture a **CPU profile** (`--cpu-prof`, inspector, continuous profiler, `clinic flame`).
3. Common culprits: large JSON serialization/parsing, regex backtracking (ReDoS), inefficient algorithms (O(n²) on growing data), logging huge objects, crypto/compression on the main thread, **GC thrashing** near the heap limit.
4. If GC dominates (`--trace-gc`, GC metrics), it's really a **memory** problem.

#### C. Memory growth / OOM

1. Which grows: **`heapUsed`** (JS objects) or **`rss`/`external`** (Buffers, native)?
2. Heap leak → **heap snapshots** (three-snapshot technique), sampling heap profiler; look for growing caches, listeners, timers, closures, unbounded queues.
3. RSS growth with stable heap → Buffers retained, native addon leaks, memory fragmentation (sometimes **glibc malloc arenas**; jemalloc or `MALLOC_ARENA_MAX=2` can help).
4. Container **OOMKilled** without a JS error → `--max-old-space-size` too high relative to the limit, or non-heap growth.
5. Use `--heapsnapshot-near-heap-limit` to capture evidence automatically before crashes.

#### D. Crashes / restarts

1. Exit codes and signals: `1` (uncaught exception/unhandled rejection), `134` (SIGABRT, often V8 fatal OOM), `137` (SIGKILL — OOM killer or K8s timeout), `139` (SIGSEGV — native crash).
2. Logs just before the crash; `process.on('uncaughtException')` logging; **`--report-on-fatalerror`** / `--report-uncaught-exception` produce a **diagnostic report** (JSON with JS + native stacks, heap stats, libuv handles, env).
3. Liveness probe failures? (A busy event loop can fail liveness → restart loop.)
4. Native crash → core dump + `llnode`; check native module versions.

#### E. Errors spike (5xx)

- Group errors by type/route in logs/Sentry; correlate with deploys and dependency health.
- Check upstream status pages, circuit breaker states, DNS/TLS errors (`ECONNRESET`, `ETIMEDOUT`, `EAI_AGAIN`, `CERT_HAS_EXPIRED`).
- 502s from the load balancer + `ECONNRESET` → keep-alive timeout mismatch.

---

## How it works

```mermaid
flowchart TD
    A["Alert: latency / errors / CPU / memory"] --> B["Assess impact, mitigate:<br/>rollback, scale, kill switch, shed load"]
    B --> C["What changed? deploys, config,<br/>traffic, dependencies, infra"]
    C --> D{"Primary symptom"}
    D -->|"latency"| L{"Event loop delay high?"}
    L -->|yes| L1["CPU profile: blocking code"]
    L -->|no| L2["Traces: slow DB/API,<br/>pool/thread-pool saturation"]
    D -->|"CPU"| P["CPU profile / flame graph<br/>check GC share"]
    D -->|"memory"| M{"heapUsed or rss/external?"}
    M -->|heap| M1["Heap snapshots,<br/>sampling heap profiler"]
    M -->|"rss/external"| M2["Buffers, native addons,<br/>allocator fragmentation"]
    D -->|"crash"| K["Exit code/signal, diagnostic report,<br/>logs before crash, core dump"]
    L1 --> F["Fix + regression test"]
    L2 --> F
    P --> F
    M1 --> F
    M2 --> F
    K --> F
    F --> G["Postmortem: alerts, guardrails, runbooks"]
```

---

## Code Example

### 1. Built-in diagnostic tooling flags (production-safe to enable)

```bash
node \
  --report-on-fatalerror \
  --report-uncaught-exception \
  --report-directory=/var/diag \
  --diagnostic-dir=/var/diag \
  --heapsnapshot-near-heap-limit=1 \
  --heapsnapshot-signal=SIGUSR2 \
  --enable-source-maps \
  dist/server.js
# kill -USR2 <pid>  -> heap snapshot written to /var/diag (process pauses while writing!)
# On-demand diagnostic reports: use process.report.writeReport() (see the admin endpoint below)
```

> Don't use `SIGUSR1` for your own handlers: Node reserves it to activate the inspector. Choose signals deliberately and document them in your runbook.

### 2. A diagnostics endpoint on an internal admin port

```javascript
// admin-server.js — listens on a separate, non-public port; protected by network policy + auth
import http from 'node:http';
import { monitorEventLoopDelay, performance } from 'node:perf_hooks';
import v8 from 'node:v8';

const loopDelay = monitorEventLoopDelay({ resolution: 10 });
loopDelay.enable();

export function startAdminServer({ pool, port = 9091 }) {
  return http
    .createServer(async (req, res) => {
      if (req.headers.authorization !== `Bearer ${process.env.ADMIN_TOKEN}`) return res.writeHead(401).end();

      if (req.url === '/debug/runtime') {
        const mem = process.memoryUsage();
        const heap = v8.getHeapStatistics();
        res.setHeader('content-type', 'application/json');
        return res.end(JSON.stringify({
          uptimeSec: Math.round(process.uptime()),
          memoryMB: Object.fromEntries(Object.entries(mem).map(([k, v]) => [k, Math.round(v / 1e6)])),
          heapLimitMB: Math.round(heap.heap_size_limit / 1e6),
          eventLoop: {
            p50ms: loopDelay.percentile(50) / 1e6,
            p99ms: loopDelay.percentile(99) / 1e6,
            maxMs: loopDelay.max / 1e6,
            utilization: performance.eventLoopUtilization().utilization,
          },
          activeResources: process.getActiveResourcesInfo().reduce((acc, type) => ({ ...acc, [type]: (acc[type] ?? 0) + 1 }), {}),
          dbPool: { total: pool.totalCount, idle: pool.idleCount, waiting: pool.waitingCount },
        }, null, 2));
      }

      if (req.url === '/debug/report') {
        const file = process.report.writeReport(); // JS stack, native stack, libuv handles, resource usage
        return res.end(JSON.stringify({ file }));
      }

      res.writeHead(404).end();
    })
    .listen(port, '0.0.0.0');
}
```

### 3. Detecting a blocked event loop with a stack trace (watchdog in a worker)

```javascript
// blocked-detector.js — logs WHERE the main thread is stuck when the loop is blocked > threshold
import { Worker } from 'node:worker_threads';

export function startBlockedDetector({ thresholdMs = 500, logger }) {
  const heartbeat = new Int32Array(new SharedArrayBuffer(4));
  setInterval(() => Atomics.store(heartbeat, 0, Date.now() % 2 ** 31), 100).unref();

  const worker = new Worker(
    `
    const { workerData, parentPort } = require('node:worker_threads');
    const hb = new Int32Array(workerData.sab);
    let reported = false;
    setInterval(() => {
      const lag = (Date.now() % 2 ** 31) - Atomics.load(hb, 0);
      if (lag > workerData.thresholdMs && !reported) { reported = true; parentPort.postMessage({ lag }); }
      if (lag < workerData.thresholdMs) reported = false;
    }, 100);
    `,
    { eval: true, workerData: { sab: heartbeat.buffer, thresholdMs } },
  );
  worker.unref();

  // The message is processed once the main thread is free again; pair it with a CPU profile/report capture
  worker.on('message', ({ lag }) => logger.warn({ lagMs: lag }, 'Event loop was blocked'));
}
```

### 4. Quick checks from the database side

```sql
-- Long-running queries and transactions (often the real cause of "Node is slow")
SELECT pid, now() - query_start AS runtime, state, wait_event_type, left(query, 120) AS query
  FROM pg_stat_activity
 WHERE state <> 'idle' AND now() - query_start > interval '5 seconds'
 ORDER BY runtime DESC;

-- Connections per application (pool exhaustion / leaks)
SELECT application_name, state, count(*) FROM pg_stat_activity GROUP BY 1, 2 ORDER BY 3 DESC;
```

## Code Explanation

- **Diagnostic flags:** reports on fatal errors and uncaught exceptions capture JS/native stacks, heap statistics, libuv handles, and environment details at the moment of failure; a signal-triggered heap snapshot and the near-heap-limit snapshot let you collect evidence from a live or dying process without adding code.
- **Admin endpoint:** a single JSON view of memory, heap limit, event loop delay and utilization, active handle counts (e.g., thousands of `TCPSocketWrap` or `Timeout` = leak), and DB pool saturation. It runs on a **separate, non-public port** with authentication.
- **`process.report.writeReport()`** writes a diagnostic report on demand.
- **Blocked detector:** a worker thread reads a heartbeat written by the main thread into shared memory; if the heartbeat stops advancing for longer than the threshold, the main thread is blocked. (In practice, combine this with continuous profiling to see **which** function blocked.)
- **Database queries:** many "Node is slow" incidents are actually long-running queries, lock waits, or connection pile-ups visible in `pg_stat_activity`.

---

## Real-World Example

**Incident:** p99 latency jumped from 120 ms to 9 s at 14:05; CPU was only 35%; no deploy that day.

1. **Mitigation:** scaled out from 10 to 20 pods → no improvement (a hint that the bottleneck was shared, not per-instance).
2. **Telemetry:** event loop delay was low → not CPU blocking. DB pool `waiting` was high on all pods. Traces showed requests waiting **before** their first query.
3. **Database:** `pg_stat_activity` showed one `UPDATE` holding row locks for minutes, and hundreds of queries waiting on it. It came from a **new nightly job** (scheduled by a feature flag flipped at 14:00) that updated a hot table in **one giant transaction**.
4. **Fix:** killed the job, rewrote it to update in small batches with short transactions. Scaling out had actually made things worse (more connections waiting on the same locks).
5. **Prevention:** `statement_timeout` and `idle_in_transaction_session_timeout` on the DB role, an alert on lock waits, and feature-flag changes added to the deploy/event timeline in dashboards.

---

## Interview Tip

- Lead with **mitigate first, then investigate**, and **"what changed?"**.
- Show **symptom-driven playbooks** (latency vs CPU vs memory vs crashes) and how **event loop delay** splits CPU-blocking from I/O-waiting problems.
- Name concrete tools: **CPU profiles, heap snapshots, diagnostic reports, `--trace-gc`, `pg_stat_activity`, traces**.
- Mention **evidence collection before restarts** and **blameless postmortems** with preventive actions.
