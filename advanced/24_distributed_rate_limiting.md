# Question 24: How do you implement rate limiting in a distributed system with many Node.js instances?

**Difficulty:** Advanced

---

## Answer

With one instance, an in-memory counter is enough. With **N instances** behind a load balancer, each instance only sees a fraction of a client's traffic. Per-instance limits allow **N × limit** and become inaccurate as instances scale up and down. Distributed rate limiting needs **shared state** or **coordination**.

### Architecture options

| Approach | How | Pros | Cons |
| --- | --- | --- | --- |
| **Centralized store (Redis)** | Every request performs an atomic operation in Redis (Lua script) | Accurate global limits; simple | Adds ~0.5–1 ms per request; Redis becomes a critical dependency; hot keys |
| **Edge / gateway limiting** | API gateway (Kong, Envoy, NGINX, AWS API Gateway, Cloudflare) enforces limits | Blocks abuse before it reaches Node; offloads work | Less business context (plans, user tiers) unless integrated |
| **Local + periodic sync** | Instances keep local counters and sync deltas to Redis every X ms | Very low latency | Approximate; can overshoot during sync windows |
| **Local limit = global / N** | Divide the limit by the number of instances | No shared state | Inaccurate with uneven load balancing and autoscaling |
| **Dedicated rate-limit service** | e.g., Envoy's global rate limit service | Centralized policy, multiple languages | Extra network hop and infrastructure |

### Algorithm choice for distributed use

- **Fixed window** (`INCR` + `EXPIRE`) — cheapest; allows 2× bursts at window boundaries.
- **Sliding window log** (sorted set of timestamps) — exact, but memory grows with the limit (O(limit) per key).
- **Sliding window counter** — weighted current + previous window; good accuracy, O(1) memory.
- **Token bucket** — allows bursts up to capacity while enforcing an average rate; **GCRA** (generic cell rate algorithm) is an elegant single-timestamp variant used by many production limiters.

### Design considerations

- **Atomicity:** use a **Lua script** (or Redis Functions) so read + decide + write happen in one atomic step. Separate `GET` and `SET` calls race under concurrency.
- **Use Redis server time** (`redis.call('TIME')`) inside scripts rather than each instance's clock to avoid clock skew.
- **Key design:** `rl:{plan}:{route}:{userId}`; with Redis Cluster, use hash tags `{...}` if a script touches multiple keys.
- **Failure mode:** **fail open** (allow traffic if Redis is down; protect with local fallback limits) vs **fail closed** (security-critical endpoints like login/OTP).
- **Tiered limits:** per user plan, per API key, per IP, per endpoint cost (weight expensive endpoints more).
- **Response contract:** `429 Too Many Requests`, `Retry-After`, `RateLimit-Limit/Remaining/Reset` (IETF draft headers).
- **Multi-region:** global limits across regions are expensive; usually enforce **per region** and accept approximation.

---

## How it works

```mermaid
flowchart LR
    C["Clients"] --> E["Edge / API Gateway<br/>coarse per-IP limits, WAF"]
    E --> LB["Load balancer"]
    LB --> N1["Node 1"]
    LB --> N2["Node 2"]
    LB --> N3["Node 3"]
    N1 -->|"EVALSHA token_bucket.lua<br/>(atomic)"| R[("Redis<br/>bucket per user/key")]
    N2 --> R
    N3 --> R
    N1 -.->|"Redis down: local fallback<br/>limit / N (fail open)"| N1
    R -->|"allowed + remaining + retryAfter"| N1
```

**How to read it:** coarse protection happens at the edge; precise, business-aware limits run in Node against shared Redis state using an atomic script. If Redis fails, each instance applies a conservative local limit rather than either blocking everyone or allowing unlimited traffic.

---

## Code Example

### Token bucket in Redis Lua (atomic, uses Redis time)

```javascript
// token-bucket.js
const TOKEN_BUCKET_LUA = `
local key        = KEYS[1]
local capacity   = tonumber(ARGV[1])   -- max burst
local refillRate = tonumber(ARGV[2])   -- tokens per second
local cost       = tonumber(ARGV[3])   -- tokens this request needs

local t = redis.call('TIME')
local now = tonumber(t[1]) + tonumber(t[2]) / 1000000

local bucket = redis.call('HMGET', key, 'tokens', 'ts')
local tokens = tonumber(bucket[1]) or capacity
local ts     = tonumber(bucket[2]) or now

-- Refill based on elapsed time
tokens = math.min(capacity, tokens + (now - ts) * refillRate)

local allowed = 0
local retryAfter = 0
if tokens >= cost then
  tokens = tokens - cost
  allowed = 1
else
  retryAfter = (cost - tokens) / refillRate
end

redis.call('HSET', key, 'tokens', tokens, 'ts', now)
-- Expire idle buckets: time to refill completely, plus a margin
redis.call('PEXPIRE', key, math.ceil((capacity / refillRate) * 1000) + 1000)

