# Question 31: What is `AsyncLocalStorage`, and how do you use it to propagate request context (request IDs, users, transactions) without passing parameters everywhere?

**Difficulty:** Advanced

---

## Answer

In thread-per-request servers (Java, .NET), "thread-local storage" holds per-request data like the current user or request ID. Node.js serves many requests on **one thread**, interleaving them across `await` points, so a global variable would mix up requests.

**`AsyncLocalStorage`** (from `node:async_hooks`, stable since Node 16) provides **async context**: a store that follows the **asynchronous call chain** — through `await`, Promises, timers, event emitter callbacks created within the context, and most I/O callbacks. Each request gets its own store, and any function called (directly or asynchronously) during that request can read it.

### Typical uses

- **Request ID / trace ID** in every log line without passing a logger everywhere.
- **Current user / tenant** for multi-tenant data access and audit logs.
- **Database transaction** propagation (e.g., "unit of work": repositories automatically use the transaction client).
- **Per-request caches** (DataLoader instances).
- **Deadlines / cancellation signals** propagated to all downstream calls.
- APM/OpenTelemetry context propagation (they use it internally).

### API

```javascript
const als = new AsyncLocalStorage();
als.run(store, callback);   // run callback (and everything async it starts) with `store`
als.getStore();             // read the current store (undefined outside a context)
als.enterWith(store);       // set for the rest of the current sync execution (use sparingly)
AsyncLocalStorage.bind(fn) / AsyncLocalStorage.snapshot()  // capture context for later callbacks
```

### Caveats

- **Context loss** can happen with libraries that use their own callback queues or connection pools created outside the request (e.g., older callback-based drivers, some pooling libraries, custom thenables). Fix with `AsyncLocalStorage.bind()` / `snapshot()` or library-specific integrations.
- **EventEmitters** created **outside** the request call listeners in the emitter's context, not the request's — bind listeners if needed.
- **Mutable store objects** are shared by everything in that context — keep them small and avoid storing large objects that prolong memory lifetime.
- **Performance:** the `AsyncContextFrame`-based implementation (opt-in with `--experimental-async-context-frame` in Node 22, the default in Node 24) made ALS significantly cheaper; still avoid creating excessive nested contexts in hot loops.
- Don't use it to hide **business dependencies** that should be explicit function parameters; it's best for **cross-cutting concerns**.

---

## How it works

```mermaid
sequenceDiagram
    participant R1 as Request A (id=a1, user=ava)
    participant R2 as Request B (id=b2, user=liam)
    participant EL as Event loop (one thread)
    participant SVC as orderService / repository / logger

    R1->>EL: als.run({ requestId: a1, user: ava }, handler)
    EL->>SVC: handler A awaits db.query()
    R2->>EL: als.run({ requestId: b2, user: liam }, handler)
    EL->>SVC: handler B awaits db.query()
    Note over EL: query for B returns first
    EL->>SVC: continuation of B -> getStore() = { b2, liam }
    EL->>SVC: continuation of A -> getStore() = { a1, ava }
    Note over SVC: logs and audits always see the correct request
```

**How to read it:** although the two requests interleave on one thread and their continuations run in a different order, each continuation restores the context captured when its async operation was started.

---

## Code Example

### 1. Request context middleware + context-aware logger

```javascript
// context.js
import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';
import pino from 'pino';

const als = new AsyncLocalStorage();
const baseLogger = pino();

export function requestContext() {
  return (req, res, next) => {
    const store = {
      requestId: req.get('x-request-id') ?? randomUUID(),
      user: null,               // filled in by auth middleware
      tenantId: req.get('x-tenant-id') ?? null,
      deadline: Date.now() + 10_000,
    };
    res.set('x-request-id', store.requestId);
    als.run(store, next);       // everything downstream runs inside this context
  };
}

export const ctx = () => als.getStore();

// Logger proxy: every log line automatically includes context fields
export const log = new Proxy(baseLogger, {
  get(target, prop) {
    const store = als.getStore();
    const logger = store
      ? target.child({ requestId: store.requestId, userId: store.user?.id, tenantId: store.tenantId })
      : target;
    const value = logger[prop];
    return typeof value === 'function' ? value.bind(logger) : value;
  },
});
```

