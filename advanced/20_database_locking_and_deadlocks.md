# Question 20: How does database locking work, what causes deadlocks, and how do you prevent and handle them in Node.js applications?

**Difficulty:** Advanced

---

## Answer

### Types of locks (PostgreSQL terms; MySQL is similar)

| Lock | Acquired by | Blocks |
| --- | --- | --- |
| **Row-level exclusive** | `UPDATE`, `DELETE`, `SELECT ... FOR UPDATE` | Other writers/`FOR UPDATE` on the same row (not plain readers, thanks to MVCC) |
| **Row-level shared** | `SELECT ... FOR SHARE` | Writers on the row |
| `FOR NO KEY UPDATE` / `FOR KEY SHARE` | Updates not touching keys / FK checks | Finer-grained variants that reduce blocking with foreign keys |
| **Table-level locks** | DDL (`ALTER TABLE` takes `ACCESS EXCLUSIVE`), `LOCK TABLE`, `CREATE INDEX` (`SHARE`) | Can block **all** reads/writes on the table |
| **Advisory locks** | `pg_advisory_lock(key)` / `pg_advisory_xact_lock(key)` | Application-defined mutual exclusion |
| **Gap / next-key locks** (MySQL InnoDB) | Locking reads and writes under Repeatable Read | Inserts into the locked range (prevents phantoms) |

**Pessimistic locking** = take locks before modifying (e.g., `FOR UPDATE`). **Optimistic locking** = don't lock; detect conflicts at write time (version column) and retry.

### Lock options

- **`NOWAIT`** — fail immediately if the row is locked.
- **`SKIP LOCKED`** — skip locked rows (perfect for job queues / outbox relays).
- **`lock_timeout`** — maximum time to wait for a lock.
- **`statement_timeout`** — maximum query duration.

### Deadlocks

A **deadlock** occurs when transactions wait for each other in a **cycle**:

- T1 locks row A, then wants row B.
- T2 locks row B, then wants row A.
- Neither can proceed.

The database detects the cycle (PostgreSQL checks after `deadlock_timeout`, default 1 s) and **aborts one transaction** with error **`40P01 deadlock_detected`** (MySQL: `ER_LOCK_DEADLOCK` 1213).

### Common causes

1. Updating the **same rows in different orders** in different code paths (transfers A→B and B→A).
2. **Foreign key** checks taking shared locks on parent rows while other transactions update them.
3. **Batch updates** without consistent ordering.
4. **Long transactions** that hold locks while doing other work (HTTP calls!) — increases overlap.
5. MySQL **gap locks** under Repeatable Read on non-unique index ranges.

### Prevention strategies

1. **Consistent lock ordering** — always lock rows in the same order (e.g., sort IDs).
2. **Short transactions** — no network calls, no user think-time inside transactions.
3. **Lock fewer rows** — precise `WHERE` clauses with indexes (unindexed `UPDATE ... WHERE` can lock many rows in MySQL).
4. **Use atomic statements** instead of read-then-write.
5. **Use `SKIP LOCKED`/`NOWAIT`** where waiting isn't necessary.
6. **Set `lock_timeout`** so blocked requests fail fast instead of piling up.
7. **Retry** deadlock victims automatically (idempotently) with jittered backoff.

### Handling DDL locks in production

`ALTER TABLE` on a busy table can wait behind a long transaction, and **all subsequent queries queue behind the ALTER** → outage. Use `SET lock_timeout = '3s'` for migrations, `CREATE INDEX CONCURRENTLY`, and add columns without defaults that rewrite the table (on older versions).

---

## How it works

```mermaid
sequenceDiagram
    participant T1 as Tx 1: transfer A -> B
    participant DB as PostgreSQL
    participant T2 as Tx 2: transfer B -> A

    T1->>DB: UPDATE accounts ... WHERE id = A  (locks A)
    T2->>DB: UPDATE accounts ... WHERE id = B  (locks B)
    T1->>DB: UPDATE accounts ... WHERE id = B  (waits for T2)
    T2->>DB: UPDATE accounts ... WHERE id = A  (waits for T1)
    Note over DB: cycle detected after deadlock_timeout
    DB-->>T2: ERROR 40P01 deadlock detected (T2 aborted)
    DB-->>T1: lock on B granted, T1 continues and commits
    Note over T2: application retries T2 -> succeeds
```

**Fix:** if both transactions lock `min(A, B)` first, then `max(A, B)`, the second one simply **waits** for the first instead of forming a cycle.

---

## Code Example

### 1. Consistent ordering + deadlock retry

