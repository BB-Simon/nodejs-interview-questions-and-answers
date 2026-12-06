# Question 21: How do you create an HTTP server using the built-in `http` module?

**Difficulty:** Basic

---

## Answer

The `node:http` module lets you build an HTTP server without any framework. `http.createServer()` takes a **request handler** `(req, res) => {}` that runs for every request.

- **`req`** (`http.IncomingMessage`) — a **readable stream** with `method`, `url`, and `headers`. The body is **not** parsed for you; you must read the stream.
- **`res`** (`http.ServerResponse`) — a **writable stream** used to send status, headers, and body.

Frameworks like Express and Fastify are built on top of this module. Understanding it helps you understand what they do for you: routing, body parsing, error handling, and helpers like `res.json()`.

---

## How it works

```mermaid
sequenceDiagram
    participant C as Client
    participant OS as OS TCP socket
    participant N as Node http module
    participant H as Your handler

    C->>OS: TCP connect + HTTP request bytes
    OS-->>N: data available (poll phase)
    N->>N: llhttp parses method, URL, headers
    N->>H: emit 'request' (req, res)
    H->>N: read body chunks from req stream
    H->>N: res.writeHead() + res.end(body)
    N->>OS: write bytes to socket
    OS-->>C: HTTP response
```

1. The OS accepts the TCP connection and notifies the event loop.
2. Node's HTTP parser (`llhttp`) parses the request line and headers.
3. Node emits a `'request'` event with `req` and `res` objects.
4. Your handler reads the body (if any) as a stream, then writes the response.
5. With HTTP keep-alive, the same connection can carry more requests.

---

## Code Example

A small JSON API with routing, body parsing, size limits, and error handling:

```javascript
// server.mjs
import http from 'node:http';

const tasks = new Map([[1, { id: 1, title: 'Learn Node.js', done: false }]]);
let nextId = 2;
const MAX_BODY_BYTES = 1_000_000; // 1 MB

function sendJson(res, statusCode, data) {
  const body = JSON.stringify(data);
  res.writeHead(statusCode, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body),
  });
  res.end(body);
}

async function readJsonBody(req) {
  let size = 0;
  const chunks = [];
  for await (const chunk of req) {
    size += chunk.length;
    if (size > MAX_BODY_BYTES) {
      throw Object.assign(new Error('Payload too large'), { statusCode: 413 });
    }
    chunks.push(chunk);
  }
  try {
    return JSON.parse(Buffer.concat(chunks).toString('utf8') || '{}');
  } catch {
    throw Object.assign(new Error('Invalid JSON'), { statusCode: 400 });
  }
}

const server = http.createServer(async (req, res) => {
  const url = new URL(req.url, `http://${req.headers.host}`);

  try {
    if (req.method === 'GET' && url.pathname === '/tasks') {
      return sendJson(res, 200, [...tasks.values()]);
    }

    if (req.method === 'POST' && url.pathname === '/tasks') {
      const { title } = await readJsonBody(req);
      if (typeof title !== 'string' || title.trim() === '') {
        return sendJson(res, 400, { error: 'title is required' });
      }
      const task = { id: nextId++, title: title.trim(), done: false };
      tasks.set(task.id, task);
      return sendJson(res, 201, task);
    }

    const match = url.pathname.match(/^\/tasks\/(\d+)$/);
    if (req.method === 'GET' && match) {
      const task = tasks.get(Number(match[1]));
      return task ? sendJson(res, 200, task) : sendJson(res, 404, { error: 'Task not found' });
    }

    sendJson(res, 404, { error: 'Route not found' });
  } catch (error) {
    const status = error.statusCode ?? 500;
    if (status === 500) console.error(error);
    sendJson(res, status, { error: status === 500 ? 'Internal Server Error' : error.message });
  }
});

server.listen(3000, () => console.log('API on http://localhost:3000'));
```

Try it:

```bash
curl http://localhost:3000/tasks
curl -X POST http://localhost:3000/tasks -H "Content-Type: application/json" -d '{"title":"Write tests"}'
curl http://localhost:3000/tasks/2
```

## Code Explanation

- `sendJson` sets `Content-Type` and `Content-Length`. `Buffer.byteLength` counts **bytes**, not characters — important for non-ASCII text like emojis.
- `readJsonBody` reads the request body using `for await...of`, because `req` is a readable stream. Data arrives in chunks (Buffers).
- The **size limit** prevents an attacker from sending a huge body that exhausts memory. Frameworks' body parsers do the same (Express's default `json()` limit is 100 KB).
- `new URL(req.url, base)` parses the path and query string. `req.url` contains only the path and query, so a base is needed.
- Routing is done manually with `if` statements and a regex — this is exactly the repetitive work Express removes.
- Errors carry a `statusCode` so client errors (400/413) are reported clearly, while unknown errors return a generic 500 and are logged.

---

## Real-World Example

Most teams use a framework, but the raw `http` module is still used for:

- Very small services or health-check sidecars with no dependencies.
- Performance-critical proxies.
- Understanding framework internals when debugging (e.g., why `req.body` is `undefined` in Express — because no body parser read the stream).

---

## Interview Tip

- Explain that **`req` is a readable stream and `res` is a writable stream**.
- Mention that **the body must be read and parsed manually** and should have a **size limit**.
- Know what frameworks add: routing, middleware, body parsing, error handling, response helpers.
