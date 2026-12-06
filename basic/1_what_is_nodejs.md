# Question 1: What is Node.js, and why is it used for backend development?

**Difficulty:** Basic

---

## Answer

**Node.js is a JavaScript runtime environment that lets you run JavaScript outside the browser**, most commonly on servers.

It is **not** a programming language and **not** a framework:

- The **language** is JavaScript.
- The **runtime** is Node.js. It provides the engine that runs the code (Google's **V8**) plus the APIs that a server needs: file system access, networking, processes, streams, cryptography, and more.
- **Frameworks** such as Express, Fastify, or NestJS are built *on top of* Node.js.

Node.js was created by Ryan Dahl in 2009. His main idea was simple: most server work is **waiting** — waiting for a database, a file, or another API. Instead of blocking a thread while waiting, Node.js starts the operation, moves on to other work, and runs a callback when the result is ready. This is called **non-blocking, event-driven I/O**.

### Why companies use Node.js

| Reason | Explanation |
| --- | --- |
| **Handles many concurrent connections efficiently** | One process can serve thousands of open connections because it does not dedicate one thread per request. |
| **One language for frontend and backend** | Teams can share code, types (TypeScript), validation schemas, and knowledge. |
| **Huge ecosystem** | npm is the largest package registry in the world. |
| **Fast startup and low memory per connection** | Good fit for APIs, microservices, and serverless functions. |
| **Great for real-time apps** | Chat, notifications, live dashboards, and WebSockets fit the event-driven model well. |

### Where Node.js is *not* the best choice

Node.js runs your JavaScript on **one main thread**. Long CPU-heavy work (video encoding, large image processing, heavy machine-learning math) blocks that thread and slows down every other request. You can still do it with **worker threads** or by offloading to another service, but it is not Node's natural strength.

---

## How it works

1. You run `node server.js`.
2. Node.js starts V8, loads your file, and executes the top-level code synchronously.
3. When your code starts an I/O operation (for example, listening on a port or reading a file), Node.js hands the work to the operating system or to its internal library **libuv**.
4. The main thread is free to keep running other JavaScript.
5. When the I/O finishes, an event is placed in a queue, and the **event loop** runs the matching callback.
6. The process stays alive as long as there is pending work (open servers, timers, pending I/O). When nothing is left, it exits.

---

## Code Example

A minimal HTTP server using only built-in modules (no framework):

```javascript
// server.js
import http from 'node:http';

const PORT = process.env.PORT ?? 3000;

const server = http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/health') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ status: 'ok', uptime: process.uptime() }));
    return;
  }

  res.writeHead(404, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ error: 'Not Found' }));
});

server.listen(PORT, () => {
  console.log(`Server listening on http://localhost:${PORT}`);
});
```

Run it (save as `server.mjs`, or add `"type": "module"` to `package.json`):

```bash
node server.mjs
curl http://localhost:3000/health
```

## Code Explanation

- `import http from 'node:http'` — loads Node's built-in HTTP module. The `node:` prefix makes it clear this is a core module, not an npm package.
- `process.env.PORT ?? 3000` — reads the port from an environment variable and falls back to `3000`. `process` is a Node-specific global; browsers do not have it.
- `http.createServer(handler)` — creates a server. The handler runs **once for every incoming request**.
- Inside the handler we check `req.method` and `req.url`, set a status code and header with `res.writeHead`, and finish the response with `res.end`.
- `server.listen(PORT, callback)` — asks the operating system to start listening on the port. This is non-blocking: the callback runs once the server is ready.
- The process does **not exit** after the file finishes running, because the open server keeps the event loop alive.

Expected output in the terminal: `Server listening on http://localhost:3000`, and `curl` returns `{"status":"ok","uptime":1.23}`.

---

## Real-World Example

- **Netflix, PayPal, LinkedIn, Uber, and Walmart** use Node.js for API layers and backend-for-frontend (BFF) services.
- A typical company uses Node.js for a REST or GraphQL API that receives requests, talks to PostgreSQL/MongoDB/Redis, calls other services, and returns JSON. Almost all of that time is spent waiting on I/O, which is exactly where Node.js is efficient.

---

## Interview Tip

- Say clearly: **"Node.js is a runtime, not a language or framework."** Many candidates get this wrong.
- Mention **V8 + libuv + event loop + non-blocking I/O** in one sentence — it shows you understand *why* Node is fast for I/O.
- Be honest about the weakness: **CPU-bound work blocks the event loop.** Interviewers like candidates who know the trade-offs, not just the benefits.
- Avoid saying "Node.js is single-threaded so it can't do anything in parallel." Your JavaScript runs on one main thread, but Node uses extra threads internally and you can create worker threads.
