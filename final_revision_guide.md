# Node.js Interview — Final Revision Guide

Use this guide in the last days before an interview. It condenses the most important ideas from the `basic/`, `intermediate/`, and `advanced/` folders into revision lists, common mistakes, terminology, and level-specific checklists.

---

## 1. The 30 Most Important Node.js Concepts to Revise

| # | Concept | What you must be able to say |
| --- | --- | --- |
| 1 | **What Node.js is** | A JavaScript **runtime** (V8 + libuv + core APIs), not a language or framework; built for non-blocking, event-driven I/O |
| 2 | **Architecture** | Layers: your code → core modules → C++ bindings → V8 + libuv → OS; network I/O uses OS async APIs, fs/dns.lookup/crypto/zlib use the thread pool |
| 3 | **Single-threaded JS, multi-threaded runtime** | One main thread runs JavaScript; libuv pool, V8 helper threads, worker threads, and processes run in parallel |
| 4 | **Event loop phases** | timers → pending callbacks → idle/prepare → poll → check → close callbacks |
| 5 | **Microtasks vs macrotasks** | After every macrotask callback: drain `process.nextTick`, then Promise microtasks |
| 6 | **`nextTick` vs `setImmediate` vs `setTimeout(0)`** | nextTick = before the loop continues; setImmediate = check phase; setTimeout = timers phase (≥1 ms); order of the last two is non-deterministic in the main module |
| 7 | **Non-blocking I/O & blocking pitfalls** | Sync APIs, big JSON, CPU loops, and ReDoS block every request |
| 8 | **Callbacks → Promises → async/await** | Error-first callbacks, Promise states, `await` suspends the function not the thread |
| 9 | **Promise combinators** | `all` (fail fast), `allSettled`, `race`, `any`; sequential vs parallel awaits |
| 10 | **Error handling** | try/catch, `.catch`, `'error'` events, operational vs programmer errors, unhandled rejections crash (Node 15+) |
| 11 | **CommonJS vs ES Modules** | sync vs async loading, live bindings, `import.meta.dirname`, `"type": "module"`, `require(esm)` in modern Node |
| 12 | **EventEmitter** | synchronous `emit`, `'error'` special case, listener leaks |
| 13 | **Buffers** | raw bytes outside the V8 heap, encodings, `alloc` vs `allocUnsafe` |
| 14 | **Streams & backpressure** | four types, `pipeline()` over `.pipe()`, `write()` returns false → wait for `'drain'` |
| 15 | **Worker threads / child processes / cluster** | threads for CPU-bound JS, processes for external programs/isolation, cluster to use all cores |
| 16 | **Memory management & GC** | young/old generation, scavenge vs mark-compact, `--max-old-space-size`, heap vs RSS |
| 17 | **Memory leaks** | unbounded caches, listeners, timers, closures; heap snapshots and retainers |
| 18 | **Express middleware** | `(req, res, next)`, order matters, 4-arg error handler, Express 5 async errors |
| 19 | **REST API design** | resources, methods, status codes, idempotency, pagination, versioning, consistent errors |
| 20 | **Authentication & authorization** | 401 vs 403, JWT (access + refresh with rotation), sessions, RBAC, object-level checks (IDOR) |
| 21 | **Password hashing** | Argon2id/bcrypt/scrypt, salts, cost factors, never fast hashes |
| 22 | **Security** | OWASP: injection, XSS, CSRF, SSRF, prototype pollution, mass assignment, rate limiting, helmet, CORS |
| 23 | **Databases** | SQL vs NoSQL, indexes, connection pooling, transactions, isolation levels, locking |
| 24 | **Caching** | cache-aside, TTL + jitter, invalidation, stampede protection, Redis |
| 25 | **Testing** | unit vs integration vs contract vs E2E, Supertest, Testcontainers, DI for testability |
| 26 | **Observability** | structured logs, RED metrics, event loop delay, distributed tracing (OpenTelemetry) |
| 27 | **Graceful shutdown** | SIGTERM → readiness off → stop intake → drain → close resources → exit, within the grace period |
| 28 | **Scaling** | stateless services, horizontal scaling, load balancing, externalized state |
| 29 | **Distributed systems patterns** | message queues, outbox, sagas, idempotency, retries with backoff + jitter, circuit breakers |
| 30 | **Architecture** | layered/clean architecture, dependency injection, repository pattern, DDD bounded contexts |

