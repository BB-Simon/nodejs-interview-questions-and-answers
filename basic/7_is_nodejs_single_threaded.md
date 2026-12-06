# Question 7: Is Node.js single-threaded?

**Difficulty:** Basic

---

## Answer

**Partly.** The correct answer is:

> **Your JavaScript code runs on a single main thread (the event loop thread), but the Node.js process itself uses multiple threads.**

### What is single-threaded

- All your JavaScript — request handlers, callbacks, promise continuations — runs one piece at a time on the **main thread**.
- There is **one call stack**. Two JavaScript functions never run at the same moment in the same thread, so you don't need locks for ordinary variables.

### What is multi-threaded

- **libuv thread pool** (default 4 threads): runs file system operations, `dns.lookup`, some crypto (`pbkdf2`, `scrypt`, async `randomBytes`), and zlib compression.
- **V8 background threads**: garbage collection helpers and background compilation.
- **Worker threads** (`node:worker_threads`): you can create extra threads that run JavaScript in parallel, each with its own event loop and V8 isolate.
- **Child processes and cluster**: separate processes, each with their own main thread.

### Why the single-threaded JavaScript model is useful

- **Simplicity:** no race conditions on shared memory between callbacks, no deadlocks from locks.
- **Efficiency:** no context switching overhead between thousands of threads.

### The downside

- **One slow synchronous operation blocks everything.** If a request handler runs a 2-second loop, every other request waits 2 seconds.

---

## How it works

```mermaid
flowchart LR
    subgraph Process["Node.js process"]
        direction TB
        M["Main thread<br/>V8 + event loop<br/>runs ALL your JS"]
        subgraph Pool["libuv thread pool (default 4)"]
            T1["Thread 1"]
            T2["Thread 2"]
            T3["Thread 3"]
            T4["Thread 4"]
        end
        GC["V8 helper threads<br/>(GC, compilation)"]
        W["Optional worker threads<br/>(your JS, separate isolate)"]
    end
    M -- "fs, dns.lookup, crypto, zlib" --> Pool
    Pool -- "completion" --> M
    M <-- "postMessage" --> W
```

**How to read it:** your code lives in the main thread. It delegates some work to the pool and receives completion notifications. Network sockets are not shown in the pool because they use OS-level async notification instead. Worker threads are opt-in and communicate by message passing.

---

## Code Example

Demonstrating that the thread pool runs work in parallel while the main thread stays single-threaded:

```javascript
import { pbkdf2 } from 'node:crypto';

const start = Date.now();

function hashPassword(id) {
  pbkdf2('secret-password', 'salt', 200_000, 64, 'sha512', (error) => {
    if (error) throw error;
    console.log(`Hash ${id} done after ${Date.now() - start} ms`);
  });
}

// Start 6 hashes. With a pool of 4, four finish together, then two more.
for (let i = 1; i <= 6; i++) {
  hashPassword(i);
}

console.log('All hash jobs started (main thread is free)');
```

Possible output (times depend on your CPU):

```text
All hash jobs started (main thread is free)
Hash 2 done after 210 ms
Hash 1 done after 212 ms
Hash 4 done after 215 ms
Hash 3 done after 216 ms
Hash 5 done after 420 ms
Hash 6 done after 423 ms
```

Run with a larger pool to see all six finish together (on a machine with 6+ cores):

```bash
UV_THREADPOOL_SIZE=6 node hash-demo.mjs
```

## Code Explanation

- `crypto.pbkdf2` (callback version) runs on the **libuv thread pool**, not the main thread.
- We start six jobs instantly. The main thread prints "All hash jobs started" right away, proving it was not blocked.
- Only **four** threads exist by default, so jobs 1–4 run in parallel and jobs 5–6 wait in the pool's queue. That is why they finish about twice as late.
- Setting `UV_THREADPOOL_SIZE=6` gives six threads, so all six run in parallel (if you have enough CPU cores).
- If we had used `pbkdf2Sync` instead, each hash would run on the main thread one after another, blocking everything.

---

## Real-World Example

A login endpoint hashes passwords with `bcrypt` or `scrypt`. Under heavy login traffic, the 4-thread pool can become a bottleneck, and file reads (which share the same pool) slow down too. Teams fix this by tuning `UV_THREADPOOL_SIZE`, scaling out processes, or rate-limiting login attempts.

---

## Interview Tip

- Never answer just "yes" or "no". Say **"JavaScript execution is single-threaded; the runtime is multi-threaded."**
- Mention the **thread pool**, **worker threads**, and **cluster/child processes**.
- Don't claim that HTTP requests use the thread pool — network I/O uses the OS's async mechanisms.
