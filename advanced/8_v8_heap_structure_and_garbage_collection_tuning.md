# Question 8: Explain the V8 heap structure and garbage collector in depth. How do you tune GC for production workloads?

**Difficulty:** Advanced

---

## Answer

### Heap spaces

The V8 heap is divided into **spaces**, each optimized for a kind of object:

| Space | Contents | Collected by |
| --- | --- | --- |
| **New space (young generation)** | Newly allocated objects; split into two **semi-spaces** | **Scavenger** (minor GC) |
| **Old space** | Objects that survived two scavenges; long-lived data | **Mark-Compact** (major GC) |
| **Code space** | Compiled machine code (JIT output) | Major GC |
| **Large object space** | Objects bigger than a size threshold (~ hundreds of KB); never moved | Major GC |
| **Map space** (merged into old space in newer V8) | Hidden classes | Major GC |
| **Read-only space** | Immutable built-ins from the snapshot | Never |
| **External memory** (not in heap) | `ArrayBuffer`/`Buffer` backing stores | Freed when the owning JS object is collected |

### Minor GC: the Scavenger

- Uses **Cheney's semi-space copying** algorithm: live objects are copied from "from-space" to "to-space"; dead objects are freed implicitly (nothing to sweep).
- Cost is proportional to **live** objects, not total allocations — so allocating lots of short-lived garbage is cheap.
- Runs **in parallel** on helper threads but **stops the world** (main thread pauses), typically for ~1–10 ms.
- Survivors of two scavenges are **promoted** to old space.

### Major GC: Mark-Compact (Orinoco)

1. **Marking** — find all reachable objects from roots (stack, globals, handles). V8 does most marking **concurrently** (on background threads while JS runs) and **incrementally**, with a short final stop-the-world pause.
2. **Sweeping** — free memory of unmarked objects, done **concurrently**.
3. **Compaction** — move objects to reduce fragmentation (selectively, for highly fragmented pages; done in **parallel**).

Major GC cost is proportional to the **size of the live old generation** — large heaps (multiple GB) mean longer marking work and potentially longer pauses.

### When GC becomes a production problem

- **High allocation rate** → frequent scavenges → CPU overhead and frequent small pauses.
- **Premature promotion**: objects that live "a bit too long" (e.g., kept alive across an `await` for a slow request) get promoted and then die in old space → more major GCs.
- **Large live heap** (big in-memory caches) → long major GCs, latency spikes.
- **Approaching the heap limit** → V8 runs major GCs back-to-back ("GC thrashing"), CPU near 100%, then OOM crash.

### Tuning knobs

| Flag | Effect | When |
| --- | --- | --- |
| `--max-old-space-size=<MB>` | Old generation limit | Set to ~70–80% of the container memory limit, leaving room for new space, code, Buffers, native memory |
| `--max-semi-space-size=<MB>` | Young generation semi-space size (default ~16 MB on 64-bit in recent versions) | **High allocation-rate services**: a larger young gen (32–64 MB) can cut scavenge frequency and premature promotion — measure! |
| `--heapsnapshot-near-heap-limit=<n>` | Write heap snapshots automatically before OOM | Diagnosing OOM crashes |
| `--trace-gc` | Log every GC with duration | Investigating |
| `--expose-gc` | Allows `global.gc()` | Testing only |

Application-level tuning is usually more effective than flags:

- **Reduce allocations in hot paths** (avoid creating closures/objects per item in tight loops, reuse buffers).
- **Stream** instead of materializing huge arrays/strings.
- **Move big caches out of the heap** (Redis, or `Buffer`-based structures) or bound them (LRU).
- **Avoid holding request data across long awaits** when possible.

---

## How it works

```mermaid
flowchart TB
    subgraph Young["New space (young generation)"]
        FS["From-space<br/>(allocation here)"]
        TS["To-space"]
    end
    subgraph Old["Old generation"]
        OS["Old space"]
        LO["Large object space"]
        CS["Code space"]
    end
    A["new objects"] --> FS
    FS -->|"Scavenge: copy live objects"| TS
    TS -->|"survived 2 scavenges: promote"| OS
    BIG["large allocation"] --> LO
    OS -->|"Mark (concurrent) -> Sweep (concurrent)<br/>-> Compact (parallel)"| OS
    EXT["Buffers / ArrayBuffers<br/>(external memory)"] -.->|"freed when JS wrapper is collected"| OS
```

### How to read this diagram

- New objects go into from-space. A scavenge copies the **live** ones to to-space (then the spaces swap roles). Survivors are promoted to old space.
- Old space is collected by mark-sweep-compact, mostly in the background.
- Big objects and Buffers live outside the young generation; Buffer memory is "external" and only released when the JavaScript object referencing it is collected.

