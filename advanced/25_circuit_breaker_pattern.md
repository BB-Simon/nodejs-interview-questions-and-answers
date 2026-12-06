# Question 25: What is the circuit breaker pattern, and how would you implement it in Node.js?

**Difficulty:** Advanced

---

## Answer

When a downstream dependency (payment API, inventory service, database replica) becomes **slow or failing**, callers keep sending requests, waiting for timeouts, and retrying. This:

- **Ties up resources** (sockets, memory, pending promises, DB connections) in the caller.
- **Increases latency** for every user.
- **Overloads the struggling dependency**, preventing its recovery.
- **Cascades** failures upstream through the system.

A **circuit breaker** wraps calls to a dependency and **stops calling it** when failures exceed a threshold, failing fast (or using a fallback) instead. After a cool-down, it lets a few **trial** requests through to check whether the dependency has recovered.

### States

| State | Behavior | Transition |
| --- | --- | --- |
| **Closed** (normal) | Requests pass through; failures/timeouts are counted in a rolling window | → **Open** when the failure rate exceeds a threshold (with a minimum number of requests) |
| **Open** | Requests **fail immediately** (or return a fallback) without calling the dependency | → **Half-open** after a reset timeout |
| **Half-open** | A limited number of trial requests are allowed | → **Closed** if trials succeed; → **Open** again if any fails |

### What counts as a failure

- Timeouts (essential — a breaker without timeouts never sees slow failures).
- 5xx responses, connection errors.
- **Not** 4xx client errors (validation, not found) — those don't indicate an unhealthy dependency.

### Related resilience patterns (used together)

- **Timeouts** — bound each call.
- **Retries with backoff + jitter** — for transient errors, **inside** the breaker and with a retry budget.
- **Bulkheads** — limit concurrent calls per dependency, so one slow dependency can't consume all resources.
- **Fallbacks** — cached data, default values, degraded features, queue-for-later.
- **Load shedding** — reject excess work early.

### Implementation choices in Node.js

- **opossum** — the most popular Node.js circuit breaker (rolling windows, half-open, fallbacks, events for metrics).
- **cockatiel** — composable policies (retry, circuit breaker, timeout, bulkhead), TypeScript-friendly.
- **Service mesh** (Istio/Envoy outlier detection) — breaker at the network layer, language-agnostic.

Note: breakers are **per instance** by default — each Node process has its own state. That's usually fine (each instance protects itself), but means different instances may open at slightly different times.

---

## How it works

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Closed: success / failure below threshold
    Closed --> Open: failure rate >= 50%<br/>(min 20 requests in 10s window)
    Open --> Open: requests fail fast<br/>(fallback, no remote call)
    Open --> HalfOpen: reset timeout elapsed (e.g. 30s)
    HalfOpen --> Closed: trial requests succeed
    HalfOpen --> Open: a trial request fails
```

```mermaid
sequenceDiagram
    participant API as Checkout API
    participant CB as Circuit breaker (payment)
    participant PAY as Payment provider

    API->>CB: charge()
    CB->>PAY: request (timeout 2s)
    PAY--xCB: timeout
    Note over CB: failures accumulate, rate > threshold
    CB->>CB: state = OPEN
    API->>CB: charge()
    CB-->>API: fail fast (CircuitOpenError) in ~0 ms
    API-->>API: fallback: queue payment, show "processing"
    Note over CB: after 30s -> HALF-OPEN
    API->>CB: charge()
    CB->>PAY: trial request
    PAY-->>CB: 200 OK
    CB->>CB: state = CLOSED
```

---

## Code Example

### 1. A compact circuit breaker implementation (to understand the mechanics)

```javascript
// circuit-breaker.js
import { EventEmitter } from 'node:events';

export class CircuitOpenError extends Error {
  constructor(name) {
    super(`Circuit "${name}" is open`);
    this.name = 'CircuitOpenError';
  }
}

export class CircuitBreaker extends EventEmitter {
  #state = 'CLOSED';
  #openedAt = 0;
  #halfOpenInFlight = 0;
  #window = []; // [{ at, ok }]

  constructor(action, {
    name = action.name || 'dependency',
    timeoutMs = 2_000,
    windowMs = 10_000,
    minimumRequests = 20,
    failureRateThreshold = 0.5,
    resetTimeoutMs = 30_000,
    halfOpenMaxCalls = 3,
    isFailure = (error) => !(error.status >= 400 && error.status < 500), // 4xx are not dependency failures
  } = {}) {
    super();
    Object.assign(this, { action, name, timeoutMs, windowMs, minimumRequests, failureRateThreshold, resetTimeoutMs, halfOpenMaxCalls, isFailure });
  }

