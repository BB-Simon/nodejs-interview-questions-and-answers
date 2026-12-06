# Question 11: What is callback hell, and how do you avoid it?

**Difficulty:** Basic

---

## Answer

**Callback hell** (also called the "pyramid of doom") happens when several asynchronous operations depend on each other and each one is nested inside the callback of the previous one. The code drifts to the right and becomes:

- **Hard to read** — the logic is buried in indentation.
- **Hard to handle errors** — every level needs its own `if (error)` check.
- **Hard to maintain** — adding a step or running steps in parallel is painful.
- **Easy to break** — forgetting a `return` or calling a callback twice causes subtle bugs.

### How to avoid it

1. **Use Promises and `async/await`** (the modern standard solution).
2. **Use promise-based APIs** — `fs/promises`, `timers/promises`, `stream/promises`, database drivers with Promise support.
3. **Use `util.promisify`** to convert old callback APIs.
4. **Split code into small named functions** instead of anonymous nested callbacks.
5. **Run independent operations in parallel** with `Promise.all` / `Promise.allSettled`.

---

## How it works

```mermaid
flowchart LR
    subgraph Hell["Callback hell"]
        A1["getUser(cb)"] --> A2["getOrders(cb)"]
        A2 --> A3["getPayment(cb)"]
        A3 --> A4["sendEmail(cb)"]
        A1 -.->|"error check"| E1["handle error"]
        A2 -.->|"error check"| E2["handle error"]
        A3 -.->|"error check"| E3["handle error"]
    end
    subgraph Flat["async/await"]
        B1["await getUser()"] --> B2["await getOrders()"]
        B2 --> B3["await getPayment()"]
        B3 --> B4["await sendEmail()"]
        B4 --> BE["one try/catch<br/>for all errors"]
    end
```

**How to read it:** with callbacks, each step has its own error branch. With `async/await`, the steps read top-to-bottom like synchronous code, and one `try/catch` handles any failure.

---

## Code Example

### The problem

```javascript
// Callback hell: process an order
getUser(userId, (err, user) => {
  if (err) return handleError(err);
  getCart(user.id, (err, cart) => {
    if (err) return handleError(err);
    chargeCard(user.paymentMethodId, cart.total, (err, payment) => {
      if (err) return handleError(err);
      createOrder(user.id, cart, payment.id, (err, order) => {
        if (err) return handleError(err);
        sendConfirmationEmail(user.email, order, (err) => {
          if (err) return handleError(err);
          console.log('Order completed:', order.id);
        });
      });
    });
  });
});
```

### The solution with async/await

```javascript
async function checkout(userId) {
  try {
    const user = await getUser(userId);
    const cart = await getCart(user.id);
    const payment = await chargeCard(user.paymentMethodId, cart.total);
    const order = await createOrder(user.id, cart, payment.id);

    // Email failure should not fail the whole checkout
    sendConfirmationEmail(user.email, order).catch((error) =>
      console.error('Email failed, will retry later:', error.message),
    );

    return order;
  } catch (error) {
    console.error('Checkout failed:', error.message);
    throw error; // let the caller (e.g. an Express error handler) respond
  }
}
```

### Running independent work in parallel

```javascript
async function getDashboard(userId) {
  // These three calls don't depend on each other -> run them concurrently
  const [profile, orders, notifications] = await Promise.all([
    getProfile(userId),
    getRecentOrders(userId),
    getNotifications(userId),
  ]);

  return { profile, orders, notifications };
}
```

### Converting a callback function

```javascript
import { promisify } from 'node:util';
import legacyDb from './legacy-db.js'; // exposes legacyDb.query(sql, cb)

const query = promisify(legacyDb.query).bind(legacyDb);
const rows = await query('SELECT id, email FROM users WHERE active = true');
```

## Code Explanation

- In the callback version, each step can only start inside the previous callback, so the nesting grows with every step. Error handling is repeated five times.
- In `checkout`, each `await` pauses the function until the Promise settles, so the code reads top to bottom. Any rejected Promise jumps straight to the single `catch`.
- The email is intentionally **not awaited**, and its rejection is handled with `.catch` so it cannot become an unhandled rejection. This is a business decision: the order is valid even if the email fails.
- `Promise.all` starts all three calls at once. Total time ≈ the slowest call, not the sum. If any one rejects, `Promise.all` rejects.
- `promisify(legacyDb.query).bind(legacyDb)` keeps the correct `this` value, which many callback-style methods need.

---

## Real-World Example

Migrating an old Express codebase from the `request` library (callback-based, now deprecated) to `fetch` or `undici` usually removes several levels of nesting per route and makes error handling consistent through a single error middleware.

---

## Interview Tip

- Show both the **problem** and **at least two solutions** (async/await and named functions/promisify).
- Mention **`Promise.all` for parallel work** — a common mistake is awaiting independent calls one after another, which makes the code slower.
- Point out that async/await is built on Promises — it doesn't replace them.
