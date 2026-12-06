# Question 9: What are the phases of the Node.js event loop?

**Difficulty:** Basic

---

## Answer

The Node.js event loop (implemented by **libuv**) runs in a cycle. Each cycle is called a **tick** or **iteration**, and it moves through a fixed set of **phases**. Each phase has its own queue of callbacks.

| # | Phase | What runs here |
| --- | --- | --- |
| 1 | **timers** | Callbacks from `setTimeout` and `setInterval` whose time has expired |
| 2 | **pending callbacks** | Some system-level I/O callbacks deferred from the previous iteration (for example, certain TCP errors like `ECONNREFUSED`) |
| 3 | **idle, prepare** | Internal use only by Node.js/libuv |
| 4 | **poll** | Retrieves new I/O events and runs their callbacks (incoming data, file reads completed, new connections). May **wait (block)** here for I/O if nothing else is scheduled |
| 5 | **check** | `setImmediate` callbacks |
| 6 | **close callbacks** | Close events, for example `socket.on('close', ...)` |

**Between every individual callback** in these phases, Node drains the **`process.nextTick` queue** and then the **Promise microtask queue**.

The loop exits when there is nothing left to do: no active timers, no open handles (servers, sockets), and no pending requests.

---

## How it works

```mermaid
flowchart TD
    Start(["Start of iteration"]) --> T["1. timers<br/>expired setTimeout / setInterval"]
    T --> P["2. pending callbacks<br/>deferred system I/O callbacks"]
    P --> I["3. idle, prepare<br/>(internal)"]
    I --> Poll["4. poll<br/>get new I/O events, run I/O callbacks<br/>wait here if nothing else is pending"]
    Poll --> C["5. check<br/>setImmediate callbacks"]
    C --> CL["6. close callbacks<br/>socket.on('close')"]
    CL --> Alive{"Any active handles<br/>or requests left?"}
    Alive -->|yes| Start
    Alive -->|no| Exit(["Process exits"])

    MT["After EACH callback:<br/>drain process.nextTick queue,<br/>then Promise microtasks"]
    T -.-> MT
    Poll -.-> MT
    C -.-> MT
```

### How to read this diagram

- The loop goes **timers → pending → idle/prepare → poll → check → close**, then starts again.
- The dotted box shows that **microtasks are not a phase**. They are drained after every single callback in any phase (since Node.js 11).
- **The poll phase is special:**
  - If there are `setImmediate` callbacks waiting, poll does not wait; it moves on to the check phase.
  - If there are timers scheduled, poll waits at most until the nearest timer is due.
  - If nothing is scheduled at all but handles are open (like a listening server), poll waits for new I/O events.
- The process exits only when the "any active handles?" check is **no**.

> **Version note:** libuv 1.45 (shipped with Node.js 20) changed internal timer handling so timers are checked only after the poll phase in some cases. The documented phase order is still the right mental model, but **never write code that depends on precise timer vs. immediate ordering**.

---

## Code Example

Showing that inside an I/O callback, `setImmediate` always runs before `setTimeout(..., 0)`:

```javascript
import { readFile } from 'node:fs';

readFile(import.meta.filename ?? new URL(import.meta.url), () => {
  // We are now in the POLL phase (I/O callback)

  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
  process.nextTick(() => console.log('nextTick'));
  Promise.resolve().then(() => console.log('promise'));
});
```

Output (always this order):

```text
nextTick
promise
immediate
timeout
```

## Code Explanation

- `readFile` completes and its callback runs in the **poll** phase.
- Inside the callback we schedule four things.
- When the callback finishes, Node drains microtasks: **`nextTick` first, then `promise`**.
- The loop then continues to the **check** phase, which comes right after poll → **`immediate`**.
- Only in the **next iteration** does the loop reach **timers** → **`timeout`**.
- `import.meta.filename` exists in Node 20.11+; the fallback uses the file URL, which `fs` also accepts.

Close callback example:

```javascript
import net from 'node:net';

const server = net.createServer((socket) => {
  socket.on('close', () => console.log('close callback phase: socket closed'));
  socket.end('bye\n');
});

server.listen(4000, () => console.log('TCP server on 4000'));
```

When a client disconnects, the `'close'` handler runs in the **close callbacks** phase.

---

## Real-World Example

Understanding the phases helps when splitting long work into chunks. A batch job that processes 100,000 records can process 1,000 records, then call `setImmediate(processNextChunk)`. Because `setImmediate` runs in the check phase **after** the poll phase, incoming HTTP requests (poll phase) still get handled between chunks, and the API stays responsive.

---

## Interview Tip

- Memorize the six phases in order: **timers, pending callbacks, idle/prepare, poll, check, close callbacks**.
- Stress that **microtasks run between callbacks**, not as a separate phase.
- Explain the **poll phase waiting behavior** — it is where Node "sleeps" efficiently when idle.
- Mention that `setImmediate` is designed to run **right after I/O**, which is why it is preferred over `setTimeout(fn, 0)` for yielding.
