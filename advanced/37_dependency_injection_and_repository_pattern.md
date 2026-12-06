# Question 37: Explain dependency injection and the repository pattern in Node.js. How do they improve testability and maintainability?

**Difficulty:** Advanced

---

## Answer

### Dependency Injection (DI)

**Dependency injection** means a component **receives** the things it depends on (database clients, repositories, loggers, HTTP clients, clocks, config) from the outside instead of **creating or importing** them itself.

```javascript
// Without DI: hidden, hard-wired dependency
import { db } from './db.js';
export async function getUser(id) { return db.query(/* ... */); }

// With DI: dependency is explicit and replaceable
export function makeUserService({ userRepository }) {
  return { getUser: (id) => userRepository.findById(id) };
}
```

**Forms of DI:**

| Form | Example | Notes |
| --- | --- | --- |
| **Constructor / factory injection** | `new OrderService({ orders, payments })` | Most common; dependencies are required and visible |
| **Function parameter injection** | `placeOrder(input, { clock })` | Good for small functions |
| **DI container** | Awilix, InversifyJS, tsyringe, **NestJS** built-in | Automates wiring and lifetimes in large apps |
| **Module mocking** (not real DI) | `jest.mock('./db.js')` | Works, but couples tests to file structure; brittle with ESM |

**Lifetimes:** **singleton** (one per process: DB pool, config), **scoped** (one per request: request logger, DataLoader, transaction), **transient** (new each time).

**Benefits:** testability (pass fakes), flexibility (swap implementations per environment), explicit dependencies (easier to understand and refactor), no hidden global state, easier configuration of lifetimes (per-request objects).

**Pitfalls:** over-abstraction, "service locator" anti-pattern (pulling dependencies from a global container inside functions), giant constructors (a sign the class does too much), and containers that obscure the flow ("magic").

### Repository Pattern

A **repository** provides a **collection-like interface** for loading and saving domain objects, **hiding persistence details** (SQL, ORM, document store, caching):

```typescript
// The contract (shown in TypeScript; in plain JavaScript it's a documented convention)
interface OrderRepository {
  findById(id: string): Promise<Order | null>;
  findRecentByCustomer(customerId: string, options: { limit?: number; cursor?: string }): Promise<Order[]>;
  save(order: Order): Promise<void>;
}
```

**Why:**

- Business logic doesn't contain SQL or ORM-specific calls.
- Query logic is **centralized** and reusable; easier to optimize (indexes, N+1 fixes) in one place.
- **Swappable implementations:** PostgreSQL in production, in-memory in tests, a cached decorator, a read replica variant.
- Natural place to **map** between persistence models (rows) and domain objects.

**Design guidance:**

- Repositories are per **aggregate root** (e.g., `OrderRepository`, not separate `OrderItemRepository`).
- Expose **intention-revealing methods** (`findOverdueInvoices()`), not a generic `query(anySql)` that leaks persistence.
- Don't wrap an ORM in a repository that just mirrors every ORM method — that adds code without benefits.
- Transactions: pass a unit-of-work/transaction context (explicitly or via `AsyncLocalStorage`).

---

## How it works

```mermaid
flowchart LR
    subgraph Root["Composition root (startup)"]
        C["Container / manual wiring"]
    end
    C -->|"inject pool"| PR["PgOrderRepository"]
    C -->|"inject repository + gateway + logger"| S["OrderService"]
    C -->|"inject service"| CT["OrderController"]
    CT --> S
    S -->|"OrderRepository interface"| PR
    PR --> DB[("PostgreSQL")]
    subgraph Test["Unit test"]
        F["InMemoryOrderRepository"] --> S2["OrderService under test"]
    end
```

**How to read it:** in production, the composition root injects the PostgreSQL repository; in tests, the same service receives an in-memory repository. The service code doesn't change — only what's injected.

---

## Code Example

### 1. Repository interface with two implementations

```javascript
// repositories/order-repository.pg.js
export class PgOrderRepository {
  constructor({ pool }) {
    this.pool = pool;
  }

  #toDomain(row) {
    return { id: row.id, customerId: row.customer_id, status: row.status, totalCents: row.total_cents, createdAt: row.created_at };
  }

  async findById(id) {
    const { rows } = await this.pool.query('SELECT * FROM orders WHERE id = $1', [id]);
    return rows[0] ? this.#toDomain(rows[0]) : null;
  }

  async findRecentByCustomer(customerId, { limit = 20 } = {}) {
    const { rows } = await this.pool.query(
      'SELECT * FROM orders WHERE customer_id = $1 ORDER BY created_at DESC LIMIT $2',
      [customerId, limit],
    );
    return rows.map((row) => this.#toDomain(row));
  }

  async save(order) {
    await this.pool.query(
      `INSERT INTO orders (id, customer_id, status, total_cents) VALUES ($1, $2, $3, $4)
       ON CONFLICT (id) DO UPDATE SET status = EXCLUDED.status, total_cents = EXCLUDED.total_cents`,
      [order.id, order.customerId, order.status, order.totalCents],
    );
  }
}
```

```javascript
// repositories/order-repository.memory.js — for tests and local prototyping
export class InMemoryOrderRepository {
  #orders = new Map();

  async findById(id) {
    return structuredClone(this.#orders.get(id) ?? null);
  }

  async findRecentByCustomer(customerId, { limit = 20 } = {}) {
    return [...this.#orders.values()]
      .filter((o) => o.customerId === customerId)
      .sort((a, b) => b.createdAt - a.createdAt)
      .slice(0, limit)
      .map((o) => structuredClone(o));
  }

  async save(order) {
    this.#orders.set(order.id, structuredClone({ createdAt: new Date(), ...order }));
  }
}
```

### 2. A caching decorator (same interface, added behavior)

