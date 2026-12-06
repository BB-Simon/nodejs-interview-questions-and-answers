# Question 33: How do you write unit and integration tests for a Node.js API using Jest and Supertest?

**Difficulty:** Intermediate

---

## Answer

### Types of tests

| Type | What it tests | Dependencies | Speed |
| --- | --- | --- | --- |
| **Unit test** | One function/class in isolation | Mocked or faked | Milliseconds |
| **Integration test** | Several parts working together (route + service + real DB) | Real DB/Redis (often in Docker/Testcontainers) | Seconds |
| **End-to-end (E2E)** | The whole deployed system through its public interface | Everything real | Slowest |

The **testing pyramid**: many unit tests, fewer integration tests, very few E2E tests. Many Node.js API teams find integration tests (HTTP → real DB) give the **best confidence per test**, sometimes called the "testing trophy".

### Tools

- **Jest** — test runner, assertions, mocks, coverage. Alternatives: **Vitest** (fast, ESM-native), **`node:test`** (built-in, zero dependencies).
- **Supertest** — sends HTTP requests to an Express/Fastify app **without** opening a real port.
- **Testcontainers** — starts real PostgreSQL/Redis containers for tests.
- **nock** / **MSW** — intercept outgoing HTTP calls to third-party APIs.

### Principles

1. **Separate `app` from `server.listen()`** so tests can import the app.
2. **Use dependency injection** (pass the repository/client into the service) to make mocking easy.
3. **Test behavior, not implementation** — assert on outputs and side effects, not on internal calls, when possible.
4. **Each test is independent** — reset the database/state between tests.
5. **Cover error paths** (400, 401, 404, 409, 500), not just the happy path.
6. **Mock only at boundaries** (external APIs, time, randomness) — over-mocking makes tests pass while production fails.

---

## How it works

```mermaid
flowchart TB
    subgraph Unit["Unit test"]
        U1["Test"] --> U2["OrderService"]
        U2 --> U3["Mock repository<br/>(jest.fn)"]
        U2 --> U4["Mock payment client"]
    end
    subgraph Integration["Integration test"]
        I1["Supertest request"] --> I2["Express app<br/>(no port opened)"]
        I2 --> I3["Middleware + routes"]
        I3 --> I4["OrderService"]
        I4 --> I5[("Real PostgreSQL<br/>test database")]
        I4 --> I6["Mocked external payment API<br/>(nock)"]
    end
```

---

## Code Example

### Code under test

```javascript
// src/order-service.js
export class OrderService {
  constructor({ orderRepository, paymentClient }) {
    this.orderRepository = orderRepository;
    this.paymentClient = paymentClient;
  }

  async placeOrder(userId, items) {
    if (!items?.length) {
      throw Object.assign(new Error('Order must contain items'), { status: 400 });
    }
    const totalCents = items.reduce((sum, i) => sum + i.priceCents * i.quantity, 0);
    const payment = await this.paymentClient.charge({ userId, amountCents: totalCents });
    return this.orderRepository.create({ userId, items, totalCents, paymentId: payment.id });
  }
}
```

```javascript
// src/app.js
import express from 'express';

export function createApp({ orderService }) {
  const app = express();
  app.use(express.json());

  app.post('/orders', async (req, res) => {
    const userId = req.get('x-user-id');
    if (!userId) return res.status(401).json({ error: 'Unauthorized' });
    const order = await orderService.placeOrder(userId, req.body.items);
    res.status(201).json(order);
  });

  app.use((err, req, res, next) => {
    res.status(err.status ?? 500).json({ error: err.status ? err.message : 'Internal Server Error' });
  });
  return app;
}
```

### Unit tests (Jest)

```javascript
// test/order-service.test.js
import { jest } from '@jest/globals';
import { OrderService } from '../src/order-service.js';

describe('OrderService.placeOrder', () => {
  let orderRepository;
  let paymentClient;
  let service;

  beforeEach(() => {
    orderRepository = { create: jest.fn(async (data) => ({ id: 'order-1', ...data })) };
    paymentClient = { charge: jest.fn(async () => ({ id: 'pay-1' })) };
    service = new OrderService({ orderRepository, paymentClient });
  });

  test('charges the total and saves the order', async () => {
    const items = [
      { sku: 'A', priceCents: 1000, quantity: 2 },
      { sku: 'B', priceCents: 500, quantity: 1 },
    ];

    const order = await service.placeOrder('user-1', items);

    expect(paymentClient.charge).toHaveBeenCalledWith({ userId: 'user-1', amountCents: 2500 });
    expect(order).toMatchObject({ id: 'order-1', totalCents: 2500, paymentId: 'pay-1' });
  });

  test('rejects empty orders without charging', async () => {
    await expect(service.placeOrder('user-1', [])).rejects.toMatchObject({ status: 400 });
    expect(paymentClient.charge).not.toHaveBeenCalled();
  });

  test('does not save the order if payment fails', async () => {
    paymentClient.charge.mockRejectedValueOnce(new Error('Card declined'));

    await expect(service.placeOrder('user-1', [{ sku: 'A', priceCents: 100, quantity: 1 }])).rejects.toThrow('Card declined');
    expect(orderRepository.create).not.toHaveBeenCalled();
  });
});
```

