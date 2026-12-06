# Question 9: Compare worker threads, child processes, and the cluster module. When would you choose each?

**Difficulty:** Intermediate

---

## Answer

All three give you **parallelism** beyond the single JavaScript thread, but they solve different problems.

| Aspect | Worker threads | Child processes | Cluster |
| --- | --- | --- | --- |
| **Unit** | Thread **inside** the same process | Separate **OS process** | Multiple **Node.js processes** sharing a port |
| **Runs** | JavaScript only | **Any program** (ffmpeg, Python, git) or Node scripts | Your Node.js server code |
| **Memory** | Separate V8 heap per worker; can **share** memory via `SharedArrayBuffer` | Fully separate; no shared memory | Fully separate; no shared memory |
| **Communication** | `postMessage` (structured clone), transferables, `SharedArrayBuffer` + `Atomics` | stdin/stdout pipes; IPC with `fork` | IPC messages between primary and workers |
| **Startup cost** | Low-medium (~ms, few MB) | Higher (new process, ~30+ MB for Node) | Higher (one full process per worker) |
| **Isolation** | Medium — a native crash or `process.exit` can affect the whole process | **Strong** — crash stays in the child | Strong — one worker crash doesn't kill others |
| **Primary purpose** | Offload **CPU-heavy JS** from the event loop | Run **external programs** or isolate risky work | Scale an **HTTP server** across CPU cores |
| **Typical tools** | piscina, workerpool | `spawn`, `execFile`, `fork` | `node:cluster`, PM2 cluster mode |

### Decision guide

- **"My API endpoint does heavy computation in JavaScript."** → **Worker threads** (with a pool).
- **"I need to run ffmpeg / ImageMagick / a Python script."** → **Child process** (`spawn`/`execFile`).
- **"I need to isolate untrusted or crash-prone code."** → **Child process** (separate memory and OS-level limits).
- **"My server uses only one core on a multi-core VM."** → **Cluster** (or PM2), or **more containers** in Kubernetes.
- **"My API is slow because it waits on the database."** → **None of these.** That's I/O; fix queries, add caching, tune connection pools.

---

## How it works

```mermaid
flowchart TB
    subgraph WT["Worker threads: ONE process"]
        direction LR
        M1["Main thread<br/>event loop"] <-->|"postMessage /<br/>SharedArrayBuffer"| T1["Worker thread<br/>own isolate"]
        M1 <--> T2["Worker thread<br/>own isolate"]
    end
    subgraph CP["Child process: TWO processes"]
        direction LR
        P1["Node parent"] <-->|"stdio pipes /<br/>IPC (fork)"| P2["Child: ffmpeg,<br/>python, or node"]
    end
    subgraph CL["Cluster: N processes, one port"]
        direction LR
        PR["Primary<br/>owns :3000"] --> CW1["Worker process 1<br/>HTTP server"]
        PR --> CW2["Worker process 2<br/>HTTP server"]
    end
```

### How to read this diagram

- **Worker threads** live inside one process; they're the lightest option and the only one that can share memory directly.
- **Child processes** are completely separate programs connected by pipes; they can be written in any language.
- **Cluster** is a special use of child processes (`fork`) where the primary shares a listening socket so each process serves HTTP traffic.

---

## Code Example

The same CPU-bound task (hashing a large dataset) with each approach:

```javascript
// hash-task.js — shared logic
import { createHash } from 'node:crypto';

export function hashMany(count) {
  let last = '';
  for (let i = 0; i < count; i++) {
    last = createHash('sha256').update(`item-${i}-${last}`).digest('hex');
  }
  return last;
}
```

**1. Worker thread**

```javascript
// worker-thread-runner.js
import { Worker } from 'node:worker_threads';

export function hashInThread(count) {
  const code = `
    const { parentPort, workerData } = require('node:worker_threads');
    const { createHash } = require('node:crypto');
    let last = '';
    for (let i = 0; i < workerData; i++) last = createHash('sha256').update('item-' + i + '-' + last).digest('hex');
    parentPort.postMessage(last);
  `;
  return new Promise((resolve, reject) => {
    const worker = new Worker(code, { eval: true, workerData: count });
    worker.once('message', resolve);
    worker.once('error', reject);
  });
}
```

**2. Child process (fork)**

```javascript
// hash-child.js
import { hashMany } from './hash-task.js';
process.once('message', (count) => {
  process.send(hashMany(count));
  process.disconnect(); // close IPC so the child can exit
});

// child-runner.js
import { fork } from 'node:child_process';
export function hashInChild(count) {
  return new Promise((resolve, reject) => {
    const child = fork(new URL('./hash-child.js', import.meta.url));
    child.once('message', resolve);
    child.once('error', reject);
    child.send(count);
  });
}
```

**3. Cluster** — not used for a single task; it scales a whole server:

```javascript
// Each cluster worker runs the full HTTP server; the task runs per request.
import cluster from 'node:cluster';
import http from 'node:http';
import os from 'node:os';
import { hashMany } from './hash-task.js';

if (cluster.isPrimary) {
  for (let i = 0; i < os.availableParallelism(); i++) cluster.fork();
} else {
  http.createServer((req, res) => res.end(hashMany(50_000))).listen(3000);
}
```

## Code Explanation

- **Worker thread:** uses `eval: true` to run inline code (convenient for demos; in real code, point to a file). Starts quickly and returns the result through `postMessage`.
- **Child process:** `fork` starts a whole new Node.js process with an IPC channel. After sending the result, `process.disconnect()` closes the channel so the child exits. Higher startup cost, but a crash or memory leak in the child cannot affect the parent.
- **Cluster:** each request still runs `hashMany` on the worker process's main thread, so a single heavy request still blocks **that** worker. Cluster increases **total throughput** across cores, but it does **not** make an individual CPU-heavy request non-blocking. That's why cluster and worker threads are often combined.

---

## Real-World Example

A document-processing SaaS used all three:

- **Cluster/PM2** (later replaced by Kubernetes replicas) to scale the HTTP API across cores.
- **Worker threads (piscina)** to parse large uploaded spreadsheets without blocking the API.
- **Child processes** to run **LibreOffice** in headless mode to convert DOCX → PDF, isolated so its occasional crashes didn't affect Node.

---

## Interview Tip

- Lead with the **unit of execution** (thread vs process vs process group sharing a port).
- Mention **memory sharing** (only worker threads), **isolation** (processes), and **the purpose** of each.
- Point out that **cluster doesn't solve a blocking request** — it only adds more event loops. This distinction impresses interviewers.
