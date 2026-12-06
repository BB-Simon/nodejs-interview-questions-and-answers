# Question 14: How do you design microservices with Node.js, and how should services communicate?

**Difficulty:** Advanced

---

## Answer

**Microservices** split a system into small, independently deployable services, each owning a **business capability** and **its own data**. Node.js is a popular choice for microservices because of fast startup, small footprint, and strong I/O performance.

### When microservices make sense (and when they don't)

✅ Multiple teams need to deploy independently; parts of the system have very different scaling or reliability needs; clear domain boundaries exist.

❌ Small team, unclear domain, early-stage product. A **modular monolith** (clear internal module boundaries, one deployable) is often the better starting point. Microservices add network failures, distributed data, observability and deployment complexity.

### Core design principles

1. **Bounded contexts** (from DDD): split by business capability (Orders, Payments, Inventory, Notifications), not by technical layer.
2. **Database per service:** no other service reads/writes your tables. Share data via APIs or events.
3. **Loose coupling, high cohesion:** a change in one service rarely requires changes in others.
4. **Design for failure:** timeouts, retries with backoff, circuit breakers, bulkheads, fallbacks.
5. **Observability from day one:** correlation IDs, distributed tracing, centralized logs, metrics.
6. **Versioned contracts:** backward-compatible API/event changes; consumer-driven contract tests.
7. **Automation:** CI/CD per service, infrastructure as code, containers/Kubernetes.

### Communication styles

| Style | Examples | Pros | Cons | Use for |
| --- | --- | --- | --- | --- |
| **Synchronous request/response** | REST/HTTP+JSON, **gRPC** (HTTP/2 + Protobuf), GraphQL federation | Simple mental model; immediate answer | **Temporal coupling** (both must be up); latency adds up; cascading failures | Queries needing an immediate answer |
| **Asynchronous messaging (commands)** | RabbitMQ, SQS, BullMQ | Decoupled in time; load leveling; retries | Eventual consistency; harder debugging | Tasks: "send this email", "generate invoice" |
| **Asynchronous events (pub/sub)** | Kafka, RabbitMQ topics, SNS/SQS, Redis Streams, NATS | Many consumers react independently; easy to add new consumers | Eventual consistency; event schema evolution | Facts: "OrderPlaced", "PaymentCaptured" |

**Rule of thumb:** use **sync calls for queries** that need fresh data to answer the user, and **events for propagating state changes** between services. Avoid long **synchronous call chains** (A → B → C → D): availability multiplies (99.9%⁴ ≈ 99.6%) and latency adds up.

### Supporting infrastructure

- **API Gateway / BFF** (Backend for Frontend): single entry point; auth, rate limiting, routing, response aggregation.
- **Service discovery**: Kubernetes DNS/Services, Consul.
- **Service mesh** (Istio, Linkerd): mTLS, retries, traffic splitting at the network layer.
- **Message broker**, **schema registry** for events.

---

## How it works

```mermaid
flowchart LR
    Client["Web / Mobile"] --> GW["API Gateway / BFF<br/>auth, rate limit, routing"]
    GW -->|"REST"| OS["Order Service<br/>(Node.js)"]
    GW -->|"REST"| CS["Catalog Service<br/>(Node.js)"]
    OS -->|"gRPC: check stock (sync)"| IS["Inventory Service"]
    OS --> ODB[("Orders DB")]
    CS --> CDB[("Catalog DB")]
    IS --> IDB[("Inventory DB")]
    OS -->|"publish OrderPlaced"| BUS{{"Event bus<br/>Kafka / RabbitMQ"}}
    BUS --> PS["Payment Service"]
    BUS --> NS["Notification Service"]
    BUS --> AS["Analytics Service"]
    PS -->|"publish PaymentCaptured"| BUS
    BUS --> OS
```

### How to read this diagram

- Clients talk only to the **gateway**.
- The Order service **synchronously** asks Inventory about stock (it needs the answer now), but **publishes an event** after placing the order.
- Payment, Notification, and Analytics react to `OrderPlaced` independently. Adding a new consumer (e.g., Fraud Detection) requires **no change** to the Order service.
- Each service owns its database; no shared tables.

---

## Code Example

### 1. A resilient synchronous call between services

