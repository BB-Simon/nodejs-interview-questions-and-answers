# Question 40: System design — how would you design a scalable, highly available API in Node.js (for example, a URL shortener handling 100 million redirects per day)?

**Difficulty:** Advanced

---

## Answer

System design interviews test whether you can turn vague requirements into a **reasonable architecture**, reason about **scale with numbers**, and discuss **trade-offs**. A structured approach:

1. **Clarify requirements** (functional + non-functional).
2. **Estimate scale** (traffic, storage, bandwidth).
3. **Define the API** and data model.
4. **High-level architecture.**
5. **Deep dives** into the hardest parts (ID generation, caching, database scaling, hot keys).
6. **Reliability, security, observability.**
7. **Trade-offs and evolution.**

### 1. Requirements (URL shortener example)

**Functional:**
- Create a short URL for a long URL (optionally custom alias, expiration).
- Redirect `GET /{code}` → long URL.
- Basic analytics (click counts per day, referrer, country).

**Non-functional:**
- **Read-heavy:** ~100M redirects/day; ~1M creations/day (100:1 read:write).
- Redirect latency p99 < 50 ms (excluding client network).
- **High availability** (99.99% for redirects); creation can be slightly less available.
- Short codes must be unique and not guessable sequentially (to avoid enumeration).
- Analytics can be **eventually consistent** (minutes).

### 2. Back-of-the-envelope estimates

| Metric | Calculation | Result |
| --- | --- | --- |
| Redirects/sec (avg) | 100M / 86,400 | ~1,160 RPS |
| Peak (×5) | | ~6,000 RPS |
| Creations/sec | 1M / 86,400 | ~12 RPS (peak ~60) |
| Storage per URL | code + URL + metadata | ~500 bytes |
| URLs per 5 years | 1M × 365 × 5 | ~1.8 B |
| Storage | 1.8 B × 500 B | ~0.9 TB (plus indexes, replication) |
| Code length | base62, 7 chars → 62⁷ | ~3.5 trillion codes — plenty |
| Click events | 100M/day × ~200 B | ~20 GB/day raw analytics |

**Conclusions:** redirects need aggressive **caching**; the write path is small; analytics is a **high-volume stream** that must be **decoupled** from the redirect path.

### 3. API

```text
POST /api/v1/links          { url, customAlias?, expiresAt? } -> 201 { code, shortUrl }
GET  /{code}                -> 301/302 Location: longUrl   (or 404/410)
GET  /api/v1/links/{code}/stats?from&to -> aggregated counts
DELETE /api/v1/links/{code}
```

**301 vs 302:** 301 (permanent) lets browsers cache the redirect — less load, but you lose analytics for repeat clicks and can't change the target. Most shorteners use **302** (or 307) for analytics accuracy, with CDN caching controlled by `Cache-Control`.

### 4. High-level architecture

- **CDN / edge** for redirects (cache popular codes with short TTL), TLS termination, DDoS protection.
- **Redirect service** (Node.js, stateless): Fastify, in-process LRU → Redis → database; emits click events asynchronously.
- **Link management API** (Node.js): auth, validation (URL safety, malware/phishing checks), creation, custom aliases.
- **Database:** key-value access pattern by `code` → a horizontally scalable store (**DynamoDB/Cassandra**) or **PostgreSQL** with read replicas and partitioning (fine at ~1 TB with good indexing).
- **Cache:** Redis cluster (hot codes); expected hit rate > 95% due to power-law popularity.
- **Click pipeline:** Kafka (or Kinesis) → stream processor/consumers → aggregated tables (ClickHouse/BigQuery/TimescaleDB).
- **ID generation service/strategy.**

### 5. Deep dives

**Short code generation options:**

| Approach | Pros | Cons |
| --- | --- | --- |
| Hash of URL (e.g., first 7 chars of base62(SHA-256)) | Same URL → same code (dedup) | Collisions must be handled; predictable for same URL |
| **Random code** (7–8 chars, crypto random) + uniqueness check | Simple, non-sequential | Collision retry (rare at low fill ratio) |
| **Counter + encoding** (DB sequence / range allocation per instance) + bijective scramble | No collisions, fast | Needs coordination; scramble to avoid enumeration |

A good choice: **range allocation** — each instance reserves a block of 10,000 IDs from a DB sequence / Redis `INCRBY`, then encodes `scramble(id)` in base62. No per-request coordination, no collisions.

**Caching and hot keys:** viral links get millions of hits; L1 in-process LRU (seconds TTL) + Redis + CDN prevents a single Redis shard from becoming the bottleneck.

**Analytics without slowing redirects:** never write to the DB on the redirect path. Produce a click event asynchronously (fire-and-forget with a local buffer and batching), accept small loss risk or use a durable local queue. Aggregate in the stream layer.

