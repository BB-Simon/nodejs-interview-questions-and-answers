# Question 38: What is Domain-Driven Design (DDD)? Explain bounded contexts, aggregates, value objects, and domain events with a Node.js example.

**Difficulty:** Advanced

---

## Answer

**Domain-Driven Design** (Eric Evans) is an approach to building software for **complex business domains** by modeling the code closely on the business, in collaboration with domain experts.

### Strategic DDD (big picture)

| Concept | Meaning |
| --- | --- |
| **Ubiquitous language** | Developers and business experts use the **same precise terms** in conversations, code, tests, and APIs (e.g., "Order is *placed*, then *fulfilled*", not "status=2") |
| **Bounded context** | A boundary inside which a model and its language are consistent. The word "Customer" can mean different things in *Sales*, *Billing*, and *Support* — each context has its own model |
| **Context map** | How contexts relate: upstream/downstream, shared kernel, customer/supplier, **anti-corruption layer (ACL)** that translates another context's model |
| **Subdomains** | **Core** (competitive advantage — invest most), **supporting**, **generic** (buy/use SaaS: auth, email) |

Bounded contexts are the best guide for **microservice boundaries** or **modules in a modular monolith**.

### Tactical DDD (building blocks)

| Building block | Description | Example |
| --- | --- | --- |
| **Entity** | Has an **identity** that persists over time; attributes can change | `Order` (id `o-123`) |
| **Value object** | Defined by its **values**, no identity, **immutable**, self-validating | `Money(1999, 'USD')`, `Email`, `Address`, `DateRange` |
| **Aggregate** | A cluster of entities/value objects treated as **one consistency unit**, with one **aggregate root** that enforces invariants. External code references only the root | `Order` (root) + `OrderLine`s |
| **Domain event** | Something meaningful that happened, named in past tense | `OrderPlaced`, `PaymentCaptured` |
| **Repository** | Loads/saves whole aggregates | `OrderRepository` |
| **Domain service** | Domain logic that doesn't belong to one entity | `PricingService` calculating discounts across products |
| **Application service** | Orchestrates use cases (load aggregate, call methods, save, publish events) | `PlaceOrderHandler` |

### Aggregate design rules

1. **Protect invariants inside the aggregate boundary** (e.g., "total quantity per order ≤ 100", "can't add items after payment").
2. **Keep aggregates small.**
3. **Reference other aggregates by ID**, not object references.
4. **One transaction modifies one aggregate**; use **domain events** + eventual consistency to update others.
5. Use **optimistic concurrency** (version numbers) to protect aggregates from concurrent modification.

### When DDD is worth it

✅ Complex business rules, many edge cases, evolving domain, multiple teams.
❌ Simple CRUD or data-pipeline services — the overhead isn't justified.

---

## How it works

```mermaid
flowchart LR
    subgraph Sales["Sales context"]
        O["Order aggregate (root)<br/>OrderLine, Money, Status"]
        OR["OrderRepository"]
    end
    subgraph Billing["Billing context"]
        I["Invoice aggregate<br/>BillingCustomer (own model)"]
    end
    subgraph Shipping["Shipping context"]
        S["Shipment aggregate<br/>Parcel, Address"]
    end
    subgraph Legacy["Legacy ERP (external)"]
        ERP["ERP product codes"]
    end
    O -->|"OrderPlaced event"| I
    O -->|"OrderPlaced event"| S
    S -->|"ShipmentDispatched event"| O
    ERP -->|"Anti-corruption layer<br/>translates ERP codes to SKUs"| Sales
```

### How to read this diagram

- Each context owns its model: Billing has its own `BillingCustomer`, not Sales' `Customer`.
- Contexts integrate through **domain events** (eventually consistent), not shared tables.
- The **anti-corruption layer** prevents the legacy ERP's confusing model from leaking into the Sales model.

---

## Code Example

### Value objects

