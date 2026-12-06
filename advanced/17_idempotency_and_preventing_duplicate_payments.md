# Question 17: What is idempotency, and how would you prevent duplicate payment requests in a Node.js API?

**Difficulty:** Advanced

---

## Answer

An operation is **idempotent** if performing it **multiple times has the same effect as performing it once**.

In distributed systems, duplicates are **normal**, not exceptional:

- A mobile client times out and **retries**, but the first request actually succeeded.
- A user **double-clicks** "Pay".
- A load balancer or service mesh **retries** on a connection reset.
- A message broker **redelivers** a message (at-least-once delivery).
- A webhook provider **re-sends** an event.

For reads and `PUT`/`DELETE`, idempotency is natural. For **`POST` operations with side effects** (charging a card, creating an order, sending money), you must **design** idempotency explicitly.

### The Idempotency-Key pattern (used by Stripe, Adyen, PayPal)

1. The client generates a **unique key** (UUID) per **logical operation** and sends it in an `Idempotency-Key` header. Retries reuse the **same** key.
2. The server stores the key with a **request fingerprint** (hash of the body + user) and the **result**.
3. On a repeated key:
   - Same fingerprint + completed → **return the stored response** (don't execute again).
   - Same key, **different** request body → **422/409** (client bug).
   - Same key, still **in progress** → **409 Conflict** (or wait), never execute concurrently.
4. Keys expire after a retention window (e.g., 24 hours).

### Layers of protection

| Layer | Mechanism |
| --- | --- |
| **Client** | Disable button after click; reuse the same idempotency key on retries |
| **API** | Idempotency-Key table with **unique constraint** + stored responses |
| **Database** | Unique constraints on business keys (e.g., one payment per `order_id`), conditional state transitions (`UPDATE ... WHERE status = 'PENDING'`) |
| **Payment provider** | Pass an idempotency key to Stripe/Adyen too, so retries to the provider don't double-charge |
| **Consumers** | Inbox/deduplication by message ID |

### Race conditions to handle

Two identical requests can arrive **simultaneously** on different instances. A "check-then-insert" without a lock lets both pass. The solution is an **atomic insert with a unique constraint** (`INSERT ... ON CONFLICT DO NOTHING`) — only one request "wins" the key.

---

## How it works

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Payment API
    participant DB as PostgreSQL
    participant PSP as Payment provider (Stripe)

    C->>API: POST /payments  Idempotency-Key: K1
    API->>DB: INSERT idempotency_keys (K1, fingerprint, status=IN_PROGRESS) ON CONFLICT DO NOTHING
    DB-->>API: inserted (this request owns K1)
    API->>PSP: create charge (provider idempotency key = K1)
    PSP-->>API: charge succeeded
    API->>DB: save payment + update K1: COMPLETED, response=201 {...}
    API--xC: response lost (network timeout)

    C->>API: retry POST /payments  Idempotency-Key: K1
    API->>DB: INSERT K1 ... ON CONFLICT DO NOTHING
    DB-->>API: conflict (already exists)
    API->>DB: SELECT K1 -> COMPLETED, same fingerprint
    API-->>C: 201 {...} replayed (no second charge)
```

---

## Code Example

### Schema

```sql
CREATE TABLE idempotency_keys (
  user_id        UUID        NOT NULL,
  key            TEXT        NOT NULL,
  fingerprint    TEXT        NOT NULL,           -- hash of method + path + body
  status         TEXT        NOT NULL CHECK (status IN ('IN_PROGRESS', 'COMPLETED')),
  response_code  INT,
  response_body  JSONB,
  locked_until   TIMESTAMPTZ NOT NULL,           -- recover from crashed requests
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, key)
);

