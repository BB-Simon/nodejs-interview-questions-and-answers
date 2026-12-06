# Question 15: What are error-first callbacks, and how do you convert them to Promises?

**Difficulty:** Intermediate

---

## Answer

### The error-first callback convention

Before Promises existed (pre-2015), Node.js standardized asynchronous APIs on **error-first callbacks** (also called "Node-style callbacks"):

```javascript
asyncOperation(arg1, arg2, (error, result) => { /* handle error or use result */ });
```

The contract:

1. The callback is the **last argument**.
2. The callback's **first parameter** is an error: `null`/`undefined` on success, an `Error` on failure.
3. Result values come **after** the error.
4. The callback is called **exactly once**.
5. The callback is called **asynchronously** (never sometimes-sync, sometimes-async).

### Why "error first"?

- Errors in async code can't be caught with a surrounding `try/catch` (the callback runs later, on a new call stack), so they must be **passed explicitly**.
- Putting the error first **forces** developers to think about it.

### Converting to Promises

| Approach | Use |
| --- | --- |
| **Built-in promise APIs** | `fs/promises`, `dns/promises`, `stream/promises`, `timers/promises`, `readline/promises` — prefer these |
| **`util.promisify(fn)`** | Convert any error-first callback function |
| **Manual `new Promise`** | When the API doesn't follow the convention exactly (multiple results, events) |
| **`util.callbackify(asyncFn)`** | The reverse: expose an async function to callback-based consumers |

`promisify` also respects **`util.promisify.custom`**: some functions (like `setTimeout`, `exec`) define a custom promisified version.

---

## How it works

`util.promisify(fn)` returns a new function roughly like this:

```javascript
function promisify(fn) {
  return function (...args) {
    return new Promise((resolve, reject) => {
      fn.call(this, ...args, (error, value) => {
        if (error) reject(error);
        else resolve(value);
      });
    });
  };
}
```

It appends its own callback, then **rejects** on error or **resolves** with the first result.

---

## Code Example

### 1. Writing an API that follows the convention

```javascript
import { readFile } from 'node:fs';

function loadUserSettings(userId, callback) {
  if (typeof userId !== 'string' || userId.length === 0) {
    // Report argument errors asynchronously too -> consistent behavior
    process.nextTick(callback, new TypeError('userId must be a non-empty string'));
    return;
  }

  readFile(`./settings/${userId}.json`, 'utf8', (readError, content) => {
    if (readError) return callback(readError);

    let settings;
    try {
      settings = JSON.parse(content);
    } catch (parseError) {
      return callback(parseError);
    }
    callback(null, settings); // outside try: errors thrown by the callback aren't swallowed
  });
}
```

### 2. Promisify it

```javascript
import { promisify } from 'node:util';

const loadUserSettingsAsync = promisify(loadUserSettings);

try {
  const settings = await loadUserSettingsAsync('u-42');
  console.log(settings);
} catch (error) {
  console.error('Failed to load settings:', error.code ?? error.message);
}
```

### 3. Methods that use `this` and multi-result callbacks

```javascript
import { promisify } from 'node:util';

// Methods: bind to keep `this`
const legacyClient = createLegacyRedisClient();
const getAsync = promisify(legacyClient.get).bind(legacyClient);

// Multiple results: promisify only resolves the FIRST result -> wrap manually
function legacyQuery(sql, callback) { /* calls callback(err, rows, fields) */ }

function query(sql) {
  return new Promise((resolve, reject) => {
    legacyQuery(sql, (error, rows, fields) => {
      if (error) reject(error);
      else resolve({ rows, fields });
    });
  });
}
```

### 4. Custom promisified versions

```javascript
import { promisify } from 'node:util';
import { exec } from 'node:child_process';

const sleep = promisify(setTimeout); // uses setTimeout[util.promisify.custom]
await sleep(100);

const execAsync = promisify(exec); // resolves { stdout, stderr } thanks to a custom implementation
const { stdout } = await execAsync('node --version');
console.log(stdout.trim());
```

### 5. The reverse: `callbackify`

```javascript
import { callbackify } from 'node:util';

async function getInvoice(id) {
  return { id, total: 99 };
}

const getInvoiceCb = callbackify(getInvoice);
getInvoiceCb('inv-1', (error, invoice) => {
  if (error) return console.error(error);
  console.log(invoice.total);
});
```

## Code Explanation

- **Example 1:** argument validation errors are delivered via `process.nextTick` so the callback is **always async**. `JSON.parse` is wrapped in `try/catch` because it throws synchronously. We call `callback(null, settings)` **outside** the `try` — if we called it inside, an exception thrown by the *caller's* callback would be caught by our `catch` and the callback would be called a **second time**.
- **Example 2:** `promisify` converts it to a Promise-returning function usable with `await`.
- **Example 3:** `promisify(obj.method)` loses `this` — `.bind(obj)` restores it. For callbacks with multiple results, write a manual wrapper.
- **Example 4:** `setTimeout` and `exec` provide `util.promisify.custom` implementations, so `promisify` returns the right shapes. (For timers, `node:timers/promises` is cleaner.)
- **Example 5:** `callbackify` lets you migrate internal code to async/await while keeping a callback-based public API.

---

## Real-World Example

When migrating an older Express 4 codebase that used callback-based `mysql` and `redis` v3 clients, teams first wrapped the clients with `promisify` to start using `async/await` in new code, then gradually switched to promise-native drivers (`mysql2/promise`, `redis` v4+).

---

## Interview Tip

- State the **five rules** of the convention (last argument, error first, once, async, null on success).
- Know **`promisify` pitfalls**: losing `this`, only the first result is returned.
- Show the **"call callback outside try"** detail — it's a subtle bug that senior interviewers love to see.
