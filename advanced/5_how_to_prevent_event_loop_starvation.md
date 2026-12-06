# Question 5: What is event loop starvation? How does it affect production, and how do you diagnose and fix it?

**Difficulty:** Advanced

---

## Answer

**Event loop starvation** (or **event loop blocking**) happens when the main thread is kept busy for so long that the event loop can't process other callbacks: incoming requests, timers, I/O completions, health checks. Because every request in a Node.js process shares one JavaScript thread, **one slow operation degrades every concurrent request**.

### Two forms

1. **Long synchronous work (macro-blocking):** a single callback runs for a long time — CPU-heavy loops, big `JSON.parse/stringify`, sync crypto/zlib/fs, catastrophic regex backtracking, sorting huge arrays, template rendering.
2. **Microtask starvation:** code keeps scheduling microtasks (`process.nextTick` recursion, long promise chains resolving synchronously) so the loop never reaches the next phase. The CPU may not look "stuck" in one function, but I/O is never processed.

### Production symptoms

- **p99 latency spikes across all endpoints**, not just the slow one.
- **Timeouts and 502/504s** from the load balancer; health checks fail → Kubernetes restarts healthy-but-busy pods → **cascading failures**.
- **Timers fire late** (heartbeats, lock renewals, metric flushes).
- WebSocket ping/pong timeouts → mass disconnections.
- High **event loop delay** and **ELU ≈ 1.0**, CPU of one core at 100%.
- Throughput collapses under load even though other cores are idle.

### Diagnosis workflow

1. **Confirm** with metrics: `monitorEventLoopDelay` p99/max and `eventLoopUtilization`.
2. **Correlate** with routes/payloads in logs (which requests were in flight during spikes; payload sizes).
3. **Profile**: `node --cpu-prof`, `clinic doctor` / `clinic flame`, `0x`, or an APM continuous profiler (Datadog, Pyroscope). Look for wide frames in the flame graph.
4. **Find blocking stack traces live:** Node's `--trace-sync-io` (warns about sync I/O after the first tick); the `blocked-at` package; or a watchdog that captures a stack trace when the loop is blocked (e.g., via the inspector session in a worker).
5. **Reproduce** with a load test and the suspect payload.

### Fixes

| Cause | Fix |
| --- | --- |
| CPU-heavy computation | Move to **worker threads** (piscina) or a **job queue** |
| Large JSON responses | **Stream** responses, paginate, limit payload sizes |
| Large JSON parse | Limit request body size; stream-parse (e.g., `stream-json`) |
| Sync APIs (`*Sync`) | Use async versions |
| Regex backtracking (ReDoS) | Rewrite regex, bound input length, use `re2` |
| Long loops over big arrays | **Chunk with `setImmediate`**, or offload |
| Recursive `nextTick` / promise loops | Yield with `setImmediate` |
| Unavoidable bursts | **Load shedding**: reject with 503 when lag is high, so the process recovers instead of collapsing |

---

## How it works

```mermaid
sequenceDiagram
    participant LB as Load balancer
    participant EL as Event loop (main thread)
    participant H as Health check

    LB->>EL: Request A: export 50 MB JSON
    Note over EL: JSON.stringify runs 1.5 s (blocked)
    LB->>EL: Requests B, C, D (queued in kernel)
    H->>EL: GET /health/live (queued)
    Note over EL: nothing else can run
    EL-->>LB: A responds after 1.5 s
    EL-->>LB: B, C, D respond late (latency +1.5 s)
    EL-->>H: health responds late -> probe timeout
    Note over H: repeated failures -> pod restarted
```

**How to read it:** while request A's synchronous work runs, other requests are accepted by the kernel but their JavaScript can't run. Their latency includes A's blocking time, and timeouts can trigger restarts that make the incident worse.

---

## Code Example

### 1. Detecting starvation with event loop delay

```javascript
// loop-monitor.js
import { monitorEventLoopDelay, performance } from 'node:perf_hooks';

const delay = monitorEventLoopDelay({ resolution: 10 });
delay.enable();

export const loopHealth = { p99Ms: 0, utilization: 0 };
let lastELU = performance.eventLoopUtilization();

setInterval(() => {
  const current = performance.eventLoopUtilization();
  loopHealth.utilization = performance.eventLoopUtilization(current, lastELU).utilization;
  lastELU = current;
  loopHealth.p99Ms = delay.percentile(99) / 1e6;
  delay.reset();
  if (loopHealth.p99Ms > 200) {
    console.warn(`Event loop lag p99=${loopHealth.p99Ms.toFixed(0)}ms, ELU=${loopHealth.utilization.toFixed(2)}`);
  }
}, 5_000).unref();
```