CREATE TABLE payments (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id      UUID NOT NULL UNIQUE,            -- business-level guard: one payment per order
  amount_cents  INT  NOT NULL,
  provider_ref  TEXT NOT NULL,
  status        TEXT NOT NULL,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Idempotency middleware

```javascript
// idempotency.js
import { createHash } from 'node:crypto';
import { pool } from './db.js';

const LOCK_MS = 60_000;

function fingerprintOf(req) {
  return createHash('sha256')
    .update(`${req.method}:${req.baseUrl}${req.path}:${JSON.stringify(req.body ?? {})}`)
    .digest('hex');
}

export function idempotent() {
  return async (req, res, next) => {
    const key = req.get('idempotency-key');
    if (!key || key.length > 255) {
      return res.status(400).json({ error: 'A valid Idempotency-Key header is required' });
    }

    const userId = req.user.id;
    const fingerprint = fingerprintOf(req);

    // 1. Atomically claim the key (only one concurrent request can win)
    const claim = await pool.query(
      `INSERT INTO idempotency_keys (user_id, key, fingerprint, status, locked_until)
       VALUES ($1, $2, $3, 'IN_PROGRESS', now() + $4 * interval '1 millisecond')
       ON CONFLICT (user_id, key) DO NOTHING`,
      [userId, key, fingerprint, LOCK_MS],
    );

    if (claim.rowCount === 0) {
      // 2. Key exists: inspect it
      const { rows: [existing] } = await pool.query(
        'SELECT fingerprint, status, response_code, response_body, locked_until FROM idempotency_keys WHERE user_id = $1 AND key = $2',
        [userId, key],
      );

      if (existing.fingerprint !== fingerprint) {
        return res.status(422).json({ error: 'Idempotency-Key was already used with a different request' });
      }
      if (existing.status === 'COMPLETED') {
        res.set('Idempotent-Replayed', 'true');
        return res.status(existing.response_code).json(existing.response_body);
      }
      // IN_PROGRESS: either a concurrent request, or a crashed one whose lock hasn't expired yet
      const takeover = await pool.query(
        `UPDATE idempotency_keys SET locked_until = now() + $3 * interval '1 millisecond'
          WHERE user_id = $1 AND key = $2 AND status = 'IN_PROGRESS' AND locked_until < now()`,
        [userId, key, LOCK_MS],
      );
      if (takeover.rowCount === 0) {
        res.set('Retry-After', '2');
        return res.status(409).json({ error: 'A request with this Idempotency-Key is already in progress' });
      }
      // lock expired -> we took over; fall through and execute
    }

    // 3. Capture the response to store it for replays
    const originalJson = res.json.bind(res);
    res.json = (body) => {
      const done = res.statusCode < 500
        ? pool.query(
            `UPDATE idempotency_keys SET status = 'COMPLETED', response_code = $3, response_body = $4
              WHERE user_id = $1 AND key = $2`,
            [userId, key, res.statusCode, body],
          )
        : pool.query('DELETE FROM idempotency_keys WHERE user_id = $1 AND key = $2', [userId, key]); // allow retry on 5xx
      done.catch((error) => req.log?.error({ err: error }, 'Failed to persist idempotency result'));
      return originalJson(body);
    };

    next();
  };
}
```

### Payment route with layered protection

```javascript
// payments.routes.js
import Stripe from 'stripe';
import { idempotent } from './idempotency.js';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

router.post('/payments', authenticate, idempotent(), async (req, res) => {
  const { orderId } = req.body;
  const order = await orders.findForCustomer(orderId, req.user.id);
  if (!order) return res.status(404).json({ error: 'Order not found' });
  if (order.status === 'PAID') return res.status(409).json({ error: 'Order already paid' });

  // Provider-level idempotency: retries to Stripe with the same key never double-charge
  const intent = await stripe.paymentIntents.create(
    { amount: order.totalCents, currency: 'usd', customer: req.user.stripeCustomerId, confirm: true, payment_method: req.body.paymentMethodId },
    { idempotencyKey: `payment:${order.id}` },
  );

  const payment = await withTransaction(async (client) => {
    // Business-level guard: UNIQUE(order_id) + conditional state transition
    const { rows: [saved] } = await client.query(
      `INSERT INTO payments (order_id, amount_cents, provider_ref, status)
       VALUES ($1, $2, $3, $4)
       ON CONFLICT (order_id) DO UPDATE SET provider_ref = EXCLUDED.provider_ref
       RETURNING id, status`,
      [order.id, order.totalCents, intent.id, intent.status],
    );
    await client.query(`UPDATE orders SET status = 'PAID' WHERE id = $1 AND status = 'PENDING_PAYMENT'`, [order.id]);
    return saved;
  });

  res.status(201).json({ paymentId: payment.id, status: payment.status });
});
```

## Code Explanation

- **Atomic claim:** `INSERT ... ON CONFLICT DO NOTHING` on the primary key `(user_id, key)` guarantees only **one** request owns a key, even across many instances. Keys are scoped per user so one user can't replay another's results.
- **Fingerprint check:** reusing a key with a different body indicates a client bug; we refuse instead of returning an unrelated stored response.
- **Replay:** completed keys return the stored status and body with an `Idempotent-Replayed` header — the client gets exactly what the first request produced.
- **In-progress handling:** concurrent duplicates get **409 + Retry-After**. If the original request crashed, its `locked_until` expires and a retry can take over.
- **Response capture:** wrapping `res.json` stores the result. 5xx results **delete** the key so the client can retry safely (the operation didn't complete).
- **Layer 2 (provider):** Stripe's `idempotencyKey` derived from the order ID makes even internal retries to Stripe safe.
- **Layer 3 (database):** `UNIQUE(order_id)` makes a second payment row for the same order impossible, and the conditional `UPDATE ... WHERE status = 'PENDING_PAYMENT'` makes the state transition happen once.

---

## Real-World Example

A food-delivery app found ~0.3% of payments were duplicated: Android clients retried requests after a 10 s timeout while the payment provider sometimes took 12 s. Adding client-generated idempotency keys, the server-side idempotency table, and provider idempotency keys eliminated duplicates. Customer-support refund tickets dropped significantly, and the team added a metric for `Idempotent-Replayed` responses to monitor retry behavior.

---

## Interview Tip

- Define idempotency and explain **why duplicates are inevitable** (retries, double clicks, redelivery).
- Describe the **Idempotency-Key** flow, including **fingerprints, in-progress conflicts, stored responses, expiry**.
- Emphasize **atomic claiming (unique constraint)** to beat race conditions.
- Mention **defense in depth**: client, API, DB constraints, provider keys, idempotent consumers.
