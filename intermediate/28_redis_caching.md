# Question 28: How do you use Redis for caching in a Node.js application?

**Difficulty:** Intermediate

---

## Answer

**Redis** is an in-memory data store (key-value with rich data structures: strings, hashes, lists, sets, sorted sets, streams). Reads and writes typically take **under a millisecond**, making it ideal for caching. (Valkey is an open-source fork with the same API.)

### Why cache?

- **Reduce latency:** a Redis lookup (~0.5 ms) vs a complex SQL query (50–500 ms) or a third-party API call (100+ ms).
- **Reduce load** on databases and external APIs (and their costs/rate limits).
- **Absorb traffic spikes.**

### Cache-aside (lazy loading) — the most common pattern

1. Look for the key in Redis.
2. **Hit:** return the cached value.
3. **Miss:** load from the database, store it in Redis **with a TTL**, return it.
4. On **writes**, update the database and **delete (invalidate)** the cache key.

### Key design decisions

| Decision | Guidance |
| --- | --- |
| **What to cache** | Read-heavy, expensive, tolerates slight staleness (product pages, configs, profiles, computed aggregates) |
| **TTL (time to live)** | Always set one; it bounds staleness and memory. Add **jitter** so many keys don't expire at the same time |
| **Key naming** | Namespaced and versioned: `app:v2:product:123` |
| **Invalidation** | Delete on write (simple and safe) rather than updating the cache in place |
| **Serialization** | JSON for most cases; watch out for `Date` objects becoming strings |
| **Failure handling** | Cache errors should **not** break the request — fall back to the DB |
| **Eviction policy** | Set `maxmemory` + `allkeys-lru` (or `allkeys-lfu`) on cache-only Redis instances |

### Common problems

- **Cache stampede (thundering herd):** a popular key expires and thousands of requests hit the database simultaneously. Mitigations: request coalescing (single-flight), locks, early refresh, TTL jitter.
- **Stale data:** forgetting to invalidate on writes.
- **Cache penetration:** repeated requests for keys that don't exist (e.g., random IDs) always miss and hit the DB. Mitigation: cache "not found" results briefly.
- **Caching per-user data under a shared key** → data leak between users.

---

## How it works

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Node.js API
    participant R as Redis
    participant DB as PostgreSQL

    C->>API: GET /products/42
    API->>R: GET app:v1:product:42
    alt cache hit
        R-->>API: JSON value
        API-->>C: 200 (fast, ~1 ms)
    else cache miss
        R-->>API: null
        API->>DB: SELECT ... WHERE id = 42
        DB-->>API: row
        API->>R: SET app:v1:product:42 value EX 300
        API-->>C: 200 (slower, first time)
    end

    C->>API: PATCH /products/42
    API->>DB: UPDATE products ...
    API->>R: DEL app:v1:product:42
    API-->>C: 200
```

**How to read it:** reads check Redis first and populate it on a miss. Writes go to the database (the source of truth) and **delete** the cached copy, so the next read loads fresh data.

---

## Code Example

```javascript
// cache.js
import { createClient } from 'redis';

export const redis = createClient({
  url: process.env.REDIS_URL,
  socket: { reconnectStrategy: (retries) => Math.min(retries * 100, 3_000) },
});
redis.on('error', (error) => console.error('Redis error:', error.message));
await redis.connect();

const inFlight = new Map(); // request coalescing per process

/**
 * Cache-aside with TTL jitter, "not found" caching, graceful degradation, and coalescing.
 */
export async function cached(key, ttlSeconds, loader) {
  try {
    const hit = await redis.get(key);
    if (hit !== null) return JSON.parse(hit).value;
  } catch (error) {
    console.warn(`Cache read failed for ${key}, using source`, error.message);
  }

  // Coalesce: if another request in this process is already loading the key, wait for it
  if (inFlight.has(key)) return inFlight.get(key);

  const loadPromise = (async () => {
    const value = await loader();
    const ttl = value === null ? 30 : Math.round(ttlSeconds * (0.9 + Math.random() * 0.2)); // jitter ±10%
    redis
      .set(key, JSON.stringify({ value }), { EX: ttl })
      .catch((error) => console.warn(`Cache write failed for ${key}`, error.message));
    return value;
  })();

  inFlight.set(key, loadPromise);
  try {
    return await loadPromise;
  } finally {
    inFlight.delete(key);
  }
}

export async function invalidate(...keys) {
  try {
    await redis.del(keys);
  } catch (error) {
    console.warn('Cache invalidation failed', keys, error.message); // consider a retry/outbox
  }
}
```

```javascript
// products.routes.js
import express from 'express';
import { cached, invalidate } from './cache.js';
import { pool } from './db.js';

const router = express.Router();
const productKey = (id) => `app:v1:product:${id}`;

router.get('/products/:id', async (req, res) => {
  const product = await cached(productKey(req.params.id), 300, async () => {
    const { rows } = await pool.query('SELECT id, name, price_cents, stock FROM products WHERE id = $1', [req.params.id]);
    return rows[0] ?? null;
  });

  if (!product) return res.status(404).json({ error: 'Product not found' });
  res.json(product);
});

router.patch('/products/:id', async (req, res) => {
  const { name, priceCents } = req.body;
  const { rows } = await pool.query(
    'UPDATE products SET name = COALESCE($1, name), price_cents = COALESCE($2, price_cents) WHERE id = $3 RETURNING *',
    [name ?? null, priceCents ?? null, req.params.id],
  );
  if (!rows[0]) return res.status(404).json({ error: 'Product not found' });

  await invalidate(productKey(req.params.id)); // after the DB write succeeds
  res.json(rows[0]);
});

export default router;
```

## Code Explanation

- **Reconnect strategy** with capped backoff, and an `'error'` listener (an unhandled `'error'` event would crash the process).
- **`cached()`**:
  - Tries Redis first. If Redis is down, it **logs and continues** to the database — the cache is an optimization, not a dependency.
  - Wraps values as `{ value }` so a cached `null` ("not found") is distinguishable from a cache miss. "Not found" is cached for only 30 s to block **cache penetration** without hiding newly created items for long.
  - **TTL jitter** (±10%) spreads expirations so keys created together don't all expire at once.
  - **Request coalescing:** concurrent misses for the same key in one process share a single DB query (`inFlight` map), reducing stampedes. For cross-instance protection, use a short Redis lock or stale-while-revalidate.
  - The cache **write is not awaited** — the response doesn't wait for Redis.
- **On update:** write to the DB first, **then delete** the cache key. Deleting (instead of writing the new value) avoids races where two concurrent updates write cache values in the wrong order.

---

## Real-World Example

A product-detail endpoint served 5,000 requests/second during a flash sale. Without caching, PostgreSQL CPU hit 95%. With cache-aside (TTL 60 s), 99% of requests were served from Redis, DB load dropped by 50×, and p95 latency fell from 180 ms to 8 ms. Stock levels, which must be accurate, were **not** cached — they were read separately or decremented atomically in the DB.

---

## Interview Tip

- Explain **cache-aside** step by step, plus **invalidation on write**.
- Mention **TTL + jitter**, **stampede protection**, **penetration**, and **graceful degradation** when Redis fails.
- Say what you **would not cache** (highly consistent data like balances/stock), showing judgment.
- Mention per-user key scoping to avoid **data leaks**.
