# Question 1: What is the difference between microtasks and macrotasks in Node.js?

**Difficulty:** Intermediate

---

## Answer

Node.js schedules asynchronous callbacks into two broad categories:

### Macrotasks (tasks)

Callbacks that the **event loop** picks up **one per step in its phases**:

- `setTimeout`, `setInterval` → **timers** phase
- I/O callbacks (network, file system) → **poll** phase
- `setImmediate` → **check** phase
- `'close'` events → **close callbacks** phase

### Microtasks

Callbacks that run **immediately after the currently executing JavaScript finishes**, **before** the event loop moves on to the next macrotask:

- **`process.nextTick` queue** (Node-specific, highest priority)
- **Promise microtask queue** (V8): `.then/.catch/.finally` callbacks, continuations after `await`, `queueMicrotask()`

### The key rules

1. After **every single macrotask callback**, Node drains **all** microtasks: first the entire `nextTick` queue, then the entire Promise queue — and repeats until both are empty.
2. Microtasks added while draining microtasks are also run **in the same drain**. This means microtasks can **starve** the event loop if they keep scheduling more microtasks.
3. Since **Node.js 11**, microtasks run between individual timers/immediates (matching browser behavior). Before Node 11, they ran only between phases.

| | Microtask | Macrotask |
| --- | --- | --- |
| Examples | `nextTick`, Promise callbacks, `queueMicrotask` | timers, I/O, `setImmediate`, close |
| Managed by | Node (`nextTick`) and V8 (Promises) | libuv event loop |
| When it runs | As soon as the call stack is empty, before any other macrotask | When the loop reaches the matching phase |
| Can starve I/O? | **Yes**, if it schedules itself recursively | No, the loop proceeds to other phases |

---

## How it works

```mermaid
flowchart TD
    A["Run one macrotask callback<br/>(e.g. a timer, an I/O callback)"] --> B{"nextTick queue empty?"}
    B -->|no| C["Run ALL nextTick callbacks"]
    C --> B
    B -->|yes| D{"Promise microtask queue empty?"}
    D -->|no| E["Run ALL promise microtasks"]
    E --> B
    D -->|yes| F["Next macrotask in this phase,<br/>or move to next phase"]
    F --> A
```

### How to read this diagram

- After any macrotask, Node checks the **nextTick queue** first and drains it fully.
- Then it drains the **Promise queue**. If a Promise callback schedules a `nextTick`, the loop goes back to the nextTick check (that's why the arrow returns to B).
- Only when both are empty does the event loop continue to the next macrotask.

---

## Code Example

### 1. Microtasks run between timers (Node 11+)

```javascript
// micro-macro.cjs
setTimeout(() => {
  console.log('timeout 1');
  Promise.resolve().then(() => console.log('  promise inside timeout 1'));
  process.nextTick(() => console.log('  nextTick inside timeout 1'));
}, 0);

setTimeout(() => {
  console.log('timeout 2');
}, 0);
```

Output (Node 11+):

```text
timeout 1
  nextTick inside timeout 1
  promise inside timeout 1
timeout 2
```

### 2. Nested scheduling

```javascript
// nested.cjs
Promise.resolve().then(() => {
  console.log('promise 1');
  process.nextTick(() => console.log('nextTick scheduled by promise 1'));
  Promise.resolve().then(() => console.log('promise scheduled by promise 1'));
});

Promise.resolve().then(() => console.log('promise 2'));
setImmediate(() => console.log('immediate'));
```

Output:

```text
promise 1
promise 2
promise scheduled by promise 1
nextTick scheduled by promise 1
immediate
```

### 3. Microtask starvation

```javascript
// starvation.cjs
let count = 0;
setTimeout(() => console.log('timer finally ran after', count, 'microtasks'), 0);

function spin() {
  count += 1;
  if (count < 1_000_000) Promise.resolve().then(spin); // keeps the microtask queue non-empty
}
spin();
```

## Code Explanation

- **Example 1:** after the callback of `timeout 1` finishes, Node drains microtasks (`nextTick` first, then promise) **before** running `timeout 2`. In Node 10 and earlier, both timeouts would have printed first.
- **Example 2:** while the Promise queue is being drained, `promise 1` adds a new promise job (appended to the end of the current Promise queue) and a `nextTick`. V8 keeps draining the Promise queue until empty — so `promise 2` and `promise scheduled by promise 1` run — and only then does Node return to the `nextTick` queue. Finally the loop reaches the check phase for `immediate`.
- **Example 3:** the timer can't run until **one million** microtasks finish, because the microtask queue never becomes empty in between. With `setImmediate(spin)` instead, the timer would get a chance to run between iterations.
- Files use `.cjs` because in an ES module the top-level code runs inside a Promise job, which slightly changes the ordering of top-level `nextTick` vs Promise callbacks.

---

## Real-World Example

A team built a "fast" in-memory job processor that used `Promise.resolve().then(processNext)` to loop through a queue of 200,000 items. During processing, the server's health check (an HTTP request — poll phase) timed out, and Kubernetes restarted the pod. Replacing the loop with batches separated by `setImmediate` let I/O be handled between batches.

---

## Interview Tip

- Clearly list which APIs are **micro** and which are **macro**.
- State the rule: **"all microtasks are drained after every macrotask; nextTick before Promises."**
- Mention **starvation** and the **Node 11 behavior change** — both are strong signals of depth.
- Expect follow-up "predict the output" puzzles — practice them.
