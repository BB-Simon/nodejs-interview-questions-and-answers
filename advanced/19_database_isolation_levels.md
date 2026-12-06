# Question 19: Explain database isolation levels and the anomalies they prevent. Which would you use for a booking or banking system?

**Difficulty:** Advanced

---

## Answer

**Isolation** (the "I" in ACID) defines how much concurrent transactions can see of each other's work. Stronger isolation prevents more anomalies but reduces concurrency (more locking, waiting, or aborted transactions).

### Anomalies

| Anomaly | What happens | Example |
| --- | --- | --- |
| **Dirty read** | Reading another transaction's **uncommitted** changes | T2 sees a balance that T1 later rolls back |
| **Non-repeatable read** | Reading the same row twice gives **different values** because another transaction committed in between | Price changes between two reads in the same report |
| **Phantom read** | Re-running a query returns **different rows** because another transaction inserted/deleted matching rows | "Count bookings for room 12 on May 1" changes mid-transaction |
| **Lost update** | Two transactions read, modify, and write the same row; one overwrites the other | Two admins set stock from 10 → 9 instead of 8 |
| **Write skew** | Two transactions read overlapping data, make decisions, and write **different** rows, violating a constraint together | Two doctors each check "at least one other doctor on call" and both go off call |

### SQL standard isolation levels

| Level | Dirty read | Non-repeatable read | Phantom | Notes |
| --- | --- | --- | --- | --- |
| **Read Uncommitted** | Possible | Possible | Possible | PostgreSQL treats it as Read Committed |
| **Read Committed** | Prevented | Possible | Possible | **Default in PostgreSQL, Oracle, SQL Server** |
| **Repeatable Read** | Prevented | Prevented | Possible (standard) | **Default in MySQL InnoDB**. PostgreSQL's RR is **snapshot isolation** and also prevents phantoms, but **not write skew** |
| **Serializable** | Prevented | Prevented | Prevented | Equivalent to running transactions one at a time. PostgreSQL uses **SSI** (Serializable Snapshot Isolation): transactions may fail with `40001 serialization_failure` and must be **retried** |

### Implementation differences matter

- **PostgreSQL** uses **MVCC** (multi-version concurrency control): readers don't block writers and vice versa. Each transaction (RR/Serializable) or statement (RC) sees a **snapshot**.
- **MySQL InnoDB** RR uses MVCC snapshots for plain reads but **next-key/gap locks** for locking reads (`SELECT ... FOR UPDATE`) and writes to prevent phantoms.
- **Lost updates** aren't fully prevented by Read Committed. Use atomic updates (`SET qty = qty - 1`), `SELECT ... FOR UPDATE`, optimistic locking (version column), or higher isolation.

### Choosing for booking/banking

- **Default: Read Committed + explicit concurrency control** where needed:
  - **Atomic conditional updates** (`UPDATE ... WHERE balance >= $1`).
  - **Row locks** (`SELECT ... FOR UPDATE`) for read-then-write logic on known rows.
  - **Constraints**: `UNIQUE`, `CHECK (balance >= 0)`, PostgreSQL **exclusion constraints** for overlapping time ranges (perfect for bookings).
  - **Optimistic locking** with version columns for user-facing edits.
- **Serializable** for complex invariants spanning multiple rows/tables (write-skew risks), **with automatic retries**. It's simpler to reason about, at the cost of retries under contention.

---

## How it works

```mermaid
sequenceDiagram
    participant T1 as Transaction 1 (Dr. Alice)
    participant DB as PostgreSQL (Repeatable Read)
    participant T2 as Transaction 2 (Dr. Bob)

    T1->>DB: BEGIN, then SELECT count(*) FROM on_call WHERE shift=7 -> 2
    T2->>DB: BEGIN, then SELECT count(*) FROM on_call WHERE shift=7 -> 2
    T1->>DB: DELETE FROM on_call WHERE doctor='alice' AND shift=7
    T2->>DB: DELETE FROM on_call WHERE doctor='bob' AND shift=7
    T1->>DB: COMMIT (ok)
    T2->>DB: COMMIT (ok under RR -> nobody on call! write skew)
    Note over DB: Under SERIALIZABLE, one COMMIT fails with 40001 -> retry -> sees count=1 -> refuses
```

**How to read it:** both transactions read a consistent snapshot showing 2 doctors on call, each removes a **different** row, so there's no write conflict. Snapshot isolation (PostgreSQL RR) allows it; Serializable detects the dangerous read/write dependency and aborts one transaction.

---

## Code Example

### 1. Lost update and three fixes

