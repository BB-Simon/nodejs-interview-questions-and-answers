# Question 14: How do you handle errors in Node.js?

**Difficulty:** Basic

---

## Answer

Error handling depends on **how** the code runs. Node.js has four main error-handling patterns:

| Code style | How to handle errors |
| --- | --- |
| **Synchronous code** | `try/catch` |
| **Callbacks** | Check the first `error` argument (error-first callbacks) |
| **Promises** | `.catch()` |
| **async/await** | `try/catch` around `await` |
| **EventEmitters / streams** | Listen to the `'error'` event |

Plus **process-level safety nets**:

- `process.on('uncaughtException', ...)` — a synchronous error nobody caught.
- `process.on('unhandledRejection', ...)` — a rejected Promise with no handler.

These should only be used to **log and shut down gracefully**, not to keep running as if nothing happened, because the application may be in an unknown state.

### Types of errors

1. **Operational errors** — expected problems at runtime: invalid input, file not found, database timeout, network failure. **Handle them** (retry, return 400/404/503, use defaults).
2. **Programmer errors** — bugs: reading a property of `undefined`, calling a function with wrong arguments. **Fix the code.** The safest runtime reaction is to crash and restart.

---

## How it works

- A `throw` unwinds the **call stack** until it finds a `try/catch`. If none, it becomes an **uncaught exception**, and Node.js exits with code 1.
- An async callback runs on a **new call stack** later, so a `try/catch` around the original call **cannot catch** errors thrown inside the callback.
- A rejected Promise without a handler triggers `unhandledRejection`. **Since Node.js 15, the default behavior is to crash the process.**

---

## Code Example

### 1. Sync, callback, promise, async/await

```javascript
import fs from 'node:fs';
import { readFile } from 'node:fs/promises';

// Sync
try {
  JSON.parse('{ invalid json');
} catch (error) {
  console.error('Sync error:', error.message);
}

// Callback
fs.readFile('./missing.txt', 'utf8', (error, data) => {
  if (error) {
    console.error('Callback error:', error.code); // ENOENT
    return;
  }
  console.log(data);
});

// Promise
readFile('./missing.txt', 'utf8')
  .then((data) => console.log(data))
  .catch((error) => console.error('Promise error:', error.code));

// async/await
async function readSafely(path) {
  try {
    return await readFile(path, 'utf8');
  } catch (error) {
    console.error('Await error:', error.code);
    return null;
  }
}
await readSafely('./missing.txt');
```

### 2. Why try/catch does not catch async callback errors

```javascript
try {
  setTimeout(() => {
    throw new Error('Thrown later'); // NOT caught below -> crashes the process
  }, 0);
} catch (error) {
  console.log('This never runs');
}
```

### 3. EventEmitter / stream errors

```javascript
import { createReadStream } from 'node:fs';

const stream = createReadStream('./missing.csv');
stream.on('error', (error) => {
  console.error('Stream error:', error.message); // without this listener, the process crashes
});
```

### 4. Process-level safety net

```javascript
process.on('unhandledRejection', (reason) => {
  console.error('Unhandled rejection:', reason);
  process.exitCode = 1;
  // trigger graceful shutdown here (close server, DB) then exit
});

process.on('uncaughtException', (error) => {
  console.error('Uncaught exception:', error);
  process.exit(1); // state is unknown; let the process manager restart us
});
```

## Code Explanation

- **Sync:** `JSON.parse` throws immediately, and `try/catch` catches it.
- **Callback:** errors arrive as the first argument. `error.code` (`ENOENT`, `EACCES`, `ECONNREFUSED`) is the reliable way to identify system errors; don't parse messages.
- **Promise and async/await** are two syntaxes for the same thing. `return await` inside `try` is needed so the rejection happens **inside** the `try` block.
- **Example 2** shows the most important rule: the callback runs on a later call stack, after the `try` block has already exited.
- **Streams/emitters** report errors via an `'error'` event; an emitter with no `'error'` listener throws, crashing the process.
- **Process handlers** are the last line of defense: log the error, then exit so a supervisor (Docker, Kubernetes, PM2, systemd) restarts a clean process.

---

## Real-World Example

In an API:

- Validation errors → **400 Bad Request** with details.
- Resource not found → **404**.
- Database down → **503**, logged with high severity, alert triggered.
- Unexpected bug → **500** with a generic message (never leak stack traces to clients), full details logged with a request ID.

All of these are usually funneled through **one centralized error-handling middleware** (see the Express error-handling question).

---

## Interview Tip

- Explain **operational vs programmer errors** — this is a classic Node.js interview topic.
- Explain **why** `try/catch` doesn't catch errors in async callbacks.
- Don't suggest keeping the process alive after `uncaughtException`. The expected answer is **log, clean up, exit, and let a process manager restart**.
- Always throw/reject with **`Error` objects**, not strings — strings have no stack trace.
