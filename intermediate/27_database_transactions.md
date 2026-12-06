# Question 27: What are database transactions, and how do you implement them in Node.js?

**Difficulty:** Intermediate

---

## Answer

A **transaction** is a group of database operations that are treated as **one unit of work**: either **all succeed** (commit) or **none take effect** (rollback).

Classic example — transferring money: subtract from account A **and** add to account B. If the server crashes between the two updates without a transaction, money disappears.

### ACID properties

| Property | Meaning |
| --- | --- |
| **Atomicity** | All operations succeed or all are undone |
| **Consistency** | The database moves from one valid state to another; constraints (foreign keys, `CHECK`, unique) hold |
| **Isolation** | Concurrent transactions don't see each other's uncommitted, intermediate changes (degree depends on isolation level) |
| **Durability** | Once committed, data survives crashes (written to the write-ahead log) |

### Rules for transactions in Node.js

1. **All statements must run on the same connection.** With a pool, acquire one client and use it for `BEGIN ... COMMIT`. Using `pool.query()` for each statement may send them to **different** connections — that is **not** a transaction.
2. **Always roll back on error** and **always release** the connection (`finally`).
3. **Keep transactions short.** Don't make HTTP calls or wait for user input inside a transaction — locks and connections are held the whole time.
4. **Handle concurrency** with row locks (`SELECT ... FOR UPDATE`), atomic updates (`SET balance = balance - $1 WHERE balance >= $1`), or optimistic locking (version columns).
5. **Retry** on serialization failures or deadlocks (PostgreSQL error codes `40001`, `40P01`).

---

## How it works

```mermaid
sequenceDiagram
    participant API as Node.js service
    participant Pool as Connection pool
    participant DB as PostgreSQL

    API->>Pool: connect() - get ONE client
    API->>DB: BEGIN
    API->>DB: SELECT balance FROM accounts WHERE id=A FOR UPDATE
    Note over DB: row A locked for other writers
    API->>DB: UPDATE accounts SET balance = balance - 100 WHERE id=A
    API->>DB: UPDATE accounts SET balance = balance + 100 WHERE id=B
    API->>DB: INSERT INTO transfers (...)
    alt all statements succeeded
        API->>DB: COMMIT
        Note over DB: changes become visible + durable
    else any error
        API->>DB: ROLLBACK
        Note over DB: all changes discarded
    end
    API->>Pool: client.release()
```

---

## Code Example

### A reusable transaction helper (node-postgres)

```javascript
// transaction.js
import { pool } from './db.js';

const RETRYABLE = new Set(['40001', '40P01']); // serialization_failure, deadlock_detected

export async function withTransaction(work, { isolationLevel = 'READ COMMITTED', retries = 3 } = {}) {
  for (let attempt = 1; ; attempt++) {
    const client = await pool.connect();
    try {
      await client.query(`BEGIN ISOLATION LEVEL ${isolationLevel}`);
      const result = await work(client);
      await client.query('COMMIT');
      return result;
    } catch (error) {
      await client.query('ROLLBACK').catch(() => {}); // connection might be broken
      if (RETRYABLE.has(error.code) && attempt < retries) {
        await new Promise((r) => setTimeout(r, 20 * 2 ** attempt + Math.random() * 20)); // backoff + jitter
        continue;
      }
      throw error;
    } finally {
      client.release();
    }
  }
}
```

### Money transfer

```javascript
// transfer-service.js
import { withTransaction } from './transaction.js';

export class InsufficientFundsError extends Error {
  statusCode = 422;
}

export async function transferMoney({ fromAccountId, toAccountId, amountCents, reference }) {
  if (fromAccountId === toAccountId) throw new Error('Cannot transfer to the same account');
  if (!Number.isInteger(amountCents) || amountCents <= 0) throw new Error('Invalid amount');

  return withTransaction(async (client) => {
    // Lock both rows in a consistent order (by id) to avoid deadlocks
    const [firstId, secondId] = [fromAccountId, toAccountId].sort();
    await client.query('SELECT id FROM accounts WHERE id = ANY($1) ORDER BY id FOR UPDATE', [[firstId, secondId]]);

    // Atomic conditional debit: fails if insufficient funds
    const debit = await client.query(
      'UPDATE accounts SET balance_cents = balance_cents - $1 WHERE id = $2 AND balance_cents >= $1 RETURNING balance_cents',
      [amountCents, fromAccountId],
    );
    if (debit.rowCount === 0) throw new InsufficientFundsError('Insufficient funds');

    await client.query('UPDATE accounts SET balance_cents = balance_cents + $1 WHERE id = $2', [amountCents, toAccountId]);

    const { rows } = await client.query(
      `INSERT INTO transfers (from_account_id, to_account_id, amount_cents, reference)
       VALUES ($1, $2, $3, $4) RETURNING id, created_at`,
      [fromAccountId, toAccountId, amountCents, reference],
    );

    return { transferId: rows[0].id, newBalanceCents: debit.rows[0].balance_cents };
  });
}
```

### The same idea with an ORM (Prisma)

```javascript
await prisma.$transaction(async (tx) => {
  const from = await tx.account.update({
    where: { id: fromAccountId },
    data: { balanceCents: { decrement: amountCents } },
  });
  if (from.balanceCents < 0) throw new Error('Insufficient funds'); // throwing rolls back
  await tx.account.update({ where: { id: toAccountId }, data: { balanceCents: { increment: amountCents } } });
});
```

### MongoDB (multi-document transaction; requires a replica set)

```javascript
const session = mongoClient.startSession();
try {
  await session.withTransaction(async () => {
    await accounts.updateOne({ _id: fromId, balance: { $gte: amount } }, { $inc: { balance: -amount } }, { session });
    await accounts.updateOne({ _id: toId }, { $inc: { balance: amount } }, { session });
  });
} finally {
  await session.endSession();
}
```

## Code Explanation

- **`withTransaction`** acquires **one** client, runs `BEGIN`, executes the callback, and `COMMIT`s. Any error triggers `ROLLBACK`. `finally` always releases the client. It also retries **serialization failures and deadlocks** with exponential backoff and jitter — these are normal under concurrency, not bugs.
- **Locking in a consistent order** (sorted IDs) prevents two simultaneous transfers A→B and B→A from deadlocking each other.
- **Conditional atomic update** (`WHERE balance_cents >= $1`) makes the balance check and the debit one operation — no race window between "read balance" and "write balance".
- **Money as integer cents** avoids floating-point rounding errors (`0.1 + 0.2 !== 0.3`).
- **Prisma's interactive transaction** passes a `tx` client; throwing inside rolls everything back.
- **MongoDB's `withTransaction`** automatically retries on transient errors; every operation must receive the `session`.

---

## Real-World Example

An e-commerce checkout must: create the order, reserve inventory, and record the payment intent. Wrapping these in a transaction prevents "orders without reserved stock" if a step fails. However, the **external payment API call** happens **outside** the transaction (before or after, with idempotency keys and status tracking), because holding DB locks during a 2-second HTTP call would kill throughput. Coordinating across services requires patterns like **Saga** and **Outbox** (covered at the advanced level).

---

## Interview Tip

- Define **ACID** clearly with an example.
- Stress **same connection for all statements** and **rollback + release in `finally`**.
- Mention **row locking**, **atomic conditional updates**, **deadlock avoidance**, and **retries**.
- Mention **keeping external calls out of transactions** — a strong production-experience signal.
