# Question 8: What are the call stack and the event loop, and how do they work together?

**Difficulty:** Basic

---

## Answer

### Call stack

The **call stack** is how JavaScript keeps track of which function is currently running.

- When a function is called, a **frame** is **pushed** onto the stack.
- When the function returns, its frame is **popped** off.
- JavaScript can only run the function at the **top** of the stack. There is only **one** call stack per thread.
- If functions call each other forever, the stack overflows: `RangeError: Maximum call stack size exceeded`.

### Event loop

The **event loop** is the mechanism that decides **what to run next** when the call stack is empty. It continuously:

1. Checks whether the call stack is empty.
2. Runs all queued **microtasks** (`process.nextTick` callbacks first, then Promise callbacks).
3. Takes the next ready callback from one of its **queues** (timers, I/O, `setImmediate`, close events).
4. Pushes that callback onto the call stack to run.
5. Repeats.

### Queues

- **Microtask queue:** Promise `.then/.catch/.finally` callbacks, code after `await`, `queueMicrotask()`.
- **`process.nextTick` queue:** Node-specific; runs even before Promise microtasks.
- **Macrotask (callback) queues:** timers (`setTimeout`, `setInterval`), I/O callbacks, `setImmediate`, close callbacks.

**Rule:** the event loop never interrupts running code. A callback only runs when the stack is empty.

---

## How it works

```mermaid
flowchart TD
    A["Call Stack<br/>(currently running JS)"] -->|"stack empty?"| B{"Event Loop"}
    B --> C["1. process.nextTick queue"]
    C --> D["2. Promise microtask queue"]
    D --> E["3. Next macrotask:<br/>timers / I/O / setImmediate / close"]
    E -->|"push callback"| A
    F["Node APIs / libuv / OS<br/>(timers, file system, network)"] -->|"when work completes,<br/>enqueue callback"| E
    A -->|"async call: setTimeout, fs.readFile, fetch"| F
    A -->|"promise resolves"| D
```

### How to read this diagram

1. Your code runs on the **call stack**.
2. When it calls an async API (timer, file read, network), the work is handed to **Node/libuv/OS**, and the function returns immediately.
3. When that work completes, its callback is placed in a **macrotask queue**.
4. When the stack becomes empty, the event loop first drains **nextTick** and **Promise microtasks** completely, then takes the next macrotask.
5. After **each** macrotask callback, microtasks are drained again (behavior since Node 11, matching browsers).

---

## Code Example

Save this as a **CommonJS** file (`event-loop-order.cjs`) and run `node event-loop-order.cjs`:

```javascript
console.log('1: script start');

setTimeout(() => {
  console.log('6: setTimeout (macrotask - timers phase)');
}, 0);

setImmediate(() => {
  console.log('7: setImmediate (macrotask - check phase)');
});

Promise.resolve().then(() => {
  console.log('4: promise.then (microtask)');
});

process.nextTick(() => {
  console.log('3: process.nextTick (runs before promises)');
});

queueMicrotask(() => {
  console.log('5: queueMicrotask (microtask)');
});

console.log('2: script end');
```

Output:

```text
1: script start
2: script end
3: process.nextTick (runs before promises)
4: promise.then (microtask)
5: queueMicrotask (microtask)
6: setTimeout (macrotask - timers phase)
7: setImmediate (macrotask - check phase)
```

## Code Explanation

1. The whole script is itself the first task on the call stack. Synchronous `console.log` calls (`1`, `2`) run immediately.
2. `setTimeout`, `setImmediate`, `.then`, `nextTick`, and `queueMicrotask` only **schedule** callbacks — nothing runs yet.
3. When the script finishes, the stack is empty. Node drains the **nextTick queue** (`3`), then the **Promise microtask queue** in order (`4`, `5`).
4. The event loop then enters its phases. `setTimeout(..., 0)` is in the **timers** phase, `setImmediate` in the **check** phase.

> **ES module caveat:** if you run the same code as an ES module (`.mjs` or `"type": "module"`), you will see `4` and `5` print **before** `3`. The top-level code of an ES module is itself evaluated as part of a Promise job, so the Promise microtask queue is drained before Node gets a chance to process the `nextTick` queue. Inside normal callbacks (request handlers, I/O callbacks) the rule "nextTick before Promises" applies in both module systems.

> **Important caveat:** in the main module, the order of `setTimeout(fn, 0)` vs. `setImmediate` is **not guaranteed**. It depends on whether 1 ms has passed when the loop starts (timers have a minimum delay of 1 ms). It usually prints timeout first but can flip. Inside an I/O callback, `setImmediate` always runs first. This is covered in depth in the intermediate section.

Call stack overflow example:

```javascript
function recurseForever() {
  return recurseForever();
}

try {
  recurseForever();
} catch (error) {
  console.error(error.message); // "Maximum call stack size exceeded"
}
```

---

## Real-World Example

If a request handler does `JSON.parse` on a 200 MB string, that one call occupies the call stack for a long time. The event loop cannot pick up any other callbacks, so health checks time out and the load balancer might mark the instance as unhealthy — even though the server is "running".

---

## Interview Tip

- Draw the diagram: **call stack, Node APIs, macrotask queues, microtask queue, event loop**. Interviewers love whiteboard explanations.
- Know the order: **sync code → nextTick → promises → timers/immediates**.
- Mention the **`setTimeout` vs `setImmediate` non-determinism** in the main module — very few candidates do.