---

## Code Example

### 1. Observe GC behavior

```bash
node --trace-gc server.js
# [12345:0x...]  1520 ms: Scavenge 38.2 (52.1) -> 22.4 (52.1) MB, 2.3 / 0.0 ms  (average mu = 0.991...) allocation failure;
# [12345:0x...]  9875 ms: Mark-Compact 410.5 (445.2) -> 280.1 (430.0) MB, 95.4 / 0.0 ms ...
```

### 2. Measure GC pauses as metrics

```javascript
import { PerformanceObserver, constants } from 'node:perf_hooks';

const KIND = {
  [constants.NODE_PERFORMANCE_GC_MINOR]: 'minor',
  [constants.NODE_PERFORMANCE_GC_MAJOR]: 'major',
  [constants.NODE_PERFORMANCE_GC_INCREMENTAL]: 'incremental',
  [constants.NODE_PERFORMANCE_GC_WEAKCB]: 'weakcb',
};

const totals = { minor: 0, major: 0, incremental: 0, weakcb: 0, pauseMs: 0, maxPauseMs: 0 };

new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    totals[KIND[entry.detail.kind]] += 1;
    totals.pauseMs += entry.duration;
    totals.maxPauseMs = Math.max(totals.maxPauseMs, entry.duration);
  }
}).observe({ entryTypes: ['gc'] });

setInterval(() => {
  console.log(JSON.stringify({ gc: totals, heapUsedMB: Math.round(process.memoryUsage().heapUsed / 1e6) }));
  Object.assign(totals, { minor: 0, major: 0, incremental: 0, weakcb: 0, pauseMs: 0, maxPauseMs: 0 });
}, 10_000).unref();
```

### 3. Reduce allocation in a hot path

```javascript
// ❌ Allocates a new array + objects + closure for every event (millions/sec)
function summarizeBad(events) {
  return events
    .map((e) => ({ value: e.value * 1.2 }))
    .filter((x) => x.value > 10)
    .reduce((sum, x) => sum + x.value, 0);
}

// ✅ Single pass, no intermediate arrays or objects
function summarize(events) {
  let sum = 0;
  for (let i = 0; i < events.length; i++) {
    const value = events[i].value * 1.2;
    if (value > 10) sum += value;
  }
  return sum;
}
```

### 4. Production-ready flags in a container

```dockerfile
# Container limit: 1 GiB
ENV NODE_OPTIONS="--max-old-space-size=768 --heapsnapshot-near-heap-limit=1 --diagnostic-dir=/tmp/diag"
```

## Code Explanation

- **`--trace-gc` output:** `38.2 -> 22.4 MB, 2.3 ms` means the heap went from 38.2 MB to 22.4 MB and the pause took 2.3 ms. "allocation failure" is the normal trigger for a scavenge (new space full). Watch for **frequent Mark-Compact** lines and long pauses.
- **GC observer:** aggregates counts and pause time per interval. A rising `major` count with `heapUsed` near the limit indicates memory pressure or a leak; high `minor` counts indicate a high allocation rate.
- **Allocation reduction:** the chained `map/filter/reduce` creates two intermediate arrays and one object per element. For 1 million events per second, that's millions of short-lived objects — more scavenges. The single loop allocates nothing per element. Only do this in **measured hot paths**; readability matters elsewhere.
- **Container flags:** limiting old space to 768 MB in a 1 GiB container leaves headroom for semi-spaces, code space, Buffers, and native memory, so V8 triggers GC **before** the kernel's OOM killer. `--heapsnapshot-near-heap-limit` captures evidence automatically.

---

## Real-World Example

A real-time bidding service (strict 50 ms p99 SLA) saw latency spikes every ~30 seconds. `--trace-gc` showed 120 ms Mark-Compact pauses because a 3 GB in-memory segment cache lived in the heap. The team moved the cache into Redis on localhost and kept only a small LRU in-process. Major GC pauses dropped below 15 ms. Separately, raising `--max-semi-space-size` from 16 to 64 MB reduced premature promotion of per-request objects and cut minor GC CPU by ~30% (verified by load tests).

---

## Interview Tip

- Describe **heap spaces**, **scavenge vs mark-compact**, and **concurrent/parallel/incremental** techniques.
- Explain **what costs what**: scavenge ∝ live young objects; major GC ∝ live old heap.
- Give **tuning advice grounded in measurement**: `--trace-gc`, GC metrics, then flags (`--max-old-space-size`, `--max-semi-space-size`) or code changes.
- Mention **external memory (Buffers)** and **container limits** — common sources of confusion in production.
