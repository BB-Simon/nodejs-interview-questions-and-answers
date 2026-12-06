# Question 4: What is the difference between concurrency and parallelism in Node.js?

**Difficulty:** Intermediate

---

## Answer

- **Concurrency** = **dealing with** many tasks at once. Tasks make progress in **overlapping time periods**, but not necessarily at the same instant. One worker can switch between tasks while others are waiting.
- **Parallelism** = **doing** many tasks at the **same instant**, on **multiple CPU cores**.

An analogy: one chef cooking three dishes by switching between them while things boil is **concurrency**. Three chefs each cooking one dish simultaneously is **parallelism**.

### How Node.js fits

| | Node.js mechanism |
| --- | --- |
| **Concurrency** (default) | The single-threaded event loop interleaves thousands of requests. While request A waits for the database, request B's JavaScript runs. |
| **Parallelism** (hidden) | The libuv thread pool runs file system, DNS lookup, crypto, and zlib work on multiple threads. The OS kernel handles network I/O in parallel. |
| **Parallelism** (explicit) | `worker_threads` (JS in parallel threads), `child_process`, `cluster` (multiple processes), or multiple containers/instances. |

**Your JavaScript code is concurrent but not parallel** — unless you use workers or multiple processes.

### Why it matters

- **I/O-bound** workloads (APIs, DB calls) benefit from **concurrency** — one thread is enough because the CPU is mostly idle while waiting.
- **CPU-bound** workloads (image processing, hashing, large JSON transformations) need **parallelism** — concurrency alone does not help because there is no waiting to overlap.

---

## How it works

```mermaid
gantt
    title Concurrency (1 thread) vs Parallelism (2 threads)
    dateFormat X
    axisFormat %L ms
    section Concurrent: main thread
    Req A JS          :a1, 0, 5
    Req B JS          :b1, 5, 10
    Req A JS (after DB)  :a2, 30, 35
    Req B JS (after DB)  :b2, 35, 40
    section Concurrent: waiting (no CPU)
    Req A waits for DB :w1, 5, 30
    Req B waits for DB :w2, 10, 35
    section Parallel: core 1
    Task 1 CPU work   :p1, 0, 40
    section Parallel: core 2
    Task 2 CPU work   :p2, 0, 40
```

### How to read this chart

- **Concurrent section:** one thread runs short pieces of JavaScript for A and B. The long waits for the database **overlap**, so both requests finish around 40 ms instead of 70 ms, even though only one piece of JS runs at a time.
- **Parallel section:** two CPU-heavy tasks run on two cores **at the same time**. This only happens with multiple threads or processes.

---

## Code Example

### Concurrency: overlapping I/O waits

```javascript
import { setTimeout as sleep } from 'node:timers/promises';

async function fakeDbQuery(name, ms) {
  await sleep(ms); // simulates waiting on the network
  return `${name} result`;
}

console.time('sequential');
await fakeDbQuery('users', 200);
await fakeDbQuery('orders', 200);
await fakeDbQuery('payments', 200);
console.timeEnd('sequential'); // ~600 ms

console.time('concurrent');
await Promise.all([
  fakeDbQuery('users', 200),
  fakeDbQuery('orders', 200),
  fakeDbQuery('payments', 200),
]);
console.timeEnd('concurrent'); // ~200 ms — still ONE JavaScript thread
```

### Concurrency does NOT help CPU-bound work

```javascript
function cpuHeavy(n) {
  let sum = 0;
  for (let i = 0; i < n; i++) sum += Math.sqrt(i);
  return sum;
}

console.time('cpu with Promise.all');
await Promise.all([1, 2, 3].map(async () => cpuHeavy(200_000_000)));
console.timeEnd('cpu with Promise.all'); // ~3x single time: they run one after another
```

### Parallelism with worker threads

```javascript
// parallel.mjs
import { Worker, isMainThread, parentPort, workerData } from 'node:worker_threads';

function cpuHeavy(n) {
  let sum = 0;
  for (let i = 0; i < n; i++) sum += Math.sqrt(i);
  return sum;
}

if (isMainThread) {
  const runInWorker = (n) =>
    new Promise((resolve, reject) => {
      const worker = new Worker(new URL(import.meta.url), { workerData: n });
      worker.once('message', resolve);
      worker.once('error', reject);
    });

  console.time('cpu in 3 workers');
  await Promise.all([1, 2, 3].map(() => runInWorker(200_000_000)));
  console.timeEnd('cpu in 3 workers'); // ~1x single time on a machine with 3+ free cores
} else {
  parentPort.postMessage(cpuHeavy(workerData));
}
```

## Code Explanation

- **First example:** `Promise.all` starts three waits at once. Total ≈ the longest wait. This is concurrency: waiting is overlapped, CPU work is tiny.
- **Second example:** wrapping CPU work in `async` does **not** make it parallel. Each `cpuHeavy` call blocks the single thread until it finishes, so total time ≈ 3× one call. A common misconception is that `async` = "runs in background".
- **Third example:** each `Worker` runs the same file in a **separate thread with its own V8 instance**. `isMainThread` distinguishes the main thread from workers. The three calculations run on different cores simultaneously, so total time ≈ one calculation (given enough cores).

---

## Real-World Example

- An API gateway that calls 5 downstream services per request uses **concurrency** (`Promise.all`) to cut latency from the sum of calls to the slowest call.
- A service that generates PDF thumbnails uses a **worker pool** (e.g., `piscina`) for **parallelism**, so thumbnails don't block the API's event loop.
- At infrastructure level, running **N replicas** behind a load balancer is parallelism too.

---

## Interview Tip

- Give crisp definitions: **concurrency = structure (interleaving), parallelism = execution (simultaneous)**.
- Say explicitly: **"Node's JavaScript is concurrent, not parallel, unless you use workers or multiple processes."**
- Point out that **`async` doesn't make CPU work non-blocking** — a very common misunderstanding.
