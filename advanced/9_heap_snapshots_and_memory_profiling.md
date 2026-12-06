# Question 9: How do you investigate a memory leak in production using heap snapshots and memory profiling?

**Difficulty:** Advanced

---

## Answer

A senior engineer should be able to go from "memory keeps growing" to "this line of code retains these objects" systematically. The main tools:

| Tool | What it shows | Overhead |
| --- | --- | --- |
| **Metrics** (`rss`, `heapUsed`, `external`, GC stats) | Whether there's a leak, and which memory type grows | Very low |
| **Heap snapshot** (`.heapsnapshot`) | Every object on the heap, its size, and **who retains it** | High: pauses the process; may need ~2× heap memory while writing |
| **Allocation sampling** (sampling heap profiler) | Which **functions allocate** memory that stays alive | Low — usable in production |
| **Allocation timeline** (DevTools) | Allocations over time with stack traces | High — dev/staging only |
| **`--heapsnapshot-near-heap-limit`** | Automatic snapshot right before an OOM crash | Only when triggered |
| **memlab** (Meta) | Automated leak detection by diffing snapshots | Testing |

### Key heap snapshot concepts

- **Shallow size:** memory held by the object itself.
- **Retained size:** memory that would be freed if this object were deleted (the object + everything only reachable through it). **Sort by retained size** to find what's holding memory.
- **Retainers:** the chain of references from a GC root to the object — this is the **path you need to break**.
- **Distance:** number of references from the root.
- **Views:** *Summary* (grouped by constructor), *Comparison* (delta between two snapshots), *Containment*, *Statistics*.

### Methodology: the "three snapshot technique"

1. Start the app, warm it up (caches, JIT, connection pools fill up).
2. Take **snapshot 1**.
3. Run a workload that you suspect leaks (e.g., 10,000 requests).
4. Take **snapshot 2**.
5. Run the same workload again.
6. Take **snapshot 3**.
7. In snapshot 3, use **Comparison** against snapshot 2 (or filter "objects allocated between 1 and 2" that **still exist** in 3). Objects that keep growing with each workload run are leak candidates.
8. Inspect the **retainers** of a few leaked objects to find the code path.

### Production-safety considerations

- Taking a snapshot **blocks the event loop** for seconds (large heaps: tens of seconds) and can double memory. Do it on **one instance taken out of the load balancer**, or in a staging replica with production-like traffic.
- Snapshots contain **all data in memory** (user data, tokens, secrets). Treat them as **sensitive**: restrict access, encrypt, delete after analysis.
- Expose snapshot triggers only through **secured** mechanisms (signals, internal admin endpoints, not public routes).

---

## How it works

```mermaid
flowchart TD
    A["Alert: heapUsed trending up after GCs"] --> B{"Which memory grows?"}
    B -->|"heapUsed"| C["JS heap leak"]
    B -->|"rss/external, heap flat"| D["Buffers / native memory<br/>check arrayBuffers, native addons"]
    C --> E["Isolate one instance<br/>(remove from LB)"]
    E --> F["Snapshot 1 after warm-up"]
    F --> G["Run workload"]
    G --> H["Snapshot 2"]
    H --> I["Run workload again"]
    I --> J["Snapshot 3"]
    J --> K["Comparison view: constructors<br/>with growing # New / Size Delta"]
    K --> L["Inspect retainers path<br/>to a GC root"]
    L --> M["Identify code: cache, listener,<br/>closure, timer, global"]
    M --> N["Fix + verify with load test<br/>and memory metrics"]
```

---

## Code Example

### 1. Ways to capture snapshots

```bash
# a) Signal-triggered snapshot (no code changes); writes to the current directory
node --heapsnapshot-signal=SIGUSR2 server.js
kill -USR2 <pid>

# b) Automatic snapshot before OOM
node --heapsnapshot-near-heap-limit=2 --diagnostic-dir=/var/diag server.js

# c) Attach Chrome DevTools to a staging instance (never expose publicly)
node --inspect=127.0.0.1:9229 server.js
ssh -L 9229:127.0.0.1:9229 staging-host   # then open chrome://inspect
```

### 2. Programmatic snapshot + sampling heap profiler

