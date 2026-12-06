# Question 33: How do you implement centralized error handling in Express?

**Difficulty:** Basic

---

## Answer

**Centralized error handling** means all errors in the application flow into **one error-handling middleware**, which decides the status code, formats the response, and logs the error. Route handlers don't need to build error responses themselves; they just **throw** or call **`next(error)`**.

### Benefits

- **Consistent error format** for clients.
- **No duplicated `try/catch` + `res.status(500)` code** in every route.
- **One place for logging**, monitoring (e.g., Sentry), and hiding internal details.
- **Security:** stack traces and database messages are never leaked to clients.

### How errors reach the error handler

| Situation | Express 4 | Express 5 |
| --- | --- | --- |
| Synchronous `throw` in handler | Caught automatically | Caught automatically |
| `next(error)` | Works | Works |
| Rejected Promise / `throw` in `async` handler | **Not caught** — needs `try/catch` + `next(err)` or a wrapper | **Caught automatically** |
| Error in a callback (e.g., `setTimeout`) | Not caught — must call `next(err)` | Not caught — must call `next(err)` |

### Error handler rules

- Must have **exactly four parameters**: `(err, req, res, next)`.
- Must be registered **after** all routes and other middleware.
- If headers were already sent, delegate to Express's default handler with `next(err)` (it closes the connection).

---

## How it works

```mermaid
flowchart TD
    R["Route handler / middleware"] -->|"throw err (sync)"| EH
    R -->|"next(err)"| EH
    R -->|"async rejection (Express 5)"| EH
    R -->|"res.json() success"| OK["Response sent"]
    EH["Central error handler<br/>(err, req, res, next)"] --> K{"Known AppError?"}
    K -->|"yes: 4xx"| C["Respond with status + safe message"]
    K -->|"no: unknown"| U["Log full error + stack<br/>Respond 500 generic message"]
    C --> L["Log at warn level"]
```

**How to read it:** every failure path leads to one handler. The handler distinguishes **expected (operational) errors** — which have a status code and a safe message — from **unexpected errors** (bugs), which are logged in full while the client only gets a generic 500.

---

## Code Example

```javascript
// errors.js
export class AppError extends Error {
  constructor(message, { statusCode = 500, code = 'INTERNAL_ERROR', details } = {}) {
    super(message);
    this.name = this.constructor.name;
    this.statusCode = statusCode;
    this.code = code;
    this.details = details;
    this.isOperational = true;
  }
}

export class NotFoundError extends AppError {
  constructor(resource = 'Resource') {
    super(`${resource} not found`, { statusCode: 404, code: 'NOT_FOUND' });
  }
}

export class ValidationError extends AppError {
  constructor(details) {
    super('Validation failed', { statusCode: 400, code: 'VALIDATION_ERROR', details });
  }
}
```

```javascript
// app.js
import express from 'express';
import { AppError, NotFoundError, ValidationError } from './errors.js';

const app = express();
app.use(express.json());

// Fake data layer
const db = {
  async findUser(id) {
    if (id === 'crash') throw new Error('connection terminated unexpectedly'); // simulated DB failure
    return id === '1' ? { id: '1', name: 'Ava' } : null;
  },
};

// Express 5: async errors are forwarded automatically
app.get('/users/:id', async (req, res) => {
  const user = await db.findUser(req.params.id);
  if (!user) throw new NotFoundError('User');
  res.json(user);
});

app.post('/users', (req, res) => {
  const { email } = req.body ?? {};
  if (typeof email !== 'string' || !email.includes('@')) {
    throw new ValidationError([{ field: 'email', message: 'A valid email is required' }]);
  }
  res.status(201).json({ id: crypto.randomUUID(), email });
});

// 404 for unknown routes -> forwarded to the error handler
app.use((req, res, next) => next(new NotFoundError('Route')));

// Central error handler (must be last, 4 params)
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);

  // Body-parser JSON syntax errors have status 400 and type 'entity.parse.failed'
  if (err.type === 'entity.parse.failed') {
    err = new AppError('Malformed JSON body', { statusCode: 400, code: 'INVALID_JSON' });
  }

  const isKnown = err instanceof AppError;
  const statusCode = isKnown ? err.statusCode : 500;

  if (statusCode >= 500) {
    console.error({ msg: 'Unhandled error', method: req.method, url: req.originalUrl, err });
  } else {
    console.warn({ msg: err.message, code: err.code, url: req.originalUrl });
  }

  res.status(statusCode).json({
    error: {
      code: isKnown ? err.code : 'INTERNAL_ERROR',
      message: isKnown ? err.message : 'Something went wrong',
      ...(err.details && { details: err.details }),
    },
  });
});

export default app;
```

**For Express 4**, wrap async handlers so rejections reach `next`:

```javascript
const asyncHandler = (fn) => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

app.get('/users/:id', asyncHandler(async (req, res) => {
  const user = await db.findUser(req.params.id);
  if (!user) throw new NotFoundError('User');
  res.json(user);
}));
```

## Code Explanation

- **`AppError`** is the base class for expected errors. It holds `statusCode`, a machine-readable `code` (clients can switch on `code` instead of parsing messages), and optional `details`.
- `this.name = this.constructor.name` makes logs show `NotFoundError` instead of `Error`.
- **Subclasses** (`NotFoundError`, `ValidationError`) make route code short and readable: `throw new NotFoundError('User')`.
- In `/users/:id`, a database failure (`id === 'crash'`) is an **unknown** error → logged in full, client gets a generic 500 without the internal message "connection terminated unexpectedly".
- The unknown-route middleware calls `next(new NotFoundError('Route'))`, so even 404s use the same format.
- `res.headersSent` check: if streaming already started, we can't send JSON, so we let Express's default handler close the connection.
- `entity.parse.failed` comes from Express's JSON parser when the body isn't valid JSON — we convert it to a clean 400.
- **`asyncHandler`** (Express 4): `Promise.resolve(fn(...)).catch(next)` forwards any rejection to the error handler.

---

## Real-World Example

Client responses become consistent across the whole API:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [{ "field": "email", "message": "A valid email is required" }]
  }
}
```

The frontend shows field-level messages from `details`, while the 500s are reported to Sentry/Datadog with the full stack trace and request ID.

---

## Interview Tip

- Mention: **custom error classes + one 4-parameter error middleware registered last**.
- Know **Express 4 vs 5** behavior for async errors — a very common question.
- Emphasize **never leaking stack traces or DB errors** to clients.
- Distinguish **operational errors (4xx, expected)** from **programmer errors (500, bugs)**.
