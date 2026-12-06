# Question 23: What is rate limiting, and how do you implement it in a Node.js API?

**Difficulty:** Intermediate

---

## Answer

**Rate limiting** restricts how many requests a client can make in a given time window. It protects your API from:

- **Brute-force attacks** (password guessing, OTP guessing).
- **Abuse and scraping**.
- **Accidental overload** (a buggy client retrying in a tight loop).
- **Resource exhaustion / DoS** at the application level.
- **Cost overruns** on expensive endpoints (e.g., AI calls, SMS sending).

When the limit is exceeded, respond with **`429 Too Many Requests`** and a **`Retry-After`** header.

### Identifying the client ("key")

- **IP address** — simplest, but many users can share one IP (offices, mobile carriers), and attackers can rotate IPs.
- **User ID / API key** — fairer for authenticated APIs.
- **Combination** — e.g., `login:${ip}:${email}` for login endpoints.

Behind a load balancer, configure **`app.set('trust proxy', ...)`** correctly, or every request appears to come from the proxy's IP.

### Common algorithms

| Algorithm | How it works | Pros / cons |
| --- | --- | --- |
| **Fixed window** | Count requests per fixed interval (e.g., per minute) | Simple; allows bursts at window edges (2× limit across a boundary) |
| **Sliding window log** | Store timestamps of each request; count those within the last N seconds | Accurate; more memory |
| **Sliding window counter** | Weighted mix of current and previous window counts | Good accuracy, low memory |
| **Token bucket** | Bucket refills at a steady rate; each request takes a token; allows controlled bursts | Flexible; widely used (AWS, Stripe) |
| **Leaky bucket** | Requests processed at a constant rate; excess queued/dropped | Smooth output rate |

### Where to store counters

- **In-memory** — only for a single instance. With multiple instances (cluster, Kubernetes replicas), each has its own counters → the effective limit becomes `limit × instances`.
- **Redis** — shared across all instances; atomic operations (`INCR`, Lua scripts). The standard choice.
- **At the edge** — API gateway, NGINX, Cloudflare, AWS WAF. Blocks abuse before it reaches Node.js. Often combined with app-level limits for business rules.

---

## How it works

```mermaid
flowchart LR
    C["Client request"] --> K["Build key<br/>e.g. rl:login:203.0.113.7"]
    K --> R[("Redis<br/>INCR key + EXPIRE window")]
    R --> D{"count <= limit?"}
    D -->|yes| N["next(): handle request<br/>set RateLimit headers"]
    D -->|no| E["429 Too Many Requests<br/>Retry-After: seconds"]
```

**How to read it:** each request increments a counter in Redis for its key. The first increment also sets the key's expiry (the window). If the count exceeds the limit, the API returns 429 without running the handler.

---

## Code Example

### 1. Library approach: `express-rate-limit` with a Redis store

```javascript
import express from 'express';
import { rateLimit } from 'express-rate-limit';
import { RedisStore } from 'rate-limit-redis';
import { createClient } from 'redis';

const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();

const app = express();
app.set('trust proxy', 1); // one load balancer in front: use X-Forwarded-For safely

const makeStore = (prefix) =>
  new RedisStore({ sendCommand: (...args) => redis.sendCommand(args), prefix });

// General API limit: 300 requests / 15 minutes per user or IP
const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 300,
  standardHeaders: 'draft-7', // RateLimit-* headers
  legacyHeaders: false,
  keyGenerator: (req) => req.user?.id ?? req.ip,
  store: makeStore('rl:api:'),
});

// Strict login limit: 5 attempts / 15 minutes per IP + email
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,
  keyGenerator: (req) => `${req.ip}:${String(req.body?.email ?? '').toLowerCase()}`,
  skipSuccessfulRequests: true, // only count failed logins
  handler: (req, res, next, options) =>
    res.status(429).json({ error: 'Too many login attempts. Try again later.' }),
  store: makeStore('rl:login:'),
});

app.use(express.json());
app.use('/api', apiLimiter);
app.post('/auth/login', loginLimiter, loginHandler);
```

### 2. Hand-written fixed-window limiter with Redis

```javascript
export function redisRateLimit({ redis, limit, windowSeconds, keyPrefix }) {
  return async (req, res, next) => {
    const windowId = Math.floor(Date.now() / 1000 / windowSeconds);
    const key = `${keyPrefix}:${req.user?.id ?? req.ip}:${windowId}`;

    try {
      // MULTI makes INCR + EXPIRE atomic as a group
      const [count] = await redis.multi().incr(key).expire(key, windowSeconds).exec();
      const remaining = Math.max(0, limit - count);
      const resetSeconds = windowSeconds - (Math.floor(Date.now() / 1000) % windowSeconds);

      res.set('RateLimit-Limit', String(limit));
      res.set('RateLimit-Remaining', String(remaining));
      res.set('RateLimit-Reset', String(resetSeconds));

      if (count > limit) {
        res.set('Retry-After', String(resetSeconds));
        return res.status(429).json({ error: 'Too many requests' });
      }
      next();
    } catch (error) {
      // Fail open: if Redis is down, don't take the whole API down with it
      req.log?.warn({ err: error }, 'Rate limiter unavailable, allowing request');
      next();
    }
  };
}

app.post('/api/sms/send', redisRateLimit({ redis, limit: 3, windowSeconds: 3600, keyPrefix: 'rl:sms' }), sendSms);
```

## Code Explanation

- **`trust proxy`** makes `req.ip` the real client IP from `X-Forwarded-For`. Setting it to `true` blindly would let clients spoof their IP by sending the header themselves; use the number of trusted hops or specific proxy addresses.
- **`keyGenerator`** limits per user when authenticated, per IP otherwise.
- **Login limiter** keys on IP **and** email, so one attacker can't lock everyone out from a shared IP, and attempts against one account are limited. `skipSuccessfulRequests` avoids penalizing successful logins.
- **Redis store** makes counters shared across all instances, so the limit is global.
- **Hand-written version:** the window ID is part of the key, so each minute/hour gets a fresh counter. `MULTI` sends `INCR` and `EXPIRE` together. The `RateLimit-*` headers tell well-behaved clients how to pace themselves.
- **Fail open vs fail closed:** if Redis fails, this limiter allows requests (availability first). For security-critical limits (login, OTP), you might **fail closed** instead. It's a trade-off you should state explicitly.

---

## Real-World Example

- **GitHub API:** 5,000 requests/hour per authenticated user, with `X-RateLimit-Remaining` headers.
- **OTP/SMS endpoints:** strict per-phone-number limits to prevent "SMS pumping" fraud, which can cost thousands of dollars in hours.
- Advanced setups use **token bucket in a Redis Lua script** for atomic, burst-friendly limits, and **tiered limits** per pricing plan.

---

## Interview Tip

- Explain **why** (abuse, brute force, fairness, cost), **how** (algorithms), and **where** (edge vs app, Redis for multiple instances).
- Mention **429 + Retry-After** and **`trust proxy`** pitfalls.
- Discuss **fail-open vs fail-closed** — this trade-off discussion signals maturity.
