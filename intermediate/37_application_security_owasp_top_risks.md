# Question 37: What are the most important application security risks for Node.js APIs, and how do you prevent them?

**Difficulty:** Intermediate

---

## Answer

The **OWASP Top 10** (web) and **OWASP API Security Top 10** list the most common and dangerous vulnerabilities. For Node.js APIs, the most relevant are:

| Risk | What goes wrong | Prevention in Node.js |
| --- | --- | --- |
| **Broken object-level authorization (IDOR)** | User accesses another user's resource by changing an ID | Check ownership on every request; scope queries by `userId` |
| **Broken authentication** | Weak passwords, no rate limits, token leakage, long-lived tokens | Argon2/bcrypt, rate limiting, MFA, short-lived JWTs, secure cookies |
| **Broken property-level authorization / mass assignment** | Client sets fields it shouldn't (`isAdmin`) or receives fields it shouldn't (`passwordHash`) | Schema validation with allowlists; explicit response DTOs |
| **Injection** (SQL, NoSQL, command, LDAP) | User input interpreted as code/query | Parameterized queries, ORM, type validation, `execFile` with args |
| **Cross-Site Scripting (XSS)** | Attacker's script runs in other users' browsers | Output encoding (template auto-escaping), Content Security Policy, sanitize HTML (DOMPurify) |
| **Cross-Site Request Forgery (CSRF)** | Victim's browser sends authenticated requests from a malicious site | `SameSite` cookies, CSRF tokens for cookie-based auth, check `Origin` |
| **Security misconfiguration** | Debug mode, verbose errors, permissive CORS, default credentials, missing headers | `helmet`, CORS allowlist, `NODE_ENV=production`, hide stack traces |
| **Vulnerable dependencies** | Known CVEs in npm packages; malicious packages | `npm audit`, Dependabot/Renovate, lockfiles, minimal deps |
| **Unrestricted resource consumption** | Large payloads, unbounded pagination, expensive queries, ReDoS | Body limits, pagination caps, timeouts, rate limits, safe regex |
| **SSRF** | Server fetches attacker-controlled URLs (internal network, cloud metadata) | URL allowlists, block private IPs (advanced topic) |
| **Sensitive data exposure** | Secrets in logs/URLs, unencrypted data | HTTPS, redaction, encryption at rest, no secrets in query strings |
| **Insufficient logging & monitoring** | Attacks go unnoticed | Security event logs (logins, permission denials), alerts |

---

## How it works

```mermaid
flowchart LR
    A["Request"] --> B["Edge: WAF, TLS,<br/>rate limit"]
    B --> C["helmet headers<br/>CORS allowlist<br/>body size limit"]
    C --> D["Authentication"]
    D --> E["Input validation<br/>(schema allowlist)"]
    E --> F["Authorization<br/>(role + ownership)"]
    F --> G["Business logic<br/>parameterized queries"]
    G --> H["Response DTO<br/>(only allowed fields)<br/>output encoding"]
    H --> I["Audit / security logs"]
```

**How to read it:** security is **defense in depth** — several independent layers, so one mistake doesn't lead to a breach.

---

## Code Example

### Security headers, CORS, limits

```javascript
import express from 'express';
import helmet from 'helmet';

const app = express();
app.disable('x-powered-by');
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'"],
        objectSrc: ["'none'"],
        frameAncestors: ["'none'"], // clickjacking protection
      },
    },
    strictTransportSecurity: { maxAge: 63072000, includeSubDomains: true, preload: true },
  }),
);
app.use(express.json({ limit: '50kb' }));
```

### IDOR prevention + response DTO

