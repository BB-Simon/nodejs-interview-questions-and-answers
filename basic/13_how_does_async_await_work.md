# Question 13: How does async/await work?

**Difficulty:** Basic

---

## Answer

`async/await` is **syntax built on top of Promises** that lets you write asynchronous code that reads like synchronous code.

- An **`async` function always returns a Promise.**
  - If it returns a value, the Promise is fulfilled with that value.
  - If it throws, the Promise is rejected with the error.
- **`await`** pauses the execution of the **current async function** until the awaited Promise settles:
  - If fulfilled, `await` evaluates to the value.
  - If rejected, `await` **throws** the error, so you can use `try/catch`.

**Crucially, `await` does not block the thread.** It only suspends that one function. The event loop keeps running other code, and the function resumes later as a **microtask**.

Since Node.js 14.8, **top-level `await`** is allowed in ES modules (outside of any function).

---

## How it works

```mermaid
sequenceDiagram
    participant Caller
    participant Fn as async getOrder()
    participant DB as Database (I/O)
    participant EL as Event Loop

    Caller->>Fn: call getOrder(42)
    Fn->>DB: start query, get pending Promise
    Fn-->>Caller: hits await -> returns pending Promise immediately
    Caller->>Caller: continues running other code
    Note over EL: Loop serves other requests
    DB-->>EL: query result ready -> Promise fulfilled
    EL->>Fn: resume after await (microtask)
    Fn-->>Caller: returned Promise fulfills with order
```

### Step by step

1. `getOrder(42)` starts running **synchronously** until the first `await`.
2. At `await`, the function is **suspended**, its local state saved, and a pending Promise is returned to the caller.
3. The caller continues; the event loop handles other work.
4. When the awaited Promise settles, a **microtask** is queued to resume the function.
5. The function continues from where it left off, with all local variables intact.

---

## Code Example

### Basic usage with error handling

```javascript
import { readFile } from 'node:fs/promises';

async function loadConfig(path) {
  try {
    const raw = await readFile(path, 'utf8');
    return JSON.parse(raw);
  } catch (error) {
    if (error.code === 'ENOENT') {
      console.warn(`${path} not found, using defaults`);
      return { port: 3000, logLevel: 'info' };
    }
    throw error; // unknown problem: let the caller decide
  }
}

const config = await loadConfig('./config.json'); // top-level await (ESM)
console.log(config);
```

### Execution order proof

```javascript
async function task() {
  console.log('2: inside task, before await');
  await null; // even awaiting a non-Promise yields to the microtask queue
  console.log('4: inside task, after await');
}

console.log('1: before calling task');
task();
console.log('3: after calling task (task is suspended)');
```

Output:

```text
1: before calling task
2: inside task, before await
3: after calling task (task is suspended)
4: inside task, after await
```

### Sequential vs parallel

```javascript
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const getPrice = async (sku) => { await sleep(300); return { sku, price: 10 }; };

// Sequential: ~900 ms
console.time('sequential');
const a = await getPrice('A');
const b = await getPrice('B');
const c = await getPrice('C');
console.timeEnd('sequential');

// Parallel: ~300 ms
console.time('parallel');
const prices = await Promise.all(['A', 'B', 'C'].map(getPrice));
console.timeEnd('parallel');
```

### Common mistake: `await` inside `forEach`

```javascript
const userIds = [1, 2, 3];

// WRONG: forEach ignores the returned Promises; "done" prints first
userIds.forEach(async (id) => { await sendEmail(id); });
console.log('done?');

// RIGHT (sequential)
for (const id of userIds) {
  await sendEmail(id);
}

// RIGHT (parallel)
await Promise.all(userIds.map((id) => sendEmail(id)));
```

## Code Explanation

- In `loadConfig`, `await readFile` either gives us the text or throws. `try/catch` handles both a missing file (`ENOENT`) and invalid JSON. Unknown errors are re-thrown so they are not silently swallowed.
- The execution-order example shows that code before the first `await` runs synchronously, and the rest runs later as a microtask, **after** the caller's synchronous code.
- Sequential `await`s add up the delays; `Promise.all` runs them at the same time.
- `forEach` does not wait for async callbacks. Use `for...of` for sequential work, or `Promise.all` + `map` for parallel work.

---

## Real-World Example

```javascript
// Express 5 route: rejected promises are forwarded to the error handler automatically
app.get('/orders/:id', async (req, res) => {
  const order = await orderService.findById(req.params.id);
  if (!order) return res.status(404).json({ error: 'Order not found' });
  res.json(order);
});
```

In **Express 4**, a rejection inside an async handler is not caught automatically; you must use `try/catch` and call `next(error)`, or use a wrapper.

---

## Interview Tip

- Say: **"async/await is syntactic sugar over Promises; `await` suspends the function, not the thread."**
- Show you know **sequential vs parallel** awaiting and the **`forEach` pitfall** — both are very common interview questions.
- Mention that a function missing `await` on a Promise can lead to **unhandled rejections** and responses sent before data is ready.
