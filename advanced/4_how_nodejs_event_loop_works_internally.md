# Question 4: How does the Node.js event loop work internally, including timers, `setImmediate`, the poll timeout, and microtask processing?

**Difficulty:** Advanced

---

## Answer

At the basic level, the event loop is "phases in a circle". At the senior level, you should know **how each phase decides what to do**, especially **how long the poll phase blocks**, how Node implements **timers** and **immediates** on top of libuv, and **when microtasks run**.

### `uv_run` — one iteration (libuv, simplified)

1. **Update loop time** (`uv_update_time`) — cached "now", used for timer calculations.
2. **Run due timers** — libuv keeps timers in a **min-heap** ordered by expiry.
3. **Pending callbacks** — I/O callbacks deferred from the previous iteration.
4. **Idle handles**, then **prepare handles**.
5. **Compute poll timeout:**
   - `0` if there are **active idle handles** (Node uses one when `setImmediate` callbacks are pending), pending callbacks, or the loop is stopping;
   - otherwise the time until the **nearest timer**;
   - or **infinite** (`-1`) if no timers exist but handles are active (e.g., a listening server).
6. **Poll for I/O** (`epoll_wait`/`kevent`/`GetQueuedCompletionStatusEx`) with that timeout, then run I/O callbacks.
7. **Check handles** → Node's `setImmediate` queue.
8. **Closing handles** → `'close'` callbacks.
9. Loop again if there are active, ref'ed handles or requests.

> libuv 1.45 (Node 20+) adjusted where timers are run within an iteration (timers are now processed after the poll phase in the default run mode, rather than both before and after). The observable rules below still hold; ordering between a `setTimeout(0)` and `setImmediate` scheduled from the main module remains **non-deterministic**.

### How Node builds on libuv

- **Timers:** Node does **not** create one libuv timer per `setTimeout`. It keeps **JS-side lists grouped by duration** (all 1000 ms timers in one linked list, appended in order, so the list is naturally sorted) inside a **priority queue keyed by expiry**, and uses a **single libuv timer handle** scheduled for the earliest expiry. When it fires, Node processes all expired timers from the lists. This makes creating/clearing thousands of timers cheap.
- **`setImmediate`:** callbacks go into a JS queue; Node starts a libuv **check handle** to run them, plus an **idle handle** while immediates are pending so the poll phase **doesn't block**.
- **Microtasks:** after **every** callback that native code makes into JavaScript (`MakeCallback` → `InternalCallbackScope` closes), Node runs `processTicksAndRejections()`:
  1. Run all `process.nextTick` callbacks.
  2. Run V8's microtask checkpoint (Promise jobs).
  3. Repeat until both are empty.
  4. Process unhandled-rejection bookkeeping.
- **Timers and immediates also drain microtasks between each callback** (Node ≥ 11).

### Consequences

- A `setTimeout(fn, 0)` is actually `setTimeout(fn, 1)` — and timers fire **no earlier** than requested, but can fire **later** if the loop is busy.
- A long synchronous callback delays **everything**: timers, I/O, immediates.
- An idle server sits in `epoll_wait` with no CPU usage — the poll phase "sleeps" efficiently.
- `setImmediate` inside an I/O callback always runs before timers, because check comes right after poll.

---

## How it works

```mermaid
flowchart TD
    S(["iteration start"]) --> UT["update loop time"]
    UT --> TM["timers: pop expired from min-heap<br/>(Node: single uv timer -> JS timer lists)"]
    TM --> PC["pending callbacks"]
    PC --> IP["idle + prepare handles"]
    IP --> TO{"compute poll timeout"}
    TO -->|"immediates pending (idle handle active)"| Z["timeout = 0"]
    TO -->|"timers scheduled"| N["timeout = ms until nearest timer"]
    TO -->|"no timers, handles active"| INF["timeout = infinite"]
    Z --> PO["poll: epoll_wait / kqueue / IOCP<br/>run I/O callbacks"]
    N --> PO
    INF --> PO
    PO --> CK["check: setImmediate queue"]
    CK --> CL["close callbacks"]
    CL --> AL{"alive?<br/>ref'ed handles / requests"}
    AL -->|yes| S
    AL -->|no| EX(["exit loop"])

    MT["After EVERY JS callback:<br/>1. nextTick queue (all)<br/>2. Promise microtasks (all)<br/>repeat until empty"]
    TM -.-> MT
    PO -.-> MT
    CK -.-> MT
    CL -.-> MT
```

