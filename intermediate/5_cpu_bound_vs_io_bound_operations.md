# Question 5: What is the difference between CPU-bound and I/O-bound operations, and how should each be handled in Node.js?

**Difficulty:** Intermediate

---

## Answer

- **I/O-bound** operations spend most of their time **waiting** for something external: database queries, HTTP calls, file reads, cache lookups, message queues. The CPU is idle during the wait.
- **CPU-bound** operations spend most of their time **computing**: image/video processing, encryption, compression, parsing huge JSON/XML, sorting millions of items, report generation, machine learning inference, complex regex.

### Why the distinction is crucial in Node.js

Node.js executes JavaScript on **one main thread**:

- **I/O-bound work is Node's strength.** Waiting is delegated to the OS/libuv, so the main thread serves other requests meanwhile.
- **CPU-bound work is Node's weakness.** While the CPU-heavy function runs, the event loop is **blocked** — no other request, timer, or health check can be processed.

### How to handle each

| Type | Approach |
| --- | --- |
| I/O-bound | Use async APIs (`await`), run independent calls concurrently (`Promise.all`), use connection pooling, caching, and timeouts |
| CPU-bound (short, < few ms) | Fine on the main thread |
| CPU-bound (medium) | Break into chunks with `setImmediate` to yield to the event loop |
| CPU-bound (heavy) | **Worker threads** (ideally a pool like `piscina`), **child processes**, or offload to a **job queue** (BullMQ) processed by separate worker services |
| CPU-bound (very heavy / specialized) | A separate service in a more suitable language, or native addons (C++/Rust via N-API) |

### Hidden CPU-bound traps

- `JSON.parse` / `JSON.stringify` on multi-MB payloads.
- Synchronous crypto: `crypto.pbkdf2Sync`, `bcrypt.hashSync`, `scryptSync`.
- **Catastrophic regex backtracking (ReDoS)** — a regex like `/^(a+)+$/` on malicious input can take seconds or minutes.
- Large array `sort`, `map`, `filter` chains on hundreds of thousands of items per request.
- Template rendering of huge pages; `zlib.gzipSync`.

---

## How it works

```mermaid
flowchart TD
    R["Incoming request"] --> Q{"What kind of work?"}
    Q -->|"I/O: DB, HTTP, file"| IO["Start async operation<br/>main thread stays free"]
    IO --> W["OS / libuv performs I/O"]
    W --> CB["Callback / promise resolves<br/>on main thread"]
    Q -->|"Light CPU < ~5ms"| L["Run on main thread"]
    Q -->|"Heavy CPU"| H{"Must respond<br/>immediately?"}
    H -->|yes| WT["Worker thread pool<br/>(piscina)"]
    H -->|no| JQ["Background job queue<br/>(BullMQ + worker service)"]
    WT --> CB
    JQ --> N["Notify client later<br/>(webhook / polling / websocket)"]
```

**How to read it:** classify the work first. I/O goes async. Light CPU work stays on the main thread. Heavy CPU work goes to a worker thread if the user waits for the result, or to a background queue if the result can be delivered later.

---

## Code Example

### The problem: a CPU-bound endpoint blocks everyone

```javascript
import express from 'express';
import { pbkdf2Sync } from 'node:crypto';

const app = express();

app.get('/health', (req, res) => res.json({ ok: true }));

// ❌ Blocks the event loop for ~1 second
app.get('/report-blocking', (req, res) => {
  let checksum = '';
  for (let i = 0; i < 10; i++) {
    checksum = pbkdf2Sync(`row-${i}`, 'salt', 300_000, 64, 'sha512').toString('hex');
  }
  res.json({ checksum: checksum.slice(0, 16) });
});

app.listen(3000);
```

While `/report-blocking` runs, `curl localhost:3000/health` waits too.

### The fix: offload to a worker pool

```javascript
// report-worker.js (runs in worker threads)
import { pbkdf2Sync } from 'node:crypto';

export default function generateChecksum({ rows }) {
  let checksum = '';
  for (let i = 0; i < rows; i++) {
    checksum = pbkdf2Sync(`row-${i}`, 'salt', 300_000, 64, 'sha512').toString('hex');
  }
  return checksum.slice(0, 16);
}
```

```javascript
// server.js
import express from 'express';
import { Piscina } from 'piscina';
import os from 'node:os';

const pool = new Piscina({
  filename: new URL('./report-worker.js', import.meta.url).href,
  maxThreads: Math.max(1, os.availableParallelism() - 1), // leave a core for the main thread
});

const app = express();
app.get('/health', (req, res) => res.json({ ok: true }));

app.get('/report', async (req, res) => {
  const checksum = await pool.run({ rows: 10 }); // runs in a worker; main thread stays free
  res.json({ checksum });
});

app.listen(3000);
```

### I/O-bound: maximize concurrency, add timeouts

```javascript
app.get('/dashboard/:userId', async (req, res) => {
  const signal = AbortSignal.timeout(2_000); // fail fast if a dependency hangs
  const [profile, orders] = await Promise.all([
    fetch(`http://profile-svc/users/${req.params.userId}`, { signal }).then((r) => r.json()),
    fetch(`http://orders-svc/users/${req.params.userId}/orders`, { signal }).then((r) => r.json()),
  ]);
  res.json({ profile, orders });
});
```

## Code Explanation

- `pbkdf2Sync` runs on the **main thread**. Ten iterations × ~100 ms each block the loop for about a second — every other request waits.
- **Piscina** manages a pool of worker threads. `pool.run(data)` sends the data to an idle worker, runs the default export, and returns a Promise with the result. Reusing workers avoids the cost (~tens of ms and memory) of creating a new thread per request.
- `os.availableParallelism()` (Node 18.14+) returns the number of CPUs the process can actually use.
- For I/O, `Promise.all` runs both HTTP calls concurrently; `AbortSignal.timeout` ensures a slow dependency can't hold the request forever.
- Note: in real apps, you'd use the async `crypto.pbkdf2` (thread pool) for hashing — the sync version is used here to demonstrate blocking.

---

## Real-World Example

An e-commerce API generated invoices (PDF rendering) directly in the request handler. During sales peaks, p99 latency of **all** endpoints jumped from 80 ms to 4 s. Moving PDF generation to a BullMQ queue consumed by separate worker containers restored latency; users received the invoice by email a few seconds later.

---

## Interview Tip

- Classify examples quickly: interviewers often list tasks and ask "CPU or I/O?".
- Mention **hidden CPU traps** (big JSON, sync crypto, ReDoS) — this shows production experience.
- Present the **range of solutions**: chunking → worker threads → job queues → separate services, and when each fits.
