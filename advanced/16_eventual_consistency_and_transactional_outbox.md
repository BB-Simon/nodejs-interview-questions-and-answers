# Question 16: What is eventual consistency, and how does the Transactional Outbox pattern solve the dual-write problem?

**Difficulty:** Advanced

---

## Answer

### Eventual consistency

In a distributed system where each service owns its data, you usually **cannot** update all services in one ACID transaction. Instead, changes propagate asynchronously (via events), and the system **eventually** becomes consistent: if no new updates occur, all replicas/services converge to the same state.

Examples:

- An order is created, and a few hundred milliseconds later the Loyalty service adds points.
- A product price changes, and the search index reflects it a few seconds later.

This is a deliberate trade-off (**CAP theorem**: during network partitions, choose between Consistency and Availability; **PACELC**: even without partitions, choose between latency and consistency). Most large systems choose availability + low latency and handle temporary inconsistency in the **product design** (e.g., "Your points will appear shortly").

### The dual-write problem

A service often needs to **update its database** *and* **publish an event**:

```javascript
await db.orders.insert(order);                  // write 1
await broker.publish('order.placed', orderEvent); // write 2
```

These two writes can't be atomic:

- Crash between them → order saved, **event lost** → downstream services never know.
- Publish first, then DB insert fails → **event for an order that doesn't exist**.
- Publishing inside the DB transaction → broker message sent even if the transaction later rolls back.

### Transactional Outbox pattern

1. In the **same local DB transaction** as the business change, insert the event into an **`outbox` table**.
2. A separate **relay** (poller or CDC) reads unpublished outbox rows and publishes them to the broker.
3. After successful publish, mark rows as published (or delete them).

Because the business row and the outbox row commit **atomically**, an event exists **if and only if** the business change committed. The relay may publish an event **more than once** (crash after publish, before marking) → consumers must be **idempotent** (dedupe by event ID).

### Relay options

| Approach | How | Trade-offs |
| --- | --- | --- |
| **Polling publisher** | Query `outbox WHERE published_at IS NULL` periodically, `FOR UPDATE SKIP LOCKED` for multiple relays | Simple; adds DB polling load; latency = poll interval |
| **Change Data Capture (CDC)** | Debezium reads the DB's write-ahead log (WAL/binlog) and publishes to Kafka | Low latency, no polling; more infrastructure |

The mirror pattern on the consumer side is the **Inbox** (store processed message IDs to deduplicate).

---

## How it works

```mermaid
sequenceDiagram
    participant API as Order Service
    participant DB as PostgreSQL
    participant Relay as Outbox Relay
    participant Broker as Kafka / RabbitMQ
    participant Cons as Consumer (Loyalty)

    API->>DB: BEGIN
    API->>DB: INSERT INTO orders (...)
    API->>DB: INSERT INTO outbox (event_id, type, payload)
    API->>DB: COMMIT (both or neither)
    API-->>API: respond 201 to client
    loop every 500 ms (or CDC stream)
        Relay->>DB: SELECT unpublished ... FOR UPDATE SKIP LOCKED
        Relay->>Broker: publish event (with event_id)
        Broker-->>Relay: ack
        Relay->>DB: UPDATE outbox SET published_at = now()
    end
    Broker->>Cons: deliver event (at-least-once)
    Cons->>Cons: dedupe by event_id (inbox), apply change
```

---

## Code Example

### Schema

```sql
CREATE TABLE outbox (
  id            BIGSERIAL PRIMARY KEY,
  event_id      UUID NOT NULL UNIQUE,
  aggregate_id  TEXT NOT NULL,          -- e.g. order id, used as message key for ordering
  type          TEXT NOT NULL,          -- e.g. 'order.placed'
  payload       JSONB NOT NULL,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at  TIMESTAMPTZ,
  attempts      INT NOT NULL DEFAULT 0
);
CREATE INDEX outbox_unpublished ON outbox (id) WHERE published_at IS NULL;
```

### Writing business data + event atomically