```javascript
// ❌ Any logged-in user can read any invoice, and the full DB row is returned
app.get('/invoices/:id', authenticate, async (req, res) => {
  res.json(await db.invoices.findById(req.params.id));
});

// ✅ Scope by owner and return only safe fields
const toInvoiceDto = (invoice) => ({
  id: invoice.id,
  number: invoice.number,
  totalCents: invoice.totalCents,
  status: invoice.status,
  issuedAt: invoice.issuedAt,
});

app.get('/invoices/:id', authenticate, async (req, res) => {
  const invoice = await db.invoices.findOne({ id: req.params.id, customerId: req.user.id });
  if (!invoice) return res.status(404).json({ error: 'Invoice not found' });
  res.json(toInvoiceDto(invoice));
});
```

### XSS: escaping output and sanitizing rich text

```javascript
import createDOMPurify from 'dompurify';
import { JSDOM } from 'jsdom';

const DOMPurify = createDOMPurify(new JSDOM('').window);

// User-submitted rich text (e.g. comments with formatting)
app.post('/comments', authenticate, async (req, res) => {
  const safeHtml = DOMPurify.sanitize(req.body.html, { ALLOWED_TAGS: ['b', 'i', 'a', 'p', 'ul', 'li'], ALLOWED_ATTR: ['href'] });
  const comment = await db.comments.create({ authorId: req.user.id, html: safeHtml });
  res.status(201).json(comment);
});

// Server-side templates: use auto-escaping syntax ({{ }} in Handlebars, <%= %> in EJS) — never raw output for user data
```

### CSRF for cookie-based sessions

```javascript
app.use(session({
  cookie: { httpOnly: true, secure: true, sameSite: 'lax' }, // blocks most cross-site POSTs
  // ...
}));

// Extra layer for state-changing requests: verify the Origin header
app.use((req, res, next) => {
  if (['POST', 'PUT', 'PATCH', 'DELETE'].includes(req.method)) {
    const origin = req.get('origin');
    if (origin && !ALLOWED_ORIGINS.has(origin)) return res.status(403).json({ error: 'Invalid origin' });
  }
  next();
});
```

### ReDoS-safe validation

```javascript
// ❌ Catastrophic backtracking on input like "aaaaaaaaaaaaaaaaaaaaaaaa!"
const badEmail = /^([a-zA-Z0-9]+)*@example\.com$/;

// ✅ Use a validated library (zod's .email()) and limit input length first
const emailSchema = z.string().max(254).email();
```

## Code Explanation

- **`helmet`** sets protective headers. **CSP** restricts which scripts can run — even if an attacker injects HTML, inline scripts are blocked. **HSTS** forces HTTPS. `frameAncestors 'none'` prevents clickjacking.
- **IDOR fix:** the query includes `customerId: req.user.id`, so another user's invoice simply isn't found. **404** avoids confirming existence.
- **DTO mapping** returns only intended fields; adding a sensitive column to the table later won't accidentally leak it.
- **DOMPurify** sanitizes HTML with a strict allowlist of tags/attributes. For plain text, simply escaping on output (templates/React) is enough.
- **CSRF:** `SameSite=Lax` cookies aren't sent with cross-site POST requests in modern browsers; checking `Origin` adds defense in depth. APIs using `Authorization: Bearer` headers (not cookies) aren't vulnerable to classic CSRF because browsers don't attach those automatically.
- **ReDoS:** nested quantifiers like `(x+)*` can take exponential time. Since regex runs on the main thread, one malicious request can freeze the whole server. Limit length and use vetted validators.

---

## Real-World Example

A fintech API passed a penetration test only after fixing: (1) IDOR on `/statements/:id`; (2) responses that included internal `riskScore` fields; (3) `Access-Control-Allow-Origin` reflecting any origin with credentials; (4) a user-search regex vulnerable to ReDoS. None required new infrastructure — just consistent authorization checks, DTOs, CORS allowlisting, and safer validation.

---

## Interview Tip

- Reference **OWASP Top 10 / API Security Top 10** and pick the most relevant risks.
- For each risk, give **one concrete Node.js prevention** (library or pattern).
- Emphasize **authorization (IDOR)** — it's the #1 API risk and the one candidates most often forget.
- Mention **defense in depth**: no single control is enough.
