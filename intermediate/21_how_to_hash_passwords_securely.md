# Question 21: How do you securely hash and verify passwords in Node.js?

**Difficulty:** Intermediate

---

## Answer

Passwords must **never** be stored in plain text or with reversible encryption. They must be stored as the output of a **slow, salted, one-way password hashing function**.

### Why not SHA-256 or MD5?

General-purpose hashes like SHA-256 are designed to be **fast** — a GPU can compute **billions per second**. If your database leaks, attackers can try huge password dictionaries quickly. Password hashing functions are deliberately **slow** and often **memory-hard** to make brute-forcing expensive.

### Recommended algorithms

| Algorithm | Notes | Node.js |
| --- | --- | --- |
| **Argon2id** | Winner of the Password Hashing Competition; memory-hard; **OWASP's first recommendation** | `argon2` npm package |
| **scrypt** | Memory-hard; **built into Node.js** | `crypto.scrypt` |
| **bcrypt** | Battle-tested, widely used; input limited to **72 bytes** | `bcrypt` / `bcryptjs` |
| **PBKDF2** | Acceptable with high iterations (OWASP suggests 600,000 for SHA-256); FIPS-compliant | `crypto.pbkdf2` |

### Key concepts

- **Salt:** a random value unique per password, stored alongside the hash. Identical passwords produce different hashes, and precomputed "rainbow tables" become useless. Modern libraries generate salts automatically.
- **Work factor / cost:** tunable parameters (bcrypt cost, Argon2 memory/time) that control slowness. Aim for roughly **100–500 ms** per hash on your servers, and increase over time as hardware gets faster.
- **Pepper (optional):** a secret key stored outside the database (e.g., in a secret manager), combined with the password via HMAC. A DB-only leak isn't enough to crack hashes.
- **Constant-time comparison:** compare hashes with `crypto.timingSafeEqual` (libraries do this for you) to avoid timing attacks.
- **Rehash on login:** when you raise the cost or change algorithms, re-hash the password the next time the user logs in successfully.

### Node.js-specific concern: the thread pool

`bcrypt`, `argon2`, `crypto.scrypt`, and `crypto.pbkdf2` (async versions) run on the **libuv thread pool** (or native threads). **Never use the sync versions** in a server. Heavy login traffic can saturate the default 4 thread-pool threads, slowing down file I/O and DNS lookups too — consider `UV_THREADPOOL_SIZE` and rate limiting.

---

## Code Example

### Option A: Argon2id (recommended)

```javascript
import argon2 from 'argon2';

const ARGON2_OPTIONS = {
  type: argon2.argon2id,
  memoryCost: 19_456, // 19 MiB (OWASP minimum recommendation)
  timeCost: 2,
  parallelism: 1,
};

export async function hashPassword(password) {
  return argon2.hash(password, ARGON2_OPTIONS);
  // => "$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>" (params + salt are embedded)
}

export async function verifyPassword(storedHash, password) {
  const valid = await argon2.verify(storedHash, password);
  const needsRehash = valid && argon2.needsRehash(storedHash, ARGON2_OPTIONS);
  return { valid, needsRehash };
}
```

### Option B: built-in `crypto.scrypt` (no dependencies)

```javascript
import { scrypt, randomBytes, timingSafeEqual } from 'node:crypto';
import { promisify } from 'node:util';

const scryptAsync = promisify(scrypt);
const KEY_LENGTH = 64;
const PARAMS = { N: 2 ** 15, r: 8, p: 1, maxmem: 64 * 1024 * 1024 };

export async function hashPassword(password) {
  const salt = randomBytes(16);
  const derived = await scryptAsync(password.normalize('NFKC'), salt, KEY_LENGTH, PARAMS);
  return `scrypt$${PARAMS.N}$${PARAMS.r}$${PARAMS.p}$${salt.toString('base64')}$${derived.toString('base64')}`;
}

export async function verifyPassword(stored, password) {
  const [algorithm, N, r, p, saltB64, hashB64] = stored.split('$');
  if (algorithm !== 'scrypt') return false;

  const expected = Buffer.from(hashB64, 'base64');
  const derived = await scryptAsync(password.normalize('NFKC'), Buffer.from(saltB64, 'base64'), expected.length, {
    N: Number(N), r: Number(r), p: Number(p), maxmem: 64 * 1024 * 1024,
  });
  return timingSafeEqual(derived, expected);
}
```

### Using it in a login flow with rehashing

```javascript
app.post('/auth/login', loginRateLimiter, async (req, res) => {
  const { email, password } = req.body ?? {};
  if (typeof email !== 'string' || typeof password !== 'string' || password.length > 1024) {
    return res.status(400).json({ error: 'Invalid input' });
  }

  const user = await users.findByEmail(email.toLowerCase());
  // Verify against a dummy hash when the user doesn't exist -> similar response time
  const { valid, needsRehash } = await verifyPassword(user?.passwordHash ?? DUMMY_HASH, password);

  if (!user || !valid) return res.status(401).json({ error: 'Invalid email or password' });

  if (needsRehash) {
    await users.updatePasswordHash(user.id, await hashPassword(password)); // upgrade silently
  }

  res.json({ accessToken: signAccessToken(user) });
});
```

## Code Explanation

- **Argon2id** embeds the algorithm, parameters, and salt in the output string, so verification needs only the stored string. `needsRehash` tells you if the stored hash uses old parameters.
- **scrypt version:** generates a 16-byte random salt per password, derives a 64-byte key, and stores everything needed for verification in one string. `password.normalize('NFKC')` ensures Unicode passwords that look identical hash identically. `timingSafeEqual` compares in constant time. `maxmem` must be raised for higher `N` values.
- **Login flow:**
  - A **max password length** prevents attackers from sending megabyte-long passwords that waste CPU (a DoS vector).
  - Verifying against a **dummy hash** when the user doesn't exist keeps response times similar, so attackers can't detect valid emails by timing.
  - The same **401 message** for both cases avoids user enumeration.
  - **Rehash on login** upgrades old hashes transparently.
  - A **rate limiter** slows online brute-force attacks.

---

## Real-World Example

After the LinkedIn 2012 breach (unsalted SHA-1), most of the 117 million passwords were cracked. Companies using bcrypt/Argon2 with proper cost factors in later breaches saw a much smaller fraction cracked. Modern systems also check new passwords against known breached-password lists (e.g., the "Have I Been Pwned" k-anonymity API) and support **MFA** and **passkeys**.

---

## Interview Tip

- Say **"slow, salted, adaptive hashing: Argon2id, scrypt, or bcrypt — never SHA-256/MD5 alone."**
- Explain **salt vs pepper** and **cost factors**.
- Mention the **thread pool impact** in Node.js and **never using sync versions**.
- Mention **timing-safe comparison**, **user enumeration prevention**, and **rehash on login**.