```javascript
// place-order.js
import { withTransaction } from './transaction.js';

export async function placeOrder({ customerId, items }) {
  return withTransaction(async (client) => {
    const totalCents = items.reduce((sum, i) => sum + i.priceCents * i.quantity, 0);

    const { rows: [order] } = await client.query(
      `INSERT INTO orders (customer_id, status, total_cents) VALUES ($1, 'PLACED', $2) RETURNING id, created_at`,
      [customerId, totalCents],
    );

    await client.query(
      `INSERT INTO outbox (event_id, aggregate_id, type, payload) VALUES ($1, $2, $3, $4)`,
      [crypto.randomUUID(), order.id, 'order.placed', { orderId: order.id, customerId, items, totalCents, version: 1 }],
    );

    return order; // no broker call here
  });
}
```

### Polling relay (safe to run on multiple instances)

```javascript
// outbox-relay.js
import { pool } from './db.js';
import { setTimeout as sleep } from 'node:timers/promises';

export async function runOutboxRelay(publisher, { batchSize = 100, idleDelayMs = 500, signal } = {}) {
  while (!signal?.aborted) {
    const published = await publishBatch(publisher, batchSize);
    if (published === 0) await sleep(idleDelayMs, undefined, { signal }).catch(() => {});
  }
}

async function publishBatch(publisher, batchSize) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    // SKIP LOCKED: multiple relay instances take different rows, no double-processing in parallel
    const { rows } = await client.query(
      `SELECT id, event_id, aggregate_id, type, payload
         FROM outbox
        WHERE published_at IS NULL
        ORDER BY id
        LIMIT $1
        FOR UPDATE SKIP LOCKED`,
      [batchSize],
    );

    for (const row of rows) {
      try {
        await publisher.publish(row.type, row.payload, { key: row.aggregate_id, messageId: row.event_id });
        await client.query('UPDATE outbox SET published_at = now() WHERE id = $1', [row.id]);
      } catch (error) {
        await client.query('UPDATE outbox SET attempts = attempts + 1 WHERE id = $1', [row.id]);
        console.error({ eventId: row.event_id, err: error }, 'Outbox publish failed; will retry');
        break; // keep ordering: stop this batch at the first failure
      }
    }

    await client.query('COMMIT');
    return rows.length;
  } catch (error) {
    await client.query('ROLLBACK').catch(() => {});
    throw error;
  } finally {
    client.release();
  }
}
```

### Cleanup job

```sql
-- Keep published rows for a while for debugging, then delete
DELETE FROM outbox WHERE published_at < now() - interval '7 days';
```

## Code Explanation

- **`placeOrder`** writes the order and the outbox event in **one transaction** — atomicity is guaranteed by PostgreSQL. The HTTP request completes without depending on broker availability: **the broker can be down and orders still work**.
- **Relay:**
  - `FOR UPDATE SKIP LOCKED` lets multiple relay instances run concurrently without blocking each other or publishing the same row at the same time.
  - Each event is published with `event_id` as the message ID (for consumer deduplication) and `aggregate_id` as the **key** (Kafka partition key → per-order ordering).
  - On failure, `attempts` is incremented and the batch stops, preserving order; the next loop retries. Monitoring `attempts` and the age of the oldest unpublished row detects stuck relays.
  - If the relay crashes **after** publishing but **before** commit, the row remains unpublished and will be **published again** → duplicates are possible by design → consumers must be idempotent.
- **Partial index** on unpublished rows keeps the polling query fast even as the table grows.

---

## Real-World Example

A marketplace's order service published events directly after DB commits. During a broker maintenance window, ~3,000 `order.placed` events were silently lost; sellers never got notified. After adopting the outbox pattern (later moved to **Debezium CDC** for lower latency), broker outages only delayed events; nothing was lost. They added an alert on "oldest unpublished outbox event > 60 s".

---

## Interview Tip

- Define **eventual consistency** and connect it to **CAP/PACELC** trade-offs.
- Explain the **dual-write problem** with concrete failure scenarios.
- Explain the **outbox** (atomic write + relay) and **why consumers still need idempotency**.
- Mention **polling with `SKIP LOCKED` vs CDC (Debezium)** and **monitoring outbox lag**.
