# Question 5: What is event-driven architecture in Node.js?

**Difficulty:** Basic

---

## Answer

**Event-driven architecture** means the flow of the program is controlled by **events** — things that happen — rather than by a fixed top-to-bottom sequence.

Examples of events in Node.js:

- A new HTTP request arrives.
- A file finishes reading.
- A timer expires.
- A database query returns a result.
- A stream has new data available.
- A process receives a `SIGTERM` signal.

Your code **registers handlers (listeners/callbacks)** for these events. Node.js waits for events and calls the right handler when an event occurs.

Node.js uses event-driven design at two levels:

1. **Runtime level:** the **event loop** waits for I/O events from the operating system and runs the callbacks for them.
2. **API level:** many Node.js objects (HTTP servers, streams, sockets, child processes) are **EventEmitters**. You subscribe with `.on('eventName', handler)`.

### Why this matters

In a traditional thread-per-request server, each request gets a thread that sits idle while waiting for the database. In Node.js, there is no idle thread — the request is simply "parked" until its event fires. This allows one process to handle many concurrent connections with little memory.

---

## How it works

```mermaid
sequenceDiagram
    participant Client
    participant OS as Operating System
    participant EL as Event Loop (main thread)
    participant Handler as Your Event Handler

    Client->>OS: Opens connection, sends HTTP request
    OS-->>EL: "Socket readable" event
    EL->>Handler: Emit 'request' event -> run handler
    Handler->>OS: Start DB query (non-blocking)
    Handler-->>EL: Return immediately
    Note over EL: Loop handles other events meanwhile
    OS-->>EL: "DB socket readable" event
    EL->>Handler: Run callback with query result
    Handler->>Client: Send response
```

### How to read this diagram

1. The OS detects network activity and tells the event loop.
2. The event loop emits a `request` event; your handler runs.
3. The handler starts a database query and **returns immediately** instead of waiting.
4. The event loop is free to handle other clients.
5. When the database replies, another event fires, and the callback finishes the response.

---

## Code Example

Using events at the API level — an HTTP server is an `EventEmitter`:

```javascript
import http from 'node:http';

const server = http.createServer();

// 'request' event: fired for each incoming HTTP request
server.on('request', (req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end(`Hello from ${req.url}\n`);
});

// 'listening' event: server is ready
server.on('listening', () => {
  console.log('Server is listening on port 3000');
});

// 'error' event: e.g. port already in use
server.on('error', (error) => {
  if (error.code === 'EADDRINUSE') {
    console.error('Port 3000 is already in use');
    process.exit(1);
  }
  throw error;
});

// 'SIGINT' event on the process: Ctrl+C
process.on('SIGINT', () => {
  console.log('Shutting down...');
  server.close(() => process.exit(0));
});

server.listen(3000);
```

## Code Explanation

- `http.createServer()` without a handler creates a server, and we attach the handler with `server.on('request', ...)`. Passing a handler to `createServer` does exactly the same thing internally.
- `listening`, `request`, and `error` are events emitted by the server object. Our code never "asks" for requests — it **reacts** when they arrive.
- The `error` listener is important: an `EventEmitter` that emits `'error'` with **no listener** throws, which crashes the process.
- `process.on('SIGINT', ...)` reacts to an OS signal (Ctrl+C). `server.close()` stops accepting new connections and calls the callback when existing ones finish.

---

## Real-World Example

- **Order processing:** when an order is created, the service emits an `order.created` event. Separate listeners send a confirmation email, update analytics, and reserve inventory. The order code does not need to know about emails or analytics — this keeps modules decoupled.
- At a larger scale, the same idea becomes **event-driven microservices** using Kafka or RabbitMQ (covered at the advanced level).

---

## Interview Tip

- Connect the concept to the **event loop** and to **EventEmitter** — interviewers want to see that you understand both levels.
- Mention the benefit: **high concurrency with low memory** because there is no thread waiting per request.
- Mention a pitfall: an **unhandled `'error'` event crashes the process**.
