# Question 6: How do worker threads communicate? Explain `MessageChannel`, structured cloning, transferables, and how to build a worker pool.

**Difficulty:** Advanced

---

## Answer

Worker threads run in **separate V8 isolates**, so they cannot access each other's JavaScript objects. They communicate through **message passing** (and optionally **shared memory**).

### Communication primitives

| Primitive | Description |
| --- | --- |
| `parentPort` / `worker.postMessage()` | Default channel between a worker and the thread that created it |
| `workerData` | Initial data cloned into the worker at startup |
| **`MessageChannel`** | Creates a pair of connected `MessagePort`s (`port1`, `port2`); ports can be **transferred** to other workers for direct worker-to-worker communication |
| **`BroadcastChannel`** | One-to-many messaging between all threads subscribed to the same name |
| `SharedArrayBuffer` + `Atomics` | Shared memory with synchronization (covered separately) |
| `receiveMessageOnPort(port)` | Synchronously read a message (rare, for sync bridges) |

### How data is passed

1. **Structured clone (default):** the value is **deep-copied** (serialized in the sender, deserialized in the receiver). Supports objects, arrays, `Map`, `Set`, `Date`, `RegExp`, typed arrays, `Error` objects, circular references. **Not** supported: functions, class instances' prototypes (they arrive as plain objects), symbols-keyed properties, DOM-like objects. Cost is **proportional to data size** — cloning 100 MB takes real CPU time on **both** threads.
2. **Transfer (zero-copy move):** `postMessage(value, [arrayBuffer])` moves ownership of an `ArrayBuffer` (or a `MessagePort`) to the receiver. The sender's buffer becomes **detached** (byteLength 0). Near-constant cost regardless of size.
3. **Sharing:** `SharedArrayBuffer` is visible to both threads simultaneously; requires synchronization.

### Designing worker usage in production

- **Reuse workers** — startup costs tens of ms and several MB per worker.
- **Bound the queue** — unbounded task queues hide overload and grow memory.
- **Timeouts and cancellation** — terminate stuck workers and replace them.
- **Crash recovery** — replace workers that exit unexpectedly; reject their in-flight tasks.
- **Size the pool** to available cores (`os.availableParallelism() - 1` leaves a core for the main thread).
- Use a mature library (**piscina**) unless you have special requirements.

---

## How it works

```mermaid
sequenceDiagram
    participant M as Main thread
    participant P as Pool queue
    participant W1 as Worker 1
    participant W2 as Worker 2

    M->>P: run(task A)
    P->>W1: postMessage(A) [structured clone]
    M->>P: run(task B with 50MB ArrayBuffer)
    P->>W2: postMessage(B, [buffer]) [transfer: zero copy]
    M->>P: run(task C)
    Note over P: no idle worker -> C waits in queue
    W1-->>P: result A
    P-->>M: resolve promise A
    P->>W1: postMessage(C)
    W2-->>P: result B (buffer transferred back)
    P-->>M: resolve promise B
```

---

## Code Example

### 1. Direct worker-to-worker communication with `MessageChannel`

```javascript
// channel-demo.mjs
import { Worker, MessageChannel, isMainThread, parentPort } from 'node:worker_threads';

if (isMainThread) {
  const producer = new Worker(new URL(import.meta.url), { argv: ['producer'] });
  const consumer = new Worker(new URL(import.meta.url), { argv: ['consumer'] });

  const { port1, port2 } = new MessageChannel();
  // Transfer each end of the channel to a different worker
  producer.postMessage({ port: port1 }, [port1]);
  consumer.postMessage({ port: port2 }, [port2]);
} else {
  const role = process.argv[2];
  parentPort.once('message', ({ port }) => {
    if (role === 'producer') {
      for (let i = 1; i <= 3; i++) port.postMessage({ seq: i, at: Date.now() });
      port.close();
    } else {
      port.on('message', (msg) => console.log('consumer received', msg));
      port.on('close', () => process.exit(0));
    }
  });
}
```

### 2. A small, production-minded worker pool

