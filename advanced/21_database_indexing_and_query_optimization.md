# Question 21: How do database indexes work, and how do you optimize slow queries in a Node.js application?

**Difficulty:** Advanced

---

## Answer

### What an index is

An index is an auxiliary data structure that lets the database find rows **without scanning the whole table**. The default in PostgreSQL and MySQL is a **B-tree**: a balanced, sorted tree where lookups, range scans, and ordered reads take **O(log n)**.

Without an index, `WHERE email = 'x'` on 50 million rows is a **sequential scan**. With a B-tree index on `email`, it's a few page reads.

### Index types (PostgreSQL)

| Type | Good for |
| --- | --- |
| **B-tree** (default) | Equality, ranges (`<`, `>`, `BETWEEN`), `ORDER BY`, prefix `LIKE 'abc%'` |
| **Hash** | Equality only |
| **GIN** | `JSONB` containment (`@>`), arrays, full-text search (`tsvector`), trigram (`pg_trgm`) for `ILIKE '%term%'` |
| **GiST** | Geometric data, ranges, exclusion constraints, nearest-neighbor |
| **BRIN** | Huge, naturally ordered tables (time-series by `created_at`) with tiny index size |

### Key concepts

- **Composite indexes** `(a, b, c)` follow the **leftmost prefix rule**: usable for filters on `a`, `a+b`, `a+b+c` — not efficiently for `b` alone. Put **equality columns first**, then range/sort columns.
- **Covering index / index-only scan:** if the index contains all needed columns (`INCLUDE (...)` in PostgreSQL), the table isn't touched.
- **Partial index:** index only rows matching a condition (`WHERE status = 'PENDING'`) — smaller and faster.
- **Expression index:** index a computed value (`lower(email)`).
- **Selectivity:** indexes help most when the filter returns a small fraction of rows. For low-selectivity predicates (e.g., `is_active = true` for 95% of rows), a sequential scan may be faster — the planner decides using **statistics**.
- **Costs of indexes:** slower writes (every insert/update maintains all indexes), more storage, more memory pressure. Don't index everything.

### Why queries stay slow even with indexes

- Functions on the column: `WHERE lower(email) = $1` won't use an index on `email` (use an expression index).
- Type mismatch / implicit casts.
- Leading wildcard: `LIKE '%term'` (use trigram GIN or full-text search).
- `OR` across different columns (sometimes rewrite as `UNION`).
- Wrong composite order, or sorting in a different direction than the index supports for multi-column sorts.
- **Outdated statistics** (run `ANALYZE`), table bloat.
- **Large `OFFSET`** pagination (use keyset pagination).
- **N+1 query patterns** from ORMs — many fast queries that add up.

### Optimization workflow

1. **Find slow queries:** `pg_stat_statements` (total time, calls, mean), slow query logs, APM traces.
2. **`EXPLAIN (ANALYZE, BUFFERS)`** the query with realistic parameters.
3. Look for: **Seq Scan** on big tables, **rows estimated vs actual** mismatches, **Sort** spilling to disk, nested loops with huge inner row counts, high buffer reads.
4. Fix: add/adjust an index, rewrite the query, reduce returned columns/rows, batch N+1, denormalize/materialize, or cache.
5. **Verify** with `EXPLAIN ANALYZE` again and production metrics. Create indexes with **`CREATE INDEX CONCURRENTLY`** to avoid blocking writes.

---

## How it works

```mermaid
flowchart TB
    R["Root page<br/>[ 'h' | 'p' ]"] --> I1["Internal page<br/>[ 'c' | 'f' ]"]
    R --> I2["Internal page<br/>[ 'k' | 'm' ]"]
    R --> I3["Internal page<br/>[ 's' | 'v' ]"]
    I2 --> L1["Leaf: keys 'h'..'j'<br/>-> row pointers (TIDs)"]
    I2 --> L2["Leaf: keys 'k'..'l'"]
    I2 --> L3["Leaf: keys 'm'..'o'"]
    L1 <--> L2
    L2 <--> L3
    L2 -->|"TID (page 9132, item 4)"| H[("Heap table page")]
```

### How to read this diagram

- A lookup for `'kim@example.com'` starts at the root, follows `'h' ≤ key < 'p'` to the middle internal page, then to the leaf containing `'k'..'l'` — only ~3–4 page reads even for millions of rows.
- Leaves are **linked**, so range scans (`BETWEEN`, `ORDER BY ... LIMIT`) walk sideways efficiently.
- The leaf stores a pointer (TID) to the row in the table ("heap"). If the index **covers** all needed columns, this last hop is skipped (index-only scan).

---

## Code Example

### 1. Diagnose with `EXPLAIN ANALYZE`

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total_cents, created_at
  FROM orders
 WHERE customer_id = '8b1c...'
   AND status = 'PAID'
 ORDER BY created_at DESC
 LIMIT 20;

