# Question 17: What are global objects in Node.js, and what are `__dirname` and `__filename`?

**Difficulty:** Basic

---

## Answer

**Global objects** are values you can use in any file **without importing them**.

### True globals in Node.js

| Global | Purpose |
| --- | --- |
| `globalThis` / `global` | The global object itself (`globalThis` is the standard name everywhere) |
| `process` | Information and control over the current process (env vars, argv, exit, signals) |
| `console` | Logging |
| `Buffer` | Binary data handling |
| `setTimeout`, `setInterval`, `setImmediate` and their `clear*` functions | Timers |
| `queueMicrotask`, `structuredClone` | Microtask scheduling, deep cloning |
| `URL`, `URLSearchParams`, `TextEncoder`, `TextDecoder` | Web-standard utilities |
| `fetch`, `Request`, `Response`, `Headers`, `FormData` | HTTP client (Node 18+) |
| `AbortController`, `AbortSignal` | Cancelling async operations |
| `crypto` | Web Crypto API (`crypto.randomUUID()`, `crypto.subtle`) |

### "Module-scoped" variables that look global (CommonJS only)

`__dirname`, `__filename`, `require`, `module`, and `exports` are **not real globals**. They are **parameters of the module wrapper function** that Node.js puts around every CommonJS file. That is why each file gets its own values.

- **`__filename`** — the absolute path of the **current file**, e.g. `/app/src/routes/users.js`.
- **`__dirname`** — the absolute path of the **directory containing the current file**, e.g. `/app/src/routes`.

These are **not available in ES Modules**. In ESM use:

- `import.meta.filename` and `import.meta.dirname` (Node.js 20.11+ / 21.2+)
- or `fileURLToPath(import.meta.url)` for older versions.

### `__dirname` vs `process.cwd()`

- `__dirname` → where the **file** is. Fixed, no matter where you run Node from.
- `process.cwd()` → the **current working directory** of the process — where you ran the `node` command from. Can differ.

---

## Code Example

### CommonJS

```javascript
// /app/src/server.cjs
const path = require('node:path');
const fs = require('node:fs');

console.log(__filename);     // /app/src/server.cjs
console.log(__dirname);      // /app/src
console.log(process.cwd());  // /app   (if started with: node src/server.cjs from /app)

// Reliable path to a file next to this module:
const templatePath = path.join(__dirname, 'templates', 'welcome.html');
const template = fs.readFileSync(templatePath, 'utf8'); // OK at startup
```

### ES Modules

```javascript
// /app/src/server.mjs
import path from 'node:path';
import { fileURLToPath } from 'node:url';

// Node 20.11+
const currentDir = import.meta.dirname;
const currentFile = import.meta.filename;

// Older Node versions
const legacyFile = fileURLToPath(import.meta.url);
const legacyDir = path.dirname(legacyFile);

console.log(currentDir === legacyDir); // true
const uploadsDir = path.join(currentDir, '..', 'uploads');
```

### Avoid creating your own globals

```javascript
// ❌ Bad: hidden dependency, hard to test, can collide with libraries
globalThis.db = createDatabaseConnection();

// ✅ Good: export it and import where needed
// db.js
export const db = createDatabaseConnection();
```

## Code Explanation

- `path.join(__dirname, 'templates', 'welcome.html')` builds a path relative to the **source file**, so it works no matter which directory the process was started from. Using a relative path like `'./templates/welcome.html'` would be resolved against `process.cwd()` and may fail in production.
- `import.meta.url` is the module's URL (`file:///app/src/server.mjs`). `fileURLToPath` turns it into a normal path.
- Avoid putting your own values on `globalThis` — it hides dependencies, causes naming collisions, and makes testing harder.

---

## Real-World Example

A service runs locally with `node src/index.js` from the project root, but in Docker it is started with `node /app/src/index.js` from `/`. Code that read `./config/default.json` worked locally but crashed in the container with `ENOENT`. Switching to `path.join(__dirname, '../config/default.json')` (or `import.meta.dirname`) fixed it.

---

## Interview Tip

- Explain that `__dirname`, `require`, `module`, and `exports` are **wrapper-function parameters**, not true globals — this shows deep understanding.
- Know the **ESM replacement** (`import.meta.dirname` / `fileURLToPath(import.meta.url)`).
- Know the difference between **`__dirname` and `process.cwd()`** — it is a frequent follow-up question.
