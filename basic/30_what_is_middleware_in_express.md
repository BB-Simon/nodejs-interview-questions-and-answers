# Question 30: What is middleware in Express, and how does the request lifecycle work?

**Difficulty:** Basic

---

## Answer

**Middleware** is a function that runs **during the request-response cycle** and has access to the request (`req`), the response (`res`), and the `next` function.

```javascript
function middleware(req, res, next) { /* ... */ }
```

A middleware can:

1. **Execute code** (logging, timing).
2. **Modify `req` and `res`** (add `req.user`, set headers).
3. **End the request** by sending a response (`res.json(...)`).
4. **Call `next()`** to pass control to the next middleware.
5. **Call `next(error)`** to skip to the error-handling middleware.

If a middleware neither sends a response nor calls `next()`, the request **hangs** until the client times out.

### Types of middleware

| Type | Example |
| --- | --- |
| **Application-level** | `app.use(logger)` |
| **Router-level** | `router.use(authenticate)` |
| **Route-specific** | `app.get('/admin', authenticate, authorize('admin'), handler)` |
| **Built-in** | `express.json()`, `express.urlencoded()`, `express.static()` |
| **Third-party** | `helmet`, `cors`, `compression`, `cookie-parser`, `express-rate-limit` |
| **Error-handling** | `(err, req, res, next) => {}` — exactly **four** parameters |

**Order matters:** middleware runs in the order it is registered with `app.use()` / route definitions.

---

## How it works

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Logger
    participant B as express.json()
    participant A as authenticate
    participant H as Route handler
    participant E as Error handler

    C->>L: GET /api/orders
    L->>B: next()
    B->>A: next()
    alt valid token
        A->>H: req.user set, next()
        H-->>C: 200 res.json(orders)
    else invalid token
        A->>E: next(new UnauthorizedError())
        E-->>C: 401 { error }
    end
    Note over L,C: Logger's res.on('finish') logs status and duration
```

### How to read this diagram

1. The request enters the first registered middleware (logger), which calls `next()`.
2. The body parser reads the body and calls `next()`.
3. `authenticate` either attaches `req.user` and calls `next()`, or calls `next(error)`.
4. On success, the route handler sends the response. On error, Express **skips all normal middleware** and jumps to the error handler.
5. The logger runs code when the response finishes, because it registered a `'finish'` listener on the way in.

---

## Code Example

```javascript
import express from 'express';

const app = express();

// 1. Request ID + logging (application-level)
app.use((req, res, next) => {
  req.id = req.get('x-request-id') ?? crypto.randomUUID();
  res.set('x-request-id', req.id);
  const start = process.hrtime.bigint();

  res.on('finish', () => {
    const ms = Number(process.hrtime.bigint() - start) / 1e6;
    console.log(JSON.stringify({ id: req.id, method: req.method, url: req.originalUrl, status: res.statusCode, ms }));
  });

  next();
});

// 2. Built-in body parser
app.use(express.json());

// 3. Reusable authentication middleware
function authenticate(req, res, next) {
  const header = req.get('authorization') ?? '';
  const token = header.startsWith('Bearer ') ? header.slice(7) : null;

  if (token !== 'valid-demo-token') {
    const error = new Error('Authentication required');
    error.statusCode = 401;
    return next(error); // jump to error handler
  }

  req.user = { id: 'u1', role: 'customer' }; // pass data downstream
  next();
}

// 4. Middleware factory (returns a middleware) for authorization
function authorize(...allowedRoles) {
  return (req, res, next) => {
    if (!allowedRoles.includes(req.user?.role)) {
      const error = new Error('Forbidden');
      error.statusCode = 403;
      return next(error);
    }
    next();
  };
}

// 5. Route-specific middleware chain
app.get('/api/orders', authenticate, (req, res) => {
  res.json({ userId: req.user.id, orders: [] });
});

app.delete('/api/admin/cache', authenticate, authorize('admin'), (req, res) => {
  res.status(204).end();
});

// 6. 404 handler (after all routes)
app.use((req, res) => {
  res.status(404).json({ error: 'Not Found' });
});

// 7. Error handler (last, 4 params)
app.use((err, req, res, next) => {
  const status = err.statusCode ?? 500;
  if (status >= 500) console.error({ requestId: req.id, err });
  res.status(status).json({
    error: status >= 500 ? 'Internal Server Error' : err.message,
    requestId: req.id,
  });
});

app.listen(3000);
```

Test it:

```bash
curl localhost:3000/api/orders                                        # 401
curl -H "Authorization: Bearer valid-demo-token" localhost:3000/api/orders   # 200
curl -X DELETE -H "Authorization: Bearer valid-demo-token" localhost:3000/api/admin/cache  # 403
```

## Code Explanation

- **Middleware 1** creates a request ID (or reuses one from an upstream proxy), returns it in a header, and logs a structured JSON line when the response finishes. It calls `next()` **immediately**; the logging happens later via the event.
- **`authenticate`** demonstrates the two possible outcomes: `next(error)` or attaching `req.user` then `next()`. The `return` before `next(error)` prevents the function from continuing.
- **`authorize(...roles)`** is a **middleware factory** — a function that returns a middleware configured with parameters. This pattern is used by many libraries (`cors(options)`, `rateLimit(options)`).
- Route-level chains (`authenticate, authorize('admin'), handler`) run left to right.
- The **404 handler** must be after all routes; the **error handler** must be last and have exactly 4 parameters, or Express treats it as normal middleware.
- In the error handler, 5xx errors hide internal details from the client but are logged with the request ID for debugging.

---

## Real-World Example

A typical production middleware order:

1. `helmet()` — security headers
2. `cors()` — cross-origin rules
3. Request ID + logging
4. Rate limiting
5. Body parsing (`express.json({ limit })`)
6. Authentication
7. Routes (with validation + authorization per route)
8. 404 handler
9. Error handler

Putting the body parser **after** routes, or authentication **after** the route it should protect, are common bugs.

---

## Interview Tip

- Define middleware as a function with **`(req, res, next)`** that can modify, end, or pass the request on.
- Emphasize **order matters** and **forgetting `next()` hangs the request**.
- Know the **4-parameter error handler** rule.
- Show the **middleware factory** pattern — it signals practical experience.