```javascript
// inventory-client.js
import { request } from 'undici';

export class InventoryClient {
  constructor({ baseUrl, timeoutMs = 800 }) {
    this.baseUrl = baseUrl;
    this.timeoutMs = timeoutMs;
  }

  async checkStock(items, { requestId }) {
    const { statusCode, body } = await request(`${this.baseUrl}/v1/stock/check`, {
      method: 'POST',
      headers: { 'content-type': 'application/json', 'x-request-id': requestId },
      body: JSON.stringify({ items }),
      headersTimeout: this.timeoutMs,
      bodyTimeout: this.timeoutMs,
    });

    if (statusCode >= 500) {
      await body.dump();
      throw Object.assign(new Error(`Inventory unavailable (${statusCode})`), { retryable: true });
    }
    if (statusCode !== 200) {
      const error = await body.json();
      throw Object.assign(new Error(error.message ?? 'Stock check failed'), { status: statusCode });
    }
    return body.json(); // { available: boolean, missing: [...] }
  }
}
```

### 2. Publishing a domain event (RabbitMQ topic exchange)

```javascript
// event-publisher.js
import amqp from 'amqplib';

export async function createEventPublisher(url) {
  const connection = await amqp.connect(url);
  const channel = await connection.createConfirmChannel(); // broker confirms persistence
  await channel.assertExchange('domain-events', 'topic', { durable: true });

  return {
    async publish(type, data, { correlationId }) {
      const event = {
        id: crypto.randomUUID(),       // consumers use this for deduplication
        type,                          // e.g. "order.placed"
        version: 1,                    // schema version for evolution
        occurredAt: new Date().toISOString(),
        correlationId,
        data,
      };
      channel.publish('domain-events', type, Buffer.from(JSON.stringify(event)), {
        persistent: true,
        contentType: 'application/json',
        messageId: event.id,
      });
      await channel.waitForConfirms();
      return event.id;
    },
    close: () => connection.close(),
  };
}
```

### 3. Order service use case combining both

```javascript
// place-order.js
export async function placeOrder({ customerId, items, requestId }, { inventory, orders, events }) {
  const stock = await inventory.checkStock(items, { requestId }); // sync: need the answer now
  if (!stock.available) {
    throw Object.assign(new Error('Some items are out of stock'), { status: 409, details: stock.missing });
  }

  const order = await orders.create({ customerId, items, status: 'PENDING_PAYMENT' });

  // async: other services react on their own schedule
  await events.publish('order.placed', { orderId: order.id, customerId, items, totalCents: order.totalCents }, {
    correlationId: requestId,
  });

  return order;
}
```

## Code Explanation

- **`InventoryClient`** encapsulates the remote call: explicit **timeouts**, propagation of `x-request-id` for tracing, and classification of errors as **retryable** (5xx) vs **business errors** (4xx). In production you'd add retries with backoff and a circuit breaker (covered in separate questions).
- **Event envelope:** each event has a unique `id` (for idempotent consumers), `type`, `version` (for schema evolution), timestamp, and `correlationId`. **Confirm channels** ensure the broker has accepted the message before we continue.
- **`placeOrder`** shows the hybrid approach: a synchronous **query** for stock, then an asynchronous **event** for downstream processing.
- ⚠️ There's a subtle problem: if the process crashes **after** `orders.create` but **before** `events.publish`, the order exists but no event is sent (a **dual-write** problem). The fix is the **Transactional Outbox** pattern (next questions).

---

## Real-World Example

A retailer split its monolith into ~15 Node.js services. Early on, the checkout flow made 7 synchronous HTTP calls in sequence; any slow service slowed checkout, and outages cascaded. They redesigned: checkout synchronously validates only what the user must see immediately (price, stock), then emits `OrderPlaced`; payments, emails, loyalty points, and analytics happen asynchronously. Checkout p99 dropped from 2.4 s to 350 ms, and an outage of the email service no longer affected orders.

---

## Interview Tip

- Start with **"when to use microservices"** — mentioning the **modular monolith** shows judgment.
- Cover **bounded contexts, database per service, sync vs async communication, API gateway, observability, resilience**.
- Point out the **dual-write problem** and **eventual consistency** — natural bridges to Outbox and Saga questions.
- Mention **gRPC** for internal low-latency calls and **events** for decoupling.