---

## 2. Common Node.js Interview Mistakes

### Conceptual mistakes

- ❌ "Node.js is a framework / a language." → It's a **runtime**.
- ❌ "Node.js is single-threaded, so it can't do anything in parallel." → JS runs on one thread; the runtime uses many threads; you can use workers and processes.
- ❌ "All async operations use the thread pool." → Network I/O uses OS async mechanisms; the pool handles fs, `dns.lookup`, some crypto, zlib.
- ❌ "`async` makes CPU work non-blocking." → It doesn't; CPU work still blocks the event loop.
- ❌ "`setImmediate` runs before `process.nextTick`." → The opposite.
- ❌ "`emit()` is asynchronous." → It calls listeners **synchronously**.
- ❌ "CORS protects my API." → CORS is a **browser** policy; it doesn't stop curl or servers.
- ❌ "JWT payloads are encrypted." → They're only **encoded and signed**; anyone can read them.
- ❌ "`Promise.all` runs tasks in parallel threads." → It **waits** concurrently for already-started operations.
- ❌ "Exactly-once delivery is easy with Kafka/RabbitMQ." → Design for **at-least-once + idempotency**.

### Coding mistakes

- Forgetting `await` (floating promises) or using `await` inside `forEach`.
- Awaiting independent operations sequentially instead of using `Promise.all`.
- `return promise` inside `try` instead of `return await promise`.
- Missing `return` after sending a response → "Cannot set headers after they are sent".
- Using sync APIs (`readFileSync`, `bcrypt.hashSync`) in request handlers.
- Not handling `'error'` events on streams/emitters.
- Using `.pipe()` without error handling instead of `pipeline()`.
- Leaking DB connections (no `release()` in `finally`).
- Building SQL with string concatenation; interpolating user input into `ORDER BY`.
- Trusting `req.body` without validation (mass assignment, NoSQL operator injection).
- Storing sessions/caches in memory and then scaling to multiple instances.
- Reassigning `exports` instead of `module.exports`.
- Reading `process.env.FLAG` as a boolean (`"false"` is truthy).

### Production / design mistakes

- No timeouts on outgoing HTTP calls and DB queries.
- Retrying non-idempotent operations, or retrying at every layer (retry storms).
- Running cron jobs in every instance.
- No graceful shutdown; `CMD npm start` in Docker (signals not forwarded).
- `keepAliveTimeout` lower than the load balancer idle timeout (random 502s).
- Unbounded in-memory caches and queues.
- High-cardinality metric labels (user IDs in Prometheus labels).
- Logging secrets/tokens; returning stack traces to clients.
- Dropping a column in the same deploy that stops using it (breaks rolling deploys).
- Scaling app instances without considering DB connection limits.

### Interview behavior mistakes

- Giving one-line answers without explaining **why** or **trade-offs**.
- Jumping to a solution in scenario questions without **clarifying** or **measuring**.
- Claiming tools solve everything ("just use Kubernetes / Redis / microservices").
- Not admitting uncertainty — saying "I'd verify this by…" is better than guessing.

---

## 3. Important Node.js Terminology and Definitions

