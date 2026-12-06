# Question 26: How do you design safe retry strategies? Explain exponential backoff, jitter, retry budgets, and retry storms.

**Difficulty:** Advanced

---

## Answer

Retries make systems resilient to **transient failures** (network blips, brief overload, leader elections, deadlocks). Done naively, they turn a small problem into an outage.

### When to retry

✅ Retry **transient** errors: connection resets (`ECONNRESET`), timeouts, `503 Service Unavailable`, `429 Too Many Requests` (respect `Retry-After`), `502/504`, database deadlocks (`40P01`) and serialization failures (`40001`).

❌ Don't retry **permanent** errors: `400`, `401`, `403`, `404`, `409` business conflicts, `422` validation, most `500`s caused by bugs (may retry once at most).

✅ Only retry operations that are **idempotent** — or made idempotent with idempotency keys. Retrying a non-idempotent `POST /payments` can double-charge.

### Backoff strategies

| Strategy | Delay for attempt n | Problem |
| --- | --- | --- |
| Immediate | 0 | Hammers a struggling service |
| Fixed | `d` | Clients retry in lockstep |
| **Exponential** | `base × 2^n` (capped) | Without jitter, clients still synchronize ("waves") |
| **Exponential + full jitter** | `random(0, min(cap, base × 2^n))` | ✅ Recommended (AWS Architecture Blog analysis) |
| Decorrelated jitter | `min(cap, random(base, prev × 3))` | ✅ Also good |

**Jitter** spreads retries randomly so thousands of clients that failed at the same moment don't all retry at the same moment.

### Retry storms and amplification

If each layer retries 3 times and there are 4 layers (gateway → BFF → service → DB), one user request can become **3⁴ = 81** requests to the database during an outage. Defenses:

1. **Retry at one layer only** (usually closest to the failure or at the edge of your service), not everywhere.
2. **Retry budgets:** allow retries only up to a percentage of normal traffic (e.g., retries ≤ 10% of requests). Beyond that, fail fast.
3. **Circuit breakers** to stop retrying a dependency that is clearly down.
4. **Deadlines / timeouts that propagate:** don't retry if the caller's overall deadline has passed.
5. **Respect `Retry-After`** and server overload signals.
6. **Cap attempts** (e.g., 3) and **cap max delay**.

### Where retries live

- **HTTP client calls** to other services/APIs.
- **Database transactions** on deadlock/serialization failure.
- **Message consumers** (redelivery with backoff, then DLQ).
- **Background jobs** (BullMQ `attempts` + `backoff`).

---

## How it works

```mermaid
flowchart TD
    A["Call dependency<br/>with per-attempt timeout"] --> B{"Success?"}
    B -->|yes| Z["Return result"]
    B -->|no| C{"Retryable error?<br/>(timeout, 503, 429, ECONNRESET)"}
    C -->|no| F["Fail immediately"]
    C -->|yes| D{"Attempts left AND<br/>retry budget available AND<br/>deadline not exceeded AND<br/>circuit closed?"}
    D -->|no| F
    D -->|yes| E["Wait: Retry-After header OR<br/>random(0, min(cap, base * 2^attempt))"]
    E --> A
```

```mermaid
xychart-beta
    title "Retry delay ceiling per attempt (base 100ms, cap 5s)"
    x-axis "attempt" [1, 2, 3, 4, 5, 6, 7]
    y-axis "max delay (ms)" 0 --> 5200
    bar [200, 400, 800, 1600, 3200, 5000, 5000]
```

### How to read these diagrams

- **Flowchart:** retries only happen for **retryable** errors and only if the attempt count, the **retry budget**, the overall **deadline**, and the **circuit breaker** all allow it.
- **Chart:** the exponential **ceiling** doubles each attempt until it hits the cap. With **full jitter**, the actual delay is a random value between 0 and that ceiling, which spreads clients out.

---

## Code Example

