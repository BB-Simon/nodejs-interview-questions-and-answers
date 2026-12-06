# Question 3: How does Promise execution order work? Predict the output of async code.

**Difficulty:** Intermediate

---

## Answer

"Predict the output" questions test whether you understand **exactly when** code runs. The rules:

1. **Synchronous code runs first**, top to bottom, including:
   - The **executor** of `new Promise((resolve) => { ... })` — it runs **immediately**.
   - The body of an `async` function **up to its first `await`**.
2. **`.then/.catch/.finally` callbacks are microtasks.** They are queued only when the Promise is **settled**, and run after the current synchronous code.
3. **`await x`** suspends the async function. The rest of the function becomes a microtask that runs after `x` settles.
   - Awaiting an already-resolved value takes **1 microtask tick**.
   - Awaiting a **native promise** takes 1 tick (since V8 7.2 / Node 12 optimization).
   - **Returning a Promise from a `.then` callback** or from an `async` function adds **extra ticks** (about 2), because the outer promise must "adopt" the inner promise's state.
4. Microtasks are processed **FIFO** (first in, first out) — the order in which they were queued.
5. **`process.nextTick`** callbacks run before Promise microtasks (in CommonJS and inside callbacks).
6. **Macrotasks** (`setTimeout`, `setImmediate`, I/O) run only after **all** microtasks are drained.

---

## How it works

```mermaid
sequenceDiagram
    participant S as Sync code (call stack)
    participant M as Microtask queue
    participant T as Macrotask queues

    S->>S: run script top to bottom
    S->>M: queue .then callbacks of settled promises
    S->>T: queue setTimeout callback
    Note over S: script ends, stack empty
    M->>S: run microtask 1 (may queue more microtasks)
    M->>S: run microtask 2 ...
    Note over M: queue empty
    T->>S: run first macrotask
    S->>M: drain microtasks again
```

---

## Code Example

### Puzzle 1: the classic

```javascript
// puzzle1.cjs
console.log('A');

setTimeout(() => console.log('B'), 0);

new Promise((resolve) => {
  console.log('C');           // executor runs synchronously
  resolve();
  console.log('D');           // still synchronous, resolve() doesn't stop execution
}).then(() => console.log('E'));

(async () => {
  console.log('F');           // sync until the first await
  await null;
  console.log('G');           // microtask
})();

process.nextTick(() => console.log('H'));

console.log('I');
```

**Output:** `A C D F I H E G B`

### Puzzle 2: chaining vs separate handlers

```javascript
// puzzle2.cjs
Promise.resolve()
  .then(() => console.log('1'))
  .then(() => console.log('2'))
  .then(() => console.log('3'));

Promise.resolve()
  .then(() => console.log('a'))
  .then(() => console.log('b'))
  .then(() => console.log('c'));
```

**Output:** `1 a 2 b 3 c`

### Puzzle 3: async function returning a promise

```javascript
// puzzle3.cjs
async function getValue() {
  return Promise.resolve('value'); // returning a promise adds extra ticks
}

getValue().then((v) => console.log('1:', v));

Promise.resolve()
  .then(() => console.log('2: tick 1'))
  .then(() => console.log('3: tick 2'))
  .then(() => console.log('4: tick 3'));
```

**Output:**

```text
2: tick 1
3: tick 2
1: value
4: tick 3
```

### Puzzle 4: error flow

```javascript
// puzzle4.cjs
Promise.reject(new Error('boom'))
  .then(() => console.log('then 1'))          // skipped
  .catch((error) => {
    console.log('catch:', error.message);
    return 'recovered';
  })
  .then((value) => console.log('then 2:', value))
  .finally(() => console.log('finally'));
```

**Output:** `catch: boom`, `then 2: recovered`, `finally`

## Code Explanation

**Puzzle 1, step by step:**

1. `A` — sync.
2. `setTimeout` queues `B` as a macrotask.
3. Executor runs: `C`, `resolve()` (queues `E`), `D`.
4. Async IIFE: `F` sync, `await null` queues the continuation `G`.
5. `nextTick` queues `H` in the nextTick queue.
6. `I` — sync. Script ends.
7. nextTick queue: `H`.
8. Promise queue (FIFO): `E`, then `G`.
9. Macrotask: `B`.

**Puzzle 2:** each `.then` returns a **new** promise that is resolved only when its callback finishes. So `2` can only be queued after `1` runs. The two chains interleave: `1` and `a` are queued first; running `1` queues `2`; running `a` queues `b`; and so on.

**Puzzle 3:** when an `async` function returns a Promise, the returned promise has to **adopt** it: V8 schedules a `PromiseResolveThenableJob`, which then calls `.then` on the inner promise, which then resolves the outer promise — about **2 extra ticks**. So `1: value` appears after `tick 2`. Writing `return 'value'` (no inner Promise) would print `1: value` first. This is why `return await promise` vs `return promise` can differ in timing (and why `return await` is needed inside `try/catch` to catch rejections).

**Puzzle 4:** a rejection skips `.then` handlers until a `.catch`. Returning a value from `.catch` **recovers** the chain — the next `.then` receives `'recovered'`. `.finally` runs regardless and passes the value through.

---

## Real-World Example

Understanding ordering prevents real bugs:

```javascript
// ❌ Bug: response sent before the user is saved
app.post('/users', (req, res) => {
  let saved;
  userRepo.save(req.body).then((user) => { saved = user; });
  res.status(201).json(saved); // undefined! .then hasn't run yet
});

// ✅ Fix
app.post('/users', async (req, res) => {
  const saved = await userRepo.save(req.body);
  res.status(201).json(saved);
});
```

---

## Interview Tip

- Walk through puzzles **out loud**, labeling each line as *sync*, *nextTick*, *microtask*, or *macrotask*.
- Remember: **executor = sync**, **code before first `await` = sync**, **`resolve()` doesn't stop execution**.
- Mention that exact tick counts for promise adoption are **engine implementation details** — production code should never depend on them. Interviewers appreciate this caveat.
