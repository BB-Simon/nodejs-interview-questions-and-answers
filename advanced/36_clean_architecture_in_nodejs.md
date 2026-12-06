# Question 36: What is Clean Architecture, and how do you apply it to a Node.js backend?

**Difficulty:** Advanced

---

## Answer

**Clean Architecture** (Robert C. Martin), along with related styles like **Hexagonal Architecture (Ports and Adapters)** and **Onion Architecture**, organizes code so that **business logic is independent of frameworks, databases, and delivery mechanisms**.

### The Dependency Rule

> Source code dependencies point **inward**, toward higher-level policy. Inner layers know nothing about outer layers.

| Layer (inside → outside) | Contains | Depends on |
| --- | --- | --- |
| **Domain (entities)** | Business objects and rules: `Order`, `Money`, invariants ("an order total can't be negative") | Nothing (pure JS/TS) |
| **Application (use cases)** | Orchestrates domain objects for a specific action: `PlaceOrder`, `CancelSubscription`. Defines **ports** (interfaces) it needs: `OrderRepository`, `PaymentGateway`, `Clock` | Domain |
| **Interface adapters** | Controllers (HTTP → use case input), presenters, **repository implementations**, gateway clients | Application, Domain |
| **Frameworks & drivers** | Express/Fastify, PostgreSQL driver/ORM, Redis, Kafka, AWS SDK, config, the `main` composition root | Everything (outermost) |

**Dependency Inversion:** the use case depends on an **interface** (`PaymentGateway`), and the infrastructure layer provides an implementation (`StripePaymentGateway`). The arrow of control flow goes outward (use case calls Stripe), but the **source code dependency** points inward (Stripe adapter imports the port definition).

### Benefits

- **Testability:** use cases can be tested with in-memory fakes — no HTTP server or database needed.
- **Replaceability:** switch Express → Fastify, REST → GraphQL/CLI/queue consumer, or PostgreSQL → another store with changes only in adapters.
- **Clarity:** business rules live in one place instead of being spread across route handlers and SQL.
- **Longevity:** frameworks change faster than business rules.

### Costs and pragmatism

- More files, interfaces, and mapping code (DTO ↔ domain ↔ persistence).
- Overkill for simple CRUD services; a layered "controller → service → repository" structure is often enough.
- Use it where **business complexity** justifies it (billing, orders, workflows, rules engines).
- In JavaScript, "interfaces" are conventions (JSDoc/TypeScript types); TypeScript makes ports explicit and checks implementations.

---

## How it works

```mermaid
flowchart TB
    subgraph FW["Frameworks & Drivers"]
        EX["Express / Fastify"]
        PG[("PostgreSQL")]
        ST["Stripe SDK"]
        KF["Kafka"]
    end
    subgraph AD["Interface Adapters"]
        CT["OrderController<br/>(HTTP -> use case)"]
        RP["PgOrderRepository<br/>implements OrderRepository"]
        GW["StripePaymentGateway<br/>implements PaymentGateway"]
        PB["KafkaEventPublisher<br/>implements EventPublisher"]
    end
    subgraph APP["Application (Use Cases)"]
        UC["PlaceOrder use case"]
        PO["Ports: OrderRepository,<br/>PaymentGateway, EventPublisher"]
    end
    subgraph DOM["Domain"]
        EN["Order entity, Money,<br/>business rules"]
    end
    EX --> CT
    CT --> UC
    UC --> EN
    UC --> PO
    RP -.->|implements| PO
    GW -.->|implements| PO
    PB -.->|implements| PO
    RP --> PG
    GW --> ST
    PB --> KF
```

### How to read this diagram

- Solid arrows are **source code dependencies**; they all point **inward** (toward Domain).
- The use case knows only **ports** (interfaces). Adapters in the outer layer **implement** those ports (dotted arrows) and talk to real technologies.
- The **composition root** (`main.js`) is the only place that knows about everything; it wires concrete adapters into use cases.

---

## Code Example

Project structure:

