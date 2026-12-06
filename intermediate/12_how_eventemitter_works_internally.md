# Question 12: How does EventEmitter work internally, and what are its common pitfalls?

**Difficulty:** Intermediate

---

## Answer

### Internal structure

An `EventEmitter` is simpler than many people expect. Internally it stores:

- **`_events`** — an object (created with no prototype) mapping **event names → listener(s)**. For a single listener it stores the function directly; for more, an **array**.
- **`_eventsCount`** — number of event names with listeners.
- **`_maxListeners`** — the leak-warning threshold (default **10** per event).

### What `emit(name, ...args)` does

1. Looks up `_events[name]`.
2. If `name === 'error'` and there are **no listeners**, it **throws** the error (or a generic `ERR_UNHANDLED_ERROR`).
3. Copies the listener array (so listeners added/removed during emit don't affect the current emit).
4. Calls each listener **synchronously**, in order, with `this` set to the emitter (for normal functions).
5. Returns `true` if there were listeners, `false` otherwise.

There is **no queue and no async behavior** in `emit` itself.

### `once` internals

`once(name, fn)` registers a **wrapper** function. When called, the wrapper first removes itself, then calls `fn`. That's why `off(name, fn)` still works for `once` listeners — Node stores a reference to the original function on the wrapper.

### Common pitfalls

| Pitfall | Consequence | Fix |
| --- | --- | --- |
| No `'error'` listener | Process crashes on `emit('error')` | Always add an `'error'` listener |
| Adding listeners per request to a long-lived emitter | **Memory leak**, `MaxListenersExceededWarning` | Use `once`, remove listeners, or use `AbortSignal` |
| Async listener that throws | **Unhandled rejection** — `emit` ignores returned Promises | `try/catch` inside or `captureRejections: true` |
| Slow synchronous listener | Delays the emitter's caller and blocks the event loop | Keep listeners fast; offload heavy work |
| Arrow functions and `this` | `this` is not the emitter | Use regular functions or capture the emitter explicitly |
| Throwing inside a listener | Stops remaining listeners; exception propagates to `emit()` caller | Handle errors inside listeners |

---

## How it works

```mermaid
flowchart TD
    E["emitter.emit('order', data)"] --> L{"_events['order']<br/>exists?"}
    L -->|"no and name is 'error'"| T["throw error -> crash<br/>if uncaught"]
    L -->|"no"| F["return false"]
    L -->|"yes"| C["copy listener array"]
    C --> L1["call listener 1 (sync)"]
    L1 --> L2["call listener 2 (sync)"]
    L2 --> L3["call once-wrapper:<br/>remove itself, then call fn"]
    L3 --> R["return true"]
```

---

## Code Example

### A minimal EventEmitter implementation (to show the internals)

```javascript
class MiniEmitter {
  #events = new Map(); // eventName -> array of listeners

  on(name, listener) {
    const listeners = this.#events.get(name) ?? [];
    listeners.push(listener);
    this.#events.set(name, listeners);
    if (listeners.length > 10) {
      console.warn(`Possible memory leak: ${listeners.length} listeners for "${String(name)}"`);
    }
    return this; // allow chaining
  }

  once(name, listener) {
    const wrapper = (...args) => {
      this.off(name, wrapper);
      listener.apply(this, args);
    };
    wrapper.original = listener; // lets off(name, listener) find it
    return this.on(name, wrapper);
  }

  off(name, listener) {
    const listeners = this.#events.get(name);
    if (!listeners) return this;
    const index = listeners.findIndex((l) => l === listener || l.original === listener);
    if (index !== -1) listeners.splice(index, 1);
    if (listeners.length === 0) this.#events.delete(name);
    return this;
  }

  emit(name, ...args) {
    const listeners = this.#events.get(name);
    if (!listeners || listeners.length === 0) {
      if (name === 'error') throw args[0] instanceof Error ? args[0] : new Error('Unhandled error');
      return false;
    }
    for (const listener of [...listeners]) listener.apply(this, args); // copy: safe if modified during emit
    return true;
  }
}
```

### Pitfall: listener leak per request

```javascript
import { EventEmitter, once } from 'node:events';

const configEvents = new EventEmitter(); // long-lived, app-wide

// ❌ Each request adds a listener that is never removed
app.get('/wait-for-config', (req, res) => {
  configEvents.on('reloaded', () => res.json({ reloaded: true }));
});

// ✅ Use events.once with an AbortSignal tied to the request lifecycle
app.get('/wait-for-config-safe', async (req, res) => {
  const controller = new AbortController();
  req.on('close', () => controller.abort()); // client went away -> remove listener
  try {
    await once(configEvents, 'reloaded', { signal: controller.signal });
    res.json({ reloaded: true });
  } catch (error) {
    if (error.name !== 'AbortError') throw error;
  }
});
```

### Pitfall: async listeners and rejections

```javascript
import { EventEmitter } from 'node:events';

// captureRejections routes rejected promises from listeners to the 'error' event
const bus = new EventEmitter({ captureRejections: true });

bus.on('user.created', async (user) => {
  await sendWelcomeEmail(user); // if this rejects...
});

bus.on('error', (error) => {
  console.error('Listener failed:', error.message); // ...it ends up here instead of crashing
});
```

## Code Explanation

- **`MiniEmitter`** shows the core idea: a map of arrays, synchronous calls in `emit`, a self-removing wrapper for `once`, and the special `'error'` behavior. The real implementation adds optimizations (storing a single function without an array), `prependListener`, `newListener`/`removeListener` events, and symbol support.
- **Copying the array** in `emit` ensures that a `once` listener removing itself during iteration doesn't cause the next listener to be skipped.
- **Leak example:** every request adds a closure that holds `res`. If `reloaded` rarely fires, thousands of closures (and their `res` objects) stay in memory. `events.once` with an `AbortSignal` removes the listener automatically when the client disconnects.
- **`captureRejections: true`** makes the emitter attach a `.catch` to Promises returned by listeners and emit `'error'` instead of producing an unhandled rejection.

---

## Real-World Example

A Socket.IO chat service registered a listener on a global Redis pub/sub emitter for **every connected socket** and forgot to remove it on disconnect. After a day, memory reached 2 GB and the logs showed `MaxListenersExceededWarning: 11 message listeners added`. The fix was removing listeners in the `disconnect` handler.

---

## Interview Tip

- Explain that `EventEmitter` is **a map of event names to arrays of functions, called synchronously**.
- Name **three pitfalls**: missing `'error'` listener, listener leaks, async listener rejections.
- Mention `MaxListenersExceededWarning` as a **warning sign of leaks**, and that raising `setMaxListeners` just hides the symptom unless many listeners are legitimate.
