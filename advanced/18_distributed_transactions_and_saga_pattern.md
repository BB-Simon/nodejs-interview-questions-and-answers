# Question 18: How do you handle distributed transactions across microservices? Explain 2PC and the Saga pattern.

**Difficulty:** Advanced

---

## Answer

When one business operation spans **multiple services with separate databases** (e.g., Order, Payment, Inventory, Shipping), you can't wrap it in a single ACID transaction.

### Option 1: Two-Phase Commit (2PC)

A **coordinator** asks all participants to **prepare** (lock resources and vote), then tells all to **commit** (if all voted yes) or **abort**.

- ✅ Strong consistency (atomic across participants).
- ❌ **Blocking:** if the coordinator fails after "prepare", participants hold locks indefinitely.
- ❌ Requires all participants to support XA/2PC (most message brokers, many NoSQL DBs, and third-party APIs like Stripe don't).
- ❌ Poor availability and latency; tight coupling.

2PC is rarely used between microservices. It's mostly found inside distributed databases (e.g., Spanner, CockroachDB use variants internally).

### Option 2: Saga pattern (the standard approach)

A **saga** is a **sequence of local transactions**. Each step commits in its own service and triggers the next step. If a step fails, the saga runs **compensating transactions** to semantically undo previous steps.

- Compensation is a **business action**, not a database rollback: "refund the payment", "release the reserved stock", "cancel the order".
- Some actions can't be undone (an email was sent) → compensate with another action ("send cancellation email"), or order the steps so irreversible actions happen **last** (the **pivot** step).

### Two coordination styles

| | **Choreography** | **Orchestration** |
| --- | --- | --- |
| How | Each service listens to events and emits new ones; no central coordinator | A central **orchestrator** (state machine) sends commands and handles replies |
| Pros | Simple for 2–4 steps; loose coupling | Clear flow in one place; easier to monitor, test, change; handles complex branching/timeouts |
| Cons | Flow is implicit and spread across services; cyclic dependencies; hard to debug | Orchestrator is an extra component; risk of putting too much logic in it |
| Tools | Kafka/RabbitMQ events | Custom state machine + DB, **Temporal**, AWS Step Functions, Camunda/Zeebe |

### Saga properties and pitfalls

- Sagas provide **ACD** but not **I** (isolation): other transactions can see intermediate states ("order pending"). Mitigations: **semantic locks** (status fields like `PENDING`), commutative updates, re-reading values, versioning.
- Every step and compensation must be **idempotent** (messages may be redelivered).
- Persist saga **state** so it survives crashes; use **timeouts** for steps that never reply.
- Use the **outbox** pattern so state changes and messages are published atomically.

---

## How it works

```mermaid
sequenceDiagram
    participant O as Order Saga Orchestrator
    participant INV as Inventory Service
    participant PAY as Payment Service
    participant SHIP as Shipping Service

    O->>O: create saga (state = STARTED), order PENDING
    O->>INV: ReserveStock(orderId)
    INV-->>O: StockReserved
    O->>PAY: ChargePayment(orderId, amount)
    alt payment succeeds
        PAY-->>O: PaymentCharged
        O->>SHIP: CreateShipment(orderId)
        SHIP-->>O: ShipmentCreated
        O->>O: order CONFIRMED, saga COMPLETED
    else payment fails
        PAY-->>O: PaymentFailed
        O->>INV: ReleaseStock(orderId)  [compensation]
        INV-->>O: StockReleased
        O->>O: order CANCELLED, saga COMPENSATED
    end
```

```mermaid
stateDiagram-v2
    [*] --> STARTED
    STARTED --> STOCK_RESERVED: StockReserved
    STARTED --> FAILED: StockUnavailable
    STOCK_RESERVED --> PAYMENT_CHARGED: PaymentCharged
    STOCK_RESERVED --> COMPENSATING: PaymentFailed / timeout
    PAYMENT_CHARGED --> COMPLETED: ShipmentCreated
    PAYMENT_CHARGED --> COMPENSATING: ShipmentFailed
    COMPENSATING --> COMPENSATED: all compensations done
    COMPLETED --> [*]
    COMPENSATED --> [*]
    FAILED --> [*]
```

### How to read these diagrams

- **Sequence diagram:** the orchestrator drives each step. On payment failure, it compensates the steps that already succeeded (stock reservation), in reverse order.
- **State diagram:** the saga is a persisted state machine. Each incoming reply moves it to the next state. If a shipment fails after payment, the saga must compensate **both** payment (refund) and stock (release).

---

## Code Example

A simplified orchestrator persisted in PostgreSQL, communicating via a message bus (commands out, replies in). Each handler is idempotent.

```javascript
// order-saga.js
import { withTransaction } from './transaction.js';

const STEPS = [
  { name: 'reserveStock', command: 'inventory.reserve', success: 'inventory.reserved', compensate: 'inventory.release' },
  { name: 'chargePayment', command: 'payment.charge', success: 'payment.charged', compensate: 'payment.refund' },
  { name: 'createShipment', command: 'shipping.create', success: 'shipping.created', compensate: null }, // last step
];

export class OrderSagaOrchestrator {
  constructor({ outbox }) {
    this.outbox = outbox; // writes commands to the outbox table in the same transaction
  }

  async start(order) {
    return withTransaction(async (client) => {
      const { rows: [saga] } = await client.query(
        `INSERT INTO sagas (id, order_id, state, step_index, payload, deadline)
         VALUES ($1, $2, 'RUNNING', 0, $3, now() + interval '2 minutes') RETURNING *`,
        [crypto.randomUUID(), order.id, order],
      );
      await this.#sendCommand(client, saga, STEPS[0]);
      return saga.id;
    });
  }

  // Called by the message consumer for every reply event
  async onReply(reply) {
    await withTransaction(async (client) => {
      // Lock the saga row: replies for the same saga are processed one at a time
      const { rows: [saga] } = await client.query('SELECT * FROM sagas WHERE id = $1 FOR UPDATE', [reply.sagaId]);
      if (!saga || ['COMPLETED', 'COMPENSATED', 'FAILED'].includes(saga.state)) return; // late/duplicate reply

      // Idempotency: ignore replies we've already applied
      const seen = await client.query(
        'INSERT INTO saga_replies (saga_id, message_id) VALUES ($1, $2) ON CONFLICT DO NOTHING',
        [saga.id, reply.messageId],
      );
      if (seen.rowCount === 0) return;

      if (saga.state === 'RUNNING') {
        const step = STEPS[saga.step_index];
        if (reply.type === step.success) {
          const next = saga.step_index + 1;
          if (next === STEPS.length) {
            await client.query(`UPDATE sagas SET state = 'COMPLETED' WHERE id = $1`, [saga.id]);
            await client.query(`UPDATE orders SET status = 'CONFIRMED' WHERE id = $1`, [saga.order_id]);
            return;
          }
          await client.query('UPDATE sagas SET step_index = $2 WHERE id = $1', [saga.id, next]);
          await this.#sendCommand(client, { ...saga, step_index: next }, STEPS[next]);
        } else {
          // Failure of the current step -> compensate previously completed steps
          await this.#startCompensation(client, saga, saga.step_index - 1, reply.reason);
        }
      } else if (saga.state === 'COMPENSATING' && reply.type.endsWith('.compensated')) {
        await this.#startCompensation(client, saga, saga.step_index - 1);
      }
    });
  }

  async #startCompensation(client, saga, fromIndex, reason) {
    for (let i = fromIndex; i >= 0; i--) {
      if (STEPS[i].compensate) {
        await client.query(
          `UPDATE sagas SET state = 'COMPENSATING', step_index = $2, failure_reason = COALESCE(failure_reason, $3) WHERE id = $1`,
          [saga.id, i, reason ?? null],
        );
        await this.outbox.add(client, STEPS[i].compensate, { sagaId: saga.id, orderId: saga.order_id });
        return; // wait for "<x>.compensated" reply, then continue with the previous step
      }
    }
    await client.query(`UPDATE sagas SET state = 'COMPENSATED' WHERE id = $1`, [saga.id]);
    await client.query(`UPDATE orders SET status = 'CANCELLED' WHERE id = $1`, [saga.order_id]);
  }

  async #sendCommand(client, saga, step) {
    await this.outbox.add(client, step.command, { sagaId: saga.id, orderId: saga.order_id, order: saga.payload });
  }
}
```

A participant handler (Inventory) — local transaction + idempotency + reply via outbox:

```javascript
// inventory-handlers.js
export async function handleReserve(command, { outbox }) {
  await withTransaction(async (client) => {
    const fresh = await client.query(
      'INSERT INTO processed_messages (message_id) VALUES ($1) ON CONFLICT DO NOTHING',
      [command.messageId],
    );
    if (fresh.rowCount === 0) return; // duplicate command

    for (const item of command.order.items) {
      const { rowCount } = await client.query(
        'UPDATE stock SET reserved = reserved + $1 WHERE sku = $2 AND available - reserved >= $1',
        [item.quantity, item.sku],
      );
      if (rowCount === 0) {
        // Throwing rolls back ALL reservations made so far in this transaction.
        // The .catch below then writes the failure reply in its own transaction.
        throw Object.assign(new Error(`Insufficient stock for ${item.sku}`), { business: true });
      }
    }
    await outbox.add(client, 'inventory.reserved', { sagaId: command.sagaId });
  }).catch(async (error) => {
    if (!error.business) throw error; // technical error -> message will be retried
    await withTransaction((client) =>
      outbox.add(client, 'inventory.reservation_failed', { sagaId: command.sagaId, reason: error.message }),
    );
  });
}
```

A timeout sweeper handles steps that never reply:

```javascript
// Periodically: sagas past their deadline get compensated
// SELECT id FROM sagas WHERE state = 'RUNNING' AND deadline < now() FOR UPDATE SKIP LOCKED
// -> treat as failure of the current step and start compensation
```

## Code Explanation

- **Saga state is persisted** (`sagas` table): `state`, `step_index`, `payload`, `deadline`. A crash of the orchestrator loses nothing; it resumes from the database.
- **`FOR UPDATE` on the saga row** serializes replies for the same saga, preventing races when two replies arrive concurrently.
- **`saga_replies` dedup** makes reply handling idempotent; at-least-once delivery may redeliver replies.
- **Commands are written to the outbox** in the same transaction as the state change, so "state advanced" and "command sent" are atomic (no dual-write).
- **Compensation runs backwards** through completed steps, one at a time, waiting for each `*.compensated` reply (by convention, participants answer `inventory.release` with `inventory.compensated`, `payment.refund` with `payment.compensated`).
- The **last step (shipment)** has no compensation in this example — irreversible or "pivot" steps should be ordered last.
- **Participant handler** (Inventory): local transaction, conditional update (`available - reserved >= qty`) prevents overselling, dedup by message ID, reply via outbox. Business failures produce a failure reply; technical failures are retried by the broker.
- **Timeouts:** a sweeper detects stuck sagas (e.g., the payment service never responded) and compensates.
- For complex workflows, **Temporal** (with a Node.js SDK) provides durable execution, retries, timers, and compensation as ordinary async code, so you don't hand-write this state machine.

---

## Real-World Example

A travel-booking platform books a flight, hotel, and car through three different providers. 2PC is impossible (external APIs). They use an **orchestrated saga** in Temporal: if the car booking fails, the hotel and flight are cancelled (compensations), and the user is notified. Because providers occasionally take minutes to respond, durable timers and retries are critical. Each provider call includes an idempotency key so retries never double-book.

---

## Interview Tip

- Explain why **2PC is rarely viable** in microservices (blocking, availability, lack of support).
- Explain **sagas, compensating transactions, choreography vs orchestration**, and **lack of isolation**.
- Stress **idempotency, persisted state, timeouts, and the outbox pattern** as required building blocks.
- Mention **Temporal / Step Functions** for production-grade orchestration.