| Term | Definition |
| --- | --- |
| **Runtime** | Environment that executes code and provides APIs (Node.js = V8 + libuv + core modules) |
| **V8** | Google's JavaScript/WebAssembly engine: parsing, JIT compilation, garbage collection |
| **libuv** | C library providing Node's event loop, async I/O abstraction, and thread pool |
| **Event loop** | Mechanism that runs callbacks from queues in phases when the call stack is empty |
| **Call stack** | Stack of currently executing function frames |
| **Macrotask** | A callback scheduled in an event loop phase (timers, I/O, `setImmediate`, close) |
| **Microtask** | A callback run right after the current operation (Promise jobs, `queueMicrotask`); `nextTick` runs even earlier |
| **Thread pool** | libuv worker threads (default 4, `UV_THREADPOOL_SIZE`) for fs, `dns.lookup`, crypto, zlib |
| **Non-blocking I/O** | Starting I/O without waiting for it; completion is signaled later |
| **Concurrency** | Making progress on multiple tasks in overlapping time (interleaving) |
| **Parallelism** | Executing multiple tasks at the same instant on multiple cores |
| **Event loop delay (lag)** | How late timers fire versus schedule; indicates main-thread blocking |
| **ELU (event loop utilization)** | Fraction of time the event loop is busy (not idle in poll) |
| **Callback** | Function passed to be called later |
| **Error-first callback** | Callback convention `(err, result)` |
| **Promise** | Object representing a future value: pending, fulfilled, or rejected |
| **async/await** | Syntax over Promises; `await` suspends the async function |
| **CommonJS (CJS)** | Node's original module system (`require`, `module.exports`) |
| **ES Modules (ESM)** | Standard JavaScript modules (`import`/`export`), async loading, live bindings |
| **Module wrapper** | Function Node wraps around CJS files providing `exports, require, module, __filename, __dirname` |
| **EventEmitter** | Pub/sub class for named events with synchronous listener invocation |
| **Buffer** | Fixed-size raw binary data (subclass of `Uint8Array`) |
| **Stream** | Abstraction for processing data incrementally (Readable, Writable, Duplex, Transform) |
| **Backpressure** | Mechanism to slow a fast producer when a consumer can't keep up |
| **highWaterMark** | Buffer threshold at which a stream signals backpressure |
| **Worker thread** | Separate thread with its own V8 isolate and event loop, communicating by messages |
| **Isolate** | An independent V8 instance with its own heap |
| **Structured clone** | Algorithm used to copy values between threads |
| **Transferable** | Object whose ownership can be moved between threads without copying (e.g., `ArrayBuffer`) |
| **SharedArrayBuffer / Atomics** | Shared memory between threads and atomic operations on it |
| **Cluster** | Module to run multiple Node processes sharing a server port |
| **Garbage collection** | Automatic freeing of unreachable memory |
| **Scavenge / Mark-Compact** | V8's young-generation and old-generation GC algorithms |
| **Heap snapshot** | Dump of all heap objects with references, used to find leaks |
| **RSS** | Resident Set Size — total physical memory used by the process |
| **Middleware** | Function in the request pipeline with access to `req`, `res`, `next` |
| **Idempotency** | Performing an operation multiple times has the same effect as once |
| **Idempotency key** | Client-provided unique key used to deduplicate retried requests |
| **JWT** | Signed token (`header.payload.signature`) carrying claims |
| **CORS** | Browser mechanism allowing controlled cross-origin reads |
| **CSRF** | Attack making a victim's browser send authenticated requests |
| **XSS** | Injection of scripts into pages viewed by other users |
| **SSRF** | Making a server send requests to attacker-chosen (often internal) destinations |
| **Prototype pollution** | Modifying `Object.prototype` through unsafe merges/sets of user input |
| **Connection pool** | Reusable set of open database connections |
| **Transaction / ACID** | Atomic unit of work with Atomicity, Consistency, Isolation, Durability |
| **Isolation level** | How much concurrent transactions can see of each other (RC, RR, Serializable) |
| **Deadlock** | Transactions waiting for each other in a cycle |
| **Cache-aside** | App reads cache, loads from DB on miss, invalidates on write |
| **Cache stampede** | Many requests recomputing the same expired key simultaneously |
| **Message queue / broker** | Middleware that stores and delivers messages between producers and consumers |
| **At-least-once delivery** | Messages are never lost but may be delivered more than once |
| **Dead-letter queue (DLQ)** | Queue for messages that failed processing repeatedly |
| **Transactional outbox** | Writing events to an outbox table in the same DB transaction as state changes |
| **Saga** | Sequence of local transactions with compensating actions for distributed workflows |
| **Eventual consistency** | Replicas/services converge to the same state over time |
| **Circuit breaker** | Pattern that stops calling a failing dependency and fails fast |
| **Exponential backoff + jitter** | Retry delays that grow exponentially with randomness to avoid synchronized retries |
| **Bulkhead** | Isolating resources (e.g., concurrency limits) per dependency |
| **Load shedding** | Rejecting excess work early to stay healthy under overload |
| **Graceful shutdown** | Stopping without dropping in-flight work |
| **Horizontal / vertical scaling** | Adding instances vs adding resources to one machine |
| **Observability** | Ability to understand internal state from logs, metrics, traces (and profiles) |
| **Span / trace** | Unit of work / tree of spans for one request across services |
| **OpenTelemetry** | Vendor-neutral standard and SDKs for telemetry |
| **AsyncLocalStorage** | Node API for async context propagation (request IDs, tenants, transactions) |
| **Dependency injection** | Providing a component's dependencies from outside |
| **Repository pattern** | Collection-like abstraction over persistence for domain objects |
| **Clean architecture** | Architecture where dependencies point inward toward business logic |
| **Bounded context (DDD)** | Boundary within which a domain model and its language are consistent |
| **Aggregate (DDD)** | Consistency boundary of domain objects with a single root |

