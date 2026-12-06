# Question 13: How does memory management and garbage collection work in Node.js?

**Difficulty:** Intermediate

---

## Answer

JavaScript has **automatic memory management**: you allocate memory by creating values, and the **garbage collector (GC)** in V8 frees memory that is no longer **reachable**.

### Memory areas of a Node.js process

| Area | Contents |
| --- | --- |
| **Stack** | Function call frames, primitive local values, references. Small and fast; freed automatically when functions return |
| **V8 heap** | All JavaScript objects, strings, closures, arrays |
| **External / ArrayBuffers** | Memory for `Buffer` and `ArrayBuffer` data, allocated outside the V8 heap but tracked by V8 |
| **Native memory** | Node/libuv/OpenSSL internals, native addons, thread stacks |

`process.memoryUsage()` reports:

- **`rss`** (Resident Set Size) — total physical memory used by the process (all of the above).
- **`heapTotal`** / **`heapUsed`** — V8 heap allocated / actually used.
- **`external`** / **`arrayBuffers`** — memory for C++ objects bound to JS and Buffers.

### Reachability

An object is **alive** if it can be reached from a **root**: global variables, the current call stack, active closures, timers, event listeners, pending promises, etc. Anything unreachable is garbage.

### Generational garbage collection

V8 is based on the **generational hypothesis**: *most objects die young*.

1. **Young generation (new space)** — small (a few MB to tens of MB). New objects are allocated here.
   - Collected by the **Scavenger** (a "minor GC"): copies live objects between two **semi-spaces**, then discards the rest. Very fast, runs frequently.
   - Objects that survive **two** scavenges are **promoted** to the old generation.
2. **Old generation (old space)** — large. Long-lived objects (caches, modules, connection pools).
   - Collected by **Mark-Sweep-Compact** (a "major GC"): **mark** reachable objects, **sweep** dead ones, **compact** to reduce fragmentation.
   - V8's **Orinoco** collector makes this mostly **concurrent, parallel, and incremental**, so pauses are short, but large heaps still cause noticeable pauses.

### Heap size limit

V8 has a maximum old-generation size. Modern Node.js sets it based on available system memory (container-aware in recent versions), but you can control it:

```bash
node --max-old-space-size=2048 app.js   # 2 GB old space
```

Exceeding it causes: `FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory`.

---

## How it works

```mermaid
flowchart LR
    A["new object allocated"] --> Y["Young generation<br/>(semi-space: from-space)"]
    Y -->|"Scavenge: minor GC<br/>(fast, frequent)"| D1{"Still reachable?"}
    D1 -->|no| X1["Freed"]
    D1 -->|"yes, survived 1"| Y2["Copied to to-space"]
    Y2 -->|"survived 2nd scavenge"| O["Old generation"]
    O -->|"Mark-Sweep-Compact: major GC<br/>(concurrent + incremental marking)"| D2{"Reachable from roots?"}
    D2 -->|no| X2["Freed"]
    D2 -->|yes| O
```

### How to read this diagram

- New objects start in the **young generation**. Most die quickly and are freed cheaply by the scavenger.
- Survivors are copied, and after surviving twice they are **promoted** to the **old generation**.
- The old generation is collected less often with mark-sweep-compact. If old objects keep accumulating because they remain reachable (e.g., a growing cache), the heap grows until the limit — a **memory leak**.

---

## Code Example

### Monitoring memory

```javascript
const toMB = (bytes) => Math.round(bytes / 1024 / 1024);

setInterval(() => {
  const { rss, heapTotal, heapUsed, external, arrayBuffers } = process.memoryUsage();
  console.log(
    `rss=${toMB(rss)}MB heapUsed=${toMB(heapUsed)}/${toMB(heapTotal)}MB ` +
      `external=${toMB(external)}MB buffers=${toMB(arrayBuffers)}MB`,
  );
}, 5_000).unref();
```

### Observing GC events

```javascript
import { PerformanceObserver } from 'node:perf_hooks';

const gcObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    // kind: 1 = minor (scavenge), 4 = major (mark-sweep-compact), 8 = incremental, 16 = weak callbacks
    console.log(`GC kind=${entry.detail?.kind} duration=${entry.duration.toFixed(2)}ms`);
  }
});
gcObserver.observe({ entryTypes: ['gc'] });

// Generate garbage: short-lived objects -> mostly cheap minor GCs
for (let i = 0; i < 1e6; i++) {
  const temp = { id: i, payload: 'x'.repeat(100) };
}
```

### Reachability and `WeakMap`

```javascript
// Strong reference: metadata keeps every request object alive forever
const metadata = new Map();
function trackStrong(req) {
  metadata.set(req, { startedAt: Date.now() }); // leak unless you delete it
}

// Weak reference: entry disappears when req is no longer reachable elsewhere
const weakMetadata = new WeakMap();
function trackWeak(req) {
  weakMetadata.set(req, { startedAt: Date.now() }); // GC-friendly
}
```

## Code Explanation

- The monitoring loop prints memory every 5 seconds. `.unref()` stops the interval from keeping the process alive. A **steadily rising `heapUsed` after GCs** suggests a leak; a rising `rss` with stable `heapUsed` points to Buffers or native memory.
- `PerformanceObserver` with `entryTypes: ['gc']` reports each GC with its duration. Frequent long major GCs indicate memory pressure.
- In the loop, each `temp` object becomes unreachable at the end of the iteration — the scavenger frees them quickly.
- **`Map` vs `WeakMap`:** a `Map` holds **strong** references; its keys can never be collected while the map is alive. A `WeakMap` holds keys **weakly**: when nothing else references the key object, the entry is removed automatically.

---

## Real-World Example

A Node.js service in a container with a **512 MB** memory limit was killed by the OS (**OOMKilled**) without any JavaScript error, because V8's heap limit was larger than the container limit, so V8 didn't GC aggressively enough before the kernel killed it. Setting `--max-old-space-size=384` (leaving room for stack, Buffers, and native memory) made V8 collect earlier and the crashes stopped. Newer Node versions are better at detecting container limits, but setting the value explicitly is still common practice.

---

## Interview Tip

- Explain **reachability**, **young vs old generation**, **scavenge vs mark-sweep-compact**.
- Know what **`rss`, `heapUsed`, and `external`** mean.
- Mention **`--max-old-space-size`** and **container memory limits**.
- Mention **`WeakMap`/`WeakRef`** as tools for GC-friendly caches.