```text
src/
  domain/
    order.js                  # entity + invariants
    money.js
    errors.js
  application/
    place-order.js            # use case
    ports.js                  # JSDoc typedefs for repositories/gateways
  adapters/
    http/order-controller.js
    persistence/pg-order-repository.js
    payments/stripe-payment-gateway.js
    messaging/kafka-event-publisher.js
  main.js                     # composition root
test/
  place-order.test.js         # uses in-memory fakes
```

### Domain: entity with invariants (no framework imports)

```javascript
// src/domain/order.js
import { DomainError } from './errors.js';

export class Order {
  #items;
  #status;

  constructor({ id, customerId, items, status = 'PENDING' }) {
    if (!items?.length) throw new DomainError('Order must contain at least one item');
    for (const item of items) {
      if (!Number.isInteger(item.quantity) || item.quantity < 1) throw new DomainError('Invalid quantity');
      if (!Number.isInteger(item.unitPriceCents) || item.unitPriceCents < 0) throw new DomainError('Invalid price');
    }
    this.id = id;
    this.customerId = customerId;
    this.#items = items.map((i) => ({ ...i }));
    this.#status = status;
  }

  get items() { return this.#items.map((i) => ({ ...i })); }
  get status() { return this.#status; }
  get totalCents() { return this.#items.reduce((sum, i) => sum + i.quantity * i.unitPriceCents, 0); }

  markPaid(paymentId) {
    if (this.#status !== 'PENDING') throw new DomainError(`Cannot pay an order in status ${this.#status}`);
    this.#status = 'PAID';
    this.paymentId = paymentId;
  }
}
```

### Application: use case depending only on ports

```javascript
// src/application/ports.js
/**
 * @typedef {{ save(order: import('../domain/order.js').Order): Promise<void> }} OrderRepository
 * @typedef {{ charge(input: { customerId: string, amountCents: number, idempotencyKey: string }): Promise<{ paymentId: string }> }} PaymentGateway
 * @typedef {{ publish(type: string, payload: object): Promise<void> }} EventPublisher
 * @typedef {{ newId(): string }} IdGenerator
 */
export {};
```

```javascript
// src/application/place-order.js
import { Order } from '../domain/order.js';

export class PlaceOrder {
  /**
   * @param {{ orders: import('./ports.js').OrderRepository,
   *           payments: import('./ports.js').PaymentGateway,
   *           events: import('./ports.js').EventPublisher,
   *           ids: import('./ports.js').IdGenerator }} deps
   */
  constructor({ orders, payments, events, ids }) {
    Object.assign(this, { orders, payments, events, ids });
  }

  async execute({ customerId, items, idempotencyKey }) {
    const order = new Order({ id: this.ids.newId(), customerId, items }); // domain rules enforced here

    const { paymentId } = await this.payments.charge({
      customerId,
      amountCents: order.totalCents,
      idempotencyKey,
    });
    order.markPaid(paymentId);

    await this.orders.save(order);
    await this.events.publish('order.placed', { orderId: order.id, totalCents: order.totalCents });

    return { orderId: order.id, status: order.status, totalCents: order.totalCents };
  }
}
```

### Adapters: HTTP controller and PostgreSQL repository

```javascript
// src/adapters/http/order-controller.js
export function orderRoutes(router, { placeOrder }) {
  router.post('/orders', async (req, res) => {
    const result = await placeOrder.execute({
      customerId: req.user.id,
      items: req.body.items,                         // validated by schema middleware earlier
      idempotencyKey: req.get('idempotency-key'),
    });
    res.status(201).json(result);
  });
  return router;
}
```

```javascript
// src/adapters/persistence/pg-order-repository.js
export class PgOrderRepository {
  constructor(pool) {
    this.pool = pool;
  }