---

## 4. Practical Checklists by Level

### ✅ Junior Node.js Developer

You should be able to:

- [ ] Explain what Node.js is, V8, and how it differs from browser JavaScript.
- [ ] Explain non-blocking I/O and why sync APIs are bad in servers.
- [ ] Describe the call stack, event loop, and its phases at a high level.
- [ ] Write code with callbacks, Promises, and async/await; handle errors in each.
- [ ] Explain `Promise.all` vs sequential `await`.
- [ ] Use CommonJS and ES Modules; explain `module.exports` vs `exports`.
- [ ] Use `process`, `__dirname`/`import.meta.dirname`, environment variables.
- [ ] Read/write files with `fs/promises`; use streams for large files.
- [ ] Use EventEmitter and explain the `'error'` event.
- [ ] Explain Buffers and encodings.
- [ ] Explain `package.json`, lock files, `npm ci`, dependencies vs devDependencies, SemVer.
- [ ] Build a REST API with Express: routing, middleware, validation, status codes, centralized errors.
- [ ] Explain basic security: input validation, parameterized queries, password hashing, helmet, HTTPS, secrets.
- [ ] Debug with `--inspect` and read stack traces.

### ✅ Mid-Level Node.js Developer

Everything above, plus:

- [ ] Predict execution order of nextTick/Promises/timers/immediates.
- [ ] Explain concurrency vs parallelism, CPU-bound vs I/O-bound work.
- [ ] Choose between worker threads, child processes, and cluster.
- [ ] Explain backpressure and implement streaming with `pipeline`.
- [ ] Explain V8 memory basics, find common memory leaks.
- [ ] Create custom error classes; handle unhandled rejections correctly.
- [ ] Implement authentication (JWT access + refresh tokens, or sessions) and authorization (RBAC + ownership).
- [ ] Configure CORS, rate limiting (Redis-backed), and input validation (Zod).
- [ ] Use connection pooling and transactions correctly.
- [ ] Implement Redis caching with invalidation.
- [ ] Implement pagination (offset vs cursor), filtering, sorting safely.
- [ ] Handle file uploads securely.
- [ ] Set up structured logging, metrics, health checks.
- [ ] Write unit and integration tests (Jest/Vitest + Supertest).
- [ ] Implement graceful shutdown.
- [ ] Optimize performance with measurement (profiling, load tests).
- [ ] Manage dependencies and configuration safely.

### ✅ Senior Node.js Developer

Everything above, plus:

