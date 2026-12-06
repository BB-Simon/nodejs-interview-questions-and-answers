# Question 39: What testing strategy would you design for a large Node.js system with many services?

**Difficulty:** Advanced

---

## Answer

A senior engineer designs a testing strategy that gives **high confidence at low cost**: fast feedback for developers, reliable signals in CI, and protection against the failures that actually happen in production (integration mismatches, contract breaks, data migrations, performance regressions).

### Test portfolio

| Layer | Purpose | Tools | Speed | Typical volume |
| --- | --- | --- | --- | --- |
| **Static analysis** | Catch type errors, unsafe patterns, floating promises | TypeScript, ESLint (`no-floating-promises`), Semgrep | Seconds | Everything |
| **Unit tests** | Business rules, edge cases, pure logic (domain, use cases with fakes) | `node:test`, Vitest, Jest | ms each | Many |
| **Integration tests (component)** | One service end-to-end through HTTP → DB/Redis/broker with **real dependencies in containers** | Supertest + **Testcontainers** | 10s–100s ms each | Moderate — highest confidence per test |
| **Contract tests** | Verify API/event compatibility between services without deploying everything | **Pact** (consumer-driven), OpenAPI/JSON Schema validation, schema registry compatibility checks | Fast | Per integration |
| **End-to-end tests** | Critical user journeys across the deployed system | Playwright, k6 browser, API E2E | Slow, flaky-prone | Few |
| **Performance tests** | Throughput, latency, regressions | k6, autocannon, Artillery | Minutes | Critical paths |
| **Resilience tests** | Behavior under dependency failures | Toxiproxy, fault injection, chaos experiments | Varies | Key scenarios |
| **Security tests** | Dependency scanning, SAST, DAST | npm audit, CodeQL, OWASP ZAP | Varies | CI + scheduled |
| **Migration tests** | Schema changes work on realistic data, backward compatible | Run migrations against a snapshot/anonymized copy | Varies | Each migration |
| **Production verification** | Smoke tests, synthetic monitoring, canary analysis | Checkly, Datadog synthetics, Argo Rollouts | Continuous | — |

### Principles

1. **Test behavior, not implementation.** Assert on outputs, persisted state, emitted events, HTTP responses.
2. **Real dependencies where it matters.** Mocks of the database hide SQL bugs; use containers. Mock only **external third parties** (Stripe, SendGrid) via HTTP-level fakes (nock/MSW/WireMock) or their sandboxes.
3. **Contracts replace most cross-service E2E tests.** Instead of spinning up 15 services, each consumer publishes expectations; providers verify them in their own CI.
4. **Deterministic tests:** inject clocks and ID generators; seed randomness; no reliance on test order; isolated data per test (transactions rolled back, unique tenant IDs, or truncation).
5. **Fast feedback:** unit + integration tests in < 10 minutes; parallelize; run E2E/performance on merge or nightly.
6. **Flaky tests are bugs** — quarantine and fix; track flakiness.
7. **Coverage is a signal, not a goal:** focus on critical paths and risk (payments, auth, data integrity) rather than chasing 100%.
8. **Test the unhappy paths:** timeouts, retries, duplicates (idempotency), concurrency (race conditions), partial failures.

---

## How it works

```mermaid
flowchart TB
    subgraph PR["On every pull request (< 10 min)"]
        A["Lint + typecheck"] --> B["Unit tests (parallel)"]
        B --> C["Integration tests<br/>Testcontainers: Postgres, Redis, Kafka"]
        C --> D["Contract tests<br/>consumer pacts + provider verification"]
    end
    subgraph Merge["On merge to main"]
        E["Build image"] --> F["Deploy to staging"]
        F --> G["Smoke + critical E2E journeys"]
        G --> H["Performance baseline (k6)"]
    end
    subgraph Prod["Production"]
        I["Canary analysis"] --> J["Synthetic monitoring"]
    end
    D --> E
    H --> I
    K[("Pact Broker<br/>contract versions")] <--> D
```

**How to read it:** most bugs are caught by fast, local-to-the-service tests on each PR. Cross-service compatibility is checked with contracts (via a Pact Broker) rather than a full environment. A small number of E2E and performance tests run after merge, and production has its own continuous verification.

---

## Code Example

### 1. Integration test with real PostgreSQL and Redis using Testcontainers

```javascript
// test/orders.integration.test.js
import { test, before, after, beforeEach } from 'node:test';
import assert from 'node:assert/strict';
import request from 'supertest';
import { PostgreSqlContainer } from '@testcontainers/postgresql';
import { RedisContainer } from '@testcontainers/redis';
import pg from 'pg';
import { createClient } from 'redis';
import { buildApp } from '../src/app.js';
import { migrate } from '../src/db/migrate.js';

let pgContainer, redisContainer, pool, redis, app;

before(async () => {
  [pgContainer, redisContainer] = await Promise.all([
    new PostgreSqlContainer('postgres:16-alpine').start(),
    new RedisContainer('redis:7-alpine').start(),
  ]);
  pool = new pg.Pool({ connectionString: pgContainer.getConnectionUri() });
  redis = createClient({ url: redisContainer.getConnectionUrl() });
  await redis.connect();
  await migrate(pool); // run the REAL migrations -> tests migrations too

  app = buildApp({
    pool,
    redis,
    paymentGateway: { charge: async ({ amountCents }) => ({ paymentId: `test_${amountCents}` }) }, // fake 3rd party
    clock: { now: () => new Date('2026-06-01T10:00:00Z') },
  });
}, { timeout: 120_000 });

after(async () => {
  await Promise.allSettled([pool?.end(), redis?.quit()]);
  await Promise.allSettled([pgContainer?.stop(), redisContainer?.stop()]);
});

beforeEach(async () => {
  await pool.query('TRUNCATE orders, idempotency_keys, outbox RESTART IDENTITY CASCADE');
  await redis.flushDb();
});

test('POST /orders is idempotent and writes an outbox event once', async () => {
  const body = { items: [{ sku: 'BOOK-1', quantity: 2, unitPriceCents: 1500 }] };
  const send = () =>
    request(app).post('/orders').set('authorization', 'Bearer test-user-1').set('idempotency-key', 'key-123').send(body);

  const [first, second] = await Promise.all([send(), send()]); // concurrent duplicates

  const statuses = [first.status, second.status].sort();
  assert.ok(statuses.includes(201));
  assert.ok(statuses.every((s) => [200, 201, 409].includes(s)));

  const { rows: orders } = await pool.query('SELECT total_cents FROM orders');
  assert.equal(orders.length, 1);
  assert.equal(orders[0].total_cents, 3000);

  const { rows: events } = await pool.query("SELECT type FROM outbox WHERE type = 'order.placed'");
  assert.equal(events.length, 1);
});
```