  get state() {
    if (this.#state === 'OPEN' && Date.now() - this.#openedAt >= this.resetTimeoutMs) this.#transition('HALF_OPEN');
    return this.#state;
  }

  async fire(...args) {
    const state = this.state;
    if (state === 'OPEN') throw new CircuitOpenError(this.name);
    if (state === 'HALF_OPEN' && this.#halfOpenInFlight >= this.halfOpenMaxCalls) throw new CircuitOpenError(this.name);

    if (state === 'HALF_OPEN') this.#halfOpenInFlight++;
    const signal = AbortSignal.timeout(this.timeoutMs);
    try {
      const result = await this.action(...args, { signal });
      this.#record(true);
      return result;
    } catch (error) {
      const failure = error.name === 'TimeoutError' || error.name === 'AbortError' || this.isFailure(error);
      this.#record(!failure);
      throw error;
    } finally {
      if (state === 'HALF_OPEN') this.#halfOpenInFlight--;
    }
  }

  #record(ok) {
    const now = Date.now();
    if (this.#state === 'HALF_OPEN') {
      return ok ? this.#transition('CLOSED') : this.#transition('OPEN');
    }
    this.#window.push({ at: now, ok });
    this.#window = this.#window.filter((entry) => now - entry.at <= this.windowMs);

    const failures = this.#window.filter((entry) => !entry.ok).length;
    if (this.#window.length >= this.minimumRequests && failures / this.#window.length >= this.failureRateThreshold) {
      this.#transition('OPEN');
    }
  }

  #transition(next) {
    if (this.#state === next) return;
    this.#state = next;
    if (next === 'OPEN') this.#openedAt = Date.now();
    if (next === 'CLOSED') this.#window = [];
    this.emit('stateChange', { name: this.name, state: next });
  }
}
```

### 2. Using it with a fallback

```javascript
// recommendations.js
import { CircuitBreaker, CircuitOpenError } from './circuit-breaker.js';

async function fetchRecommendations(userId, { signal }) {
  const response = await fetch(`http://recs-svc/users/${userId}/recommendations`, { signal });
  if (!response.ok) {
    await response.body?.cancel();
    throw Object.assign(new Error(`recs-svc responded ${response.status}`), { status: response.status });
  }
  return response.json();
}

const recsBreaker = new CircuitBreaker(fetchRecommendations, { name: 'recs-svc', timeoutMs: 300 });
recsBreaker.on('stateChange', ({ name, state }) => logger.warn({ dependency: name, state }, 'Circuit state changed'));

export async function getRecommendations(userId) {
  try {
    return await recsBreaker.fire(userId);
  } catch (error) {
    if (error instanceof CircuitOpenError || error.name === 'TimeoutError' || error.status >= 500) {
      return popularItemsCache.get() ?? []; // graceful degradation: generic popular items
    }
    throw error;
  }
}
```

### 3. With the `opossum` library (production)

```javascript
import CircuitBreaker from 'opossum';

const breaker = new CircuitBreaker(chargeCard, {
  timeout: 2_000,                 // count as failure after 2s
  errorThresholdPercentage: 50,   // open when 50% of requests fail...
  volumeThreshold: 20,            // ...with at least 20 requests in the window
  rollingCountTimeout: 10_000,    // 10s rolling window
  resetTimeout: 30_000,           // try half-open after 30s
  errorFilter: (error) => error.status >= 400 && error.status < 500, // don't count 4xx
});

breaker.fallback((order) => ({ status: 'QUEUED', orderId: order.id })); // e.g. enqueue for later processing
breaker.on('open', () => metrics.increment('circuit.payment.open'));
breaker.on('halfOpen', () => logger.info('Payment circuit half-open'));
breaker.on('close', () => logger.info('Payment circuit closed'));

const result = await breaker.fire(order);
```

## Code Explanation

- **Rolling window:** the breaker keeps outcomes from the last `windowMs` and opens only when there are enough requests (`minimumRequests`) **and** the failure rate exceeds the threshold — avoiding opening on one or two random failures.
- **Timeouts are built in:** each call gets an `AbortSignal.timeout`; slow calls count as failures, which is critical because dependencies often fail by becoming slow.
- **Open:** `fire` throws `CircuitOpenError` immediately — no network call, no waiting.
- **Half-open:** after `resetTimeoutMs`, a limited number of trial calls pass (`halfOpenMaxCalls`), preventing a flood of requests to a recovering service. One success closes the circuit; one failure reopens it.
- **`isFailure`:** 4xx errors indicate a problem with the request, not the dependency, so they don't trip the breaker.
- **Fallback:** recommendations degrade to popular items from cache — the page still renders. For payments, the fallback might **queue** the charge rather than fail the order.
- **Events** feed metrics and alerts (circuit open = dependency incident).

---

## Real-World Example

During a payment provider's partial outage, its API responded in 30+ seconds. A checkout service without a breaker kept 2,000+ requests waiting, exhausted its HTTP agent and memory, and went down entirely — taking down **browsing** too, because the same process served the catalog. After adding a breaker (2 s timeout, 50% threshold) and a **bulkhead** (max 50 concurrent payment calls), the next provider incident only affected payments: checkout showed "payment processing, we'll email you", and the rest of the site stayed fast.

---

## Interview Tip

- Explain the **problem** (cascading failures, resource exhaustion) before the solution.
- Describe the **three states** and **transition rules** (threshold + minimum volume + reset timeout + limited half-open trials).
- Mention **timeouts, fallbacks, bulkheads, retries** as companions, and that 4xx shouldn't trip the breaker.
- Name **opossum/cockatiel** or **service mesh** implementations and monitoring of state changes.
