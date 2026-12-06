# Question 10: What are callbacks in Node.js?

**Difficulty:** Basic

---

## Answer

A **callback** is a function passed as an argument to another function, to be called **later** — usually when an operation completes.

Callbacks can be:

- **Synchronous:** called immediately during the function's execution. Example: `array.map(callback)`, `array.forEach(callback)`.
- **Asynchronous:** called later, after some I/O or timer finishes. Example: `fs.readFile(path, callback)`, `setTimeout(callback, 1000)`.

Callbacks were the original way Node.js handled asynchronous operations. Node's core APIs follow the **error-first callback** convention:

```javascript
function callback(error, result) { /* ... */ }
```

- The **first argument is an error** (or `null` if the operation succeeded).
- The **following arguments are the results**.

Today, most code uses **Promises and async/await**, but callbacks are still everywhere: event listeners (`server.on('request', cb)`), stream events, array methods, and older libraries.

---

## How it works

1. You call an async function and pass it a callback.
2. The function starts the operation and returns immediately (usually `undefined`).
3. Node.js stores your callback.
4. When the operation finishes, libuv notifies the event loop.
5. The event loop runs your callback with `(error, result)`.

---

## Code Example

### Error-first callback with a core API

```javascript
import fs from 'node:fs';

fs.readFile('./users.json', 'utf8', (error, data) => {
  if (error) {
    // Always handle the error first
    console.error('Could not read users file:', error.message);
    return;
  }

  try {
    const users = JSON.parse(data);
    console.log(`Loaded ${users.length} users`);
  } catch (parseError) {
    console.error('users.json contains invalid JSON:', parseError.message);
  }
});

console.log('Reading file...'); // prints first
```

### Writing your own callback-based function

```javascript
function findUserById(users, id, callback) {
  // Simulate async lookup (e.g., database) using setImmediate
  setImmediate(() => {
    const user = users.find((u) => u.id === id);
    if (!user) {
      callback(new Error(`User ${id} not found`));
      return;
    }
    callback(null, user);
  });
}

const users = [{ id: 1, name: 'Ava' }, { id: 2, name: 'Liam' }];

findUserById(users, 2, (error, user) => {
  if (error) return console.error(error.message);
  console.log('Found:', user.name); // Found: Liam
});
```

### Converting a callback API to a Promise

```javascript
import { promisify } from 'node:util';

const findUserByIdAsync = promisify(findUserById);

try {
  const user = await findUserByIdAsync(users, 1);
  console.log(user.name); // Ava
} catch (error) {
  console.error(error.message);
}
```

## Code Explanation

- In the first example, `readFile` returns immediately, so `'Reading file...'` prints first. The callback runs later.
- **`if (error) { ...; return; }`** — the `return` is critical. Forgetting it is a classic bug: the code continues and tries to use `data`, which is `undefined`.
- `JSON.parse` is wrapped in `try/catch` because it throws **synchronously**. Errors thrown inside an async callback are **not** caught by a `try/catch` around the original `readFile` call.
- In `findUserById`, we use `setImmediate` so the callback is **always asynchronous**. Mixing sync and async calling of a callback (sometimes immediate, sometimes later) is known as "releasing Zalgo" and causes unpredictable bugs.
- `util.promisify` converts any error-first-callback function into one that returns a Promise, so you can use `await`.

---

## Real-World Example

- Express middleware uses a callback: `next()`. Calling `next(error)` follows the same idea — pass an error to move to the error handler.
- Older libraries (some versions of `mysql`, `request`, `async.js`) are callback-based. In modern projects you wrap them with `promisify` or switch to their Promise APIs.

---

## Interview Tip

- Explain the **error-first** convention and **why** it exists: errors in async code cannot be caught with a surrounding `try/catch`, so they must be passed explicitly.
- Mention **sync vs async callbacks** — `map` callbacks are synchronous, which surprises some candidates.
- Mention **never call a callback twice** and **always return after handling an error**.
