# Question 2: What is the difference between `process.nextTick()`, `setImmediate()`, and `setTimeout(fn, 0)`?

**Difficulty:** Intermediate

---

## Answer

All three schedule a callback to run "later", but **later** means very different things:

| API | Queue | When it runs |
| --- | --- | --- |
| `process.nextTick(fn)` | **nextTick queue** (microtask-like, Node-specific) | Right after the current operation finishes, **before** Promise callbacks and **before** the event loop continues |
| `setImmediate(fn)` | **check phase** (macrotask) | In the check phase of the **current or next** loop iteration — right after the poll (I/O) phase |
| `setTimeout(fn, 0)` | **timers phase** (macrotask) | After **at least 1 ms** (0 is converted to 1), in the timers phase of a later iteration |

The names are confusing: **`nextTick` runs more "immediately" than `setImmediate`**. The Node.js docs admit the names would ideally be swapped, but they can't be changed for backward compatibility.

### `setTimeout(0)` vs `setImmediate` ordering

- **In the main module:** the order is **non-deterministic**. It depends on whether 1 ms has passed by the time the loop enters the timers phase (process performance).
- **Inside an I/O callback:** `setImmediate` **always** runs first, because the check phase comes right after the poll phase.

### When to use each

| Use case | Choose |
| --- | --- |
| Emit an event **after** the constructor returns, so the caller can attach listeners | `process.nextTick` |
| Make a callback API **always asynchronous** (avoid "Zalgo") | `process.nextTick` or `queueMicrotask` |
| **Yield to the event loop** between chunks of CPU work so I/O can run | `setImmediate` |
| Run something after a delay | `setTimeout` |
| Standard, cross-platform microtask | `queueMicrotask` (prefer over `nextTick` in new code that doesn't need Node-specific priority) |

**Danger:** recursive `process.nextTick` **starves I/O** — the event loop never reaches the poll phase. Recursive `setImmediate` does **not** starve I/O, because each iteration goes through the poll phase.

---

## How it works

```mermaid
flowchart LR
    Cur["Current callback<br/>finishes"] --> NT["process.nextTick<br/>queue"]
    NT --> PR["Promise<br/>microtasks"]
    PR --> Rest["...rest of current phase"]
    Rest --> Poll["poll phase<br/>(I/O)"]
    Poll --> Check["check phase:<br/>setImmediate"]
    Check --> Close["close callbacks"]
    Close --> Timers["timers phase:<br/>setTimeout 0<br/>(next iteration)"]
    Timers --> Poll
```

**How to read it:** starting from inside an I/O callback, `nextTick` runs first, then Promises, then the loop continues to the check phase (`setImmediate`), and only in the next iteration does it reach timers (`setTimeout`).

---

## Code Example

### 1. Ordering inside an I/O callback (deterministic)

```javascript
import { readFile } from 'node:fs';

readFile(new URL(import.meta.url), () => {
  setTimeout(() => console.log('3. setTimeout 0'), 0);
  setImmediate(() => console.log('2. setImmediate'));
  process.nextTick(() => console.log('1. nextTick'));
});
// 1. nextTick
// 2. setImmediate
// 3. setTimeout 0
```

### 2. Correct use of `nextTick`: emit after construction

```javascript
import { EventEmitter } from 'node:events';

class DatabaseClient extends EventEmitter {
  constructor(config) {
    super();
    if (!config.url) {
      // Emitting synchronously here would fire before the caller attaches .on('error')
      process.nextTick(() => this.emit('error', new Error('Database URL is required')));
      return;
    }
    process.nextTick(() => this.emit('ready'));
  }
}

const client = new DatabaseClient({});
client.on('error', (error) => console.error('Handled:', error.message)); // works
```

### 3. Correct use of `setImmediate`: yield during CPU work

```javascript
function processInChunks(items, handleItem, chunkSize = 1_000) {
  return new Promise((resolve, reject) => {
    let index = 0;

    function nextChunk() {
      try {
        const end = Math.min(index + chunkSize, items.length);
        for (; index < end; index++) handleItem(items[index]);

        if (index < items.length) setImmediate(nextChunk); // let I/O run, then continue
        else resolve();
      } catch (error) {
        reject(error);
      }
    }

    nextChunk();
  });
}

// Usage inside a request handler: the server stays responsive
await processInChunks(hugeArrayOfRecords, (record) => normalize(record));
```

### 4. The starvation trap

```javascript
// ❌ The server will never handle another request
function badLoop() {
  process.nextTick(badLoop);
}

// ✅ The loop still processes I/O between iterations
function okLoop() {
  setImmediate(okLoop);
}
```

## Code Explanation

- **Example 1:** we're in the poll phase; `nextTick` runs right after the callback, the loop then reaches the check phase (`setImmediate`), and the timer runs in the next iteration.
- **Example 2:** if `emit('error')` ran synchronously in the constructor, there would be no listener yet → the error would be **thrown** and crash the process. Deferring with `nextTick` lets the caller attach listeners first. Node core uses this pattern often (e.g., `net.Socket`).
- **Example 3:** each chunk processes 1,000 items, then schedules the next chunk with `setImmediate`. Between chunks the event loop goes through the poll phase, so incoming requests are handled. Using `nextTick` or `Promise.then` here would block I/O until all chunks finished.
- **Example 4:** `badLoop` keeps the nextTick queue permanently non-empty, so the event loop never advances.

---

## Real-World Example

Streams and sockets inside Node.js core use `process.nextTick` to emit events like `'error'` and `'close'` asynchronously. Application code more commonly uses `setImmediate` for **cooperative multitasking** — for example, a report generator that processes 500,000 rows in chunks so API latency stays stable.

---

## Interview Tip

- Clearly state: **`nextTick` = before the loop continues; `setImmediate` = check phase; `setTimeout 0` = timers phase, ≥1 ms.**
- Mention the **non-deterministic `setTimeout` vs `setImmediate` order in the main module** and the **deterministic order inside I/O callbacks**.
- Know a **legitimate use case** for each, plus the **starvation risk** of `nextTick`.
