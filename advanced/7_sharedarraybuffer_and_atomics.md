# Question 7: What are `SharedArrayBuffer` and `Atomics`, and when would you use them in Node.js?

**Difficulty:** Advanced

---

## Answer

### `SharedArrayBuffer` (SAB)

A `SharedArrayBuffer` is a block of raw memory that can be **shared between threads** (main thread and worker threads). When you `postMessage` a SAB, it is **not copied and not transferred** — both threads get a reference to the **same memory**. Writes from one thread are visible to the others.

You access it through typed arrays: `new Int32Array(sab)`, `new Float64Array(sab)`, etc. You can't store JavaScript objects in it — only numbers/bytes. (Structured data must be encoded, e.g., into fixed-size records.)

### The problem: data races

When two threads read and write the same memory without coordination:

- **Lost updates:** `counter[0]++` is read-modify-write; two threads can read the same value and both write `value + 1`.
- **Torn reads / reordering:** compilers and CPUs can reorder memory operations; one thread may observe partial or out-of-order updates.

### `Atomics`

The `Atomics` object provides **atomic operations** on integer typed arrays over a SAB:

| Operation | Purpose |
| --- | --- |
| `Atomics.add/sub/and/or/xor(ta, i, v)` | Atomic read-modify-write; returns the old value |
| `Atomics.load/store(ta, i[, v])` | Atomic read/write with ordering guarantees |
| `Atomics.compareExchange(ta, i, expected, replacement)` | CAS — the building block of locks and lock-free structures |
| `Atomics.exchange(ta, i, v)` | Atomically set and return old value |
| `Atomics.wait(ta, i, value[, timeout])` | **Block** the thread while `ta[i] === value` (not allowed on the main thread in browsers; **allowed in Node but blocks the event loop** — use only in workers) |
| `Atomics.waitAsync(...)` | Non-blocking, Promise-based wait (usable on the main thread) |
| `Atomics.notify(ta, i, count)` | Wake threads waiting on `ta[i]` |

Atomic operations are **sequentially consistent**, which also gives the memory-ordering guarantees needed for correct synchronization.

### When to use them (rarely!)

- **High-frequency data exchange** where message cloning is too expensive: shared counters/metrics, ring buffers for audio/video frames, large numeric arrays processed in parallel (simulations, image processing, ML pre-processing).
- **Synchronous coordination** between threads (e.g., a worker blocking until data is ready).
- Implementing **synchronous APIs over async work** (some tools run async code in a worker and `Atomics.wait` for the result).

### When not to use them

For typical backend tasks, **message passing is simpler and safer**. Shared memory brings concurrency bugs (races, deadlocks) that JavaScript developers rarely face otherwise.

---

## How it works

```mermaid
flowchart LR
    subgraph Threads
        M["Main thread<br/>Int32Array view"]
        W1["Worker 1<br/>Int32Array view"]
        W2["Worker 2<br/>Int32Array view"]
    end
    SAB[("SharedArrayBuffer<br/>same physical memory")]
    M <--> SAB
    W1 <--> SAB
    W2 <--> SAB
    W1 -->|"Atomics.add (no lost updates)"| SAB
    W2 -->|"Atomics.wait / notify (sleep until signaled)"| SAB
```

**How to read it:** all three threads hold views over **one** memory region. Plain reads/writes race; `Atomics` operations are indivisible and properly ordered, and `wait`/`notify` let threads sleep and wake on changes without busy-looping.

---

## Code Example

### 1. Race condition vs atomic counter

```javascript
// counter.mjs
import { Worker, isMainThread, workerData } from 'node:worker_threads';

const ITERATIONS = 1_000_000;
const THREADS = 4;

if (isMainThread) {
  const sab = new SharedArrayBuffer(Int32Array.BYTES_PER_ELEMENT * 2);
  const counters = new Int32Array(sab); // [0] = unsafe, [1] = atomic

  await Promise.all(
    Array.from({ length: THREADS }, () =>
      new Promise((resolve, reject) => {
        const worker = new Worker(new URL(import.meta.url), { workerData: { sab } });
        worker.once('exit', resolve);
        worker.once('error', reject);
      }),
    ),
  );

  console.log('expected:', ITERATIONS * THREADS);
  console.log('unsafe  :', counters[0]); // usually LESS than expected (lost updates)
  console.log('atomic  :', Atomics.load(counters, 1)); // always exactly expected
} else {
  const counters = new Int32Array(workerData.sab);
  for (let i = 0; i < ITERATIONS; i++) {
    counters[0]++;                 // read-modify-write: not atomic
    Atomics.add(counters, 1, 1);   // atomic increment
  }
}
```

