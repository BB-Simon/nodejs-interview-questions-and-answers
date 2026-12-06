# Question 17: How do you handle errors in asynchronous code, and what happens with unhandled promise rejections?

**Difficulty:** Intermediate

---

## Answer

Async error handling is where most production bugs hide. The core challenge: **an error in async code surfaces later, on a different call stack**, so it must travel through a **callback argument**, a **rejected Promise**, or an **`'error'` event**.

### Rules for robust async error handling

1. **Always `await` or `return` Promises.** A Promise that isn't awaited or returned is a "floating promise" — its rejection escapes your `try/catch`.
2. **Use `try/catch` around `await`**, or `.catch()` on Promise chains.
3. **Use `return await` inside `try` blocks** so rejections are caught there.
4. **Choose the right combinator:** `Promise.all` fails fast; `Promise.allSettled` collects every outcome.
5. **Listen for `'error'` on every EventEmitter/stream**, or use `pipeline`/`events.once` which convert errors into rejections.
6. **Clean up in `finally`** (release DB clients, clear timers, close files).
7. **Add timeouts** to external calls (`AbortSignal.timeout`).

### Unhandled rejections

A rejection is "unhandled" if no handler is attached by the time the microtask queue is drained. Node.js behavior by version:

| Node.js version | Default behavior (`--unhandled-rejections` mode) |
| --- | --- |
| ≤ 14 | Prints a warning (`UnhandledPromiseRejectionWarning`), process continues |
| **15+** | **`throw` mode — the process crashes** with exit code 1 (like an uncaught exception) |

Other modes: `strict`, `warn`, `none`, `warn-with-error-code`.

### Process-level handlers

```javascript
process.on('unhandledRejection', (reason, promise) => { /* log, then shut down gracefully */ });
process.on('uncaughtException', (error, origin) => { /* log, then exit */ });
```

Use them to **log and exit gracefully**, not to continue running. After an unexpected error, the app may be in an inconsistent state (half-completed operations, leaked resources).

---

## How it works

```mermaid
flowchart TD
    A["async operation fails"] --> B{"How is it consumed?"}
    B -->|"await inside try"| C["catch block runs"]
    B -->|".catch() attached"| C
    B -->|"floating promise:<br/>no await, no catch"| D["Rejection is unhandled<br/>after microtasks drain"]
    D --> E["'unhandledRejection' event"]
    E --> F{"Listener registered?"}
    F -->|no, Node 15+| G["Process crashes (exit code 1)"]
    F -->|yes| H["Log, start graceful shutdown,<br/>exit with code 1"]
```

---

## Code Example

### 1. Floating promises and the `return await` subtlety

```javascript
// ❌ Floating promise: the rejection is not caught by this try/catch
async function saveAuditLogBad(entry) {
  try {
    auditRepository.insert(entry); // missing await!
  } catch (error) {
    console.error('never runs');
  }
}

// ❌ "return promise" inside try: rejection happens after the function has left the try
async function getUserBad(id) {
  try {
    return userRepository.findById(id);
  } catch (error) {
    return null; // never runs for async rejections
  }
}

// ✅ return await keeps the rejection inside the try block
async function getUser(id) {
  try {
    return await userRepository.findById(id);
  } catch (error) {
    if (error.code === 'NOT_FOUND') return null;
    throw error;
  }
}
```

### 2. Intentional fire-and-forget, done safely

```javascript
function trackEvent(name, data) {
  analyticsClient
    .send({ name, data })
    .catch((error) => logger.warn({ err: error }, 'Analytics failed (ignored)'));
}
```

### 3. Partial failures with `allSettled`

```javascript
async function notifyUsers(userIds, message) {
  const results = await Promise.allSettled(userIds.map((id) => pushService.send(id, message)));

  const failed = results
    .map((result, i) => ({ result, userId: userIds[i] }))
    .filter(({ result }) => result.status === 'rejected');

  if (failed.length) {
    logger.warn({ failed: failed.map((f) => f.userId) }, `${failed.length} notifications failed`);
  }
  return { sent: userIds.length - failed.length, failed: failed.length };
}
```

### 4. Resource cleanup with `finally`

```javascript
async function transferStock(pool, fromId, toId, qty) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    await client.query('UPDATE stock SET qty = qty - $1 WHERE id = $2', [qty, fromId]);
    await client.query('UPDATE stock SET qty = qty + $1 WHERE id = $2', [qty, toId]);
    await client.query('COMMIT');
  } catch (error) {
    await client.query('ROLLBACK');
    throw error;
  } finally {
    client.release(); // always return the connection to the pool
  }
}
```

### 5. Timeouts for external calls

```javascript
async function fetchExchangeRates() {
  try {
    const response = await fetch('https://rates.example.com/latest', { signal: AbortSignal.timeout(3_000) });
    if (!response.ok) throw new Error(`Rates API responded ${response.status}`);
    return await response.json();
  } catch (error) {
    if (error.name === 'TimeoutError') throw new Error('Rates API timed out', { cause: error });
    throw error;
  }
}
```

### 6. Process-level safety net with graceful exit

```javascript
function crash(reason, error) {
  logger.fatal({ err: error }, reason);
  // stop accepting traffic, give in-flight requests a moment, then exit
  server.close(() => process.exit(1));
  setTimeout(() => process.exit(1), 5_000).unref();
}

process.on('unhandledRejection', (reason) => crash('Unhandled rejection', reason));
process.on('uncaughtException', (error) => crash('Uncaught exception', error));
```

## Code Explanation

- **Example 1:** without `await`, `insert` returns a pending Promise and the function exits the `try` immediately. Later, the rejection has no handler → crash in Node 15+. In `getUserBad`, `return promise` hands the Promise to the caller; the rejection happens outside the `try`. `return await` waits **inside** the `try`.
- **Example 2:** when you deliberately don't wait (analytics, metrics), **always attach `.catch`**.
- **Example 3:** `allSettled` never rejects; each result has `status` and `value`/`reason`. We report failures without failing the whole operation.
- **Example 4:** `finally` releases the DB connection on both success and failure — without it, every error would **leak a pooled connection**, eventually exhausting the pool.
- **Example 5:** `AbortSignal.timeout` aborts the request and rejects with a `TimeoutError`. We wrap it with a clear message and keep the `cause`.
- **Example 6:** on unexpected errors, log at fatal level, stop the server gracefully, and force exit after 5 seconds. A process manager or Kubernetes restarts a clean instance.

**Tooling tip:** the ESLint rules `@typescript-eslint/no-floating-promises` and `no-misused-promises` catch missing `await`s automatically.

---

## Real-World Example

After upgrading from Node 14 to Node 16, a service started crashing randomly. Logs showed `UnhandledPromiseRejection` from a `cache.set(...)` call that wasn't awaited and occasionally failed when Redis was slow. In Node 14, this had only printed warnings for months. The fix: `await` the call inside a `try/catch` (treating cache failures as non-fatal), plus enabling `no-floating-promises` in ESLint.

---

## Interview Tip

- Explain **floating promises** and **`return await` in `try`** — two very common real bugs.
- Know the **Node 15 change**: unhandled rejections crash the process.
- Say that **process-level handlers are for logging and graceful shutdown**, not for recovery.
- Mention **`finally` for cleanup** and **timeouts** for external calls.