---

## Code Example

### 1. Timers are a minimum delay, not a guarantee

```javascript
// timer-drift.cjs
const scheduled = performance.now();

setTimeout(() => {
  console.log(`timer fired after ${(performance.now() - scheduled).toFixed(1)} ms (requested 10 ms)`);
}, 10);

// Block the loop for 200 ms right after scheduling
const until = performance.now() + 200;
while (performance.now() < until) {}
// Output: timer fired after ~200 ms (requested 10 ms)
```

### 2. Poll phase blocking vs immediates

```javascript
// poll-timeout.cjs
const net = require('node:net');
const server = net.createServer().listen(0);

let ticks = 0;
const start = Date.now();

function spinImmediate() {
  ticks++;
  if (Date.now() - start < 100) setImmediate(spinImmediate); // idle handle active -> poll timeout 0
  else {
    console.log(`setImmediate ran ${ticks} iterations in 100ms (poll never blocked)`);
    server.close();
  }
}
spinImmediate();
```

### 3. Microtasks drain between every timer callback

```javascript
// micro-between-timers.cjs
setTimeout(() => {
  console.log('timer A');
  Promise.resolve().then(() => console.log('  microtask from A'));
}, 0);
setTimeout(() => console.log('timer B'), 0);
// timer A
//   microtask from A
// timer B
```

### 4. Measuring loop health in production

```javascript
import { monitorEventLoopDelay, performance } from 'node:perf_hooks';

const histogram = monitorEventLoopDelay({ resolution: 10 });
histogram.enable();

let lastELU = performance.eventLoopUtilization();

setInterval(() => {
  const elu = performance.eventLoopUtilization(lastELU); // delta since last sample
  lastELU = performance.eventLoopUtilization();
  console.log({
    delayP50ms: (histogram.percentile(50) / 1e6).toFixed(1),
    delayP99ms: (histogram.percentile(99) / 1e6).toFixed(1),
    delayMaxMs: (histogram.max / 1e6).toFixed(1),
    utilization: elu.utilization.toFixed(2), // 0..1: fraction of time the loop was busy (not idle in poll)
  });
  histogram.reset();
}, 10_000).unref();
```

## Code Explanation

- **Example 1:** the timer is due at 10 ms, but the loop can only check timers after the synchronous loop finishes, so it fires at ~200 ms. This is why `setTimeout` can't be used for precise scheduling under load.
- **Example 2:** while immediates are pending, Node keeps an idle handle active, so libuv's poll timeout is **0** — the loop checks for I/O without sleeping and keeps spinning through iterations. The listening server ensures the loop has a handle; without immediates, the poll would block indefinitely.
- **Example 3:** after timer A's callback, Node drains microtasks before running timer B (Node 11+ behavior).
- **Example 4:**
  - `monitorEventLoopDelay` samples how late a high-resolution timer fires → **event loop delay** (lag). p99 above ~50–100 ms for an API usually means blocking work.
  - `eventLoopUtilization()` (ELU) measures the fraction of time the loop spent **not idle** in the poll phase. ELU close to **1.0** means the process is saturated — a better autoscaling signal for Node than CPU percentage alone.

---

## Real-World Example

A service used `setInterval(flushMetrics, 1000)` and observed flushes happening every 1.0–3.5 s with gaps. ELU was ~0.98 during peaks. The intervals were delayed because each loop iteration spent long periods running request callbacks (large JSON serialization). After moving serialization to streaming and scaling out when ELU > 0.8, flush intervals stabilized and p99 latency improved.

---

## Interview Tip

- Explain the **poll timeout calculation** — it's the key to understanding why Node is idle-efficient and how `setImmediate` affects blocking.
- Mention Node's **timer lists + single uv timer** and **idle handle for immediates** — deep internals that distinguish senior candidates.
- Explain **microtask draining after each callback** via `processTicksAndRejections`.
- Mention **event loop delay and ELU** as production metrics.
