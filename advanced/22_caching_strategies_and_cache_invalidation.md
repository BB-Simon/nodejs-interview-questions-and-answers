# Question 22: Compare caching strategies (cache-aside, read-through, write-through, write-behind) and explain how to handle cache invalidation, stampedes, and consistency at scale.

**Difficulty:** Advanced

---

## Answer

> "There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton

### Caching patterns

| Pattern | Read path | Write path | Pros | Cons |
| --- | --- | --- | --- | --- |
| **Cache-aside (lazy loading)** | App checks cache → on miss, loads DB and fills cache | App writes DB, then **invalidates** cache | Simple; only caches what's used; cache failure is tolerable | First request is slow; stale window; stampede risk |
| **Read-through** | Cache library/provider loads from DB on miss | — | Loading logic centralized | Needs a cache layer that knows how to load |
| **Write-through** | — | Write to cache **and** DB synchronously | Cache always fresh for written keys | Higher write latency; caches data that may never be read |
| **Write-behind (write-back)** | — | Write to cache; DB updated **asynchronously** in batches | Very fast writes; absorbs write spikes | **Data loss risk** if cache fails; complex; eventual consistency |
| **Refresh-ahead** | Proactively refresh hot keys **before** they expire | — | No miss latency for hot keys | Extra load refreshing keys that might not be needed |

### Cache layers in a Node.js system

1. **HTTP/CDN cache** (Cache-Control, ETag) — closest to the user, offloads entire requests.
2. **In-process cache** (LRU in memory) — fastest, but per-instance (inconsistent across instances) and consumes heap.
3. **Distributed cache** (Redis/Memcached) — shared across instances.
4. **Database caches** (buffer pool, materialized views).

### Invalidation strategies

- **TTL expiry** — simplest; bounds staleness. Combine with others.
- **Explicit invalidation on write** — delete keys after DB commit (prefer **delete** over **set** to avoid races).
- **Event-driven invalidation** — services publish change events (or use CDC) and cache owners invalidate. Works across services.
- **Versioned keys** — include a version or `updatedAt` in the key (`product:42:v17`); old versions simply expire.
- **Tag-based / generational invalidation** — keep a "generation" counter per group (`catalog:gen`) included in keys; bumping it invalidates the whole group instantly.
- **Pub/sub to invalidate L1 caches** on all instances.

### Classic problems and solutions

| Problem | Description | Solutions |
| --- | --- | --- |
| **Stampede / thundering herd** | Hot key expires; thousands of requests miss simultaneously and hit the DB | Request coalescing (single-flight), distributed lock on recompute, **stale-while-revalidate**, probabilistic early expiration, TTL jitter |
| **Penetration** | Requests for non-existent keys always miss | Cache negative results briefly; Bloom filter; input validation |
| **Avalanche** | Many keys expire at the same time (e.g., after deploy/warm-up) or the cache node restarts | TTL jitter, staggered warm-up, cache replication, circuit breakers to DB |
| **Race: stale set after invalidate** | Reader loads old value, writer updates DB + deletes key, reader then sets old value into cache | Delete after commit, short TTLs, **delayed double delete**, version checks, or set-if-version-newer |
| **Hot key** | One key receives huge traffic, overloading a single Redis shard | L1 in-process cache for that key, key replication (`key#1..#N`), read replicas |
| **Large values** | Big serialized blobs slow Redis and the network | Compress, split, cache smaller projections |

### Consistency stance

Caches are **eventually consistent** by nature. Decide per data type:

- **Must be exact** (balances, inventory decrements, permissions revocation): don't cache, or cache with very short TTL **and** validate on write paths.
- **Can be slightly stale** (product descriptions, recommendations, feature lists): cache aggressively with TTL + invalidation.

---

## How it works

```mermaid
sequenceDiagram
    participant R1 as Request 1..N (same hot key)
    participant N as Node instance
    participant L1 as In-process LRU
    participant RC as Redis
    participant DB as Database

    R1->>N: GET /products/42 (x1000 concurrent)
    N->>L1: get product:42
    L1-->>N: stale value (soft TTL expired, hard TTL not)
    N-->>R1: serve stale immediately (stale-while-revalidate)
    N->>RC: SET lock:product:42 NX PX 5000
    alt lock acquired (only one instance)
        N->>DB: load fresh product
        DB-->>N: row
        N->>RC: SET product:42 value
        N->>RC: PUBLISH cache-invalidate product:42
        N->>L1: refresh
    else lock not acquired
        Note over N: another instance is refreshing, keep serving stale
    end
```

**How to read it:** with stale-while-revalidate, users never wait on a recompute for hot keys; only **one** instance in the cluster recomputes (distributed lock), and others are told to refresh their L1 via pub/sub.

---

## Code Example

A two-level cache with soft/hard TTLs, stale-while-revalidate, a distributed recompute lock, generational invalidation, and pub/sub L1 invalidation:

