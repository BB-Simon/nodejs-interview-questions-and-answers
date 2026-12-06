# Question 18: How does Express middleware work internally, and how does execution order affect behavior?

**Difficulty:** Intermediate

---

## Answer

### Internals

An Express application (and every `Router`) holds an ordered **stack of layers**. Each layer has:

- a **path matcher** (e.g., `/api`, `/users/:id`, or "any path" for `app.use(fn)`),
- an optional **HTTP method** (for `app.get`, `app.post`...),
- a **handler function**.

When a request arrives, Express calls an internal `next()` function that walks the stack **from the top**:

1. Find the next layer whose path (and method) matches.
2. If the request currently carries an **error**, skip normal handlers and only run **error handlers** (functions with 4 parameters).
3. If there's **no error**, skip error handlers and run normal handlers (3 parameters or fewer).
4. Call the handler with `(req, res, next)` — or `(err, req, res, next)`.
5. The handler either **sends a response** (chain ends), calls **`next()`** (continue), calls **`next(err)`** (switch to error mode), or calls **`next('route')`** (skip remaining handlers of the current route) / **`next('router')`** (exit the current router).

**Express detects error handlers by `function.length === 4`.** That's why you must declare all four parameters even if you don't use `next`.

### Execution order consequences

- Middleware runs in **registration order**. `app.use(auth)` placed after a route does not protect that route.
- **Mounted routers** (`app.use('/api', router)`) strip the mount path: inside the router, `req.url` is relative (`req.baseUrl` holds `/api`).
- A middleware can run code **after** the downstream handlers by listening to `res.on('finish')` (Express has no built-in "after" phase like Koa's `await next()`).
- If a middleware never calls `next()` or sends a response, the request **hangs**.

---

## How it works

```mermaid
flowchart TD
    Req["Request: POST /api/orders"] --> L1["Layer 1: helmet()"]
    L1 -->|"next()"| L2["Layer 2: express.json()"]
    L2 -->|"next()"| L3["Layer 3: requestLogger"]
    L3 -->|"next()"| R["Layer 4: router mounted at /api"]
    subgraph Router["/api router stack"]
        R1["authenticate"] -->|"next()"| R2["GET /orders<br/>(method mismatch: skipped)"]
        R2 --> R3["POST /orders: validate"]
        R3 -->|"next()"| R4["POST /orders: createOrder"]
    end
    R --> R1
    R4 -->|"res.status(201).json()"| Done["Response sent"]
    R1 -->|"next(err)"| EH["Error handler<br/>(4 params)"]
    R3 -->|"next(err)"| EH
    R4 -->|"throw / rejected promise"| EH
    EH --> Done
```

### How to read this diagram

- Layers are checked **top to bottom**. Non-matching layers (wrong method or path) are skipped.
- `next()` moves to the next matching layer; `next(err)` jumps past all normal layers to the first error handler.
- Inside the router, the same process repeats on the router's own stack.

---

## Code Example

### Order matters: a common bug

```javascript
import express from 'express';
const app = express();

app.get('/admin/stats', (req, res) => res.json({ secret: 42 })); // ❌ registered BEFORE auth

app.use(authenticate); // too late for /admin/stats

app.get('/admin/users', (req, res) => res.json([])); // ✅ protected
```

### A full example demonstrating ordering, `next('route')`, and "after" logic

```javascript
import express from 'express';

const app = express();
const log = (...args) => console.log(...args);

// 1. Runs for every request, adds timing "after" the response
app.use((req, res, next) => {
  const start = performance.now();
  log('1. timing: start');
  res.on('finish', () => log(`6. timing: finished ${res.statusCode} in ${(performance.now() - start).toFixed(1)}ms`));
  next();
});

// 2. Body parser
app.use(express.json());

// 3. Router-level middleware
const api = express.Router();

api.use((req, res, next) => {
  log(`2. api router: baseUrl=${req.baseUrl} url=${req.url}`);
  next();
});

// 4. Route with multiple handlers; next('route') skips to the next matching route
api.get(
  '/products/:id',
  (req, res, next) => {
    log('3. check if id is "featured"');
    if (req.params.id === 'featured') return next('route');
    next();
  },
  (req, res) => {
    log('4. regular product handler');
    res.json({ id: req.params.id });
  },
);

api.get('/products/featured', (req, res) => {
  log('4. featured handler');
  res.json({ featured: true });
});

// 5. Async handler error (Express 5 forwards rejections automatically)
api.post('/orders', async (req, res) => {
  if (!Array.isArray(req.body?.items)) {
    throw Object.assign(new Error('items must be an array'), { status: 400 });
  }
  res.status(201).json({ id: crypto.randomUUID() });
});

app.use('/api', api);

// 6. 404 then error handler
app.use((req, res) => res.status(404).json({ error: 'Not Found' }));

// eslint-disable-next-line no-unused-vars
app.use((err, req, res, next) => {
  log('5. error handler:', err.message);
  res.status(err.status ?? 500).json({ error: err.status ? err.message : 'Internal Server Error' });
});

app.listen(3000);
```

Requests and logs:

```text
GET /api/products/7         -> 1, 2 (baseUrl=/api url=/products/7), 3, 4 regular, 6 (200)
GET /api/products/featured  -> 1, 2, 3, 4 featured, 6 (200)
POST /api/orders {}         -> 1, 2, 5 error handler, 6 (400)
```

## Code Explanation

- **Timing middleware** shows how to run logic after the response: the `'finish'` event fires when the response has been handed to the OS. It always logs last (`6`).
- Inside the `/api` router, `req.baseUrl` is `/api` and `req.url` is the remaining path — routers are **mountable** and unaware of their prefix.
- **`next('route')`** skips the remaining callbacks of the current route (`regular product handler`) and continues to the **next route** that matches — the `featured` route. This is useful for conditional routing.
- **Async errors:** in Express 5, the rejected Promise from the `async` handler is passed to the error handler automatically. In Express 4 you'd need `try/catch` + `next(err)`.
- The error handler has **four parameters**; the ESLint comment acknowledges `next` is unused but required for Express to recognize it.

---

## Real-World Example

A team added `app.use(rateLimiter)` at the bottom of `app.js`. Because all routes were registered above it, the limiter **never ran** for real requests — only for unknown URLs. Login brute-force protection silently didn't work until a security audit caught it. Many teams now write a test that asserts security middleware runs on sensitive routes.

---

## Interview Tip

- Explain the **layer stack + `next()` walker** model and **error mode switching**.
- Mention **`fn.length === 4`** as how Express identifies error handlers.
- Know `next('route')`, `req.baseUrl`, and how to run "after" logic with `res.on('finish')`.
- Contrast with **Koa's onion model** (`await next()` lets middleware run code after downstream handlers naturally).
