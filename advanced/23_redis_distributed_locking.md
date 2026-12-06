# Question 23: How do you implement distributed locking with Redis, and what are its limitations?

**Difficulty:** Advanced

---

## Answer

A **distributed lock** ensures that only one process across many instances performs a critical action at a time: running a scheduled job, refreshing a cache key, processing a specific user's account, or calling a rate-limited external API.

### Correct single-instance Redis lock

1. **Acquire:** `SET lock:<resource> <unique-token> NX PX <ttl>`
   - `NX` — only set if the key doesn't exist (atomic "check and set").
   - `PX ttl` — auto-expire so a crashed holder doesn't block forever.
   - **Unique token** (random UUID) identifies the owner.
2. **Release:** delete the key **only if the token matches** — atomically with a **Lua script**. A plain `DEL` could delete a lock that expired and was acquired by someone else.
3. **Extend (renew):** for long tasks, extend the TTL periodically — also with a token check.

### The hard parts

- **Lock expiry while still working:** if the holder pauses (GC pause, event loop blocked, network partition) longer than the TTL, the lock expires, another process acquires it, and **two processes act simultaneously**. Renewal reduces but **cannot eliminate** this risk.
- **Redis failover:** with asynchronous replication, a lock written to the primary may not reach the replica before failover → the new primary doesn't know about the lock → a second client acquires it.
- **Redlock** (acquire on a majority of N independent Redis nodes) improves availability against a single node failure, but it's **debated**: Martin Kleppmann argued it's unsafe for correctness under process pauses and clock jumps; Redis's author argued it's fine under certain timing assumptions. Either way, **no lease-based lock without fencing is fully safe**.

### Fencing tokens: making locks safe for correctness

Each successful acquisition gets a **monotonically increasing number** (fencing token). The protected resource (e.g., the database) **rejects writes with an older token** than the latest it has seen. Even if a paused process wakes up and thinks it still holds the lock, its stale token is rejected.

### Choosing the right tool

| Need | Recommendation |
| --- | --- |
| **Efficiency** (avoid duplicate work; an occasional duplicate is harmless) | Single Redis `SET NX PX` lock — simple and fast |
| **Correctness** (duplicates cause harm: double charges, corrupted data) | Lock **plus fencing tokens**, or rely on the **database** (unique constraints, row locks, advisory locks, conditional updates), or a consensus system (**etcd**, **ZooKeeper**, Consul) |
| Job deduplication | Prefer queue semantics (BullMQ job IDs) or DB `SKIP LOCKED` |

Often the best "lock" is **no lock**: idempotent operations + database constraints.

---

## How it works

```mermaid
sequenceDiagram
    participant A as Instance A
    participant R as Redis
    participant B as Instance B
    participant DB as Database (checks fencing token)

    A->>R: SET lock:report token-A NX PX 10000
    R-->>A: OK (acquired), INCR fence -> 33
    B->>R: SET lock:report token-B NX PX 10000
    R-->>B: nil (held by A)
    Note over A: long GC pause (12s) - lock expires
    B->>R: SET lock:report token-B NX PX 10000
    R-->>B: OK, INCR fence -> 34
    B->>DB: write with fence 34 (accepted, last=34)
    Note over A: wakes up, still believes it holds the lock
    A->>DB: write with fence 33
    DB-->>A: rejected (33 < 34)
    A->>R: release via Lua: delete only if value == token-A
    R-->>A: 0 (not owner, nothing deleted)
```

**How to read it:** the TTL saved the system from a deadlock when A paused, but also created a window where A and B both believed they held the lock. The **fencing token** check at the database prevents A's stale write, and the **token-checked release** prevents A from deleting B's lock.

---

## Code Example