```javascript
// repositories/cached-order-repository.js
export class CachedOrderRepository {
  constructor({ inner, cache, ttlSeconds = 60 }) {
    Object.assign(this, { inner, cache, ttlSeconds });
  }

  async findById(id) {
    const key = `order:${id}`;
    const cached = await this.cache.get(key);
    if (cached) return JSON.parse(cached);
    const order = await this.inner.findById(id);
    if (order) await this.cache.set(key, JSON.stringify(order), { EX: this.ttlSeconds });
    return order;
  }

  findRecentByCustomer(...args) {
    return this.inner.findRecentByCustomer(...args);
  }

  async save(order) {
    await this.inner.save(order);
    await this.cache.del(`order:${order.id}`);
  }
}
```

### 3. Service with constructor injection

```javascript
// services/order-service.js
export class OrderService {
  constructor({ orderRepository, clock, logger }) {
    Object.assign(this, { orderRepository, clock, logger });
  }

  async cancel(orderId, actorId) {
    const order = await this.orderRepository.findById(orderId);
    if (!order) throw Object.assign(new Error('Order not found'), { status: 404 });
    if (order.status === 'SHIPPED') throw Object.assign(new Error('Shipped orders cannot be cancelled'), { status: 409 });

    const ageHours = (this.clock.now() - new Date(order.createdAt)) / 3_600_000;
    if (ageHours > 24) throw Object.assign(new Error('Cancellation window has passed'), { status: 409 });

    await this.orderRepository.save({ ...order, status: 'CANCELLED' });
    this.logger.info({ orderId, actorId }, 'Order cancelled');
  }
}
```

### 4. Wiring with Awilix (container) including request scope

```javascript
// container.js
import { createContainer, asClass, asValue, asFunction, Lifetime, InjectionMode } from 'awilix';
import pg from 'pg';
import { createClient } from 'redis';
import pino from 'pino';
import { PgOrderRepository } from './repositories/order-repository.pg.js';
import { CachedOrderRepository } from './repositories/cached-order-repository.js';
import { OrderService } from './services/order-service.js';

export async function buildContainer() {
  const redis = createClient({ url: process.env.REDIS_URL });
  await redis.connect();

  const container = createContainer({ injectionMode: InjectionMode.PROXY }); // deps passed as one object

  container.register({
    pool: asValue(new pg.Pool({ connectionString: process.env.DATABASE_URL })),
    cache: asValue(redis),
    clock: asValue({ now: () => new Date() }),
    logger: asValue(pino()),
    orderRepository: asFunction(({ pool, cache }) =>
      new CachedOrderRepository({ inner: new PgOrderRepository({ pool }), cache }),
    ).singleton(),
    orderService: asClass(OrderService, { lifetime: Lifetime.SCOPED }), // one per request scope
  });

  return container;
}

// Express integration: create a scope per request and register request-specific values
export function scopePerRequest(container) {
  return (req, res, next) => {
    req.scope = container.createScope();
    req.scope.register({ logger: asValue(req.log ?? container.resolve('logger').child({ requestId: req.id })) });
    next();
  };
}

// route
// app.post('/orders/:id/cancel', (req, res) => req.scope.resolve('orderService').cancel(req.params.id, req.user.id).then(() => res.status(204).end()));
```

### 5. Unit test with injected fakes (deterministic time)

```javascript
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { OrderService } from '../services/order-service.js';
import { InMemoryOrderRepository } from '../repositories/order-repository.memory.js';

test('refuses to cancel orders older than 24 hours', async () => {
  const orderRepository = new InMemoryOrderRepository();
  await orderRepository.save({ id: 'o1', customerId: 'c1', status: 'PAID', totalCents: 100, createdAt: new Date('2026-01-01T00:00:00Z') });

  const service = new OrderService({
    orderRepository,
    clock: { now: () => new Date('2026-01-02T01:00:00Z') }, // 25 hours later
    logger: { info() {} },
  });

  await assert.rejects(service.cancel('o1', 'admin'), { status: 409, message: 'Cancellation window has passed' });
});
```

## Code Explanation

- **Two repository implementations** share the same method names and return shapes. `#toDomain` maps snake_case rows to domain objects so SQL naming never leaks into business code. The in-memory version uses `structuredClone` so tests can't accidentally mutate stored state (mimicking a real database).
- **`CachedOrderRepository`** is a **decorator**: it implements the same interface, wraps another repository, and adds caching + invalidation. Services don't know caching exists.
- **`OrderService`** receives `orderRepository`, `clock`, and `logger`. Injecting a **clock** makes time-based rules (24-hour window) deterministic in tests.
- **Awilix container:** registers singletons (pool, Redis, repository) and a **scoped** service, so each request gets a service with a request-specific logger (including the request ID). `InjectionMode.PROXY` passes dependencies as a single object, matching the constructor style.
- **Test:** no database, no mocking library — just an in-memory repository and a fixed clock. The test is fast and readable.

---

## Real-World Example

A team's test suite used `jest.mock()` for 40+ modules; every refactor that moved a file broke dozens of tests, and migrating to ESM made module mocking painful. Moving to constructor injection with a composition root (and in-memory repositories for unit tests, Testcontainers for repository integration tests) made the suite faster, removed brittle mocks, and made the ESM migration straightforward.

---

## Interview Tip

- Define DI as **"receive dependencies instead of creating/importing them"**, with **constructor injection** as the default.
- Mention **lifetimes** (singleton/scoped/transient) and the **composition root**; warn against the **service locator** anti-pattern.
- Explain the **repository pattern's purpose** (hide persistence, centralize queries, enable fakes/decorators) and avoid **pass-through repositories** that add no value.
- Show how both improve **testability** with a concrete test.