```javascript
// domain/money.js
export class Money {
  #cents;
  #currency;

  constructor(cents, currency) {
    if (!Number.isInteger(cents)) throw new TypeError('Money must be in integer minor units');
    if (!/^[A-Z]{3}$/.test(currency)) throw new TypeError('Invalid currency');
    this.#cents = cents;
    this.#currency = currency;
    Object.freeze(this);
  }

  get cents() { return this.#cents; }
  get currency() { return this.#currency; }

  add(other) {
    this.#assertSameCurrency(other);
    return new Money(this.#cents + other.cents, this.#currency); // returns a NEW object
  }

  multiply(quantity) {
    return new Money(this.#cents * quantity, this.#currency);
  }

  equals(other) {
    return other instanceof Money && other.cents === this.#cents && other.currency === this.#currency;
  }

  #assertSameCurrency(other) {
    if (other.currency !== this.#currency) throw new Error(`Currency mismatch: ${this.#currency} vs ${other.currency}`);
  }

  static zero(currency) {
    return new Money(0, currency);
  }

  toJSON() {
    return { cents: this.#cents, currency: this.#currency };
  }
}
```

### Aggregate root with invariants and domain events

```javascript
// domain/order.js
import { Money } from './money.js';

export class DomainError extends Error {}

export class Order {
  #id; #customerId; #currency; #lines = new Map(); #status = 'DRAFT'; #version; #events = [];

  static MAX_TOTAL_QUANTITY = 100;

  constructor({ id, customerId, currency, lines = [], status = 'DRAFT', version = 0 }) {
    this.#id = id;
    this.#customerId = customerId; // reference another aggregate by ID only
    this.#currency = currency;
    this.#status = status;
    this.#version = version;
    for (const line of lines) this.#lines.set(line.sku, { ...line, unitPrice: new Money(line.unitPrice.cents, currency) });
  }

