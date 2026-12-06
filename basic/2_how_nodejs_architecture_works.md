# Question 2: What is the architecture of Node.js, and how does it work?

**Difficulty:** Basic

---

## Answer

Node.js is made of several layers that work together:

1. **Your JavaScript code** — your application, plus npm packages.
2. **Node.js core JavaScript library** — the public APIs you use: `fs`, `http`, `crypto`, `stream`, `events`, and so on.
3. **Node.js bindings (C++)** — the "glue" that connects JavaScript functions to native C/C++ code.
4. **V8** — Google's JavaScript engine. It compiles and runs your JavaScript and manages memory (garbage collection).
5. **libuv** — a C library that provides the **event loop**, a **thread pool**, and a cross-platform way to do asynchronous I/O.
6. **Other native libraries** — such as OpenSSL (TLS/crypto), zlib (compression), llhttp (HTTP parsing), c-ares (async DNS), and ICU (internationalization).
7. **The operating system** — which actually performs networking and file operations.

The key idea: **your JavaScript runs on a single main thread**, but the *waiting* part of I/O happens elsewhere — either inside the operating system's async mechanisms, or in libuv's thread pool.

---

## How it works

```mermaid
flowchart TD
    A["Your Application Code<br/>(JavaScript / npm packages)"] --> B["Node.js Core APIs<br/>fs, http, net, crypto, stream"]
    B --> C["Node.js C++ Bindings"]
    C --> D["V8 Engine<br/>compiles & executes JS,<br/>manages heap / GC"]
    C --> E["libuv"]
    E --> F["Event Loop<br/>(runs on the main thread)"]
    E --> G["Thread Pool<br/>default 4 threads"]
    E --> H["OS async I/O<br/>epoll / kqueue / IOCP"]
    G --> I["File system, DNS lookup,<br/>some crypto, zlib"]
    H --> J["Network sockets:<br/>TCP, UDP, HTTP, pipes"]
    I --> K["Operating System"]
    J --> K
    K -->|completion events| F
    F -->|runs callbacks / resolves promises| D
```

### How to read this diagram

- **Top layers (A, B, C):** your code calls a Node API such as `fs.readFile()`. That API is written in JavaScript, and it calls into C++ bindings.
- **V8 (D):** executes all JavaScript. It does not know anything about files or sockets — those are provided by Node.
- **libuv (E):** decides *how* to perform the async work:
  - **Network I/O (H, J)** uses the operating system's own non-blocking mechanisms (`epoll` on Linux, `kqueue` on macOS, `IOCP` on Windows). **No thread pool thread is used** for a normal HTTP request.
  - **File system operations, `dns.lookup`, some crypto functions (`pbkdf2`, `scrypt`, `randomBytes` async), and zlib compression (G, I)** run on the **libuv thread pool**, because many operating systems do not offer good non-blocking APIs for these.
- **Completion events** come back to the **event loop (F)**, which picks the right JavaScript callback and asks V8 to run it on the main thread.

> A common mistake is to say "all async operations go to the thread pool." That is wrong. Most network I/O never touches the thread pool.

### Step-by-step: what happens on a request

1. A client connects. The OS notifies libuv that the socket has data.
2. The event loop sees the event in its **poll phase** and calls Node's HTTP parser.
3. Your request handler (JavaScript) runs on the main thread.
4. Your handler calls `fs.promises.readFile()`. Node sends this task to the thread pool and immediately returns a pending Promise.
5. The main thread handles other requests meanwhile.
6. A thread-pool thread finishes reading the file and signals the event loop.
7. The Promise resolves, your `await` continues, and the response is sent.

---

## Code Example

```javascript
import { readFile } from 'node:fs/promises';
import http from 'node:http';

const server = http.createServer(async (req, res) => {
  try {
    // File read -> handled by libuv thread pool
    const template = await readFile(new URL('./index.html', import.meta.url), 'utf8');

    // Response write -> handled by OS non-blocking sockets
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end(template);
  } catch (error) {
    console.error('Failed to read template:', error);
    res.writeHead(500);
    res.end('Internal Server Error');
  }
});

server.listen(3000, () => console.log('Listening on port 3000'));
```

## Code Explanation

- `readFile` from `node:fs/promises` returns a Promise. Internally, Node asks **libuv** to read the file using a **thread pool** thread.
- `new URL('./index.html', import.meta.url)` builds a file path relative to the current module (the ES-module-friendly way to locate files).
- While the file is being read, `await` pauses only this async function. **The main thread is not blocked** — it can accept new connections.
- `res.end(template)` writes to the TCP socket. Socket writes are non-blocking and use the OS event notification system, not the thread pool.
- The `try/catch` ensures a missing file returns a `500` instead of crashing the process with an unhandled rejection.

---

## Real-World Example

In a production API, a single Node.js process may hold 10,000 open connections. Most are idle or waiting on a database. Because waiting does not consume a thread, memory use stays low. If the same server ran heavy image resizing on the main thread, all 10,000 clients would feel the delay — that is why such work is moved to worker threads or a separate service.

---

## Interview Tip

- Name the layers: **V8, libuv, bindings, core modules, event loop, thread pool**.
- Explain **which operations use the thread pool and which do not**. This single detail separates candidates who memorized "Node is non-blocking" from those who understand it.
- Mention that the thread pool size defaults to **4** and can be changed with the `UV_THREADPOOL_SIZE` environment variable (set before the pool is first used).