```javascript
// transfer.js
import { pool } from './db.js';

const RETRYABLE = new Set(['40P01', '40001']);

export async function transfer({ fromId, toId, amountCents }) {
  for (let attempt = 1; attempt <= 3; attempt++) {
    const client = await pool.connect();
    try {
      await client.query('BEGIN');
      await client.query(`SET LOCAL lock_timeout = '2s'`); // fail fast instead of waiting forever

      // Lock both accounts in a deterministic order -> no cycles possible
      const ordered = [fromId, toId].sort();
      await client.query('SELECT id FROM accounts WHERE id = ANY($1::uuid[]) ORDER BY id FOR UPDATE', [ordered]);

      const debit = await client.query(
        'UPDATE accounts SET balance_cents = balance_cents - $1 WHERE id = $2 AND balance_cents >= $1',
        [amountCents, fromId],
      );
      if (debit.rowCount === 0) throw Object.assign(new Error('Insufficient funds'), { status: 422 });

      await client.query('UPDATE accounts SET balance_cents = balance_cents + $1 WHERE id = $2', [amountCents, toId]);
      await client.query('COMMIT');
      return;
    } catch (error) {
      await client.query('ROLLBACK').catch(() => {});
      if (RETRYABLE.has(error.code) && attempt < 3) {
        await new Promise((r) => setTimeout(r, 25 * attempt + Math.random() * 25));
        continue;
      }
      if (error.code === '55P03') { // lock_not_available (lock_timeout)
        throw Object.assign(new Error('Account is busy, please retry'), { status: 409, cause: error });
      }
      throw error;
    } finally {
      client.release();
    }
  }
}
```

### 2. Job queue with `SKIP LOCKED` (no contention between workers)

```javascript
export async function claimJobs(workerId, limit = 10) {
  const { rows } = await pool.query(
    `UPDATE jobs SET status = 'RUNNING', locked_by = $1, locked_at = now()
      WHERE id IN (
        SELECT id FROM jobs
         WHERE status = 'QUEUED' AND run_at <= now()
         ORDER BY run_at
         LIMIT $2
         FOR UPDATE SKIP LOCKED
      )
      RETURNING id, type, payload`,
    [workerId, limit],
  );
  return rows;
}
```

### 3. Advisory lock: only one instance runs a task

```javascript
import { createHash } from 'node:crypto';

function advisoryKey(name) {
  // Map a string to a signed 64-bit integer for pg_advisory_* functions
  return createHash('sha256').update(name).digest().readBigInt64BE(0).toString();
}

export async function runExclusively(name, task) {
  const client = await pool.connect();
  try {
    const { rows: [{ locked }] } = await client.query('SELECT pg_try_advisory_lock($1) AS locked', [advisoryKey(name)]);
    if (!locked) return { skipped: true }; // another instance is running it
    try {
      return { result: await task(client) };
    } finally {
      await client.query('SELECT pg_advisory_unlock($1)', [advisoryKey(name)]);
    }
  } finally {
    client.release();
  }
}

await runExclusively('nightly-invoice-generation', generateInvoices);
```

### 4. Investigating locks in production

```sql
-- Who is blocking whom?
SELECT blocked.pid      AS blocked_pid,
       blocked.query    AS blocked_query,
       blocking.pid     AS blocking_pid,
       blocking.query   AS blocking_query,
       now() - blocking.xact_start AS blocking_tx_age
  FROM pg_stat_activity blocked
  JOIN pg_stat_activity blocking
    ON blocking.pid = ANY(pg_blocking_pids(blocked.pid))
 WHERE blocked.wait_event_type = 'Lock';

-- Log deadlocks and long lock waits
ALTER SYSTEM SET log_lock_waits = on;   -- logs waits longer than deadlock_timeout
```

## Code Explanation

- **Transfer:** sorting IDs and locking with `ORDER BY id FOR UPDATE` acquires row locks in the same order for every transfer, eliminating the A→B / B→A cycle. `SET LOCAL lock_timeout` applies only within this transaction. Deadlock (`40P01`) and serialization (`40001`) errors are retried with jitter; `55P03` (lock timeout) becomes a clear 409 for the client.
- **`SKIP LOCKED`:** concurrent workers each claim **different** queued jobs without waiting on each other — the standard way to build a reliable DB-backed queue.
- **Advisory lock:** `pg_try_advisory_lock` returns immediately with `true`/`false`. Session-level advisory locks are tied to the **connection**, so we hold the same client for the task and unlock in `finally` (they are also released if the connection closes).
- **Diagnostics:** `pg_blocking_pids` shows blocking chains. A long-running "idle in transaction" session is a frequent culprit — set `idle_in_transaction_session_timeout` to protect the database.

---

## Real-World Example

An inventory service hit hundreds of deadlocks per hour during flash sales. Logs showed order-line updates touching product rows in **cart order** (arbitrary), so two carts with the same products in different orders deadlocked. Sorting product IDs before updating, plus automatic retry on `40P01`, reduced deadlocks to nearly zero. A separate incident — a migration adding an index without `CONCURRENTLY` — blocked writes for 4 minutes; the team added `lock_timeout` to all migrations.

---

## Interview Tip

- Explain **row vs table vs advisory locks** and **pessimistic vs optimistic** locking.
- Describe a **deadlock cycle** and the **consistent ordering** fix.
- Mention **`SKIP LOCKED`, `NOWAIT`, `lock_timeout`**, **short transactions**, and **retries on 40P01**.
- Mention **DDL locks in migrations** — a common production outage cause.
