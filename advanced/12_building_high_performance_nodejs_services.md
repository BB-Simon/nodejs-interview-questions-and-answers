# Question 12: How would you design a high-performance Node.js service that handles tens of thousands of requests per second?

**Difficulty:** Advanced

---

## Answer

High performance in Node.js comes from **keeping the event loop free, minimizing work per request, avoiding unnecessary I/O, and scaling horizontally**. There is no single trick; it's a set of design decisions across layers.

### 1. Per-request efficiency (the hot path)

- **Choose a lean framework** for high-throughput services: **Fastify** (schema-based validation and serialization, low overhead) or even raw `node:http`/`uWebSockets.js` for extreme cases. Express is fine for most apps, but has more per-request overhead.
- **Precompile validation and serialization** (AJV, `fast-json-stringify`) instead of generic `JSON.stringify` and hand-written validation.
- **Avoid synchronous and CPU-heavy work** on the main thread; offload to worker pools.
- **Minimize allocations** in hot paths; avoid deep clones, unnecessary spread/rest in loops, and per-request creation of expensive objects (regexes, formatters, clients).
- **Fast logging** (pino) at an appropriate level; avoid logging large objects per request.

### 2. I/O efficiency

- **Connection reuse:** DB pools sized correctly; HTTP keep-alive for upstream calls (`undici` Agent / Pool).
- **Concurrency:** parallelize independent I/O (`Promise.all`), but **bound** fan-out (`p-limit`) to protect dependencies.
- **Batching:** DataLoader-style batching of DB lookups; multi-get in Redis (`MGET`, pipelines).
- **Caching layers:** in-process LRU (nanoseconds) → Redis (sub-ms) → database. Use HTTP caching/CDN for public data.
- **Timeouts everywhere** so slow dependencies don't pile up in-flight requests and memory.

### 3. Data layer

- Proper **indexes**, avoid N+1, select only needed columns, keyset pagination.
- **Read replicas** for read-heavy traffic; **CQRS/materialized views** for expensive aggregations.
- **Asynchronous writes** via queues when the client doesn't need the result immediately.

### 4. Process and infrastructure

- **Use all cores:** multiple processes (cluster/PM2) or multiple containers per node.
- **Horizontal scaling** behind a load balancer; keep services **stateless**.
- **Autoscale** on meaningful signals: event loop utilization, CPU, request concurrency, p99 latency.
- **Terminate TLS and compress** at the load balancer/reverse proxy (NGINX/Envoy/ALB) to save Node CPU.
- **HTTP/2 or HTTP/3** between clients and edge; keep-alive between edge and Node.

### 5. Protecting performance under load

- **Load shedding** (503 when event loop lag or in-flight requests are too high) using e.g. `@fastify/under-pressure`.
- **Rate limiting** per client.
- **Backpressure** in streams and queues.
- **Circuit breakers** around slow dependencies.

### 6. Measure continuously

- Load tests in CI for critical endpoints, p50/p95/p99 dashboards, continuous profiling, alerting on SLOs.

---

## How it works

```mermaid
flowchart LR
    C["Clients"] --> CDN["CDN / edge cache<br/>public GET responses"]
    CDN --> LB["Load balancer<br/>TLS, HTTP/2, compression"]
    LB --> N1["Node instance 1<br/>Fastify, pino,<br/>in-memory LRU"]
    LB --> N2["Node instance 2"]
    LB --> N3["Node instance N"]
    N1 --> R[("Redis cluster<br/>shared cache")]
    N1 --> PG[("PostgreSQL primary<br/>writes")]
    N1 --> RR[("Read replicas<br/>reads")]
    N1 --> Q["Queue<br/>async writes / heavy jobs"]
    Q --> W["Worker services<br/>(CPU-heavy tasks)"]
    N1 -.->|"keep-alive pool"| UP["Upstream services"]
```

**How to read it:** most traffic is absorbed before it reaches the database (CDN, in-process cache, Redis). Node instances stay stateless and lean; heavy or slow work is pushed to queues and workers; reads and writes are separated at the database level.

---

## Code Example

A Fastify service with precompiled schemas, two-level caching, bounded upstream concurrency, keep-alive, and load shedding:

