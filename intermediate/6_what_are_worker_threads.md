# Question 6: What are worker threads, and when should you use them?

**Difficulty:** Intermediate

---

## Answer

The **`node:worker_threads`** module (stable since Node.js 12) lets you run JavaScript **in parallel** on separate threads **inside the same process**.

Each worker has its own:

- **V8 isolate** (separate JavaScript heap and garbage collector)
- **Event loop**
- **Global scope** — variables are **not** shared with the main thread

Workers communicate with the main thread by **message passing** (`postMessage` / `'message'` events). Data is **copied** using the structured clone algorithm, unless you **transfer** ownership of an `ArrayBuffer` or share memory with a **`SharedArrayBuffer`**.

### When to use worker threads

✅ **CPU-intensive** JavaScript: image processing, parsing/transforming large files, compression in JS, cryptographic computations, data analysis, PDF generation, complex calculations.

❌ **Not for I/O-bound work.** Node's async I/O is already efficient on the main thread; workers would only add overhead.

### Key characteristics

| Aspect | Detail |
| --- | --- |
| Startup cost | Tens of milliseconds + a few MB memory per worker → **reuse workers via a pool** |
| Communication | `postMessage` (copy), transferables (move), `SharedArrayBuffer` (share) |
| Crash isolation | An uncaught error in a worker emits `'error'` on the `Worker` object; it does **not** crash the main thread unless unhandled |
| Resource limits | `resourceLimits: { maxOldGenerationSizeMb }` per worker |
| Pool libraries | **piscina** (most popular), `workerpool` |

---

## How it works

```mermaid
sequenceDiagram
    participant Main as Main thread (event loop)
    participant W as Worker thread (own V8 isolate + loop)

    Main->>W: new Worker(file, { workerData })
    Note over W: loads file, runs top-level code
    Main->>W: postMessage({ task })  [structured clone copy]
    Note over Main: keeps serving HTTP requests
    W->>W: CPU-heavy computation
    W-->>Main: postMessage({ result })
    Main->>Main: 'message' event -> resolve promise
    Main->>W: worker.terminate() (or keep for reuse)
```

### How to read this diagram

1. The main thread creates a worker, optionally passing initial `workerData`.
2. Tasks are sent via `postMessage`. The data is **cloned** into the worker's separate heap.
3. The main thread keeps handling requests while the worker computes **in parallel** on another core.
4. The worker sends the result back; the main thread receives a `'message'` event.

---

## Code Example

A reusable helper that runs a CPU task in a worker and returns a Promise:

```javascript
// prime-worker.js
import { parentPort, workerData } from 'node:worker_threads';

function countPrimes(limit) {
  const sieve = new Uint8Array(limit + 1);
  let count = 0;
  for (let i = 2; i <= limit; i++) {
    if (sieve[i] === 0) {
      count += 1;
      for (let j = i * i; j <= limit; j += i) sieve[j] = 1;
    }
  }
  return count;
}

const started = performance.now();
const primes = countPrimes(workerData.limit);
parentPort.postMessage({ primes, ms: Math.round(performance.now() - started) });
```

```javascript
// server.js
import express from 'express';
import { Worker } from 'node:worker_threads';

function runPrimeWorker(limit, timeoutMs = 10_000) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(new URL('./prime-worker.js', import.meta.url), {
      workerData: { limit },
      resourceLimits: { maxOldGenerationSizeMb: 256 },
    });

    const timer = setTimeout(() => {
      worker.terminate();
      reject(new Error('Worker timed out'));
    }, timeoutMs);

    worker.once('message', (result) => {
      clearTimeout(timer);
      resolve(result);
    });
    worker.once('error', (error) => {
      clearTimeout(timer);
      reject(error);
    });
    worker.once('exit', (code) => {
      clearTimeout(timer);
      if (code !== 0) reject(new Error(`Worker stopped with exit code ${code}`));
    });
  });
}

const app = express();

app.get('/primes', async (req, res) => {
  const limit = Math.min(Number(req.query.limit) || 1_000_000, 50_000_000);
  const result = await runPrimeWorker(limit);
  res.json({ limit, ...result });
});

app.get('/health', (req, res) => res.json({ ok: true })); // stays fast during computation

app.listen(3000);
```

Transferring a large buffer without copying:

```javascript
const pixels = new Uint8Array(50 * 1024 * 1024); // 50 MB image buffer
worker.postMessage({ pixels }, [pixels.buffer]);  // ownership moves to the worker
console.log(pixels.byteLength); // 0 — main thread can no longer use it
```

## Code Explanation

- **`prime-worker.js`** reads its input from `workerData`, computes the prime count with a sieve, and sends the result with `parentPort.postMessage`. After the top-level code finishes and nothing keeps its event loop alive, the worker exits with code 0.
- **`runPrimeWorker`** wraps the worker's events in a Promise:
  - `'message'` → resolve with the result.
  - `'error'` → an uncaught exception inside the worker; reject.
  - `'exit'` with non-zero code → the worker died unexpectedly.
  - A **timeout** terminates runaway workers (e.g., someone requests a huge limit).
- `resourceLimits` caps the worker's heap so one bad task can't consume all memory.
- The route **clamps** `limit` to avoid abuse.
- **Transfer list:** passing `[pixels.buffer]` moves the memory instead of copying 50 MB. After transfer, the original is **detached** (length 0).
- In production, prefer a **pool** (piscina) over creating a worker per request: creating workers is relatively expensive and unbounded creation can exhaust memory.

---

## Real-World Example

- **Image thumbnailing** in a media upload service (though `sharp` already uses native threads internally).
- **Server-side Markdown/HTML sanitization** of large documents.
- **Parsing huge CSV/Excel files** uploaded by users.
- Tools like **esbuild**, **Jest**, and **Vitest** use workers to parallelize work across cores.

---

## Interview Tip

- Emphasize: **"Worker threads are for CPU-bound JavaScript, not I/O."**
- Explain **isolation** (separate heaps), **message passing**, and **transferables/SharedArrayBuffer**.
- Mention **pooling** and **startup cost** — a strong sign of practical experience.
- Compare briefly with child processes and cluster (they are processes, workers are threads).