  get id() { return this.#id; }
  get status() { return this.#status; }
  get version() { return this.#version; }

  get total() {
    return [...this.#lines.values()].reduce(
      (sum, line) => sum.add(line.unitPrice.multiply(line.quantity)),
      Money.zero(this.#currency),
    );
  }

  addItem(sku, quantity, unitPrice) {
    this.#assertStatus('DRAFT', 'add items');
    if (!Number.isInteger(quantity) || quantity <= 0) throw new DomainError('Quantity must be a positive integer');
    if (unitPrice.currency !== this.#currency) throw new DomainError('Price currency must match order currency');

    const totalQuantity = [...this.#lines.values()].reduce((n, l) => n + l.quantity, 0) + quantity;
    if (totalQuantity > Order.MAX_TOTAL_QUANTITY) throw new DomainError(`An order cannot exceed ${Order.MAX_TOTAL_QUANTITY} items`);

    const existing = this.#lines.get(sku);
    this.#lines.set(sku, { sku, quantity: (existing?.quantity ?? 0) + quantity, unitPrice });
  }

  place() {
    this.#assertStatus('DRAFT', 'place');
    if (this.#lines.size === 0) throw new DomainError('Cannot place an empty order');
    this.#status = 'PLACED';
    this.#events.push({
      type: 'OrderPlaced',
      occurredAt: new Date().toISOString(),
      payload: { orderId: this.#id, customerId: this.#customerId, total: this.total.toJSON() },
    });
  }

  cancel(reason) {
    if (!['DRAFT', 'PLACED'].includes(this.#status)) throw new DomainError(`Cannot cancel an order that is ${this.#status}`);
    this.#status = 'CANCELLED';
    this.#events.push({ type: 'OrderCancelled', occurredAt: new Date().toISOString(), payload: { orderId: this.#id, reason } });
  }

  pullEvents() {
    const events = this.#events;
    this.#events = [];
    return events;
  }

  toSnapshot() {
    return {
      id: this.#id,
      customerId: this.#customerId,
      currency: this.#currency,
      status: this.#status,
      version: this.#version,
      lines: [...this.#lines.values()].map((l) => ({ sku: l.sku, quantity: l.quantity, unitPrice: l.unitPrice.toJSON() })),
    };
  }

  #assertStatus(expected, action) {
    if (this.#status !== expected) throw new DomainError(`Cannot ${action} when order is ${this.#status}`);
  }
}
```

### Repository with optimistic concurrency + outbox, and an application service

```javascript
// infrastructure/pg-order-repository.js
export class PgOrderRepository {
  constructor(client) {
    this.client = client; // a transaction client
  }

  async save(order) {
    const snapshot = order.toSnapshot();
    const result = await this.client.query(
      `INSERT INTO orders (id, data, version) VALUES ($1, $2, 1)
       ON CONFLICT (id) DO UPDATE SET data = EXCLUDED.data, version = orders.version + 1
       WHERE orders.version = $3`,
      [snapshot.id, snapshot, snapshot.version],
    );
    if (result.rowCount === 0) throw Object.assign(new Error('Concurrent modification, please retry'), { status: 409 });

    for (const event of order.pullEvents()) {
      await this.client.query('INSERT INTO outbox (event_id, type, payload) VALUES ($1, $2, $3)', [
        crypto.randomUUID(), event.type, event.payload,
      ]);
    }
  }
}
```

```javascript
// application/place-order-handler.js
import { Order } from '../domain/order.js';
import { Money } from '../domain/money.js';

export async function placeOrderHandler({ orderId, customerId, items }, { withTransaction, catalog }) {
  return withTransaction(async (client) => {
    const repository = new PgOrderRepository(client);
    const order = new Order({ id: orderId, customerId, currency: 'USD' });

    for (const { sku, quantity } of items) {
      const price = await catalog.priceOf(sku); // another context, accessed via an ACL/client
      order.addItem(sku, quantity, new Money(price.cents, 'USD'));
    }

    order.place();                // invariants checked; OrderPlaced recorded
    await repository.save(order); // state + events committed atomically
    return { orderId: order.id, status: order.status, total: order.total.toJSON() };
  });
}
```

## Code Explanation

- **`Money` value object:** immutable (`Object.freeze`, private fields), validated on creation, operations return **new** instances, and equality is by value. Currency mismatches are impossible to miss. Integer minor units avoid floating-point errors.
- **`Order` aggregate root:**
  - All modifications go through methods (`addItem`, `place`, `cancel`) that **enforce invariants**: status rules, max quantity, currency consistency, non-empty order.
  - References the customer **by ID** (another aggregate).
  - Records **domain events** (`OrderPlaced`) in an internal list; `pullEvents()` hands them to infrastructure after the state change.
  - `version` supports **optimistic concurrency**.
- **Repository:** saves the whole aggregate and its events in the **same transaction** (outbox). The `WHERE orders.version = $3` clause rejects concurrent modifications (lost-update protection) with a 409.
- **Application service:** loads/creates the aggregate, applies domain behavior, saves — it contains **orchestration**, not business rules. The catalog price lookup goes through a client representing another bounded context.

---

## Real-World Example

An insurance platform's "Policy" concept meant different things to Underwriting (risk, coverage rules), Billing (premium schedules), and Claims (coverage at the incident date). A single shared `policies` table with 140 columns made every change risky. Applying DDD, they split into three bounded contexts, each with its own Policy model, integrated through events like `PolicyIssued` and `PremiumChanged`. Teams could evolve their models independently, and business experts could read the domain code because it used their language.

---

## Interview Tip

- Separate **strategic** (ubiquitous language, bounded contexts, context maps) from **tactical** (entities, value objects, aggregates, events, repositories) DDD.
- Explain **aggregate rules**: protect invariants, small, reference by ID, one aggregate per transaction, events for cross-aggregate consistency.
- Connect **bounded contexts → microservice/module boundaries**.
- Be pragmatic: DDD for **complex core domains**, not for every CRUD service.