```javascript
// server.js
import Fastify from 'fastify';
import underPressure from '@fastify/under-pressure';
import { LRUCache } from 'lru-cache';
import { Pool as UndiciPool } from 'undici';
import pLimit from 'p-limit';
import pg from 'pg';
import { createClient } from 'redis';

const fastify = Fastify({ logger: { level: 'warn' } });
const db = new pg.Pool({ connectionString: process.env.DATABASE_URL, max: 20 });
const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();

// Keep-alive connection pool to the pricing service
const pricing = new UndiciPool('http://pricing-svc:8080', { connections: 64, keepAliveTimeout: 30_000 });
const limitUpstream = pLimit(100); // never more than 100 concurrent calls from this instance

// L1: in-process cache (very hot keys, short TTL to limit staleness across instances)
const l1 = new LRUCache({ max: 10_000, ttl: 5_000 });

await fastify.register(underPressure, {
  maxEventLoopDelay: 200,        // ms
  maxEventLoopUtilization: 0.95,
  retryAfter: 2,                 // seconds; responds 503 when exceeded
});

const productSchema = {
  params: { type: 'object', properties: { id: { type: 'string', pattern: '^[0-9]{1,12}$' } }, required: ['id'] },
  response: {
    200: {
      type: 'object',
      properties: {
        id: { type: 'string' },
        name: { type: 'string' },
        priceCents: { type: 'integer' },
        currency: { type: 'string' },
      },
    },
  },
};

async function getProduct(id) {
  const key = `product:${id}`;
  const fromL1 = l1.get(key);
  if (fromL1) return fromL1;

  const fromRedis = await redis.get(key);
  if (fromRedis) {
    const value = JSON.parse(fromRedis);
    l1.set(key, value);
    return value;
  }

  const [{ rows }, price] = await Promise.all([
    db.query('SELECT id::text, name FROM products WHERE id = $1', [id]),
    limitUpstream(async () => {
      const { statusCode, body } = await pricing.request({
        path: `/prices/${id}`,
        method: 'GET',
        headersTimeout: 500,
        bodyTimeout: 500,
      });
      if (statusCode !== 200) {
        await body.dump(); // release the connection
        throw new Error(`pricing responded ${statusCode}`);
      }
      return body.json();
    }),
  ]);

  if (!rows[0]) return null;
  const product = { ...rows[0], priceCents: price.amountCents, currency: price.currency };
  l1.set(key, product);
  redis.set(key, JSON.stringify(product), { EX: 60 }).catch(() => {}); // async, best-effort
  return product;
}

fastify.get('/products/:id', { schema: productSchema }, async (request, reply) => {
  const product = await getProduct(request.params.id);
  if (!product) return reply.code(404).send({ error: 'Not found' });
  reply.header('Cache-Control', 'public, max-age=30'); // let the CDN absorb repeat traffic
  return product;
});

await fastify.listen({ port: 3000, host: '0.0.0.0' });
```

## Code Explanation

- **Fastify schemas:** `params` are validated by precompiled AJV code; the `response` schema compiles a fast serializer that also strips unexpected fields.
- **`@fastify/under-pressure`:** returns 503 + `Retry-After` when event loop delay or ELU exceed thresholds, protecting the process from collapse under overload.
- **Two-level cache:** L1 (in-process LRU, 5 s TTL) serves the hottest keys with zero network hops; L2 (Redis, 60 s) is shared across instances. L1 TTL is short to bound cross-instance staleness.
- **Parallel I/O:** the DB query and pricing call run concurrently.
- **`undici.Pool`** keeps up to 64 keep-alive connections to the pricing service; timeouts prevent slow upstreams from accumulating requests. `body.dump()` drains error bodies so connections return to the pool.
- **`p-limit(100)`** caps concurrent upstream calls per instance — protecting the pricing service during spikes (bulkhead pattern).
- **Best-effort cache write** isn't awaited, so it doesn't add latency.
- **`Cache-Control: public, max-age=30`** lets a CDN serve repeated requests without reaching Node at all.

---

## Real-World Example

A product-catalog API moved from Express + generic serialization + no caching (2,500 req/s per instance, p99 140 ms) to Fastify + response schemas + L1/L2 caching + keep-alive upstream pools (~18,000 req/s per instance for cached reads, p99 12 ms). The biggest wins were **caching** and **removing per-request upstream connection setup**, not the framework change alone — which is why measuring each change matters.

---

## Interview Tip

- Structure your answer by **layer**: hot path, I/O, data, infrastructure, overload protection, measurement.
- Mention **Fastify schemas, keep-alive pools, multi-level caching, bounded concurrency, load shedding**.
- Emphasize **statelessness and horizontal scaling**, and **measuring** every optimization.
- Avoid claiming a single framework switch solves performance — interviewers look for systemic thinking.