```javascript
// diagnostics.js — mount only on an internal admin port, protected by auth
import express from 'express';
import v8 from 'node:v8';
import { Session } from 'node:inspector/promises';
import { writeFile } from 'node:fs/promises';
import path from 'node:path';

const DIAG_DIR = process.env.DIAG_DIR ?? '/tmp';
export const diagnostics = express.Router();

diagnostics.post('/heap-snapshot', (req, res) => {
  // Blocks the event loop while writing — instance should be out of rotation
  const file = v8.writeHeapSnapshot(path.join(DIAG_DIR, `heap-${process.pid}-${Date.now()}.heapsnapshot`));
  res.json({ file });
});

diagnostics.post('/heap-profile', async (req, res) => {
  const durationMs = Math.min(Number(req.query.ms) || 30_000, 120_000);
  const session = new Session();
  session.connect();
  try {
    // Sampling profiler: low overhead, records stacks of allocations that are still alive
    await session.post('HeapProfiler.startSampling', { samplingInterval: 32_768 });
    await new Promise((resolve) => setTimeout(resolve, durationMs));
    const { profile } = await session.post('HeapProfiler.stopSampling');
    const file = path.join(DIAG_DIR, `heap-${process.pid}-${Date.now()}.heapprofile`);
    await writeFile(file, JSON.stringify(profile));
    res.json({ file }); // open in Chrome DevTools > Memory > Load
  } finally {
    session.disconnect();
  }
});
```

### 3. A realistic leak and what the snapshot shows

```javascript
// leak.js
import express from 'express';
const app = express();

const sessionsByToken = new Map(); // module-level -> GC root

app.use((req, res, next) => {
  const token = req.get('x-session') ?? crypto.randomUUID();
  // Bug: entries are added per request but never removed or expired
  sessionsByToken.set(token, { req, lastSeen: Date.now(), payload: Buffer.alloc(10_000) });
  next();
});

app.get('/', (req, res) => res.send('ok'));
app.listen(3000);
```

In the **Comparison** view between snapshots 2 and 3 you would see, for example:

```text
Constructor          # New    # Deleted   Size Delta
IncomingMessage      +10,000  0           +9.8 MB
Object               +10,000  0           +0.6 MB
(array buffers)      +10,000  0           +97 MB (external)
```

Retainers for an `IncomingMessage`:

```text
IncomingMessage  <-  req in Object  <-  value in Map (table)  <-  sessionsByToken in (module scope)  <-  (GC roots)
```

Fix:

```javascript
import { LRUCache } from 'lru-cache';
const sessionsByToken = new LRUCache({ max: 50_000, ttl: 30 * 60 * 1000 });
// and store only the data you need — never the whole req object
sessionsByToken.set(token, { userId, lastSeen: Date.now() });
```

## Code Explanation

- **Signal-based snapshots** require no code changes — ideal for production processes started with the flag. `--heapsnapshot-near-heap-limit=2` writes up to two snapshots as the heap approaches its limit, capturing the state just before the crash.
- **`v8.writeHeapSnapshot`** writes a snapshot synchronously. The endpoint must be internal and authenticated, and the instance should not serve traffic during capture.
- **Sampling heap profiler** (via the inspector protocol) records allocation stack traces with low overhead. The resulting `.heapprofile` shows **which functions allocate memory that remains alive** — often faster than reading retainer chains.
- **The leak:** a module-level `Map` (reachable from the module scope → GC root) accumulates entries holding the entire `req` object and a 10 KB Buffer. The Comparison view shows `IncomingMessage` count growing by exactly the number of requests; the retainer chain points directly to `sessionsByToken`.
- **The fix:** bound the cache (`max`), expire entries (`ttl`), and store **only the needed fields** instead of `req` (which retains sockets, headers, and parser state).

---

## Real-World Example

A GraphQL gateway leaked ~300 MB/day. Snapshots showed hundreds of thousands of `DataLoader` instances retained by a module-level `Map` keyed by request ID — the cleanup code ran only on successful responses, not on errors or client disconnects. Moving per-request state into `AsyncLocalStorage`/request-scoped context (which is garbage-collected with the request) fixed the leak.

---

## Interview Tip

- Describe the **three-snapshot technique**, **retained size**, and **retainers**.
- Distinguish **heap leaks** from **external/native memory growth**.
- Mention **production safety**: snapshots block the process, double memory, and contain sensitive data.
- Mention **sampling heap profiling** as the low-overhead option for production.