**Database scaling:** partition by `code` (hash) for key-value stores; for PostgreSQL, a primary for writes + replicas for reads (with cache in front, the DB sees maybe 5% of redirects).

### 6. Reliability, security, operations

- **Multi-AZ** deployment, health checks, autoscaling on RPS/ELU, graceful shutdown.
- **Degradation:** if analytics pipeline is down, redirects keep working (buffer/drop events); if Redis is down, fall back to DB with load shedding.
- **Rate limiting** link creation (abuse/spam); **URL safety scanning** (Google Safe Browsing) and takedown process; don't allow `javascript:` or internal URLs (open redirect/SSRF concerns in previews).
- **Observability:** redirect latency percentiles, cache hit ratio, 404 rate, Kafka lag.
- **Data retention** & privacy (IP addresses in analytics → anonymize/aggregate).

### 7. Trade-offs to mention

- 301 vs 302 (performance vs analytics/flexibility).
- SQL vs NoSQL (operational familiarity and flexibility vs effortless horizontal scale).
- Exact vs approximate analytics (cost vs precision).
- Global uniqueness strategy (coordination vs collision handling).
- Consistency: newly created link should be readable immediately (**read-your-writes**: write-through cache on create or read from primary for very new codes).

---

## How it works

```mermaid
flowchart TB
    U["Users / browsers"] --> CDN["CDN / Edge<br/>TLS, DDoS protection,<br/>cache hot redirects (short TTL)"]
    CDN --> LB["Load balancer"]
    LB --> RS["Redirect service (Node.js, N pods)<br/>L1 LRU cache"]
    LB --> LS["Link API (Node.js)<br/>auth, validation, safety checks"]
    RS --> RC[("Redis cluster<br/>code -> url")]
    RS -->|"cache miss (~5%)"| DB[("Links DB<br/>DynamoDB / Postgres + replicas")]
    RS -->|"click events (async, batched)"| K{{"Kafka<br/>topic: clicks"}}
    LS --> IDG["ID ranges<br/>(sequence / INCRBY blocks)"]
    LS --> DB
    LS -->|"write-through"| RC
    K --> AGG["Stream consumers (Node.js)<br/>aggregate per code/day"]
    AGG --> OLAP[("ClickHouse / analytics store")]
    LS -->|"stats queries"| OLAP
```

### How to read this diagram

- The **redirect path** (left) is optimized for latency and availability: CDN → stateless Node.js → in-memory/Redis cache → database only on misses. It never waits on analytics.
- The **write path** (right) validates and stores links, allocating IDs without per-request coordination, and writes through to Redis so new links work immediately.
- **Analytics** flows asynchronously through Kafka into an OLAP store; failures there don't affect redirects.

---

## Code Example

### Redirect service (Fastify) with layered caching and async click events

```javascript
// redirect-service.js
import Fastify from 'fastify';
import { LRUCache } from 'lru-cache';
import { createClient } from 'redis';
import { Kafka, CompressionTypes } from 'kafkajs';
import { linkRepository } from './link-repository.js';

const app = Fastify({ logger: { level: 'warn' }, trustProxy: true });
const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();

const producer = new Kafka({ clientId: 'redirect', brokers: process.env.KAFKA_BROKERS.split(',') }).producer({
  allowAutoTopicCreation: false,
});
await producer.connect();

const l1 = new LRUCache({ max: 100_000, ttl: 10_000 }); // 10s: bounds staleness after deletes
const NOT_FOUND = Symbol('not-found');

// --- Click event buffer: batch to Kafka off the hot path ---
let buffer = [];
const MAX_BUFFER = 50_000;

function recordClick(event) {
  if (buffer.length >= MAX_BUFFER) return; // shed analytics under pressure rather than hurt redirects
  buffer.push({ key: event.code, value: JSON.stringify(event) });
}

setInterval(async () => {
  if (buffer.length === 0) return;
  const batch = buffer;
  buffer = [];
  try {
    await producer.send({ topic: 'clicks', compression: CompressionTypes.GZIP, messages: batch });
  } catch (error) {
    app.log.warn({ err: error, dropped: batch.length }, 'Failed to send click batch'); // accepted trade-off
  }
}, 250).unref();

// --- Lookup with L1 -> Redis -> DB ---
async function resolve(code) {
  const local = l1.get(code);
  if (local !== undefined) return local;

  let url = await redis.get(`link:${code}`).catch(() => null);
  if (url === '') url = NOT_FOUND; // cached negative result
  if (url === null) {
    const link = await linkRepository.findActiveByCode(code); // replica read
    url = link ? link.url : NOT_FOUND;
    redis.set(`link:${code}`, link ? link.url : '', { EX: link ? 3_600 : 60 }).catch(() => {});
  }
  l1.set(code, url);
  return url;
}

app.get('/:code', {
  schema: { params: { type: 'object', properties: { code: { type: 'string', pattern: '^[0-9A-Za-z]{6,10}$' } } } },
}, async (request, reply) => {
  const url = await resolve(request.params.code);
  if (url === NOT_FOUND) return reply.code(404).send({ error: 'Link not found' });

  recordClick({
    code: request.params.code,
    at: Date.now(),
    referrer: request.headers.referer ?? null,
    country: request.headers['cloudfront-viewer-country'] ?? null, // from CDN, avoid storing raw IPs
    ua: request.headers['user-agent']?.slice(0, 200) ?? null,
  });

  reply
    .header('Cache-Control', 'public, max-age=60') // CDN may cache briefly; analytics comes from edge logs for cached hits
    .redirect(url, 302);
});

await app.listen({ port: 3000, host: '0.0.0.0' });
```