```javascript
// smart-cache.js
import { LRUCache } from 'lru-cache';

export class SmartCache {
  constructor({ redis, subscriber, namespace, softTtlMs = 30_000, hardTtlMs = 300_000 }) {
    this.redis = redis;
    this.namespace = namespace;
    this.softTtlMs = softTtlMs;
    this.hardTtlMs = hardTtlMs;
    this.l1 = new LRUCache({ max: 5_000, ttl: 10_000 });
    this.inFlight = new Map();

    // Invalidate L1 on every instance when any instance invalidates a key
    subscriber.subscribe(`${namespace}:invalidate`, (key) => this.l1.delete(key));
  }

  async #generation() {
    return (await this.redis.get(`${this.namespace}:gen`)) ?? '0';
  }

  async #key(id) {
    return `${this.namespace}:${await this.#generation()}:${id}`;
  }

  async get(id, loader) {
    const key = await this.#key(id);
    const entry = this.l1.get(key) ?? (await this.#readRedis(key));

    if (entry) {
      this.l1.set(key, entry);
      const isStale = Date.now() > entry.softExpiresAt;
      if (isStale) this.#refreshInBackground(key, loader); // serve stale, refresh async
      return entry.value;
    }
    return this.#load(key, loader); // true miss: wait for the load
  }

  async #readRedis(key) {
    try {
      const raw = await this.redis.get(key);
      return raw ? JSON.parse(raw) : null;
    } catch {
      return null; // Redis down: degrade to loader
    }
  }

  #refreshInBackground(key, loader) {
    this.#load(key, loader, { requireLock: true }).catch(() => {}); // errors: keep serving stale until hard TTL
  }

  async #load(key, loader, { requireLock = false } = {}) {
    if (this.inFlight.has(key)) return this.inFlight.get(key); // per-instance single-flight

    const promise = (async () => {
      if (requireLock) {
        const acquired = await this.redis.set(`lock:${key}`, '1', { NX: true, PX: 5_000 });
        if (!acquired) return null; // someone else is refreshing
      }
      const value = await loader();
      const entry = { value, softExpiresAt: Date.now() + this.softTtlMs };
      const jitteredHardTtl = Math.round(this.hardTtlMs * (0.9 + Math.random() * 0.2));
      await this.redis.set(key, JSON.stringify(entry), { PX: jitteredHardTtl }).catch(() => {});
      this.l1.set(key, entry);
      return value;
    })();

    this.inFlight.set(key, promise);
    try {
      return await promise;
    } finally {
      this.inFlight.delete(key);
    }
  }

  async invalidate(id) {
    const key = await this.#key(id);
    await this.redis.del(key);
    await this.redis.publish(`${this.namespace}:invalidate`, key);
  }

  async invalidateAll() {
    await this.redis.incr(`${this.namespace}:gen`); // all old keys become unreachable and expire naturally
  }
}
```

Usage with invalidation after the DB commit:

```javascript
const productCache = new SmartCache({ redis, subscriber, namespace: 'product', softTtlMs: 30_000, hardTtlMs: 600_000 });

app.get('/products/:id', async (req, res) => {
  const product = await productCache.get(req.params.id, () => productRepo.findById(req.params.id));
  product ? res.json(product) : res.status(404).end();
});

app.patch('/products/:id', async (req, res) => {
  const updated = await productRepo.update(req.params.id, req.body); // commit first
  await productCache.invalidate(req.params.id);                      // then invalidate
  res.json(updated);
});

app.post('/admin/catalog/reindex', async (req, res) => {
  await productCache.invalidateAll(); // O(1) invalidation of the whole namespace
  res.status(202).end();
});
```

## Code Explanation

- **Two TTLs:** the **soft TTL** marks data as stale (refresh it), the **hard TTL** (Redis expiry) removes it. Between them, users get the stale value instantly while a refresh runs in the background — **stale-while-revalidate**.
- **Distributed lock** (`SET NX PX`) ensures only one instance recomputes a stale key across the cluster; the per-instance `inFlight` map ensures only one recompute per process. Together they prevent stampedes.
- **TTL jitter** spreads hard expirations to avoid avalanches.
- **Generational keys:** the namespace generation is part of every key. `INCR` on the generation instantly invalidates the entire namespace without scanning/deleting keys (which is slow and blocks Redis with `KEYS`). Old keys age out by TTL. The extra `GET` for the generation could itself be cached in L1 for a second or two.
- **Pub/sub invalidation** keeps each instance's **L1** consistent: deleting from Redis alone wouldn't clear other instances' in-memory copies.
- **Graceful degradation:** Redis errors fall back to the loader; the cache never becomes a single point of failure.
- **Invalidate after commit:** invalidating before the DB commit could let a concurrent reader re-cache the old value.

---

## Real-World Example

A news site's homepage cache key expired every 60 s. At peak traffic, each expiration triggered ~4,000 concurrent DB queries for the same expensive aggregation, causing periodic DB CPU spikes and timeouts ("thundering herd"). Implementing stale-while-revalidate with a distributed recompute lock reduced recomputes to **one per minute cluster-wide**, and p99 latency became flat.

---

## Interview Tip

- Compare **cache-aside, read/write-through, write-behind, refresh-ahead** with trade-offs.
- Discuss **invalidation strategies** (TTL, delete-on-write, events/CDC, versioned/generational keys, pub/sub for L1).
- Name and solve **stampede, penetration, avalanche, hot keys, and race conditions**.
- State clearly **what you would not cache** — interviewers want judgment about consistency.