### 2. A simple mutex using `compareExchange` + `wait`/`notify`

```javascript
// mutex.js — works with a SharedArrayBuffer-backed Int32Array
const UNLOCKED = 0;
const LOCKED = 1;

export class Mutex {
  constructor(int32Array, index = 0) {
    this.cell = int32Array;
    this.index = index;
  }

  lock() {
    // Try to change 0 -> 1; if it was already 1, sleep until someone unlocks
    while (Atomics.compareExchange(this.cell, this.index, UNLOCKED, LOCKED) !== UNLOCKED) {
      Atomics.wait(this.cell, this.index, LOCKED); // blocks THIS thread (use in workers only)
    }
  }

  unlock() {
    if (Atomics.compareExchange(this.cell, this.index, LOCKED, UNLOCKED) !== LOCKED) {
      throw new Error('Mutex is not locked');
    }
    Atomics.notify(this.cell, this.index, 1); // wake one waiter
  }

  withLock(fn) {
    this.lock();
    try {
      return fn();
    } finally {
      this.unlock();
    }
  }
}
```

### 3. Waiting without blocking the main thread

```javascript
// Main thread: wait for a worker to signal "ready" without freezing the event loop
const signal = new Int32Array(new SharedArrayBuffer(4));
const worker = new Worker(new URL('./loader-worker.js', import.meta.url), { workerData: { signal: signal.buffer } });

const { async, value } = Atomics.waitAsync(signal, 0, 0, 5_000); // wait while signal[0] === 0
const outcome = async ? await value : value; // 'ok' | 'timed-out' | 'not-equal'
console.log('worker signaled:', outcome);

// loader-worker.js
// ...load data...
// Atomics.store(signal, 0, 1); Atomics.notify(signal, 0);
```

## Code Explanation

- **Example 1:** each worker increments both counters one million times. The plain `counters[0]++` loses updates when threads interleave between the read and the write, so the final value is usually below 4,000,000. `Atomics.add` performs the read-modify-write **indivisibly**, so the result is exact.
- **Example 2:** the mutex stores its state in one `Int32Array` cell. `compareExchange` atomically sets 0→1 only if it was 0 (acquiring the lock). If another thread holds it, `Atomics.wait` puts this thread to sleep **while the value is still 1**, avoiding CPU-burning spin loops. `unlock` sets 1→0 and `notify` wakes one waiter. `withLock` guarantees unlock via `finally`.
- **Never call `Atomics.wait` on the main thread of a server**: it blocks the event loop exactly like a synchronous loop.
- **Example 3:** `Atomics.waitAsync` returns either an immediate result or a Promise, letting the main thread wait for a shared-memory signal without blocking.

---

## Real-World Example

- **Piscina** and similar libraries use `SharedArrayBuffer`/`Atomics` internally for low-latency signaling between threads.
- Tools that need **synchronous** behavior on top of async work (e.g., synchronous module hooks, some bundlers, `synckit`) run the async work in a worker and block the calling thread with `Atomics.wait` until the result is written to shared memory.
- A real-time analytics service used a shared ring buffer of `Float64Array` samples written by an ingest worker and read by an aggregation worker — avoiding millions of `postMessage` clones per second.

---

## Interview Tip

- Explain **shared memory vs message passing** and why shared memory needs **atomics**.
- Show a **race condition** example and explain lost updates.
- Mention **`wait`/`notify`**, **`compareExchange`** as the basis of locks, and that **blocking waits belong in workers**.
- Emphasize that these are **specialized tools** — most backends should prefer message passing.