### Link creation with range-allocated IDs and a scrambled base62 code

```javascript
// id-allocator.js
const ALPHABET = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz';
const CODE_SPACE = 62n ** 7n;              // 7-character codes
const MULTIPLIER = 1_580_030_173n;         // coprime with CODE_SPACE -> bijective scramble
const OFFSET = 59_662_831_997n;

function toBase62(n, length = 7) {
  let out = '';
  for (let i = 0; i < length; i++) {
    out = ALPHABET[Number(n % 62n)] + out;
    n /= 62n;
  }
  return out;
}

export class IdAllocator {
  #next = 0n;
  #end = 0n;
  #refill = null;

  constructor(redis, blockSize = 10_000) {
    this.redis = redis;
    this.blockSize = BigInt(blockSize);
  }

  async #allocateBlock() {
    const end = BigInt(await this.redis.incrBy('link:id-seq', Number(this.blockSize))); // atomic, cluster-wide
    this.#next = end - this.blockSize;
    this.#end = end;
  }

  async nextCode() {
    while (this.#next >= this.#end) {
      this.#refill ??= this.#allocateBlock().finally(() => { this.#refill = null; }); // one refill at a time
      await this.#refill;
    }
    const id = this.#next++;
    const scrambled = (id * MULTIPLIER + OFFSET) % CODE_SPACE; // non-sequential, still unique
    return toBase62(scrambled);
  }
}
```

```javascript
// link-api.js (excerpt)
app.post('/api/v1/links', { preHandler: [authenticate, createLinkRateLimit] }, async (request, reply) => {
  const { url, expiresAt } = createLinkSchema.parse(request.body); // http(s) only, max length
  await urlSafety.assertSafe(url);                                 // phishing/malware check

  const code = await ids.nextCode();
  await linkRepository.insert({ code, url, ownerId: request.user.id, expiresAt });
  await redis.set(`link:${code}`, url, { EX: 3_600 });             // write-through: read-your-writes for redirects

  return reply.code(201).send({ code, shortUrl: `https://sho.rt/${code}` });
});
```

## Code Explanation

- **Three cache layers** for redirects: L1 (per-instance LRU, 10 s TTL, handles viral hot keys without touching Redis), Redis (1 h TTL, shared), and the database (replica reads). **Negative caching** (`''` for 60 s) prevents random-code scans from hammering the database.
- **Async analytics:** clicks are buffered in memory and flushed to Kafka every 250 ms in compressed batches, keyed by code (per-code ordering). If Kafka is slow or down, the buffer caps at 50k events and new events are dropped — an explicit **trade-off favoring redirect availability**. (If analytics must be lossless, use a durable local spool or the CDN's access logs as the source.)
- **Schema validation** on `:code` rejects junk before any lookup.
- **302 + `Cache-Control: max-age=60`:** the CDN absorbs repeat traffic for hot links for a minute; analytics for CDN-served hits come from edge logs.
- **ID allocation:** each instance grabs a block of 10,000 IDs with a single atomic `INCRBY`, so code generation is local and collision-free. The **affine scramble** `(id × M + C) mod 62⁷` (with `M` coprime to 62⁷) is a **bijection**, so codes remain unique but look random, preventing trivial enumeration. (For stronger unpredictability, use a keyed format-preserving permutation or random codes.)
- **Write-through on create** guarantees the new link works immediately, even if replicas lag.

---

## Real-World Example

Bitly-scale shorteners follow this shape: a tiny, extremely cached redirect tier at the edge, a separate management API, and an asynchronous analytics pipeline. The key insight interviewers look for is **separating the latency-critical read path from everything else** and backing design choices with **numbers** (RPS, storage, cache hit ratios).

---

## Interview Tip

- Follow a **structure**: requirements → estimates → API → architecture → deep dives → reliability/security → trade-offs.
- **Do the math** out loud (RPS, storage, peak factor) and let it drive decisions.
- Separate **read path vs write path vs async pipelines**; cache aggressively; keep services stateless.
- Discuss **ID generation**, **hot keys**, **consistency (read-your-writes)**, **failure modes**, and **abuse prevention**.
- Always state **trade-offs** and what you'd change at 10× scale.
