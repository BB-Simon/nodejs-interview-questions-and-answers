# Question 15: What is the difference between CommonJS and ES Modules (`require` vs `import`)?

**Difficulty:** Basic

---

## Answer

Node.js supports two module systems:

1. **CommonJS (CJS)** — Node's original system: `require()` and `module.exports`.
2. **ES Modules (ESM)** — the official JavaScript standard: `import` and `export`. Supported natively in Node.js since v12 (stable since v14).

| Feature | CommonJS | ES Modules |
| --- | --- | --- |
| Syntax | `const x = require('x')`, `module.exports = ...` | `import x from 'x'`, `export default ...` |
| Loading | **Synchronous**, at runtime | **Asynchronous**, parsed and linked before execution |
| When resolved | When the `require` line runs (can be inside `if`) | Static `import` is hoisted; must be at top level. Use `import()` for dynamic loading |
| Exports | A copy of the exported **value** (object reference) | **Live bindings** — importers see updates to exported variables |
| Top-level `await` | Not supported | Supported |
| `this` at top level | `module.exports` | `undefined` |
| `__dirname`, `__filename` | Available | Not available — use `import.meta.dirname` / `import.meta.filename` (Node 20.11+) |
| File extensions in imports | Optional (`require('./util')`) | **Required** for relative paths (`import './util.js'`) |
| Strict mode | Opt-in | Always on |
| Tree-shaking by bundlers | Hard | Easy (static structure) |

### How Node.js decides which system a file uses

- `.mjs` → always ESM.
- `.cjs` → always CommonJS.
- `.js` → depends on the nearest `package.json`: `"type": "module"` means ESM; missing or `"type": "commonjs"` means CommonJS.
- Newer Node versions can also **detect** ESM syntax in ambiguous `.js` files.

### Interoperability

- **ESM can import CommonJS:** `import pkg from 'cjs-package'` (you get `module.exports` as the default export).
- **CommonJS loading ESM:** historically only via `await import()`. Since **Node.js 22.12 (and backported to 20.19), `require()` can load synchronous ES modules** (those without top-level `await`).

---

## How it works

```mermaid
flowchart TB
    subgraph CJS["CommonJS: require()"]
        C1["require('./a') called"] --> C2["Resolve path"]
        C2 --> C3{"In require.cache?"}
        C3 -->|yes| C6["Return cached module.exports"]
        C3 -->|no| C4["Read file synchronously,<br/>wrap in function"]
        C4 --> C5["Execute now, fill module.exports"]
        C5 --> C6
    end
    subgraph ESM["ES Modules: import"]
        E1["1. Parse: find all static imports"] --> E2["2. Load: fetch whole module graph"]
        E2 --> E3["3. Link: connect exports to imports<br/>(live bindings)"]
        E3 --> E4["4. Evaluate: run modules<br/>dependencies first"]
    end
```

### How to read this diagram

- **CommonJS** loads modules **one by one, when the code reaches `require`**. The file is wrapped in a function `(exports, require, module, __filename, __dirname) => { ... }`, executed, and its `module.exports` is cached. A second `require` of the same file returns the cached object.
- **ESM** works in **phases**. Node first parses the file to find all `import` statements, loads the entire dependency graph, links names together, and only then executes code. This is why static `import` cannot be inside an `if`, and why import errors are reported **before** any code runs.

---

## Code Example

### CommonJS

```javascript
// math.cjs
function add(a, b) {
  return a + b;
}
module.exports = { add };
```

```javascript
// app.cjs
const { add } = require('./math.cjs');
const path = require('node:path');

console.log(add(2, 3)); // 5
console.log(path.join(__dirname, 'uploads'));
```

### ES Modules

```javascript
// math.mjs
export function add(a, b) {
  return a + b;
}
export default function multiply(a, b) {
  return a * b;
}
```

```javascript
// app.mjs
import multiply, { add } from './math.mjs';
import path from 'node:path';

console.log(add(2, 3), multiply(2, 3)); // 5 6
console.log(path.join(import.meta.dirname, 'uploads'));

// Dynamic import: load only when needed
if (process.env.ENABLE_REPORTS === 'true') {
  const { generateReport } = await import('./reports.mjs');
  await generateReport();
}
```

### Live bindings vs value copy

```javascript
// counter.mjs
export let count = 0;
export function increment() { count += 1; }
```

```javascript
// main.mjs
import { count, increment } from './counter.mjs';
increment();
console.log(count); // 1  (live binding: sees the updated value)
```

In CommonJS, `const { count } = require('./counter.cjs')` would copy the number `0` at require time and keep printing `0`.

## Code Explanation

- `module.exports = { add }` sets what `require` returns.
- ESM has **named exports** (`export function add`) and one optional **default export**.
- `import.meta.dirname` replaces `__dirname` in ESM. For older Node versions use `path.dirname(fileURLToPath(import.meta.url))`.
- `await import()` loads a module **on demand** and works in both CJS and ESM.
- Live bindings: ESM imports are references to the exporting module's variables, not copies.

---

## Real-World Example

New projects usually set `"type": "module"` in `package.json` and use ESM. Library authors often publish **dual packages** with an `"exports"` field that points `import` users to an ESM build and `require` users to a CJS build:

```json
{
  "name": "my-lib",
  "type": "module",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  }
}
```

---

## Interview Tip

- Key differences to mention: **sync vs async loading, static vs dynamic, live bindings, top-level await, `__dirname` availability**.
- Know how Node decides the module type (**`.mjs`/`.cjs`/`"type"` field**).
- Mention the recent **`require(esm)`** support — it shows you follow Node's evolution.
- Common error: `ERR_REQUIRE_ESM` (older Node) or `SyntaxError: Cannot use import statement outside a module` — know what causes each.
