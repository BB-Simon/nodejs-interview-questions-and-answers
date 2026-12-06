# Question 14: What are common causes of memory leaks in Node.js, and how do you detect them?

**Difficulty:** Intermediate

---

## Answer

A **memory leak** in a garbage-collected language means: **objects that are no longer needed are still reachable**, so the GC can't free them. Memory grows over time until the process slows down (long GC pauses) and eventually crashes with "heap out of memory" or is killed by the OS.

### Most common causes

| # | Cause | Example |
| --- | --- | --- |
| 1 | **Unbounded in-memory caches / maps** | `const cache = {}` that only grows |
| 2 | **Event listeners not removed** | Adding `emitter.on(...)` per request on a long-lived emitter |
| 3 | **Timers not cleared** | `setInterval` per connection that is never `clearInterval`-ed |
| 4 | **Closures holding large objects** | A callback stored long-term that captures a big `req`/buffer |
| 5 | **Global variables** | Accidentally assigning to undeclared variables (non-strict mode), or module-level arrays |
| 6 | **Promises that never settle** | Pending promises keep their closures alive |
| 7 | **Unconsumed streams / unclosed resources** | Responses from `fetch` whose bodies are never read; sockets never destroyed |
| 8 | **Storing per-request data in module scope** | `requests.push(req)` for "debugging" |
| 9 | **Native/Buffer leaks** | Large Buffers retained; leaks in native addons (show up in `rss`, not `heapUsed`) |

### How to detect

1. **Monitor** `process.memoryUsage().heapUsed` and `rss` over time (metrics: Prometheus/Datadog). A **sawtooth that trends upward** after GCs indicates a leak. A sawtooth that returns to the same baseline is normal.
2. **Reproduce** under load (`autocannon`, `k6`).
3. **Take heap snapshots** (Chrome DevTools via `--inspect`, `v8.writeHeapSnapshot()`, or `--heapsnapshot-signal=SIGUSR2`) at two or three points, and **compare** them — look for object types whose count keeps growing.
4. Read the **retainers** path in the snapshot to find **what keeps the objects alive**.
5. Tools: Chrome DevTools Memory tab, `clinic heapprofiler`, `memlab`.

---

## How it works

```mermaid
flowchart TD
    R["GC roots<br/>(globals, module scope,<br/>active timers, stack)"] --> C["Module-level cache Map"]
    C --> O1["Entry for request 1"]
    C --> O2["Entry for request 2"]
    C --> O3["... entry for request 100,000"]
    R --> E["Long-lived EventEmitter"]
    E --> L1["listener closure"]
    L1 --> RES["captured res + large data"]
    style O3 fill:#fdd
    style RES fill:#fdd
```

**How to read it:** the GC frees only what is unreachable from the roots. A module-level map or a long-lived emitter is reachable forever, so everything they reference (entries, closures, captured response objects) stays in memory. The fix is to **break the chain**: remove entries, remove listeners, clear timers, or use bounded/weak structures.

---

## Code Example

### Leak 1: unbounded cache → fix with an LRU + TTL

```javascript
// ❌ grows forever: one entry per unique userId
const profileCache = new Map();
async function getProfileLeaky(userId) {
  if (!profileCache.has(userId)) profileCache.set(userId, await db.getProfile(userId));
  return profileCache.get(userId);
}

// ✅ bounded size + expiry (npm: lru-cache)
import { LRUCache } from 'lru-cache';
const boundedCache = new LRUCache({ max: 10_000, ttl: 5 * 60 * 1000 });

async function getProfile(userId) {
  const cached = boundedCache.get(userId);
  if (cached) return cached;
  const profile = await db.getProfile(userId);
  boundedCache.set(userId, profile);
  return profile;
}
```

### Leak 2: timers per connection

```javascript
// ❌ interval keeps running (and holding `socket`) after the client disconnects
wss.on('connection', (socket) => {
  setInterval(() => socket.send(JSON.stringify({ type: 'ping' })), 30_000);
});

// ✅ clear it when the connection closes
wss.on('connection', (socket) => {
  const heartbeat = setInterval(() => socket.send(JSON.stringify({ type: 'ping' })), 30_000);
  socket.on('close', () => clearInterval(heartbeat));
});
```

### Leak 3: closures capturing large objects

```javascript
// ❌ The callback stored in `auditQueue` captures the whole 5 MB `report`
const auditQueue = [];
function processReport(report) {
  auditQueue.push(() => console.log('Processed report', report.id));
}

// ✅ Capture only what you need
function processReportFixed(report) {
  const { id } = report;
  auditQueue.push(() => console.log('Processed report', id));
}
```

### Leak 4: unread fetch response bodies

```javascript
// ❌ body never consumed -> socket and buffers held until GC/timeout
const response = await fetch(url);
if (!response.ok) throw new Error(`HTTP ${response.status}`);

// ✅ consume or cancel the body
const res = await fetch(url);
if (!res.ok) {
  await res.body?.cancel();
  throw new Error(`HTTP ${res.status}`);
}
const data = await res.json();
```

### Capturing heap snapshots in production

```javascript
import v8 from 'node:v8';

// Admin-only endpoint (protect it!) or use: node --heapsnapshot-signal=SIGUSR2 app.js
app.post('/internal/heap-snapshot', requireAdmin, (req, res) => {
  const file = v8.writeHeapSnapshot(); // blocks the event loop while writing; heap size × ~2 memory
  res.json({ file });
});
```

## Code Explanation

- **LRU cache:** `max` limits the number of entries (evicting the least recently used), and `ttl` expires stale entries. Memory becomes bounded and predictable.
- **Timers:** an active `setInterval` is a GC root; the callback and everything it captures (the socket) can't be freed until the interval is cleared.
- **Closures:** a closure keeps alive every variable it references. Destructuring `id` first means only a small string is retained.
- **fetch:** in Node's `fetch` (undici), not consuming the body keeps the connection and its buffers busy; cancel or read it.
- **Heap snapshots:** `v8.writeHeapSnapshot()` writes a `.heapsnapshot` file you can load into Chrome DevTools → Memory. Take one after warm-up and another after load; use the **Comparison** view to see which constructors grew (e.g., `+50,000 IncomingMessage`). Be careful: writing a snapshot pauses the process and can temporarily double memory usage.

---

## Real-World Example

An API's memory grew by ~200 MB per day, requiring nightly restarts. Two heap snapshots showed 400,000 retained `Timeout` objects. The retainer path led to a retry helper that called `setTimeout` for a request timeout but never cleared it when the request succeeded. Each timer held the request's closure for 10 minutes. Adding `clearTimeout` in a `finally` block fixed the leak.

---

## Interview Tip

- List **at least four causes** (caches, listeners, timers, closures, globals).
- Explain the **detection workflow**: metrics → reproduce → heap snapshots → compare → retainers.
- Distinguish **heap leaks** (`heapUsed` grows) from **native/Buffer leaks** (`rss` grows, heap stable).
- Avoid saying "just restart the server" as the solution — interviewers want root-cause analysis.