  async save(order) {
    // Maps the domain object to the persistence model
    await this.pool.query(
      `INSERT INTO orders (id, customer_id, status, total_cents, payment_id, items)
       VALUES ($1, $2, $3, $4, $5, $6)
       ON CONFLICT (id) DO UPDATE SET status = EXCLUDED.status, payment_id = EXCLUDED.payment_id`,
      [order.id, order.customerId, order.status, order.totalCents, order.paymentId ?? null, JSON.stringify(order.items)],
    );
  }
}
```

### Composition root

```javascript
// src/main.js
import express from 'express';
import pg from 'pg';
import { randomUUID } from 'node:crypto';
import { PlaceOrder } from './application/place-order.js';
import { PgOrderRepository } from './adapters/persistence/pg-order-repository.js';
import { StripePaymentGateway } from './adapters/payments/stripe-payment-gateway.js';
import { KafkaEventPublisher } from './adapters/messaging/kafka-event-publisher.js';
import { orderRoutes } from './adapters/http/order-controller.js';

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

const placeOrder = new PlaceOrder({
  orders: new PgOrderRepository(pool),
  payments: new StripePaymentGateway(process.env.STRIPE_SECRET_KEY),
  events: await KafkaEventPublisher.connect(process.env.KAFKA_BROKERS),
  ids: { newId: randomUUID },
});

const app = express();
app.use(express.json());
app.use('/api', orderRoutes(express.Router(), { placeOrder }));
app.listen(3000);
```

### Testing the use case with fakes (no DB, no HTTP, no Stripe)

```javascript
// test/place-order.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { PlaceOrder } from '../src/application/place-order.js';

test('charges the order total and saves a PAID order', async () => {
  const saved = [];
  const published = [];
  const useCase = new PlaceOrder({
    orders: { save: async (order) => saved.push(order) },
    payments: { charge: async ({ amountCents }) => ({ paymentId: `pay_${amountCents}` }) },
    events: { publish: async (type, payload) => published.push({ type, payload }) },
    ids: { newId: () => 'order-1' },
  });

  const result = await useCase.execute({
    customerId: 'c1',
    items: [{ sku: 'A', quantity: 2, unitPriceCents: 1500 }],
    idempotencyKey: 'k1',
  });

  assert.deepEqual(result, { orderId: 'order-1', status: 'PAID', totalCents: 3000 });
  assert.equal(saved[0].paymentId, 'pay_3000');
  assert.equal(published[0].type, 'order.placed');
});
```

## Code Explanation

- **Domain (`Order`)** enforces invariants in its constructor and methods (`markPaid` only from `PENDING`). Private fields (`#items`, `#status`) prevent outside code from bypassing rules. No imports from Express, pg, or Stripe.
- **Use case (`PlaceOrder`)** coordinates the domain and ports. It doesn't know whether payments come from Stripe or a fake, or whether orders are stored in PostgreSQL or memory.
- **Ports** are documented with JSDoc typedefs (in TypeScript they'd be `interface`s).
- **Adapters** translate between the outside world and the use case: the controller maps HTTP to use-case input; the repository maps the domain object to SQL rows.
- **Composition root** (`main.js`) is the only module that instantiates concrete classes and wires them together.
- **Tests** run in milliseconds using plain object fakes and Node's built-in test runner.
- Note: for real consistency, `save` + `publish` should use the **transactional outbox** (the publisher port could write to the outbox within the same transaction as the repository).

---

## Real-World Example

A subscription-billing service started as Express handlers with SQL and Stripe calls inline. Pricing rules (proration, discounts, taxes) were duplicated across five route handlers and two cron jobs, each slightly different. Refactoring into domain entities (`Subscription`, `Invoice`, `Money`) and use cases (`ChangePlan`, `RenewSubscription`) consolidated the rules, enabled 400 fast unit tests of billing edge cases, and later allowed exposing the same use cases through a Kafka consumer and an admin CLI with no logic duplication.

---

## Interview Tip

- State the **Dependency Rule** and explain **dependency inversion with ports/adapters**.
- Show a **folder structure** and the **composition root**.
- Highlight **testability** and **framework independence**, but also the **costs** — say when you **wouldn't** use it (simple CRUD).
- Mention related styles: **Hexagonal/Ports & Adapters, Onion**.
