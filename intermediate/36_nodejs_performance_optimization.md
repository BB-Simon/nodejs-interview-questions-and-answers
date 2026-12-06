# Question 36: How do you optimize the performance of a Node.js application?

**Difficulty:** Intermediate

---

## Answer

Performance work should be **measurement-driven**: measure → find the bottleneck → fix it → measure again. Guessing usually optimizes the wrong thing.

### Step 1: Measure

- **Load test** with `autocannon`, `k6`, or `artillery` to get throughput and latency percentiles (p50/p95/p99).
- **Runtime metrics:** event loop delay, CPU, heap, GC pauses.
- **Profile** with `--cpu-prof`, Chrome DevTools, or `clinic.js` (`clinic doctor`, `clinic flame`).
- **Database:** slow query logs, `EXPLAIN ANALYZE`.
- **Tracing** to see where time goes across services.

### Step 2: Common bottlenecks and fixes

| Area | Problem | Fix |
| --- | --- | --- |
| **Database** | Missing indexes, N+1 queries, `SELECT *`, huge result sets | Indexes, JOINs/batching (DataLoader), select needed columns, pagination |
| **Concurrency** | Sequential `await` of independent calls | `Promise.all` |
| **Event loop blocking** | Sync APIs, big `JSON.parse/stringify`, heavy loops, ReDoS regex | Async APIs, streaming, worker threads, chunking, safe regex |
| **Caching** | Repeated expensive reads | In-memory LRU, Redis, HTTP caching (ETag, Cache-Control), CDN |
| **Connections** | New connection per request | Connection pooling; HTTP keep-alive for outgoing calls (`undici` Agent) |
| **Payload size** | Large JSON responses | Compression (at proxy), field selection, pagination |
| **Serialization** | Slow `JSON.stringify` on large objects | Schema-based serializers (`fast-json-stringify`, used by Fastify) |
| **Logging** | Synchronous/verbose logging | pino, async transports, appropriate log level |
| **Framework overhead** | Many middleware layers | Remove unused middleware; consider Fastify for high-throughput services |
| **Multi-core** | One process uses one core | Cluster/PM2 or multiple container replicas |
| **Memory/GC** | Excess allocations, leaks | Reuse objects, streams, fix leaks, tune heap size |
| **Thread pool** | Saturated by fs/crypto/zlib/dns.lookup | Increase `UV_THREADPOOL_SIZE`, reduce sync-ish work, cache DNS |
| **Startup** | Slow cold starts (serverless) | Lazy imports, smaller bundles, V8 compile cache (`module.enableCompileCache()`, Node 22.1+) |

### Step 3: Verify

Re-run the same load test. Compare p99 latency, throughput, CPU, and memory. Keep performance tests in CI for critical paths if possible.

---

## How it works

```mermaid
flowchart TD
    A["Symptom: slow API / high latency"] --> B["Load test + metrics"]
    B --> C{"Event loop delay high?"}
    C -->|yes| D["CPU profile / flame graph<br/>find blocking functions"]
    D --> D1["Worker threads, streaming,<br/>chunking, fix regex"]
    C -->|no| E{"Time spent waiting on I/O?"}
    E -->|"DB slow"| F["EXPLAIN ANALYZE, indexes,<br/>fix N+1, pool tuning"]
    E -->|"external APIs"| G["Parallelize, cache, keep-alive,<br/>timeouts"]
    E -->|"no"| H{"CPU saturated on all cores?"}
    H -->|yes| I["Scale out: more instances,<br/>optimize hot paths"]
    H -->|no| J["Check thread pool, GC,<br/>network, payload sizes"]
    D1 --> K["Re-measure"]
    F --> K
    G --> K
    I --> K
    J --> K
```

---

## Code Example

### 1. N+1 queries → one batched query

```javascript
// ❌ N+1: 1 query for orders + 1 query per order for the customer (101 queries for 100 orders)
const orders = await db.query('SELECT * FROM orders ORDER BY created_at DESC LIMIT 100');
for (const order of orders.rows) {
  order.customer = (await db.query('SELECT id, name FROM customers WHERE id = $1', [order.customer_id])).rows[0];
}

// ✅ 2 queries total, run once
const { rows: orderRows } = await db.query(
  'SELECT id, customer_id, total_cents, created_at FROM orders ORDER BY created_at DESC LIMIT 100',
);
const customerIds = [...new Set(orderRows.map((o) => o.customer_id))];
const { rows: customers } = await db.query('SELECT id, name FROM customers WHERE id = ANY($1)', [customerIds]);
const byId = new Map(customers.map((c) => [c.id, c]));
const result = orderRows.map((o) => ({ ...o, customer: byId.get(o.customer_id) }));
```

### 2. Parallelize independent I/O

```javascript
// ❌ ~300 ms
const user = await getUser(id);
const settings = await getSettings(id);
const notifications = await getNotifications(id);

// ✅ ~100 ms
const [user2, settings2, notifications2] = await Promise.all([getUser(id), getSettings(id), getNotifications(id)]);
```

### 3. Keep-alive for outgoing HTTP calls

```javascript
import { Agent, setGlobalDispatcher } from 'undici';

// Reuse TCP/TLS connections to upstream services (global fetch uses undici)
setGlobalDispatcher(new Agent({ keepAliveTimeout: 10_000, connections: 100 }));
```

### 4. Fast JSON serialization with a schema (Fastify)

```javascript
import Fastify from 'fastify';

const fastify = Fastify({ logger: true });

fastify.get('/products/:id', {
  schema: {
    response: {
      200: {
        type: 'object',
        properties: { id: { type: 'string' }, name: { type: 'string' }, priceCents: { type: 'integer' } },
      },
    },
  },
}, async (request) => productService.get(request.params.id)); // extra fields are dropped, serialization is faster

await fastify.listen({ port: 3000 });
```

### 5. Measure before and after

```bash
npx autocannon -c 100 -d 30 http://localhost:3000/api/orders
node --cpu-prof src/index.js        # writes a .cpuprofile file to open in Chrome DevTools
npx clinic flame -- node src/index.js
```

## Code Explanation

- **N+1 fix:** collect all customer IDs, fetch them with one `= ANY($1)` query, and join in memory with a `Map` (O(1) lookups). ORMs have equivalents (`include`, `populate`, DataLoader in GraphQL).
- **`Promise.all`** overlaps independent waits.
- **undici `Agent`** keeps connections open between requests; without keep-alive, every outgoing call pays a TCP + TLS handshake (often 20–100 ms).
- **Fastify response schema** compiles a specialized serializer, which is faster than generic `JSON.stringify` and prevents leaking extra fields.
- **Measurement commands:** `autocannon` for load, `--cpu-prof` for a CPU profile, and `clinic flame` for a flame graph that shows which functions consume CPU.

---

## Real-World Example

A team's `/dashboard` endpoint had p95 = 1.8 s. Tracing showed 14 sequential database queries and 3 sequential HTTP calls. After parallelizing independent calls, adding one composite index, replacing an N+1 loop with a batched query, and caching a rarely-changing config call in memory for 60 s, p95 dropped to 140 ms — without adding any servers.

---

## Interview Tip

- Start with **"measure first"**, then list concrete techniques by layer (DB, I/O, CPU, caching, network, scaling).
- Mention **event loop delay** as Node's key health metric and **profiling tools** (`--cpu-prof`, clinic.js).
- Avoid premature micro-optimizations — interviewers prefer **systemic fixes** (N+1, indexes, caching, parallelism).