```javascript
// retry.js
import { setTimeout as sleep } from 'node:timers/promises';

const RETRYABLE_STATUS = new Set([408, 425, 429, 500, 502, 503, 504]);
const RETRYABLE_CODES = new Set(['ECONNRESET', 'ETIMEDOUT', 'ECONNREFUSED', 'EAI_AGAIN', 'UND_ERR_SOCKET']);

export function isRetryable(error) {
  if (error.name === 'TimeoutError') return true;
  if (error.status && RETRYABLE_STATUS.has(error.status)) return true;
  if (error.code && RETRYABLE_CODES.has(error.code)) return true;
  if (error.cause?.code && RETRYABLE_CODES.has(error.cause.code)) return true; // fetch wraps network errors
  return false;
}

/** Simple token-based retry budget: retries allowed up to `ratio` of recent requests. */
export class RetryBudget {
  #tokens;
  constructor({ ratio = 0.1, minTokens = 10, maxTokens = 100 } = {}) {
    Object.assign(this, { ratio, maxTokens });
    this.#tokens = minTokens;
  }
  recordRequest() {
    this.#tokens = Math.min(this.maxTokens, this.#tokens + this.ratio);
  }
  tryWithdraw() {
    if (this.#tokens < 1) return false;
    this.#tokens -= 1;
    return true;
  }
}

export async function retry(operation, {
  attempts = 3,
  baseDelayMs = 100,
  maxDelayMs = 5_000,
  attemptTimeoutMs = 2_000,
  deadline = Date.now() + 10_000,   // overall budget for this logical call
  budget,                            // shared RetryBudget per dependency
  shouldRetry = isRetryable,
  onRetry,
  signal,                            // caller cancellation
} = {}) {
  budget?.recordRequest();

  for (let attempt = 1; ; attempt++) {
    const remaining = deadline - Date.now();
    if (remaining <= 0) throw new Error('Retry deadline exceeded');

    const attemptSignal = AbortSignal.any([
      AbortSignal.timeout(Math.min(attemptTimeoutMs, remaining)),
      ...(signal ? [signal] : []),
    ]);

    try {
      return await operation({ attempt, signal: attemptSignal });
    } catch (error) {
      if (signal?.aborted) throw signal.reason ?? error;                 // caller gave up
      const lastAttempt = attempt >= attempts;
      if (lastAttempt || !shouldRetry(error) || (budget && !budget.tryWithdraw())) throw error;

      const retryAfterMs = error.retryAfterSeconds ? error.retryAfterSeconds * 1000 : null;
      const ceiling = Math.min(maxDelayMs, baseDelayMs * 2 ** attempt);
      const delay = retryAfterMs ?? Math.random() * ceiling;          // full jitter
      if (Date.now() + delay >= deadline) throw error;                 // no time left for another attempt

      onRetry?.({ attempt, delay, error });
      await sleep(delay, undefined, { signal });
    }
  }
}
```

Usage with an HTTP dependency, a shared budget, and idempotency:

```javascript
// shipping-client.js
import { retry, RetryBudget } from './retry.js';

const shippingBudget = new RetryBudget({ ratio: 0.1 }); // shared by all calls to this dependency

export async function createShipment(order, { requestDeadline, signal }) {
  return retry(
    async ({ signal: attemptSignal }) => {
      const response = await fetch('https://shipping.example.com/v1/shipments', {
        method: 'POST',
        headers: {
          'content-type': 'application/json',
          'idempotency-key': `shipment:${order.id}`, // makes the POST safe to retry
        },
        body: JSON.stringify({ orderId: order.id, address: order.address }),
        signal: attemptSignal,
      });

      if (!response.ok) {
        const retryAfter = Number(response.headers.get('retry-after'));
        await response.body?.cancel();
        throw Object.assign(new Error(`Shipping API ${response.status}`), {
          status: response.status,
          retryAfterSeconds: Number.isFinite(retryAfter) ? retryAfter : undefined,
        });
      }
      return response.json();
    },
    {
      attempts: 4,
      deadline: requestDeadline,
      budget: shippingBudget,
      signal,
      onRetry: ({ attempt, delay, error }) =>
        logger.warn({ attempt, delayMs: Math.round(delay), err: error.message }, 'Retrying shipping call'),
    },
  );
}
```

BullMQ job retries (background work):

```javascript
await queue.add('send-invoice', { invoiceId }, {
  attempts: 6,
  backoff: { type: 'exponential', delay: 2_000 }, // 2s, 4s, 8s, ... (BullMQ adds jitter option in newer versions)
  removeOnComplete: true,
});
```

## Code Explanation

- **`isRetryable`** classifies errors by HTTP status and Node/undici network error codes (`fetch` wraps network errors with a `cause`).
- **Per-attempt timeout + overall deadline:** each attempt gets `AbortSignal.timeout`, combined with the caller's signal via `AbortSignal.any` (Node 20.3+). The loop never schedules a retry that would exceed the request's deadline — no point retrying after the user has already received a timeout.
- **Full jitter:** `Math.random() * min(cap, base × 2^attempt)` spreads retries out.
- **`Retry-After`** from the server takes precedence over our own backoff.
- **Retry budget:** each request adds 0.1 tokens; each retry costs 1 token. During a widespread outage, the budget empties quickly and retries stop, preventing a retry storm that would multiply load on the failing dependency.
- **Idempotency key** makes the `POST` safe to retry — without it, a timeout after the server processed the request could create duplicate shipments.
- **BullMQ** handles retries for background jobs, persisted in Redis, surviving process restarts.

---

## Real-World Example

A database failover took 20 seconds. Every service retried failed queries immediately up to 5 times, and the gateway retried timed-out requests 3 times. When the new primary came up, it was hit by ~15× normal traffic and fell over again — a **retry storm** that extended a 20-second blip into a 12-minute outage. The fix: retries only at the service layer, exponential backoff with full jitter, a 10% retry budget, and circuit breakers. The next failover caused a ~25-second blip with no secondary collapse.

---

## Interview Tip

- Specify **what** to retry (transient + idempotent) and **what not** to retry.
- Explain **exponential backoff with jitter** and **why jitter** matters.
- Discuss **retry amplification across layers**, **retry budgets**, **deadlines**, and **circuit breakers**.
- Tie retries to **idempotency keys** — retries without idempotency are dangerous.
