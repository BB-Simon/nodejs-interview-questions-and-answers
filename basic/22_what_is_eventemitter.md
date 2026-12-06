# Question 22: What is EventEmitter, and how do you use it?

**Difficulty:** Basic

---

## Answer

`EventEmitter` is a class from the `node:events` module that implements the **publish/subscribe (observer) pattern**:

- **Listeners** subscribe to a named event with `.on(eventName, listener)`.
- The emitter **publishes** an event with `.emit(eventName, ...args)`.
- Every listener registered for that event is called **synchronously, in the order they were added**.

Many core Node.js objects are EventEmitters: HTTP servers, sockets, streams, child processes, and `process` itself.

### Key methods

| Method | Description |
| --- | --- |
| `on(event, fn)` / `addListener` | Add a listener |
| `once(event, fn)` | Add a listener that runs only once, then is removed |
| `off(event, fn)` / `removeListener` | Remove a specific listener |
| `removeAllListeners(event?)` | Remove all listeners |
| `emit(event, ...args)` | Call all listeners; returns `true` if there were listeners |
| `prependListener(event, fn)` | Add a listener to the **front** |
| `listenerCount(event)` | Count listeners |
| `setMaxListeners(n)` | Change the leak-warning threshold (default 10) |
| `events.once(emitter, event)` | Promise that resolves on the next event |
| `events.on(emitter, event)` | Async iterator over events |

### Important rules

1. **`emit` is synchronous.** It calls listeners immediately, one after another, before returning.
2. **The `'error'` event is special.** If an emitter emits `'error'` and has **no** `'error'` listener, Node **throws** the error and the process crashes.
3. **Memory leaks:** adding listeners repeatedly (e.g., per request) without removing them leaks memory. Node prints `MaxListenersExceededWarning` when more than 10 listeners are added for one event.

---

## How it works

```mermaid
flowchart LR
    S["OrderService.emit('order:created', order)"] --> R{"Listeners registry<br/>Map: eventName -> [listeners]"}
    R --> L1["1. sendConfirmationEmail(order)"]
    R --> L2["2. updateAnalytics(order)"]
    R --> L3["3. reserveInventory(order)"]
```

Internally, the emitter keeps an object mapping event names to arrays of listener functions. `emit` looks up the array and calls each function in order with the same arguments. Because this is synchronous, a slow listener delays the code that called `emit`.

---

## Code Example

```javascript
// order-events.mjs
import { EventEmitter, once } from 'node:events';

class OrderService extends EventEmitter {
  #orders = new Map();

  createOrder(customerEmail, items) {
    if (!items.length) {
      // Report problems through the 'error' event
      this.emit('error', new Error('Order must contain at least one item'));
      return null;
    }

    const order = { id: crypto.randomUUID(), customerEmail, items, createdAt: new Date() };
    this.#orders.set(order.id, order);
    this.emit('order:created', order);
    return order;
  }
}

const orders = new OrderService();

// Listener 1: email
orders.on('order:created', (order) => {
  console.log(`Email queued for ${order.customerEmail}`);
});

// Listener 2: async work - don't block emit; handle errors yourself
orders.on('order:created', (order) => {
  updateAnalytics(order).catch((error) => console.error('Analytics failed:', error.message));
});

// Runs only for the first order
orders.once('order:created', () => console.log('First order of the day!'));

// Required: handle errors or the process crashes
orders.on('error', (error) => console.error('OrderService error:', error.message));

async function updateAnalytics(order) {
  await new Promise((resolve) => setTimeout(resolve, 10));
  console.log(`Analytics updated for order ${order.id.slice(0, 8)}`);
}

console.log('Before createOrder');
orders.createOrder('ava@example.com', [{ sku: 'BOOK-1', qty: 1 }]);
console.log('After createOrder');
orders.createOrder('liam@example.com', []);

// Wait for an event with a Promise
setTimeout(() => orders.createOrder('mia@example.com', [{ sku: 'PEN', qty: 2 }]), 50);
const [nextOrder] = await once(orders, 'order:created');
console.log('Awaited order for', nextOrder.customerEmail);
```

Output:

```text
Before createOrder
Email queued for ava@example.com
First order of the day!
After createOrder
OrderService error: Order must contain at least one item
Analytics updated for order 1a2b3c4d
Email queued for mia@example.com
Awaited order for mia@example.com
Analytics updated for order 5e6f7a8b
```

## Code Explanation

- `class OrderService extends EventEmitter` — inheriting gives the class `on`, `emit`, etc.
- `#orders` is a private class field — internal state that outside code cannot access.
- `"After createOrder"` prints **after** the listeners' output, proving `emit` is **synchronous**.
- The analytics listener starts an async task but doesn't make `emit` wait. Since `emit` ignores returned Promises, we attach `.catch` to avoid an unhandled rejection.
- `once` registers a listener that is automatically removed after the first call.
- The `'error'` listener prevents a crash when we emit an error.
- `events.once(emitter, name)` returns a Promise resolving to the array of emitted arguments — useful with `await`.

### Preventing leaks

```javascript
function waitForReady(emitter) {
  return new Promise((resolve) => {
    const onReady = () => {
      emitter.off('ready', onReady); // clean up (or simply use once)
      resolve();
    };
    emitter.on('ready', onReady);
  });
}
```

---

## Real-World Example

- Decoupling modules inside a monolith: `user.registered` triggers a welcome email, a CRM sync, and an audit log without the registration code knowing about them.
- Listening to stream events (`data`, `end`, `error`), server events (`connection`, `close`), and process events (`SIGTERM`).
- **Limitation:** in-process events are lost if the process crashes. For reliable cross-service events, use a message broker (RabbitMQ, Kafka).

---

## Interview Tip

- Stress that **`emit` is synchronous** — many candidates think it's async.
- Mention the **`'error'` event crash behavior** and **`MaxListenersExceededWarning`** as a leak signal.
- Know `once`, `off`, and the Promise helper `events.once`.