```javascript
// auth middleware sets the user in the existing context
export function authenticate(req, res, next) {
  const user = verifyToken(req.get('authorization'));
  if (!user) return res.status(401).end();
  ctx().user = user;
  next();
}

// deep inside a service — no req/logger parameters needed
export async function cancelOrder(orderId) {
  const { user } = ctx();
  log.info({ orderId }, 'Cancelling order');            // includes requestId, userId, tenantId
  await auditLog.write({ action: 'order.cancel', orderId, actorId: user.id });
}
```

### 2. Transaction propagation (unit of work)

```javascript
// db-context.js
import { AsyncLocalStorage } from 'node:async_hooks';
import { pool } from './db.js';

const txStorage = new AsyncLocalStorage();

/** Run work in a transaction; repositories automatically use the transaction client. */
export async function transactional(work) {
  const existing = txStorage.getStore();
  if (existing) return work(); // nested call: join the outer transaction

  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const result = await txStorage.run(client, work);
    await client.query('COMMIT');
    return result;
  } catch (error) {
    await client.query('ROLLBACK').catch(() => {});
    throw error;
  } finally {
    client.release();
  }
}

/** Repositories call db() and get the transaction client if one is active, else the pool. */
export const db = () => txStorage.getStore() ?? pool;
```

```javascript
// repositories + service
const orderRepo = {
  create: (order) => db().query('INSERT INTO orders (id, customer_id, total_cents) VALUES ($1, $2, $3)', [order.id, order.customerId, order.totalCents]),
};
const stockRepo = {
  reserve: async (sku, qty) => {
    const { rowCount } = await db().query('UPDATE stock SET reserved = reserved + $2 WHERE sku = $1 AND available - reserved >= $2', [sku, qty]);
    if (rowCount === 0) throw new Error(`Out of stock: ${sku}`);
  },
};

export async function placeOrder(order) {
  return transactional(async () => {
    for (const item of order.items) await stockRepo.reserve(item.sku, item.quantity);
    await orderRepo.create(order); // same transaction, no client passed around
  });
}
```

### 3. Preserving context across a callback queue created elsewhere

```javascript
import { AsyncLocalStorage } from 'node:async_hooks';

// A batching utility created once at startup (outside any request)
const pending = [];
setInterval(() => {
  for (const callback of pending.splice(0)) callback(); // runs in the interval's context, not the request's
}, 50).unref();

export function enqueue(callback) {
  pending.push(AsyncLocalStorage.bind(callback)); // capture the CURRENT context with the callback
}
```

## Code Explanation

- **`als.run(store, next)`** starts the rest of the middleware chain inside a context. Every async continuation spawned from it (DB queries, `await`s, timers) restores the same `store`.
- **Mutable store:** `authenticate` mutates `ctx().user` because it runs **inside** the context created earlier — later code sees the user.
- **Logger proxy:** creates a child logger with context fields on each access (simple to read; in very hot paths, cache the child logger in the store instead).
- **Transaction propagation:** `transactional()` stores the transaction client in a separate ALS instance. Repositories call `db()`, getting the transaction client when inside `transactional()` and the pool otherwise. Nested calls **join** the outer transaction. This gives a clean "unit of work" without threading a `client` parameter through every function.
- **`AsyncLocalStorage.bind`** captures the current context into a function, fixing context loss when callbacks are executed later by code that was created outside the request (custom queues, some pools/libraries).

---

## Real-World Example

A multi-tenant SaaS had a bug where a background cache-refresh helper occasionally logged and **queried with the wrong tenant ID**: the tenant was stored in a module-level variable set at the start of each request, and concurrent requests overwrote it. Moving tenant context into `AsyncLocalStorage` and enforcing `tenant_id = ctx().tenantId` in the repository layer eliminated the cross-tenant leakage risk — a security issue, not just a logging one.

---

## Interview Tip

- Explain **why global variables don't work** for per-request data in Node, and how ALS **follows the async call chain**.
- Give concrete uses: **request IDs in logs, tenant/user context, transaction propagation, tracing**.
- Mention **context-loss pitfalls** and fixes (`bind`/`snapshot`), and keep ALS for **cross-cutting concerns**.