### 2. Consumer-driven contract test (Pact) — the Order service consumes the Inventory API

```javascript
// test/contracts/inventory.consumer.pact.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { PactV3, MatchersV3 } from '@pact-foundation/pact';
import { InventoryClient } from '../../src/clients/inventory-client.js';

const { like, eachLike, boolean } = MatchersV3;

const provider = new PactV3({ consumer: 'order-service', provider: 'inventory-service', dir: './pacts' });

test('checks stock for order items', async () => {
  provider
    .given('SKU BOOK-1 has 10 units in stock')
    .uponReceiving('a stock check for available items')
    .withRequest({
      method: 'POST',
      path: '/v1/stock/check',
      headers: { 'content-type': 'application/json' },
      body: { items: eachLike({ sku: 'BOOK-1', quantity: 2 }) },
    })
    .willRespondWith({
      status: 200,
      headers: { 'content-type': 'application/json' },
      body: { available: boolean(true), missing: [] },
    });

  await provider.executeTest(async (mockServer) => {
    const client = new InventoryClient({ baseUrl: mockServer.url });
    const result = await client.checkStock([{ sku: 'BOOK-1', quantity: 2 }], { requestId: 'r1' });
    assert.equal(result.available, true);
  });
  // The generated pact file is published to a Pact Broker; inventory-service verifies it in ITS CI.
});
```

### 3. Resilience test with Toxiproxy (dependency latency)

```javascript
test('returns degraded recommendations when recs-svc is slow', async () => {
  await toxiproxy.addLatency('recs-svc', { latencyMs: 2_000 }); // inject 2s latency on the proxied dependency
  const res = await request(app).get('/products/42/page').expect(200);
  assert.equal(res.body.recommendations.source, 'fallback-popular'); // circuit breaker/timeouts worked
  assert.ok(Number(res.headers['x-response-time-ms']) < 600);
  await toxiproxy.reset();
});
```

### 4. Performance regression check (k6) in CI

```javascript
// perf/orders.k6.js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: 50,
  duration: '1m',
  thresholds: {
    http_req_failed: ['rate<0.01'],      // < 1% errors
    http_req_duration: ['p(95)<250'],    // p95 under 250 ms, else the pipeline fails
  },
};

export default function () {
  const res = http.get(`${__ENV.BASE_URL}/api/orders?limit=20`, { headers: { authorization: `Bearer ${__ENV.TOKEN}` } });
  check(res, { 'status is 200': (r) => r.status === 200 });
}
```

## Code Explanation

- **Testcontainers:** starts disposable PostgreSQL and Redis containers for the test run, applies the **real migrations**, and wires the app with real infrastructure — only the **third-party** payment gateway and the **clock** are faked. Tests verify persisted rows and outbox events, not just HTTP responses.
- **Concurrency test:** sending two identical requests simultaneously checks that idempotency holds under races — exactly the kind of bug unit tests with mocks miss.
- **Isolation:** `TRUNCATE` + `flushDb` before each test; tests don't depend on order.
- **Pact consumer test:** defines what the Order service **needs** from Inventory (request shape and response fields, using matchers rather than exact values). The resulting contract is verified against the real Inventory service in **its** pipeline, so a provider change that breaks this consumer fails **before** deployment (`can-i-deploy` checks via the Pact Broker).
- **Toxiproxy:** injects latency between the app and a dependency to verify timeouts, circuit breakers, and fallbacks actually work.
- **k6 thresholds** turn performance into a pass/fail CI gate.

---

## Real-World Example

A company with 30 Node.js services had a nightly "full E2E environment" test suite that took 3 hours and failed ~40% of the time due to flakiness — teams ignored it. They replaced most of it with per-service Testcontainers integration tests and Pact contracts, keeping only 12 critical E2E journeys. Feedback time dropped from hours to ~8 minutes per PR, integration bugs reaching staging fell by ~70%, and the remaining E2E suite became trustworthy enough to block deploys.

---

## Interview Tip

- Present a **portfolio** (static → unit → integration → contract → E2E → performance/resilience → production verification) with **what each catches**.
- Emphasize **real dependencies via containers**, **contract testing over large E2E suites**, **deterministic tests**, and **testing failure modes** (concurrency, idempotency, timeouts).
- Mention **flaky test management** and **fast feedback** as organizational concerns — this is what distinguishes senior answers.