```javascript
// redis-lock.js
import { randomUUID } from 'node:crypto';

const RELEASE_SCRIPT = `
  if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
  else
    return 0
  end`;

const EXTEND_SCRIPT = `
  if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("PEXPIRE", KEYS[1], ARGV[2])
  else
    return 0
  end`;

export class RedisLock {
  constructor(redis) {
    this.redis = redis;
  }

  async acquire(resource, { ttlMs = 10_000, retries = 0, retryDelayMs = 100 } = {}) {
    const key = `lock:${resource}`;
    const token = randomUUID();

    for (let attempt = 0; attempt <= retries; attempt++) {
      const ok = await this.redis.set(key, token, { NX: true, PX: ttlMs });
      if (ok === 'OK') {
        const fence = await this.redis.incr(`fence:${resource}`); // monotonically increasing
        return { key, token, fence, ttlMs };
      }
      if (attempt < retries) await new Promise((r) => setTimeout(r, retryDelayMs + Math.random() * retryDelayMs));
    }
    return null;
  }

  async release(lock) {
    const result = await this.redis.eval(RELEASE_SCRIPT, { keys: [lock.key], arguments: [lock.token] });
    return result === 1;
  }

  async extend(lock, ttlMs = lock.ttlMs) {
    const result = await this.redis.eval(EXTEND_SCRIPT, { keys: [lock.key], arguments: [lock.token, String(ttlMs)] });
    return result === 1;
  }

  /**
   * Run a task while holding the lock, renewing it periodically.
   * The task receives an AbortSignal that fires if the lock is lost.
   */
  async withLock(resource, task, { ttlMs = 10_000 } = {}) {
    const lock = await this.acquire(resource, { ttlMs });
    if (!lock) return { acquired: false };

    const controller = new AbortController();
    const renewTimer = setInterval(async () => {
      try {
        if (!(await this.extend(lock))) controller.abort(new Error('Lock lost'));
      } catch (error) {
        controller.abort(error);
      }
    }, Math.floor(ttlMs / 3));

    try {
      const result = await task({ fence: lock.fence, signal: controller.signal });
      return { acquired: true, result };
    } finally {
      clearInterval(renewTimer);
      await this.release(lock).catch(() => {});
    }
  }
}
```

Using the fencing token at the resource (PostgreSQL):

```javascript
// The protected write only succeeds if the fence is newer than the last one stored
async function saveReport(pool, { reportId, data, fence }) {
  const { rowCount } = await pool.query(
    `UPDATE reports SET data = $2, last_fence = $3, updated_at = now()
      WHERE id = $1 AND last_fence < $3`,
    [reportId, data, fence],
  );
  if (rowCount === 0) throw new Error(`Stale fencing token ${fence}; another holder has written newer data`);
}

const locks = new RedisLock(redis);

const outcome = await locks.withLock('daily-report', async ({ fence, signal }) => {
  const data = await buildDailyReport({ signal }); // long task; should check signal.aborted periodically
  if (signal.aborted) throw signal.reason;
  await saveReport(pool, { reportId: 'daily', data, fence });
});

if (!outcome.acquired) console.log('Another instance is generating the report');
```

## Code Explanation

- **`SET NX PX`** atomically acquires the lock with an expiry — never use separate `SETNX` + `EXPIRE` calls (a crash between them leaves a lock without expiry).
- **Unique token** + **Lua release/extend scripts**: the check and the delete/expire happen atomically inside Redis, so a client can only release or extend **its own** lock.
- **Fencing token** via `INCR fence:<resource>`: each acquisition gets a larger number. The database update includes `WHERE last_fence < $3`, so a stale holder's write is rejected even if it wrongly believes it still holds the lock.
- **Renewal** every `ttl/3` keeps long tasks protected; if renewal fails (lock lost or Redis unreachable), the `AbortSignal` tells the task to stop.
- **`withLock`** always releases in `finally`. If the process crashes, the TTL frees the lock.
- Note: with a Redis primary/replica failover, a lock could be lost; the fencing check still protects correctness at the data layer.

---

## Real-World Example

A billing service ran a "charge subscriptions" cron on every pod, protected by a Redis lock with a 60 s TTL. One run took 75 s due to a slow payment provider; the lock expired, a second pod started, and some customers were charged twice. The fix combined three changes: **lock renewal**, **fencing tokens** on the `billing_runs` table, and — most importantly — **idempotency keys per customer per billing period** passed to the payment provider, so duplicates became impossible even if two runs overlapped.

---

## Interview Tip

- Show the **correct acquire/release** (`SET NX PX` + token + Lua) — many candidates use plain `DEL`.
- Explain **why TTL-based locks can be violated** (GC pauses, network delays, failover) and how **fencing tokens** fix correctness.
- Mention the **Redlock debate** and the **efficiency vs correctness** distinction.
- Suggest **alternatives**: DB constraints/advisory locks, etcd/ZooKeeper, idempotency — often better than a lock.