-- Before:
-- Limit (actual time=812.4..812.5 rows=20)
--   -> Sort (Sort Method: top-N heapsort)
--     -> Seq Scan on orders (rows=4,812,331) Filter: customer_id = ... AND status = 'PAID'
--        Rows Removed by Filter: 4,812,190
--        Buffers: shared read=98,112
```

### 2. The right composite + covering index

```sql
-- Equality columns first, then the sort column; INCLUDE makes it covering
CREATE INDEX CONCURRENTLY idx_orders_customer_status_created
    ON orders (customer_id, status, created_at DESC)
    INCLUDE (total_cents);

-- After:
-- Limit (actual time=0.041..0.058 rows=20)
--   -> Index Only Scan using idx_orders_customer_status_created on orders
--        Index Cond: customer_id = ... AND status = 'PAID'
--        Heap Fetches: 0
--        Buffers: shared hit=5
```

### 3. Other useful indexes

```sql
-- Case-insensitive email lookups
CREATE UNIQUE INDEX CONCURRENTLY idx_users_email_lower ON users (lower(email));
-- query must match: WHERE lower(email) = lower($1)

-- Partial index: only the small "hot" subset
CREATE INDEX CONCURRENTLY idx_jobs_queued ON jobs (run_at) WHERE status = 'QUEUED';

-- Substring search
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX CONCURRENTLY idx_products_name_trgm ON products USING gin (name gin_trgm_ops);
-- WHERE name ILIKE '%keyboard%'

-- JSONB containment
CREATE INDEX CONCURRENTLY idx_events_payload ON events USING gin (payload jsonb_path_ops);
-- WHERE payload @> '{"type": "signup"}'
```

### 4. Finding the worst queries from Node.js

```javascript
// top-queries.js — requires the pg_stat_statements extension
import { pool } from './db.js';

export async function topQueries(limit = 10) {
  const { rows } = await pool.query(
    `SELECT left(query, 200) AS query,
            calls,
            round(total_exec_time::numeric, 0)  AS total_ms,
            round(mean_exec_time::numeric, 2)   AS mean_ms,
            rows
       FROM pg_stat_statements
      ORDER BY total_exec_time DESC
      LIMIT $1`,
    [limit],
  );
  return rows;
}
```

### 5. Avoiding an ORM N+1 (Prisma)

```javascript
// ❌ 1 + N queries
const orders = await prisma.order.findMany({ where: { status: 'PAID' }, take: 50 });
for (const order of orders) {
  order.customer = await prisma.customer.findUnique({ where: { id: order.customerId } });
}

// ✅ Let the ORM batch the relation load and select only needed fields
const ordersWithCustomers = await prisma.order.findMany({
  where: { status: 'PAID' },
  take: 50,
  select: { id: true, totalCents: true, customer: { select: { id: true, name: true } } },
});
```

## Code Explanation

- **Before:** the planner scanned 4.8 M rows and discarded almost all of them, reading ~98k pages (~770 MB) to return 20 rows.
- **After:** the composite index matches the query shape exactly — **equality** on `customer_id` and `status`, then **ordered** by `created_at DESC` so the `LIMIT 20` stops early with no sort. `INCLUDE (total_cents)` makes it **covering**, giving an **Index Only Scan** with `Heap Fetches: 0` (when the visibility map is up to date). From 812 ms to 0.06 ms.
- **`CONCURRENTLY`** builds the index without blocking writes (it takes longer and can't run inside a transaction).
- **Expression, partial, trigram, and JSONB indexes** each target query patterns that a plain B-tree can't serve.
- **`pg_stat_statements`** ranks queries by **total** time — often the real problem is a moderately slow query called millions of times, not the slowest single query.
- **ORM N+1:** using `select`/`include` lets the ORM fetch related rows in bulk.

---

## Real-World Example

A SaaS dashboard's main endpoint degraded as data grew: p95 went from 120 ms to 4 s over six months. `pg_stat_statements` showed one query consuming 60% of total DB time. `EXPLAIN ANALYZE` revealed a sequential scan because the existing index was `(created_at, account_id)` — wrong column order for `WHERE account_id = $1 ORDER BY created_at DESC`. Replacing it with `(account_id, created_at DESC)` fixed the endpoint and cut database CPU by half.

---

## Interview Tip

- Explain **B-tree structure** and why lookups are logarithmic.
- Know **composite index column order**, **covering**, **partial**, and **expression** indexes, plus the **write cost** of indexes.
- Describe a **workflow**: `pg_stat_statements` → `EXPLAIN (ANALYZE, BUFFERS)` → fix → verify.
- Mention **`CREATE INDEX CONCURRENTLY`** and **N+1** from ORMs — practical signals.
