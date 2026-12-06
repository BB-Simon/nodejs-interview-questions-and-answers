# Question 28: Explain SQL injection, XSS, CSRF, and SSRF in depth. How do attacks work, and how do you prevent them in Node.js?

**Difficulty:** Advanced

---

## Answer

These four vulnerabilities share a root cause: **untrusted input crossing a trust boundary and being interpreted** — as SQL, as HTML/JavaScript, as an authenticated user action, or as a server-side network request.

### 1. SQL Injection (SQLi)

**What:** user input is concatenated into a SQL string, changing the query's structure.

```sql
-- input: ' OR '1'='1' --
SELECT * FROM users WHERE email = '' OR '1'='1' --' AND password = '...'
```

**Impact:** data theft, authentication bypass, data modification, sometimes remote code execution.

**Prevention:**
- **Parameterized queries / prepared statements** everywhere (`$1`, `?`). The SQL structure and data travel separately.
- **Identifiers** (table/column names, `ORDER BY` direction) can't be parameterized → map from an **allowlist**.
- ORMs/query builders are safe **unless** you use raw query APIs with interpolation (`$queryRawUnsafe`, `knex.raw` with string templates, Sequelize `literal`).
- **Least-privilege DB users** (the app user can't `DROP` tables or read other schemas).
- **NoSQL injection:** validate types (MongoDB operator injection like `{ "$ne": null }`), use `sanitizeFilter` (Mongoose) or schema validation.

### 2. Cross-Site Scripting (XSS)

**What:** attacker-controlled data is rendered into a page as executable script.

- **Stored XSS:** malicious content saved (comments, profile names) and served to other users.
- **Reflected XSS:** input from the URL echoed in the response.
- **DOM-based XSS:** frontend JS writes untrusted data into the DOM (`innerHTML`).

**Impact:** session hijacking (if tokens are readable by JS), actions as the victim, keylogging, phishing within your domain.

**Prevention:**
- **Context-aware output encoding:** template engines' auto-escaping (EJS `<%= %>`, Handlebars `{{ }}`, React JSX). Never use raw/unescaped output for user data.
- **Sanitize rich HTML** with DOMPurify (allowlist tags/attributes) when you must accept HTML.
- **Content Security Policy (CSP)** with nonces/hashes: blocks inline and third-party scripts even if injection happens.
- **`HttpOnly` cookies** so scripts can't read session tokens.
- Serve user uploads from a **separate domain** with `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff`.
- APIs returning JSON: correct `Content-Type: application/json` (never `text/html`).

### 3. Cross-Site Request Forgery (CSRF)

**What:** a malicious site makes the victim's browser send a request to your site; the browser **automatically attaches cookies**, so the request is authenticated.

```html
<!-- on evil.example -->
<form action="https://bank.example/transfer" method="POST">
  <input name="to" value="attacker"><input name="amount" value="5000">
</form>
<script>document.forms[0].submit()</script>
```

**Applies when:** authentication uses **cookies** (or HTTP auth). APIs using `Authorization: Bearer` headers set by JavaScript are not vulnerable to classic CSRF (browsers don't add those automatically).

**Prevention:**
- **`SameSite=Lax` or `Strict` cookies** (Lax is the browser default for cookies without `SameSite` in Chromium) — blocks cross-site POSTs carrying cookies.
- **CSRF tokens** (synchronizer token or double-submit cookie with signed tokens) for state-changing requests.
- **Verify `Origin`/`Referer`** headers (or `Sec-Fetch-Site`) on state-changing requests.
- Never change state on **GET**.
- Strict **CORS** (don't reflect arbitrary origins with credentials).

### 4. Server-Side Request Forgery (SSRF)

**What:** the server fetches a URL controlled by the attacker — e.g., "import image from URL", webhooks, PDF renderers, link previews. The attacker points it at **internal** resources:

- `http://169.254.169.254/latest/meta-data/iam/security-credentials/` (cloud metadata → **cloud credentials**)
- `http://localhost:6379` (Redis), internal admin panels, Kubernetes API.

**Bypass tricks:** decimal/hex/octal IPs (`http://2130706433`), IPv6 (`[::1]`, `[::ffff:127.0.0.1]`), DNS names resolving to private IPs, **DNS rebinding** (resolves public first, private later), **redirects** to internal URLs, URL parser differentials.

**Prevention:**
- **Allowlist** destination domains when possible.
- Allow only `http`/`https`; block other schemes (`file:`, `gopher:`).
- **Resolve DNS and block private, loopback, link-local, and metadata IP ranges — and connect to the validated IP** (pin it) to defeat DNS rebinding.
- **Disable or re-validate redirects**.
- Run fetchers in an **isolated network** (egress proxy, no access to internal subnets); enforce **IMDSv2** on AWS (requires a token header).
- Limit response size and timeouts.

---

## How it works

```mermaid
flowchart LR
    subgraph SQLi
        A1["Input: ' OR 1=1 --"] --> A2["String concatenation"] --> A3["Query structure changed"]
        A1 --> A4["Parameterized $1"] --> A5["Treated as data only"]
    end
    subgraph XSS
        B1["Stored comment with script tag"] --> B2["Rendered unescaped"] --> B3["Runs in victim browser"]
        B1 --> B4["Escaped output + CSP"] --> B5["Displayed as text, inline script blocked"]
    end
    subgraph CSRF
        C1["evil.example auto-submits form"] --> C2["Browser attaches cookies"] --> C3["Authenticated action"]
        C2 --> C4["SameSite cookie / CSRF token / Origin check"] --> C5["Rejected"]
    end
    subgraph SSRF
        D1["URL: http://169.254.169.254/..."] --> D2["Server fetches it"] --> D3["Cloud credentials leaked"]
        D1 --> D4["DNS resolve + block private IPs + pin IP + no redirects"] --> D5["Blocked"]
    end
```

---

## Code Example

### SQLi: parameters + identifier allowlist

```javascript
const SORT_COLUMNS = { name: 'name', created: 'created_at', price: 'price_cents' };

export async function searchProducts(pool, { term, sort = 'created', direction = 'desc' }) {
  const column = SORT_COLUMNS[sort];
  if (!column) throw Object.assign(new Error('Invalid sort'), { status: 400 });
  const dir = direction === 'asc' ? 'ASC' : 'DESC'; // allowlisted keyword

  const { rows } = await pool.query(
    `SELECT id, name, price_cents FROM products
      WHERE name ILIKE '%' || $1 || '%'
      ORDER BY ${column} ${dir}
      LIMIT 50`,
    [term],
  );
  return rows;
}
```

### XSS: CSP with nonces + escaped templates

```javascript
import helmet from 'helmet';
import { randomBytes } from 'node:crypto';

app.use((req, res, next) => {
  res.locals.cspNonce = randomBytes(16).toString('base64');
  next();
});

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", (req, res) => `'nonce-${res.locals.cspNonce}'`],
      objectSrc: ["'none'"],
      baseUri: ["'none'"],
      frameAncestors: ["'none'"],
    },
  },
}));

// EJS: <%= comment.text %> escapes HTML; <script nonce="<%= cspNonce %>"> is the only inline script allowed
app.get('/posts/:id', async (req, res) => {
  const post = await posts.get(req.params.id);
  res.render('post', { post, cspNonce: res.locals.cspNonce });
});
```

### CSRF: SameSite cookies + Origin verification + token for cookie sessions

```javascript
import { createHmac, randomBytes, timingSafeEqual } from 'node:crypto';

app.use(session({ cookie: { httpOnly: true, secure: true, sameSite: 'lax' }, /* store, secret... */ }));

const TRUSTED_ORIGINS = new Set(['https://app.example.com']);

function csrfProtection(req, res, next) {
  if (['GET', 'HEAD', 'OPTIONS'].includes(req.method)) return next();

  // 1. Origin check (modern browsers send Origin on cross-site POSTs)
  const origin = req.get('origin');
  if (origin && !TRUSTED_ORIGINS.has(origin)) return res.status(403).json({ error: 'Bad origin' });

  // 2. Synchronizer token bound to the session (HMAC so it can't be forged)
  const expected = createHmac('sha256', process.env.CSRF_SECRET).update(req.session.id).digest();
  const provided = Buffer.from(String(req.get('x-csrf-token') ?? ''), 'base64url');
  if (provided.length !== expected.length || !timingSafeEqual(provided, expected)) {
    return res.status(403).json({ error: 'Invalid CSRF token' });
  }
  next();
}

app.get('/csrf-token', (req, res) => {
  res.json({ token: createHmac('sha256', process.env.CSRF_SECRET).update(req.session.id).digest('base64url') });
});
app.use(csrfProtection);
```

### SSRF: validate, resolve, block private ranges, pin the IP, no redirects

```javascript
// safe-fetch.js
import { lookup } from 'node:dns/promises';
import net from 'node:net';
import { Agent, request } from 'undici';

const blockList = new net.BlockList();
for (const [cidr, family] of [
  ['0.0.0.0/8', 'ipv4'], ['10.0.0.0/8', 'ipv4'], ['100.64.0.0/10', 'ipv4'], ['127.0.0.0/8', 'ipv4'],
  ['169.254.0.0/16', 'ipv4'], ['172.16.0.0/12', 'ipv4'], ['192.168.0.0/16', 'ipv4'], ['224.0.0.0/4', 'ipv4'],
  ['::1/128', 'ipv6'], ['fc00::/7', 'ipv6'], ['fe80::/10', 'ipv6'],
  // Do NOT add '::ffff:0:0/96': BlockList maps IPv4 into that range, so it would block EVERY IPv4 address.
  // IPv4-mapped IPv6 addresses (e.g. ::ffff:127.0.0.1) are already checked against the IPv4 rules above.
]) {
  const [address, prefix] = cidr.split('/');
  blockList.addSubnet(address, Number(prefix), family);
}

export async function safeFetch(rawUrl, { maxBytes = 5 * 1024 * 1024, timeoutMs = 5_000 } = {}) {
  const url = new URL(rawUrl);
  if (!['http:', 'https:'].includes(url.protocol)) throw new Error('Only http(s) URLs are allowed');
  if (url.username || url.password) throw new Error('Credentials in URLs are not allowed');

  // Resolve ALL addresses and reject if any is internal
  const addresses = await lookup(url.hostname, { all: true, verbatim: true });
  if (addresses.length === 0) throw new Error('Host did not resolve');
  for (const { address, family } of addresses) {
    if (blockList.check(address, family === 6 ? 'ipv6' : 'ipv4')) throw new Error('Destination not allowed');
  }

  // Pin the connection to the validated IP -> defeats DNS rebinding between check and connect
  const pinned = addresses[0];
  const dispatcher = new Agent({
    connect: {
      // Node may call lookup with { all: true } (happy eyeballs), which expects an array of addresses
      lookup: (hostname, options, callback) =>
        options?.all
          ? callback(null, [{ address: pinned.address, family: pinned.family }])
          : callback(null, pinned.address, pinned.family),
    },
  });

  // undici.request does NOT follow redirects unless you add a redirect interceptor -> keep it that way
  const { statusCode, headers, body } = await request(url, {
    dispatcher,
    headersTimeout: timeoutMs,
    bodyTimeout: timeoutMs,
  });
  if (statusCode >= 300 && statusCode < 400) {
    await body.dump();
    throw new Error('Redirects are not allowed');
  }

  let size = 0;
  const chunks = [];
  for await (const chunk of body) {
    size += chunk.length;
    if (size > maxBytes) {
      body.destroy();
      throw new Error('Response too large');
    }
    chunks.push(chunk);
  }
  return { statusCode, headers, body: Buffer.concat(chunks) };
}
```

## Code Explanation

- **SQLi:** the search term is a **bound parameter** (`$1`), so it can never alter the query. The sort column and direction are inserted as SQL text only after mapping through an **allowlist** — the user can't inject `ORDER BY (SELECT password ...)`.
- **XSS:** each response gets a random **nonce**; CSP only allows scripts from our origin or with that nonce. Even if an attacker stores `<script>` in a comment, auto-escaping renders it as text, and CSP blocks it if escaping were ever missed. `baseUri 'none'` and `objectSrc 'none'` close other injection vectors.
- **CSRF:** `SameSite=Lax` blocks most cross-site cookie-bearing POSTs; the **Origin check** rejects requests from untrusted sites; the **HMAC token** bound to the session must be sent in a custom header (which cross-site forms can't set). `timingSafeEqual` avoids timing leaks.
- **SSRF:**
  - Allows only `http`/`https` and rejects embedded credentials.
  - Resolves **all** IPs for the hostname and checks them against a **BlockList** of private, loopback, link-local (including `169.254.169.254`), CGNAT, and multicast ranges. Node's `BlockList` also checks IPv4-mapped IPv6 addresses such as `::ffff:127.0.0.1` against the IPv4 rules, so that bypass is covered too.
  - **Pins** the connection to the validated IP via a custom `lookup`, so DNS rebinding can't swap in an internal IP after validation (TLS still uses the original hostname for SNI/certificate checks).
  - **Disables redirects**, adds timeouts and a **response size limit**.
  - Best combined with **network-level egress controls** (the fetcher runs where it physically can't reach internal services).

---

## Real-World Example

The **Capital One breach (2019)** involved SSRF: a misconfigured WAF could be made to request the AWS metadata endpoint, returning temporary IAM credentials that were used to read S3 buckets with data of ~100 million customers. AWS later promoted **IMDSv2** (session tokens required, blocking simple SSRF requests). Many "fetch URL" features in Node.js apps (link previews, webhooks, avatar-from-URL) have the same risk.

---

## Interview Tip

- For each vulnerability, explain **mechanism → impact → prevention**, with **defense in depth**.
- Mention **identifier allowlisting** for SQL, **CSP + encoding** for XSS, **SameSite + tokens + Origin** for CSRF, and **DNS resolution + IP blocking + pinning + no redirects + network isolation** for SSRF.
- Knowing **DNS rebinding** and **cloud metadata** risks signals senior-level security awareness.