return { allowed, tostring(tokens), tostring(retryAfter) }
`;

export function createTokenBucketLimiter(redis, { capacity, refillPerSecond }) {
  let sha;

  async function evalScript(key, cost) {
    const args = { keys: [key], arguments: [String(capacity), String(refillPerSecond), String(cost)] };
    try {
      sha ??= await redis.scriptLoad(TOKEN_BUCKET_LUA);
      return await redis.evalSha(sha, args);
    } catch (error) {
      if (String(error.message).includes('NOSCRIPT')) {
        sha = await redis.scriptLoad(TOKEN_BUCKET_LUA); // script cache flushed (e.g. failover)
        return redis.evalSha(sha, args);
      }
      throw error;
    }
  }

  return async function consume(key, cost = 1) {
    const [allowed, remaining, retryAfter] = await evalScript(key, cost);
    return {
      allowed: allowed === 1,
      remaining: Math.floor(Number(remaining)),
      retryAfterSeconds: Math.ceil(Number(retryAfter)),
    };
  };
}
```

### Express middleware with plans, endpoint cost, and failure policy

```javascript
// rate-limit-middleware.js
import { createTokenBucketLimiter } from './token-bucket.js';

const PLANS = {
  free: { capacity: 20, refillPerSecond: 1 },       // ~60/min, bursts of 20
  pro: { capacity: 200, refillPerSecond: 20 },      // ~1200/min
};

export function distributedRateLimit({ redis, cost = 1, failClosed = false, localFallback }) {
  const limiters = Object.fromEntries(
    Object.entries(PLANS).map(([plan, cfg]) => [plan, createTokenBucketLimiter(redis, cfg)]),
  );

  return async (req, res, next) => {
    const plan = req.user?.plan ?? 'free';
    const identity = req.user?.id ?? `ip:${req.ip}`;
    const key = `rl:${plan}:${identity}`;

    let decision;
    try {
      decision = await limiters[plan](key, cost);
    } catch (error) {
      req.log?.warn({ err: error }, 'Rate limiter backend unavailable');
      if (failClosed) return res.status(503).json({ error: 'Temporarily unavailable' });
      decision = localFallback?.consume(key, cost) ?? { allowed: true, remaining: -1, retryAfterSeconds: 0 };
    }

    res.set('RateLimit-Limit', String(PLANS[plan].capacity));
    res.set('RateLimit-Remaining', String(Math.max(decision.remaining, 0)));

    if (!decision.allowed) {
      res.set('Retry-After', String(decision.retryAfterSeconds));
      return res.status(429).json({ error: 'Rate limit exceeded', retryAfterSeconds: decision.retryAfterSeconds });
    }
    next();
  };
}

// Usage: expensive endpoints cost more tokens; login fails closed
app.get('/api/search', authenticate, distributedRateLimit({ redis, cost: 5 }), searchHandler);
app.get('/api/orders', authenticate, distributedRateLimit({ redis }), listOrders);
app.post('/auth/login', distributedRateLimit({ redis, failClosed: true }), loginHandler);
```

## Code Explanation

- **Token bucket:** each key stores `tokens` and the last update timestamp `ts`. On each request, the script refills tokens proportionally to elapsed time (up to `capacity`), then tries to subtract `cost`. If insufficient, it computes **how long until enough tokens** exist → `Retry-After`.
- **Atomicity:** the whole read-refill-decide-write runs inside Redis as one script; no race between instances.
- **`redis.call('TIME')`** uses the Redis server clock, avoiding skew between Node instances.
- **`PEXPIRE`** removes idle buckets automatically, bounding memory.
- **`EVALSHA` with `NOSCRIPT` fallback:** sends only the script hash on each call; if Redis lost its script cache (restart/failover), reload it.
- **Middleware:**
  - Limits by **plan** and **identity** (user or IP).
  - **Endpoint cost** lets expensive operations (search) consume more of the budget.
  - **Failure policy:** most endpoints fail open (with an optional local fallback limiter), while **login fails closed** to avoid unlimited password guessing during a Redis outage.
  - Standard headers help well-behaved clients self-throttle.

---

## Real-World Example

A public API with 40 autoscaling pods originally used in-memory `express-rate-limit`. As pods scaled from 10 to 40, abusive clients effectively got **4× more** requests, and limits were inconsistent between requests. Moving to a Redis token bucket with per-plan limits made limits accurate and fair; adding a per-IP limit at Cloudflare blocked bot floods before they reached the cluster. Redis CPU stayed low because each check is one `EVALSHA` on a small hash.

---

## Interview Tip

- Explain **why in-memory limits fail** with multiple instances.
- Compare **architectures** (edge, centralized Redis, local+sync, dedicated service) and **algorithms** (fixed/sliding window, token bucket/GCRA).
- Emphasize **atomic Lua scripts**, **server time**, **key design**, **fail-open vs fail-closed**, and **429 + Retry-After**.
- Mention **layered limits** (edge for volume, app for business rules).