```javascript
// ❌ Lost update under Read Committed: read-modify-write in application code
async function decrementStockUnsafe(client, sku) {
  const { rows } = await client.query('SELECT quantity FROM stock WHERE sku = $1', [sku]);
  await client.query('UPDATE stock SET quantity = $1 WHERE sku = $2', [rows[0].quantity - 1, sku]);
}

// ✅ Fix 1: atomic conditional update (best when possible)
async function decrementStock(client, sku) {
  const { rowCount } = await client.query(
    'UPDATE stock SET quantity = quantity - 1 WHERE sku = $1 AND quantity > 0',
    [sku],
  );
  if (rowCount === 0) throw new Error('Out of stock');
}

// ✅ Fix 2: pessimistic lock when logic needs the value first
async function decrementStockLocked(client, sku) {
  const { rows } = await client.query('SELECT quantity FROM stock WHERE sku = $1 FOR UPDATE', [sku]);
  if (rows[0].quantity <= 0) throw new Error('Out of stock');
  await client.query('UPDATE stock SET quantity = quantity - 1 WHERE sku = $1', [sku]);
}

// ✅ Fix 3: optimistic locking with a version column (good for user edits)
async function updateProductPrice(pool, { id, priceCents, expectedVersion }) {
  const { rowCount } = await pool.query(
    'UPDATE products SET price_cents = $1, version = version + 1 WHERE id = $2 AND version = $3',
    [priceCents, id, expectedVersion],
  );
  if (rowCount === 0) {
    throw Object.assign(new Error('Product was modified by someone else; reload and try again'), { status: 409 });
  }
}
```

### 2. Booking without double-booking: exclusion constraint

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE room_bookings (
  id       BIGSERIAL PRIMARY KEY,
  room_id  INT NOT NULL,
  stay     TSTZRANGE NOT NULL,
  guest_id UUID NOT NULL,
  -- No two bookings for the same room may have overlapping time ranges
  EXCLUDE USING gist (room_id WITH =, stay WITH &&)
);
```

```javascript
async function bookRoom(pool, { roomId, checkIn, checkOut, guestId }) {
  try {
    const { rows } = await pool.query(
      `INSERT INTO room_bookings (room_id, stay, guest_id)
       VALUES ($1, tstzrange($2, $3, '[)'), $4) RETURNING id`,
      [roomId, checkIn, checkOut, guestId],
    );
    return rows[0];
  } catch (error) {
    if (error.code === '23P01') { // exclusion_violation
      throw Object.assign(new Error('Room is not available for these dates'), { status: 409 });
    }
    throw error;
  }
}
```

### 3. Serializable transaction with automatic retry

```javascript
async function goOffCall(pool, doctor, shiftId) {
  for (let attempt = 1; attempt <= 5; attempt++) {
    const client = await pool.connect();
    try {
      await client.query('BEGIN ISOLATION LEVEL SERIALIZABLE');
      const { rows: [{ count }] } = await client.query(
        'SELECT count(*)::int AS count FROM on_call WHERE shift_id = $1',
        [shiftId],
      );
      if (count < 2) throw Object.assign(new Error('At least one doctor must remain on call'), { status: 409 });
      await client.query('DELETE FROM on_call WHERE shift_id = $1 AND doctor = $2', [shiftId, doctor]);
      await client.query('COMMIT');
      return;
    } catch (error) {
      await client.query('ROLLBACK').catch(() => {});
      if (error.code === '40001' && attempt < 5) {
        await new Promise((r) => setTimeout(r, Math.random() * 50 * attempt)); // jittered backoff
        continue;
      }
      throw error;
    } finally {
      client.release();
    }
  }
}
```

## Code Explanation

- **Lost update:** two concurrent calls of `decrementStockUnsafe` both read 10 and both write 9. **Fix 1** makes the database compute the new value atomically and enforces the rule in the `WHERE` clause. **Fix 2** locks the row so the second transaction waits until the first commits, then reads the updated value. **Fix 3** detects conflicts at write time using a `version` column and asks the user to retry — no locks held while the user is editing.
- **Exclusion constraint:** the database itself guarantees no overlapping bookings for the same room, regardless of isolation level or application bugs. `'[)'` means check-in inclusive, check-out exclusive, so back-to-back bookings are allowed. Error code `23P01` is mapped to a 409.
- **Serializable + retry:** PostgreSQL's SSI detects the write-skew pattern and aborts one transaction with `40001`. Retrying re-runs the logic with fresh data, and the second doctor's request is correctly refused. Always wrap Serializable transactions in **retry logic**.

---

## Real-World Example

A ticketing platform oversold seats during a concert presale: the code checked availability with `SELECT` and then inserted a ticket, under Read Committed. Thousands of concurrent requests passed the check simultaneously. They fixed it with a `UNIQUE(event_id, seat_id)` constraint for assigned seats and an atomic `UPDATE inventory SET sold = sold + 1 WHERE event_id = $1 AND sold < capacity` for general admission — no isolation level change needed.

---

## Interview Tip

- Define each **anomaly** with an example and map them to **isolation levels**.
- Mention **database-specific behavior** (PostgreSQL RC default + snapshot RR + SSI; MySQL RR with gap locks).
- Show **practical tools**: atomic updates, `FOR UPDATE`, optimistic locking, constraints (unique/exclusion), Serializable **with retries**.
- Explain **write skew** — it's the anomaly senior candidates are expected to know.
