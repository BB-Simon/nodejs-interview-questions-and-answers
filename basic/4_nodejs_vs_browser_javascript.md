# Question 4: What is the difference between JavaScript in Node.js and JavaScript in the browser?

**Difficulty:** Basic

---

## Answer

Both environments run the **same JavaScript language** (ECMAScript), and both may use the V8 engine (Chrome does). The difference is the **host environment** — the APIs available around the language and the purpose of the environment.

| Area | Browser | Node.js |
| --- | --- | --- |
| **Purpose** | Build user interfaces, run in a user's device | Build servers, CLIs, tools, scripts |
| **Global object** | `window` (and `globalThis`) | `global` (and `globalThis`) |
| **DOM** | `document`, `HTMLElement`, events on UI | No DOM |
| **File system** | No direct access (sandboxed) | Full access via `fs` |
| **Networking** | `fetch`, `WebSocket`, limited by CORS | `http`, `net`, `dgram`, `fetch` (Node 18+), no CORS restrictions |
| **Processes** | Not available | `process`, `child_process`, `worker_threads` |
| **Binary data** | `ArrayBuffer`, `Blob` | `Buffer` (subclass of `Uint8Array`), plus `Blob` |
| **Modules** | ES Modules (`<script type="module">`) | ES Modules **and** CommonJS (`require`) |
| **Security model** | Sandboxed, same-origin policy | Code has the same permissions as the OS user running it |
| **Runtime version** | Controlled by each user's browser | Controlled by you (the developer/server) |
| **Event loop** | HTML spec event loop (tasks, microtasks, rendering) | libuv event loop with phases (timers, poll, check...) |

### Shared features

Many APIs exist in both: `setTimeout`, `setInterval`, `console`, `URL`, `TextEncoder`, `fetch`, `AbortController`, `structuredClone`, `crypto.randomUUID()`, Web Streams. Node.js has steadily added more web-standard APIs so code can be shared.

---

## How it works

```mermaid
flowchart TB
    subgraph Language["Shared: ECMAScript language"]
        L1["Promise, Map, Set, classes,<br/>async/await, JSON, Array methods"]
    end
    subgraph Browser["Browser host APIs"]
        B1["DOM: document, window"]
        B2["Web APIs: localStorage,<br/>fetch, Canvas"]
        B3["Rendering + UI event loop"]
    end
    subgraph Node["Node.js host APIs"]
        N1["fs, path, os"]
        N2["http, net, child_process"]
        N3["process, Buffer, libuv event loop"]
    end
    Language --> Browser
    Language --> Node
```

**How to read it:** the language features in the top box behave the same everywhere. Each host adds its own APIs. When code fails with `ReferenceError: document is not defined` in Node, or `require is not defined` in the browser, you are using a host API in the wrong environment.

---

## Code Example

Writing a small utility that works in both environments by only using shared APIs and checking for host-specific ones:

```javascript
// env-info.mjs
export function getRuntimeInfo() {
  const isNode = typeof process !== 'undefined' && process.versions?.node != null;
  const isBrowser = typeof window !== 'undefined' && typeof document !== 'undefined';

  return {
    runtime: isNode ? `Node.js ${process.versions.node}` : isBrowser ? 'Browser' : 'Unknown',
    // globalThis works everywhere (ES2020)
    hasFetch: typeof globalThis.fetch === 'function',
    requestId: crypto.randomUUID(), // Web Crypto global (Node 19+ and browsers)
  };
}

console.log(getRuntimeInfo());
```

Node-only code (would fail in the browser):

```javascript
import { readFile } from 'node:fs/promises';
import os from 'node:os';

const config = JSON.parse(await readFile('./config.json', 'utf8'));
console.log(`Running on ${os.platform()} with ${os.cpus().length} CPUs`, config);
```

## Code Explanation

- `typeof process !== 'undefined'` safely checks whether the `process` global exists. Using `typeof` avoids a `ReferenceError` when the variable is missing.
- `globalThis` is the standard way to reach the global object in any environment (instead of `window` or `global`).
- `crypto.randomUUID()` is a Web Crypto API available globally in browsers and in modern Node.js — an example of a shared API.
- The second example uses `fs` and `os`, which only exist in Node.js. Top-level `await` works because the file is an ES module.

---

## Real-World Example

- **Shared validation:** a team defines a Zod schema for a "create user" form once and uses it in the React frontend *and* the Node.js API.
- **Server-side rendering (Next.js, Remix):** the same React components run in Node.js on the server and in the browser on the client. Developers must guard browser-only code (like `window.localStorage`) so it does not run on the server.

---

## Interview Tip

- Emphasize: **"Same language, different host environment."**
- Mention **security**: browser code is sandboxed; Node.js code can delete files and open network connections, so dependencies must be trusted.
- Mention **you control the Node.js version**, so you can use modern language features without transpiling for old browsers.
- A common mistake: saying "Node.js has no `fetch`." It has had a global `fetch` since Node 18.