### 2. Load shedding middleware

```javascript
import { loopHealth } from './loop-monitor.js';

export function shedLoad({ maxLagMs = 500 } = {}) {
  return (req, res, next) => {
    if (loopHealth.p99Ms > maxLagMs && !req.path.startsWith('/health')) {
      res.set('Retry-After', '2');
      return res.status(503).json({ error: 'Server busy, please retry' });
    }
    next();
  };
}
```

### 3. Fixing a blocking export by streaming

```javascript
import { pipeline } from 'node:stream/promises';

// ❌ Blocks: builds and stringifies everything in one go
app.get('/export', async (req, res) => {
  const rows = await db.query('SELECT * FROM events WHERE account_id = $1', [req.user.accountId]); // 500k rows
  res.json(rows.rows); // giant JSON.stringify on the main thread
});

// ✅ Streams rows; each chunk is small, the loop stays responsive
app.get('/export.ndjson', async (req, res) => {
  res.type('application/x-ndjson');
  await pipeline(
    eventRepository.streamByAccount(req.user.accountId), // DB cursor stream
    async function* (rows) {
      for await (const row of rows) yield `${JSON.stringify(row)}\n`;
    },
    res,
  );
});
```

### 4. Cooperative chunking for unavoidable in-process work

```javascript
import { setImmediate as yieldToLoop } from 'node:timers/promises';

export async function scoreAll(items, scoreFn, { budgetMs = 10 } = {}) {
  const results = new Array(items.length);
  let sliceStart = performance.now();

  for (let i = 0; i < items.length; i++) {
    results[i] = scoreFn(items[i]);
    if (performance.now() - sliceStart > budgetMs) {
      await yieldToLoop();        // let I/O and timers run
      sliceStart = performance.now();
    }
  }
  return results;
}
```

### 5. ReDoS fix

```javascript
// ❌ Exponential backtracking on "aaaaaaaaaaaaaaaaaaaaaaaaaaaa!"
const vulnerable = /^(a+)+$/;

// ✅ Equivalent intent without nested quantifiers + input length limit
const safe = /^a+$/;
function isValid(input) {
  return input.length <= 256 && safe.test(input);
}
// For user-supplied patterns, use the linear-time 're2' engine.
```

## Code Explanation

- **Monitor:** samples event loop delay (how late timers fire) and ELU (how busy the loop is). Exporting these as metrics and alerting on p99 lag is the fastest way to detect starvation.
- **Load shedding:** when lag is high, quickly rejecting new requests (cheap) lets the process finish its backlog instead of accepting more work it can't handle. Health endpoints are exempt to avoid restart storms. Clients/gateways should retry with backoff.
- **Streaming export:** the work is split into many small callbacks; between chunks, the loop handles other requests. Memory stays low and backpressure from slow clients is respected.
- **Time-budget chunking:** instead of a fixed chunk size, we yield whenever ~10 ms has elapsed. `timers/promises`' `setImmediate` returns a Promise that resolves in the check phase, after the poll phase processed I/O.
- **ReDoS:** `(a+)+` can match the same string in exponentially many ways; on a failing input, the engine tries them all. Removing nested quantifiers or using RE2 makes matching linear.

---

## Real-World Example

An e-commerce search API started returning 504s every few minutes. Event loop delay spikes reached 8 seconds. A CPU profile showed time inside `RegExp.prototype.exec`, called from a "sanitize product query" function using `/(\w+\s?)*$/`. Certain search strings with trailing punctuation triggered catastrophic backtracking. Replacing the regex and bounding input length eliminated the spikes. Load shedding was added as a safety net.

---

## Interview Tip

- Define starvation, then explain **why it affects all requests** in Node specifically.
- List **concrete causes** (CPU work, big JSON, sync APIs, ReDoS, microtask loops).
- Describe the **diagnosis toolkit** (event loop delay, ELU, CPU profiles/flame graphs, clinic.js).
- Offer **layered fixes**: offload, stream, chunk, fix regex, **load shedding** — and mention health-check restart cascades.