```javascript
// worker-pool.js
import { Worker } from 'node:worker_threads';
import { EventEmitter } from 'node:events';
import os from 'node:os';

export class WorkerPool extends EventEmitter {
  #workers = [];
  #idle = [];
  #queue = [];
  #closed = false;

  constructor(filename, { size = Math.max(1, os.availableParallelism() - 1), maxQueue = 1_000, taskTimeoutMs = 30_000 } = {}) {
    super();
    this.filename = filename;
    this.maxQueue = maxQueue;
    this.taskTimeoutMs = taskTimeoutMs;
    for (let i = 0; i < size; i++) this.#spawn();
  }

  #spawn() {
    const worker = new Worker(this.filename);
    worker.currentTask = null;

    worker.on('message', ({ ok, result, error }) => {
      const task = worker.currentTask;
      if (!task) return;
      clearTimeout(task.timer);
      worker.currentTask = null;
      ok ? task.resolve(result) : task.reject(Object.assign(new Error(error.message), error));
      this.#release(worker);
    });

    worker.on('error', (error) => {
      // Uncaught error inside the worker: fail its task; the 'exit' handler replaces the worker
      const task = worker.currentTask;
      if (!task) return;
      clearTimeout(task.timer);
      worker.currentTask = null;
      task.reject(error);
    });
    worker.on('exit', (code) => {
      this.#workers = this.#workers.filter((w) => w !== worker);
      this.#idle = this.#idle.filter((w) => w !== worker);
      if (worker.currentTask) worker.currentTask.reject(new Error(`Worker exited with code ${code}`));
      if (!this.#closed) this.#spawn(); // self-healing
    });

    this.#workers.push(worker);
    this.#release(worker);
  }

  #release(worker) {
    const next = this.#queue.shift();
    if (next) this.#dispatch(worker, next);
    else this.#idle.push(worker);
  }

  #dispatch(worker, task) {
    worker.currentTask = task;
    task.timer = setTimeout(() => {
      task.reject(new Error('Task timed out'));
      worker.currentTask = null;
      worker.terminate(); // 'exit' handler spawns a replacement
    }, this.taskTimeoutMs);
    worker.postMessage(task.payload, task.transferList);
  }

  run(payload, { transferList = [] } = {}) {
    if (this.#closed) return Promise.reject(new Error('Pool is closed'));
    return new Promise((resolve, reject) => {
      const task = { payload, transferList, resolve, reject, timer: null };
      const worker = this.#idle.pop();
      if (worker) return this.#dispatch(worker, task);
      if (this.#queue.length >= this.maxQueue) return reject(Object.assign(new Error('Pool queue full'), { status: 503 }));
      this.#queue.push(task);
    });
  }

  get stats() {
    return { workers: this.#workers.length, idle: this.#idle.length, queued: this.#queue.length };
  }

  async close() {
    this.#closed = true;
    for (const task of this.#queue.splice(0)) task.reject(new Error('Pool closed'));
    await Promise.all(this.#workers.map((w) => w.terminate()));
  }
}
```

```javascript
// image-worker.js
import { parentPort } from 'node:worker_threads';

parentPort.on('message', ({ pixels, width, height }) => {
  try {
    const data = new Uint8ClampedArray(pixels); // view over the transferred buffer
    for (let i = 0; i < data.length; i += 4) {
      const gray = 0.299 * data[i] + 0.587 * data[i + 1] + 0.114 * data[i + 2];
      data[i] = data[i + 1] = data[i + 2] = gray;
    }
    // Transfer the buffer back instead of cloning it
    parentPort.postMessage({ ok: true, result: { pixels, width, height } }, [pixels]);
  } catch (error) {
    parentPort.postMessage({ ok: false, error: { message: error.message, name: error.name } });
  }
});
```

```javascript
// usage
const pool = new WorkerPool(new URL('./image-worker.js', import.meta.url), { maxQueue: 200 });

app.post('/grayscale', async (req, res) => {
  const pixels = await readImagePixels(req); // ArrayBuffer
  const result = await pool.run({ pixels, width: 1920, height: 1080 }, { transferList: [pixels] });
  res.json({ ok: true, bytes: result.pixels.byteLength, pool: pool.stats });
});
```

## Code Explanation

- **MessageChannel demo:** ports are **transferred** (`[port1]` in the transfer list), so the producer and consumer talk directly without routing messages through the main thread.
- **Pool internals:**
  - `#idle` holds free workers; `#queue` holds waiting tasks. `run()` dispatches immediately if a worker is idle, otherwise queues — with a **max queue size** that returns a 503-style error (backpressure for callers).
  - Each task has a **timeout**; on expiry, the worker is terminated and the `'exit'` handler **spawns a replacement** (self-healing). In-flight tasks of crashed workers are rejected.
  - Results come back through a small protocol `{ ok, result, error }`, because thrown errors inside `on('message')` handlers would crash the worker.
  - `close()` rejects queued tasks and terminates workers for graceful shutdown.
- **Transfer both ways:** the image buffer is transferred to the worker and back, so a 8 MB frame (1920×1080×4) is never copied.
- In production, **piscina** offers all of this plus `AbortSignal` support, idle timeouts, and stats — prefer it unless you need custom behavior.

---

## Real-World Example

A PDF analytics service cloned 30–80 MB parsed documents into workers via `postMessage`. Profiling showed **serialization** on the main thread took longer than the analysis itself, and it blocked the event loop. Switching to sending the raw file bytes as a **transferred `ArrayBuffer`** (parsing inside the worker) removed the main-thread cost entirely.

---

## Interview Tip

- Explain **structured clone vs transfer vs shared memory**, including **costs** and **detached buffers**.
- Show you can design a **pool** with **bounded queues, timeouts, crash recovery, and graceful close**.
- Mention **piscina** as the industry-standard choice and when you'd build your own.
