# Question 16: How and why do you create custom error classes in Node.js?

**Difficulty:** Intermediate

---

## Answer

**Custom error classes** extend the built-in `Error` to represent **specific failure types** in your application, such as `NotFoundError`, `ValidationError`, `PaymentDeclinedError`, or `ExternalServiceError`.

### Why use them

1. **Reliable identification:** `error instanceof NotFoundError` or `error.code === 'NOT_FOUND'` is far more robust than checking `error.message.includes('not found')`.
2. **Carry structured data:** HTTP status, machine-readable code, validation details, retryability, the original cause.
3. **Centralized handling:** an Express error handler can map error types to responses automatically.
4. **Better logs:** `error.name` shows `PaymentDeclinedError` instead of `Error`.
5. **Separate operational from programmer errors:** an `isOperational` flag decides whether to respond normally or alert/crash.

### Best practices

- Always call **`super(message, { cause })`** and set **`this.name`**.
- Use the standard **`cause`** option (ES2022, Node 16.9+) to **wrap** lower-level errors without losing them.
- Add a stable **`code`** string (clients and logs rely on it; messages may change).
- Keep classes **domain-focused**; don't create a class for every possible situation.
- Don't put sensitive information in messages that might be sent to clients.

---

## How it works

```mermaid
classDiagram
    Error <|-- AppError
    AppError <|-- ValidationError
    AppError <|-- NotFoundError
    AppError <|-- ConflictError
    AppError <|-- ExternalServiceError
    class AppError {
        +string name
        +string code
        +number statusCode
        +boolean isOperational
        +unknown cause
    }
    class ValidationError {
        +array details
    }
    class ExternalServiceError {
        +string service
        +boolean retryable
    }
```

**How to read it:** all application errors inherit from `AppError`, which inherits from `Error`. The error handler checks `instanceof AppError` to recognize expected errors; subclasses add fields specific to their situation.

---

## Code Example

```javascript
// errors.js
export class AppError extends Error {
  constructor(message, { code = 'INTERNAL_ERROR', statusCode = 500, isOperational = true, cause } = {}) {
    super(message, { cause });
    this.name = new.target.name; // the actual subclass name
    this.code = code;
    this.statusCode = statusCode;
    this.isOperational = isOperational;
  }

  toJSON() {
    // What is safe to send to clients
    return { code: this.code, message: this.message };
  }
}

export class ValidationError extends AppError {
  constructor(details) {
    super('Request validation failed', { code: 'VALIDATION_ERROR', statusCode: 400 });
    this.details = details;
  }

  toJSON() {
    return { ...super.toJSON(), details: this.details };
  }
}

export class NotFoundError extends AppError {
  constructor(resource, id) {
    super(`${resource} with id "${id}" was not found`, { code: 'NOT_FOUND', statusCode: 404 });
  }
}

export class ConflictError extends AppError {
  constructor(message) {
    super(message, { code: 'CONFLICT', statusCode: 409 });
  }
}

export class ExternalServiceError extends AppError {
  constructor(service, { cause, retryable = true } = {}) {
    super(`${service} request failed`, { code: 'UPSTREAM_ERROR', statusCode: 502, cause });
    this.service = service;
    this.retryable = retryable;
  }
}
```

Using them in a service:

```javascript
// payment-service.js
import { ExternalServiceError, ValidationError, ConflictError } from './errors.js';

export async function chargeOrder(order, paymentGateway) {
  if (order.total <= 0) {
    throw new ValidationError([{ field: 'total', message: 'must be greater than 0' }]);
  }
  if (order.status === 'paid') {
    throw new ConflictError(`Order ${order.id} is already paid`);
  }

  try {
    return await paymentGateway.charge({ amount: order.total, currency: 'USD' });
  } catch (error) {
    // Wrap the low-level error but keep it as the cause for logs
    throw new ExternalServiceError('PaymentGateway', {
      cause: error,
      retryable: error.code === 'ETIMEDOUT' || error.status >= 500,
    });
  }
}
```

Express error handler using the hierarchy:

```javascript
import { AppError } from './errors.js';

export function errorHandler(err, req, res, next) {
  if (res.headersSent) return next(err);

  if (err instanceof AppError && err.isOperational) {
    req.log?.warn({ err, cause: err.cause }, err.message);
    return res.status(err.statusCode).json({ error: err });
  }

  req.log?.error({ err }, 'Unexpected error');
  res.status(500).json({ error: { code: 'INTERNAL_ERROR', message: 'Something went wrong' } });
}
```

## Code Explanation

- **`super(message, { cause })`** passes the original error as the standard `cause` property. Logging tools (and `console.error`/`util.inspect`) show the cause chain, so you don't lose the root problem when wrapping.
- **`new.target.name`** gives the name of the class actually being constructed (`NotFoundError`), even when the constructor runs in `AppError`.
- **`toJSON()`** controls what `res.json()` serializes — only the safe fields. `JSON.stringify` calls `toJSON` automatically. Stack traces and causes are never sent to clients.
- **`ExternalServiceError`** includes `retryable`, so a retry helper or a job queue can decide whether to retry.
- In the service, **business rules** throw `ValidationError`/`ConflictError`, while infrastructure failures are **wrapped**, hiding gateway details from the client but keeping them in the logs.
- The handler treats `AppError` with `isOperational` as expected (warn level), and everything else as a bug (error level, generic response).

---

## Real-World Example

Clients (web and mobile apps) switch on `error.code`:

```javascript
if (body.error.code === 'VALIDATION_ERROR') showFieldErrors(body.error.details);
else if (body.error.code === 'CONFLICT') showToast('This order was already paid.');
```

Messages can be reworded or translated without breaking clients because the **code** is the contract.

---

## Interview Tip

- Mention **`name`, `code`, `statusCode`, `cause`, and `isOperational`** as typical fields.
- Show the **`cause` option** for wrapping — it's modern and solves the "lost root cause" problem.
- Explain that custom errors enable **centralized error handling** and **consistent API responses**.