### Integration tests (Supertest + real database)

```javascript
// test/orders.integration.test.js
import request from 'supertest';
import pg from 'pg';
import { createApp } from '../src/app.js';
import { OrderService } from '../src/order-service.js';
import { PgOrderRepository } from '../src/pg-order-repository.js';

let pool;
let app;

beforeAll(async () => {
  pool = new pg.Pool({ connectionString: process.env.TEST_DATABASE_URL }); // e.g. from Testcontainers
  const orderService = new OrderService({
    orderRepository: new PgOrderRepository(pool),
    paymentClient: { charge: async () => ({ id: 'pay-test' }) }, // fake the external boundary
  });
  app = createApp({ orderService });
});

beforeEach(async () => {
  await pool.query('TRUNCATE orders RESTART IDENTITY CASCADE'); // isolated state per test
});

afterAll(async () => {
  await pool.end();
});

describe('POST /orders', () => {
  test('201: creates the order and persists it', async () => {
    const response = await request(app)
      .post('/orders')
      .set('x-user-id', 'user-42')
      .send({ items: [{ sku: 'BOOK', priceCents: 1500, quantity: 2 }] })
      .expect('Content-Type', /json/)
      .expect(201);

    expect(response.body).toMatchObject({ totalCents: 3000, paymentId: 'pay-test' });

    const { rows } = await pool.query('SELECT user_id, total_cents FROM orders');
    expect(rows).toEqual([{ user_id: 'user-42', total_cents: 3000 }]);
  });

  test('401: requires authentication', async () => {
    await request(app).post('/orders').send({ items: [] }).expect(401);
  });

  test('400: rejects empty orders', async () => {
    const res = await request(app).post('/orders').set('x-user-id', 'u').send({ items: [] }).expect(400);
    expect(res.body.error).toBe('Order must contain items');
  });
});
```

Jest config for native ESM:

```json
{
  "type": "module",
  "scripts": {
    "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js",
    "test:coverage": "npm test -- --coverage"
  },
  "jest": { "testEnvironment": "node" }
}
```

## Code Explanation

- **Dependency injection** (`new OrderService({ orderRepository, paymentClient })`) makes the service testable — tests pass fakes instead of real clients. No module-mocking magic is needed.
- **`jest.fn(impl)`** creates a mock that records calls; `toHaveBeenCalledWith` verifies the payment amount was computed correctly.
- **`mockRejectedValueOnce`** simulates a failure for one call, letting us test the **error path**: the order must not be saved if the payment fails.
- **`await expect(promise).rejects...`** asserts on async errors — forgetting `await` here makes the test pass falsely.
- **Supertest** (`request(app)`) starts the app on an ephemeral port internally, sends a real HTTP request through all middleware, and asserts on status, headers, and body.
- **`TRUNCATE ... CASCADE`** in `beforeEach` gives each test a clean database; the test then verifies the **actual persisted row**, which catches SQL mapping bugs unit tests can't.
- Only the **external payment API** is faked in the integration test — everything internal is real.
- Jest's ESM support requires `--experimental-vm-modules` and importing `jest` from `@jest/globals`; Vitest supports ESM natively.

---

## Real-World Example

A team had 95% unit-test coverage with heavily mocked repositories — yet a production bug slipped through: a SQL query used `user_Id` (wrong column name). Adding ~40 integration tests running against a real PostgreSQL container in CI (via Testcontainers) caught this class of bugs. They kept unit tests for complex business rules (pricing, discounts) where they're fast and precise.

---

## Interview Tip

- Explain **unit vs integration vs E2E** and the **pyramid/trophy** trade-off.
- Show **dependency injection for testability** and **separating `app` from `listen`**.
- Mention **testing error paths**, **isolated state**, **mocking only at boundaries**, and **real databases via containers**.