- [ ] Explain Node internals: boot sequence, V8 JIT tiers and hidden classes, libuv handles/requests and thread pool, poll-phase timeout logic.
- [ ] Diagnose event loop starvation, memory leaks (heap snapshots), CPU hotspots (flame graphs), GC issues.
- [ ] Design worker pools; explain structured clone vs transfer vs SharedArrayBuffer/Atomics.
- [ ] Implement custom streams with correct backpressure.
- [ ] Design horizontally scalable, stateless services; load balancing and timeouts.
- [ ] Design microservices: boundaries, sync vs async communication, message brokers (RabbitMQ vs Kafka).
- [ ] Apply outbox, sagas, idempotency keys, inbox/dedup consumers.
- [ ] Reason about isolation levels, locking, deadlocks, indexing, and query plans.
- [ ] Design caching strategies with stampede protection and invalidation at scale.
- [ ] Implement distributed locks (and explain fencing tokens) and distributed rate limiting.
- [ ] Apply resilience patterns: timeouts, retries with jitter and budgets, circuit breakers, bulkheads, load shedding.
- [ ] Scale WebSockets/SSE with pub/sub backplanes.
- [ ] Prevent SQLi, XSS, CSRF, SSRF (with DNS rebinding), prototype pollution.
- [ ] Implement observability with OpenTelemetry; use AsyncLocalStorage for context.
- [ ] Containerize properly; design CI/CD with zero-downtime deploys and expand/contract migrations.
- [ ] Lead production incident troubleshooting.
- [ ] Apply clean architecture, DI, repository pattern, and DDD pragmatically.
- [ ] Define a testing strategy for many services (Testcontainers, contract tests).
- [ ] Run a system design interview end-to-end with estimates and trade-offs.

---

## 5. Topics You Should Explain Without Looking at Notes

Practice explaining each of these **out loud in 2–3 minutes**, ideally drawing a diagram:

1. **What happens when a request hits a Node.js server** — from the OS socket to your handler and back (event loop, poll phase, callbacks, microtasks).
2. **The event loop phases** and where `setTimeout`, `setImmediate`, I/O callbacks, `process.nextTick`, and Promises run.
3. **Why Node is fast for I/O and weak for CPU-bound work**, and the three ways to handle CPU work (chunking, workers, queues).
4. **Which operations use the libuv thread pool** and which don't.
5. **Callbacks → Promises → async/await**, including error handling and parallel vs sequential execution.
6. **Streams and backpressure**, and why `pipeline()` is preferred.
7. **Memory leaks:** common causes and how you'd find one with heap snapshots.
8. **Express middleware pipeline** and centralized error handling.
9. **JWT authentication flow** with refresh token rotation, and where to store tokens.
10. **SQL injection, XSS, CSRF, SSRF** — mechanism and prevention.
11. **Connection pooling and transactions** — including leaks, sizing math, and why external calls don't belong in transactions.
12. **Caching with Redis** — cache-aside, invalidation, and stampede protection.
13. **Graceful shutdown in Kubernetes** — signals, readiness, draining, timeouts.
14. **Idempotency keys** for payment APIs.
15. **Outbox pattern and sagas** for consistency across services.
16. **Circuit breaker + retries with exponential backoff and jitter.**
17. **Horizontal scaling** — what state must be externalized and why.
18. **Observability** — logs vs metrics vs traces, and how a trace crosses services.
19. **Clean architecture / dependency injection** and how they improve testability.
20. **A system design** (URL shortener, notification system, or rate limiter) with estimates and trade-offs.

---

## 6. Final Tips for the Interview Day

- **Structure your answers:** definition → how it works → example → trade-offs → real-world experience.
- **Draw diagrams** for the event loop, architectures, and flows — it shows clarity of thought.
- **Use numbers** in system design (RPS, storage, latency budgets).
- **Talk about failure modes:** timeouts, retries, duplicates, crashes, partial failures.
- **Be honest:** "I haven't used X in production, but here's how I'd approach it and verify it" is a strong answer.
- **Connect theory to experience:** mention incidents you debugged, metrics you watched, and what you changed afterwards.
