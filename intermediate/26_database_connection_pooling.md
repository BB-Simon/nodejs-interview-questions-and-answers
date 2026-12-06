# Question 26: What is database connection pooling, and how do you configure it in Node.js?

**Difficulty:** Intermediate

---

## Answer

Opening a database connection is **expensive**: TCP handshake, TLS negotiation, authentication, and server-side process/memory allocation (PostgreSQL creates a **process per connection**). Doing this for every request adds tens of milliseconds and can overwhelm the database.

A **connection pool** keeps a set of **open connections** and **reuses** them:

1. A request **borrows** (acquires) a connection from the pool.
2. It runs its queries.
3. It **returns** (releases) the connection to the pool.
4. If all connections are busy, new requests **wait in a queue** until one is free (or a timeout is reached).

### Key settings (node-postgres `pg.Pool` names)

| Setting | Meaning | Typical value |
| --- | --- | --- |
| `max` | Maximum connections in this pool | 10–20 per instance |
| `min` (some libs) | Connections kept open even when idle | 0–2 |
| `idleTimeoutMillis` | Close connections idle for this long | 10–30 s |
| `connectionTimeoutMillis` | Max wait to get a connection before failing | 2–5 s |
| `statement_timeout` / `query_timeout` | Kill queries running too long | 5–30 s |
| `maxLifetimeSeconds` | Recycle connections periodically | 30 min |

### Sizing the pool

- **Total connections = pool max × number of app instances.** 20 Kubernetes pods × `max: 20` = 400 connections. PostgreSQL's default `max_connections` is 100.
- **Bigger is not better.** A database has limited CPU cores and disk; hundreds of concurrent queries cause contention and slow everything. A small pool with a queue often gives **better** throughput.
- For many instances or serverless (Lambda), use an external pooler: **PgBouncer**, **RDS Proxy**, or a provider's built-in pooler.

### Common problems

- **Connection leaks:** acquiring a client and not releasing it on error → pool exhaustion → all requests hang until timeout.
- **Pool per request:** creating `new Pool()` inside a handler defeats the purpose.
- **No timeouts:** requests wait forever when the DB is slow.
- **Long transactions holding connections** while waiting on external HTTP calls.

---

## How it works

```mermaid
flowchart LR
    subgraph App["Node.js instance"]
        R1["Request 1"] --> P
        R2["Request 2"] --> P
        R3["Request 3"] --> P
        R4["Request 4"] --> Q["Wait queue<br/>(connectionTimeoutMillis)"]
        Q --> P
        P["Pool (max 3)"]
        P --- C1["Conn 1 (busy)"]
        P --- C2["Conn 2 (busy)"]
        P --- C3["Conn 3 (busy)"]
    end
    C1 --> DB[("PostgreSQL<br/>max_connections = 100")]
    C2 --> DB
    C3 --> DB
```

### How to read this diagram

- The pool holds at most 3 open connections. Requests 1–3 get one each.
- Request 4 waits in the queue. When any request releases its connection, request 4 gets it — **no new TCP/TLS/auth handshake** needed.
- If request 4 waits longer than `connectionTimeoutMillis`, it fails fast with an error instead of hanging.

---

## Code Example

```javascript
// db.js — one pool per process, created at startup
import pg from 'pg';

export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: Number(process.env.DB_POOL_MAX ?? 10),
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000,
  statement_timeout: 10_000,          // server-side: cancel queries > 10 s
  application_name: 'orders-api',      // visible in pg_stat_activity
  ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: true } : false,
});

// Errors on idle clients (e.g., DB restarted) must be handled or the process crashes
pool.on('error', (error) => {
  console.error('Unexpected error on idle PostgreSQL client', error);
});

// Simple queries: pool.query acquires + releases automatically
export async function findUserById(id) {
  const { rows } = await pool.query('SELECT id, email, name FROM users WHERE id = $1', [id]);
  return rows[0] ?? null;
}

// Multiple statements on the SAME connection: acquire manually, always release
export async function withClient(work) {
  const client = await pool.connect();
  try {
    return await work(client);
  } finally {
    client.release();
  }
}

// Expose pool metrics for monitoring
export function poolStats() {
  return { total: pool.totalCount, idle: pool.idleCount, waiting: pool.waitingCount };
}

// Graceful shutdown
export async function closePool() {
  await pool.end(); // waits for checked-out clients to be released, then closes all
}
```

Usage:

```javascript
import express from 'express';
import { pool, findUserById, withClient, poolStats } from './db.js';

const app = express();

app.get('/users/:id', async (req, res) => {
  const user = await findUserById(req.params.id);
  user ? res.json(user) : res.status(404).json({ error: 'Not found' });
});

app.get('/reports/daily-sales', async (req, res) => {
  const result = await withClient(async (client) => {
    // Both statements must run on the SAME connection: the temp table only exists there
    await client.query(
      `CREATE TEMP TABLE IF NOT EXISTS today_orders AS
         SELECT * FROM orders WHERE created_at >= current_date`,
    );
    const { rows } = await client.query('SELECT count(*)::int AS orders, sum(total) AS revenue FROM today_orders');
    await client.query('DROP TABLE today_orders'); // clean up before the connection is reused
    return rows[0];
  });
  res.json(result);
});

app.get('/internal/metrics/db', (req, res) => res.json(poolStats()));
```

MongoDB and others have the same idea built in:

```javascript
import { MongoClient } from 'mongodb';
const mongo = new MongoClient(process.env.MONGO_URL, { maxPoolSize: 20, minPoolSize: 2, waitQueueTimeoutMS: 5_000 });
```

## Code Explanation

- **One pool per process**, created at module load. Every module imports the same `pool`.
- **`max: 10`** — combined with the number of instances, keep the total under the database limit (leave room for migrations, admin tools, and other services).
- **`connectionTimeoutMillis`** makes requests fail fast under pool exhaustion instead of piling up.
- **`statement_timeout`** is enforced by PostgreSQL — a runaway query is cancelled instead of holding a connection forever.
- **`pool.on('error')`** — if an idle connection breaks (network blip, DB failover), `pg` emits an error on the pool; without a listener, it would crash the process.
- **`pool.query()`** is the safest API: it acquires and releases automatically.
- **`withClient`** encapsulates the `connect` / `try` / `finally release` pattern, eliminating leaks for multi-statement work (transactions).
- **`poolStats`** — `waitingCount > 0` for long periods means the pool is too small or queries are too slow; alerts on this metric catch problems early.
- **`pool.end()`** during graceful shutdown closes connections cleanly.

---

## Real-World Example

A team scaled their API from 4 to 40 pods during a marketing campaign. Each pod had `max: 20` → 800 connections, but PostgreSQL allowed 200. New pods failed with `FATAL: sorry, too many clients already`, and the database's CPU spiked from connection churn. They fixed it by introducing **PgBouncer** in transaction mode and reducing per-pod `max` to 5 — overall throughput **increased**.

---

## Interview Tip

- Explain **why** pools exist (expensive connections) and **how** they work (borrow/release/queue).
- Do the **math**: `pool max × instances ≤ DB max_connections`.
- Mention **leaks** (always `release()` in `finally`), **timeouts**, and **external poolers** for serverless/many instances.
