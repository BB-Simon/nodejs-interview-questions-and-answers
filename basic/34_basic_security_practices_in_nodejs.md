# Question 34: What basic security practices should every Node.js developer follow?

**Difficulty:** Basic

---

## Answer

Security is not only a senior topic. Junior developers are expected to know the basics, because most breaches come from simple mistakes.

### Essential practices

| # | Practice | Why |
| --- | --- | --- |
| 1 | **Validate and sanitize all input** (body, query, params, headers) | Prevents injection, crashes, and bad data |
| 2 | **Use parameterized queries / ORMs** | Prevents SQL and NoSQL injection |
| 3 | **Hash passwords** with bcrypt, argon2, or scrypt — never store plain text, never use MD5/SHA-1 | Protects users if the database leaks |
| 4 | **Keep secrets out of code** — use environment variables / secret managers | Prevents leaked API keys in Git |
| 5 | **Use HTTPS** everywhere | Prevents eavesdropping and tampering |
| 6 | **Set security headers** with `helmet` | Mitigates XSS, clickjacking, MIME sniffing |
| 7 | **Rate-limit** login and public endpoints | Slows brute-force and abuse |
| 8 | **Limit request body size** | Prevents memory exhaustion (DoS) |
| 9 | **Don't leak error details** (stack traces, SQL errors) | Attackers use them for reconnaissance |
| 10 | **Keep dependencies updated** and run `npm audit` | Most vulnerabilities come from known CVEs |
| 11 | **Configure CORS** with an explicit allowlist | Prevents unwanted browser access |
| 12 | **Use secure cookies** (`httpOnly`, `secure`, `sameSite`) | Protects sessions from theft and CSRF |
| 13 | **Apply least privilege** — non-root containers, limited DB users | Limits damage if compromised |
| 14 | **Avoid `eval`, `new Function`, and `child_process.exec` with user input** | Prevents code/command injection |
| 15 | **Check authorization on every request**, not just authentication | Prevents users reading others' data (IDOR) |

---

## Code Example

A secure Express setup combining several practices:

```javascript
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';
import rateLimit from 'express-rate-limit';
import bcrypt from 'bcrypt';
import { z } from 'zod';
import pg from 'pg';

const app = express();
const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

app.disable('x-powered-by');                     // don't advertise Express
app.use(helmet());                                // secure HTTP headers
app.use(cors({ origin: ['https://app.example.com'], credentials: true }));
app.use(express.json({ limit: '10kb' }));         // limit body size

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,                                      // 5 attempts per IP per 15 min
  standardHeaders: 'draft-7',
  legacyHeaders: false,
});

const registerSchema = z.object({
  email: z.string().email().max(254),
  password: z.string().min(12).max(128),
});

app.post('/api/register', async (req, res, next) => {
  const parsed = registerSchema.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({ error: 'Invalid input', details: parsed.error.flatten().fieldErrors });
  }

  const { email, password } = parsed.data;
  try {
    const passwordHash = await bcrypt.hash(password, 12);
    // Parameterized query: user input is never concatenated into SQL
    const { rows } = await pool.query(
      'INSERT INTO users (email, password_hash) VALUES ($1, $2) RETURNING id, email',
      [email.toLowerCase(), passwordHash],
    );
    res.status(201).json(rows[0]); // never return password_hash
  } catch (error) {
    if (error.code === '23505') return res.status(409).json({ error: 'Email already registered' });
    next(error);
  }
});

app.post('/api/login', loginLimiter, async (req, res, next) => {
  try {
    const { email, password } = req.body ?? {};
    if (typeof email !== 'string' || typeof password !== 'string') {
      return res.status(400).json({ error: 'Invalid input' });
    }
    const { rows } = await pool.query('SELECT id, password_hash FROM users WHERE email = $1', [email.toLowerCase()]);
    const user = rows[0];
    const valid = user ? await bcrypt.compare(password, user.password_hash) : false;

    // Same message for unknown email and wrong password (no user enumeration)
    if (!valid) return res.status(401).json({ error: 'Invalid email or password' });

    // ...issue session/JWT here
    res.json({ message: 'Logged in' });
  } catch (error) {
    next(error);
  }
});

app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'Internal Server Error' }); // no stack traces to clients
});

app.listen(3000);
```

**Dangerous vs safe patterns:**

```javascript
// ❌ SQL injection: email = "' OR '1'='1"
pool.query(`SELECT * FROM users WHERE email = '${req.body.email}'`);
// ✅ Parameterized
pool.query('SELECT * FROM users WHERE email = $1', [req.body.email]);

// ❌ Command injection: filename = "a.txt; rm -rf /"
exec(`convert ${req.query.filename} out.png`);
// ✅ execFile passes arguments without a shell
execFile('convert', [validatedFilename, 'out.png']);
```

## Code Explanation

- `helmet()` sets headers like `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, and `X-Frame-Options`.
- `cors({ origin: [...] })` only allows the known frontend origin. `origin: '*'` with credentials is unsafe (and browsers reject it).
- `express.json({ limit: '10kb' })` rejects large bodies with `413`.
- `rateLimit` restricts login attempts per IP to slow down password guessing.
- **Zod schema** validates types and lengths. The max password length avoids very long inputs that waste CPU when hashing.
- `bcrypt.hash(password, 12)` — the **cost factor** 12 makes each hash deliberately slow (~200–300 ms), making brute-forcing leaked hashes expensive. Bcrypt also adds a random **salt** automatically.
- `$1, $2` placeholders send values separately from the SQL text, so the database never interprets user input as SQL.
- `error.code === '23505'` is PostgreSQL's unique violation; we return 409 instead of leaking the DB message.
- **Same error message** for "user not found" and "wrong password" prevents attackers from discovering which emails are registered.
- `execFile` doesn't spawn a shell, so `;` or `&&` in input can't run extra commands.

---

## Real-World Example

Many real incidents come from basics:

- AWS keys committed to a public GitHub repo → crypto-mining bills within minutes.
- An API returning `user.password_hash` in a JSON response because the whole DB row was serialized.
- `GET /api/invoices/1001` returning **any** user's invoice because the code checked login but not ownership (**IDOR — Insecure Direct Object Reference**).

---

## Interview Tip

- Organize your answer: **input validation, injection prevention, authentication/password hashing, secrets, transport security (HTTPS/headers), rate limiting, dependencies, error handling**.
- Mention the **OWASP Top 10** as the reference list.
- Mention **authorization checks (ownership)**, not just authentication — this is the most common real-world API vulnerability.
