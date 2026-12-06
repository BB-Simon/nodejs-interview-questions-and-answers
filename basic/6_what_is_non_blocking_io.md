# Question 6: What is non-blocking I/O, and how is synchronous code different from asynchronous code?

**Difficulty:** Basic

---

## Answer

**I/O (Input/Output)** means any operation that talks to something outside the CPU and memory: reading files, network requests, database queries, writing logs.

- **Blocking (synchronous) I/O:** the program **stops and waits** until the operation finishes. Nothing else can run on that thread in the meantime.
- **Non-blocking (asynchronous) I/O:** the program **starts** the operation and **continues** with other work. When the operation finishes, the result is delivered through a callback, a Promise, or an event.

Because Node.js runs your JavaScript on **one main thread**, blocking that thread blocks **every** request in the process. That is why Node.js APIs are asynchronous by default, and why synchronous versions (like `fs.readFileSync`) should be avoided inside request handlers.

### A simple analogy

- **Blocking:** a waiter takes your order, walks to the kitchen, and stands there until your food is cooked. Other tables wait.
- **Non-blocking:** the waiter gives your order to the kitchen and serves other tables. When the food is ready, the kitchen rings a bell (an event) and the waiter brings it.

---

## How it works

```mermaid
sequenceDiagram
    participant Main as Main Thread
    participant IO as OS / libuv

    Note over Main,IO: Synchronous (blocking)
    Main->>IO: readFileSync('big.json')
    Note over Main: Thread is stuck waiting (cannot serve requests)
    IO-->>Main: data
    Main->>Main: continue

    Note over Main,IO: Asynchronous (non-blocking)
    Main->>IO: readFile('big.json', callback)
    Main->>Main: handle request #2
    Main->>Main: handle request #3
    IO-->>Main: completion event -> callback(data)
```

### How to read this diagram

- In the **synchronous** half, the main thread calls `readFileSync` and is frozen until the data returns.
- In the **asynchronous** half, the main thread hands the work to libuv/OS and immediately continues with other requests. Later, the event loop runs the callback.

Note: **non-blocking does not mean faster for a single operation.** Reading the file takes the same time either way. The benefit is that the **thread is free** to do other work while waiting, which improves **throughput** under load.

---

## Code Example

```javascript
import fs from 'node:fs';
import { readFile } from 'node:fs/promises';

console.log('1. Start');

// Blocking: nothing else runs until this returns
const configSync = fs.readFileSync('./package.json', 'utf8');
console.log('2. Sync read finished, length:', configSync.length);

// Non-blocking: starts the read and moves on
readFile('./package.json', 'utf8')
  .then((content) => console.log('4. Async read finished, length:', content.length))
  .catch((error) => console.error('Read failed:', error.message));

console.log('3. End of script (async read still in progress)');
```

Expected output:

```text
1. Start
2. Sync read finished, length: 512
3. End of script (async read still in progress)
4. Async read finished, length: 512
```

## Code Explanation

- `readFileSync` returns the file contents directly. Execution only continues after the read completes, so line `2` prints before line `3`.
- `readFile` from `fs/promises` returns a **Promise** immediately. The actual read is done by a libuv thread-pool thread.
- The script prints line `3` **before** line `4`, proving the main thread did not wait.
- When the read completes, the event loop resolves the Promise and the `.then` callback runs.

### When is sync acceptable?

- At **startup**, before the server starts accepting requests (for example, loading a config file or TLS certificates).
- In **CLI scripts** where there is no concurrency to protect.

Never in a request handler or a hot code path.

---

## Real-World Example

A logging library that called `fs.appendFileSync` on every request would add disk latency to every response and block all other requests. Production loggers like **pino** write asynchronously (or in a worker thread) for this reason.

---

## Interview Tip

- Define both terms, then explain **why it matters specifically in Node.js**: one main thread is shared by all requests.
- Say that **CPU-heavy code is also "blocking"** even though it isn't I/O — a long `for` loop blocks the event loop just like `readFileSync`.
- Mention that sync APIs are fine during startup — showing you understand the nuance, not just the rule.
