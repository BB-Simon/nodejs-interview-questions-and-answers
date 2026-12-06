# Question 35: How do you debug a Node.js application?

**Difficulty:** Basic

---

## Answer

Debugging means finding **why** the code behaves differently from what you expect. Node.js offers several tools, from simple to powerful:

| Technique | When to use |
| --- | --- |
| **`console.log` / `console.error` / `console.table` / `console.dir`** | Quick checks; remove or replace with a logger afterwards |
| **Node.js inspector (`--inspect`)** + Chrome DevTools or VS Code | Step through code with **breakpoints**, inspect variables, view the call stack |
| **`debugger;` statement** | Pause execution at a specific line when an inspector is attached |
| **Reading stack traces** | First step for any thrown error |
| **`--watch` mode** | Auto-restart on file changes during development |
| **Structured logging** (pino, winston) | Debugging in staging/production, where you can't attach a debugger |
| **`NODE_DEBUG=http,net`** | Enable internal debug logs of core modules |
| **`util.inspect`** | Print deeply nested objects |
| **`--trace-warnings`, `--trace-uncaught`** | Find where warnings / uncaught errors originate |

### Reading a stack trace

```text
TypeError: Cannot read properties of undefined (reading 'email')
    at sendWelcomeEmail (/app/src/services/email.js:12:28)
    at createUser (/app/src/services/users.js:45:9)
    at async /app/src/routes/users.js:20:18
```

- **First line:** error type and message — `user` was `undefined` when reading `.email`.
- **First stack frame:** exactly where it happened (`email.js`, line 12, column 28).
- **Following frames:** who called it. Read top-down until you reach your own code. `async` frames show the async call chain (V8 "zero-cost async stack traces").

---

## How it works

When you start Node with `--inspect`, it opens a **WebSocket debugging server** (default `127.0.0.1:9229`) that speaks the **Chrome DevTools Protocol**. Debugger clients (Chrome DevTools, VS Code) connect to it to set breakpoints, step through code, and evaluate expressions inside the running process.

- `--inspect` — start normally, allow a debugger to attach.
- `--inspect-brk` — pause on the first line, so you can debug startup code.
- `--inspect=0.0.0.0:9229` — listen on all interfaces. **Never expose this in production**: anyone who connects can run arbitrary code in your process.

---

## Code Example

A buggy function:

```javascript
// cart.js
export function calculateTotal(items) {
  let total = 0;
  for (const item of items) {
    debugger; // pauses here when a debugger is attached
    total += item.price * item.qty;
  }
  return total;
}
```

```javascript
// main.js
import { calculateTotal } from './cart.js';
import util from 'node:util';

const items = [
  { name: 'Book', price: 12.5, qty: 2 },
  { name: 'Pen', price: '1.5', qty: 3 },      // price is a string (bug from a form/CSV)
  { name: 'Bag', price: 30, quantity: 1 },    // wrong property name -> qty is undefined
];

console.table(items);
console.log('Total:', calculateTotal(items)); // NaN

// Print deep objects fully, with colors
console.log(util.inspect({ order: { items, meta: { nested: { deep: true } } } }, { depth: null, colors: true }));
```

Run with the debugger:

```bash
node --inspect-brk main.js
# Then open chrome://inspect in Chrome and click "inspect",
# or in VS Code use "JavaScript Debug Terminal" and run: node main.js
```

VS Code `launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug API",
      "program": "${workspaceFolder}/src/index.js",
      "envFile": "${workspaceFolder}/.env",
      "skipFiles": ["<node_internals>/**"]
    }
  ]
}
```

Fixed function with defensive validation:

```javascript
export function calculateTotal(items) {
  return items.reduce((total, item, index) => {
    const price = Number(item.price);
    const qty = Number(item.qty);
    if (!Number.isFinite(price) || !Number.isInteger(qty) || qty < 0) {
      throw new TypeError(`Invalid item at index ${index}: ${JSON.stringify(item)}`);
    }
    return total + price * qty;
  }, 0);
}
```

## Code Explanation

- `console.table(items)` shows the array as a table — the missing `qty` column value for "Bag" is immediately visible.
- `debugger;` pauses execution when DevTools/VS Code is attached. You can hover over `item` and see `price: '1.5'` (a string) and `qty: undefined`.
- `'1.5' * 3` actually works (`4.5`) due to coercion, but `30 * undefined` is `NaN`, and `NaN` spreads through every later addition — which is why the total is `NaN`.
- `util.inspect(..., { depth: null })` prints the full nested object; plain `console.log` stops at depth 2 and shows `[Object]`.
- `skipFiles: ["<node_internals>/**"]` stops the debugger from stepping into Node's internal code.
- The fixed version converts and validates each item and throws a **clear error with the index and data**, so the next developer immediately knows what's wrong.

---

## Real-World Example

Debugging an API endpoint that returns wrong data:

1. Reproduce with `curl` or a test.
2. Check logs for the request ID and any errors.
3. Run locally with `--inspect`, set a breakpoint in the controller, and step into the service and repository.
4. Inspect the actual database query and parameters.
5. Write a failing test that reproduces the bug, fix the code, and confirm the test passes.

In production, you rely on **structured logs, metrics, and traces**, because attaching a debugger to a live server pauses all requests.

---

## Interview Tip

- Go beyond `console.log`: mention **`--inspect`, breakpoints, Chrome DevTools / VS Code**.
- Show you can **read stack traces** — interviewers sometimes paste one and ask what's wrong.
- Mention that **you never expose the inspector port in production**.
- Mention **writing a test that reproduces the bug** — it shows a professional workflow.
