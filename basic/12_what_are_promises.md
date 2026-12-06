# Question 12: What are Promises, and what are their states?

**Difficulty:** Basic

---

## Answer

A **Promise** is a JavaScript object that represents the **eventual result of an asynchronous operation**. Instead of passing a callback into a function, the function **returns a Promise**, and you attach handlers to it.

A Promise is always in one of three states:

| State | Meaning |
| --- | --- |
| **pending** | The operation has not finished yet |
| **fulfilled** | The operation succeeded and the Promise has a **value** |
| **rejected** | The operation failed and the Promise has a **reason** (usually an `Error`) |

Once a Promise is fulfilled or rejected, it is **settled** and can **never change state again**.

### Main methods

- `.then(onFulfilled)` — runs when fulfilled, returns a **new** Promise (enables chaining).
- `.catch(onRejected)` — runs when rejected.
- `.finally(onFinally)` — runs either way (good for cleanup).

### Static helpers

| Method | Behavior |
| --- | --- |
| `Promise.all([...])` | Waits for **all**; rejects as soon as **one** rejects |
| `Promise.allSettled([...])` | Waits for all; never rejects; gives the status of each |
| `Promise.race([...])` | Settles with the **first** settled Promise (fulfilled or rejected) |
| `Promise.any([...])` | Fulfills with the **first fulfilled**; rejects only if all reject (`AggregateError`) |
| `Promise.withResolvers()` | Returns `{ promise, resolve, reject }` (Node 22+) |

Promises are a **JavaScript language feature** (part of ECMAScript), not a Node.js-specific feature.

---

## How it works

```mermaid
stateDiagram-v2
    [*] --> Pending: new Promise / async call
    Pending --> Fulfilled: resolve(value)
    Pending --> Rejected: reject(error) or throw
    Fulfilled --> [*]: .then handlers run as microtasks
    Rejected --> [*]: .catch handlers run as microtasks
```

1. Creating a Promise runs the **executor function immediately and synchronously**.
2. The executor starts async work and later calls `resolve` or `reject`.
3. Handlers attached with `.then/.catch` **always run asynchronously**, as **microtasks**, even if the Promise is already settled.
4. Each `.then` returns a new Promise. Returning a value fulfills the new Promise; throwing rejects it; returning a Promise makes it follow that Promise.

---

## Code Example

### Creating a Promise around a callback/timer API

```javascript
function delay(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

function fetchUserFromDb(id) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (id <= 0) {
        reject(new Error('Invalid user id'));
        return;
      }
      resolve({ id, name: 'Ava' });
    }, 100);
  });
}
```

### Chaining and error handling

```javascript
fetchUserFromDb(1)
  .then((user) => {
    console.log('User:', user.name);
    return delay(50).then(() => user.id); // returning a Promise -> chain waits
  })
  .then((userId) => {
    console.log('Next step with id', userId);
    throw new Error('Something failed in step 2'); // becomes a rejection
  })
  .catch((error) => {
    console.error('Caught:', error.message);
  })
  .finally(() => {
    console.log('Cleanup: close connections, stop timers, etc.');
  });
```

Output:

```text
User: Ava
Next step with id 1
Caught: Something failed in step 2
Cleanup: close connections, stop timers, etc.
```

### Comparing `all` and `allSettled`

```javascript
const results = await Promise.allSettled([
  fetchUserFromDb(1),
  fetchUserFromDb(-1),
]);

for (const result of results) {
  if (result.status === 'fulfilled') console.log('OK:', result.value.name);
  else console.log('Failed:', result.reason.message);
}
// OK: Ava
// Failed: Invalid user id
```

### Timeouts with `Promise.race`

```javascript
function withTimeout(promise, ms) {
  let timer;
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error(`Timed out after ${ms} ms`)), ms);
  });
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer));
}

await withTimeout(fetchUserFromDb(1), 500); // resolves
```

## Code Explanation

- `new Promise((resolve, reject) => ...)` — the **executor** runs immediately. We call `resolve` or `reject` when the async work finishes. Always reject with an **`Error` object** to get a stack trace.
- Returning a Promise from `.then` (`delay(50).then(...)`) makes the next `.then` wait for it — this is how chains stay flat.
- Throwing inside `.then` turns into a rejection that skips to the nearest `.catch`.
- `.finally` runs regardless of outcome and passes the original result/error through.
- `allSettled` is useful when partial success is acceptable (e.g., sending notifications to many users).
- In `withTimeout`, `clearTimeout` in `.finally` prevents a leftover timer from keeping the process alive. Note: `race` does not **cancel** the original operation; for real cancellation use `AbortController`.

---

## Real-World Example

All modern database drivers (`pg`, `mongodb`, `mysql2/promise`, Prisma), HTTP clients (`fetch`, `axios`), and Redis clients return Promises. An API route typically chains or awaits several Promises: validate input → query DB → call payment API → return JSON.

---

## Interview Tip

- Know the **three states** and that settled Promises are **immutable**.
- Know that **`.then` callbacks are microtasks** and always run asynchronously.
- Know the difference between **`all`, `allSettled`, `race`, and `any`** — this is asked very often.
- Common mistake: creating a Promise and **forgetting to return it** in a `.then` chain, which breaks the chain and loses errors.
- Unhandled rejections **crash the process by default since Node.js 15**.
