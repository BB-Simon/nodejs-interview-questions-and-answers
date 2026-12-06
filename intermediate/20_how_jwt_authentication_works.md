# Question 20: How does JWT authentication work? Explain access tokens and refresh tokens.

**Difficulty:** Intermediate

---

## Answer

A **JWT (JSON Web Token)** is a compact, URL-safe token format that carries **claims** (statements about a user) and is **digitally signed** so the server can verify it wasn't tampered with.

### Structure: `header.payload.signature`

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1LTQyIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzM1MDAwMDAwfQ.k7X...
```

1. **Header** (Base64URL JSON): algorithm and type — `{ "alg": "HS256", "typ": "JWT" }`.
2. **Payload** (Base64URL JSON): claims — `sub` (subject/user id), `exp` (expiry), `iat` (issued at), `iss` (issuer), `aud` (audience), plus custom claims like `role`.
3. **Signature**: `HMAC-SHA256(base64url(header) + "." + base64url(payload), secret)` — or an RSA/ECDSA signature with a private key.

**Important: the payload is only encoded, NOT encrypted.** Anyone can decode and read it. Never put passwords, secrets, or sensitive personal data in a JWT.

### Signing algorithms

- **HS256 (symmetric):** same secret signs and verifies. Simple, but every verifying service needs the secret.
- **RS256 / ES256 (asymmetric):** private key signs (auth service only), public key verifies (any service). Better for microservices; public keys can be published via a **JWKS** endpoint.

### Access tokens vs refresh tokens

| | Access token | Refresh token |
| --- | --- | --- |
| Purpose | Sent with every API request | Used **only** to get new access tokens |
| Lifetime | **Short** (5–15 minutes) | **Long** (days–weeks) |
| Format | Usually JWT (stateless verification) | Usually an opaque random string stored server-side (hashed) |
| Storage (browser) | Memory (JS variable) | **`httpOnly`, `secure`, `sameSite` cookie** |
| Revocation | Hard (valid until expiry) | Easy (delete it from the DB) |

### Why both?

JWTs are **stateless** — the server verifies them without a database lookup, which is fast and scalable. But a stateless token **can't be revoked** before it expires. The solution: keep access tokens short-lived, and use a revocable refresh token to get new ones. **Refresh token rotation** (issue a new refresh token on every use and invalidate the old one) also detects token theft: if an old token is reused, revoke the whole session.

---

## How it works

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Auth API
    participant DB as Database
    participant R as Resource API

    C->>A: POST /login { email, password }
    A->>DB: find user, verify password hash
    A->>DB: store hashed refresh token (session)
    A-->>C: access token (JWT, 15 min) + refresh token (httpOnly cookie)
    C->>R: GET /orders  Authorization: Bearer <access token>
    R->>R: verify signature + exp (no DB call)
    R-->>C: 200 orders
    Note over C: 15 minutes later, access token expired
    C->>R: GET /orders (expired token)
    R-->>C: 401 token expired
    C->>A: POST /refresh (cookie with refresh token)
    A->>DB: validate, revoke old, store new refresh token (rotation)
    A-->>C: new access token + new refresh token cookie
    C->>R: retry GET /orders with new token
    R-->>C: 200 orders
```

---

## Code Example

```javascript
// auth-service.js
import jwt from 'jsonwebtoken';
import { randomBytes, createHash } from 'node:crypto';
import bcrypt from 'bcrypt';

const ACCESS_TTL = '15m';
const REFRESH_TTL_MS = 7 * 24 * 60 * 60 * 1000;
const sha256 = (value) => createHash('sha256').update(value).digest('hex');

export function signAccessToken(user) {
  return jwt.sign({ role: user.role }, process.env.JWT_SECRET, {
    subject: user.id,
    expiresIn: ACCESS_TTL,
    issuer: 'auth.example.com',
    audience: 'api.example.com',
    algorithm: 'HS256',
  });
}

export function verifyAccessToken(token) {
  return jwt.verify(token, process.env.JWT_SECRET, {
    algorithms: ['HS256'], // never accept "none" or unexpected algorithms
    issuer: 'auth.example.com',
    audience: 'api.example.com',
  });
}

async function issueRefreshToken(db, userId, familyId = crypto.randomUUID()) {
  const token = randomBytes(32).toString('base64url'); // opaque, unguessable
  await db.refreshTokens.insert({
    tokenHash: sha256(token), // store only a hash, like a password
    userId,
    familyId,
    expiresAt: new Date(Date.now() + REFRESH_TTL_MS),
    revoked: false,
  });
  return token;
}

export async function login(db, email, password) {
  const user = await db.users.findByEmail(email.toLowerCase());
  const valid = user && (await bcrypt.compare(password, user.passwordHash));
  if (!valid) throw Object.assign(new Error('Invalid credentials'), { status: 401 });

  return { accessToken: signAccessToken(user), refreshToken: await issueRefreshToken(db, user.id) };
}

export async function refresh(db, presentedToken) {
  const stored = await db.refreshTokens.findByHash(sha256(presentedToken));
  if (!stored || stored.expiresAt < new Date()) {
    throw Object.assign(new Error('Invalid refresh token'), { status: 401 });
  }

  if (stored.revoked) {
    // Reuse of a rotated token = likely theft -> revoke the whole session family
    await db.refreshTokens.revokeFamily(stored.familyId);
    throw Object.assign(new Error('Refresh token reuse detected'), { status: 401 });
  }

  await db.refreshTokens.revoke(stored.id); // rotation: old token can't be used again
  const user = await db.users.findById(stored.userId);
  return {
    accessToken: signAccessToken(user),
    refreshToken: await issueRefreshToken(db, user.id, stored.familyId),
  };
}
```

```javascript
// routes.js
const refreshCookie = {
  httpOnly: true,                 // not readable by JavaScript (XSS can't steal it)
  secure: true,                   // HTTPS only
  sameSite: 'strict',             // not sent on cross-site requests (CSRF protection)
  path: '/auth/refresh',          // only sent to the refresh endpoint
  maxAge: 7 * 24 * 60 * 60 * 1000,
};

app.post('/auth/login', async (req, res) => {
  const { accessToken, refreshToken } = await login(db, req.body.email, req.body.password);
  res.cookie('refresh_token', refreshToken, refreshCookie).json({ accessToken });
});

app.post('/auth/refresh', async (req, res) => {
  const { accessToken, refreshToken } = await refresh(db, req.cookies.refresh_token ?? '');
  res.cookie('refresh_token', refreshToken, refreshCookie).json({ accessToken });
});

app.post('/auth/logout', async (req, res) => {
  if (req.cookies.refresh_token) await db.refreshTokens.revokeByHash(sha256(req.cookies.refresh_token));
  res.clearCookie('refresh_token', refreshCookie).status(204).end();
});
```

## Code Explanation

- **`signAccessToken`** puts only non-sensitive claims in the payload. `subject`, `issuer`, `audience`, and `expiresIn` become the standard `sub`, `iss`, `aud`, `exp` claims.
- **`verifyAccessToken`** checks the signature, expiry, issuer, and audience, and **pins the algorithm list**. Older JWT libraries had vulnerabilities where an attacker set `"alg": "none"` or switched RS256 to HS256 using the public key as the secret.
- **Refresh tokens** are random bytes (not JWTs) and only their **SHA-256 hash** is stored — a database leak doesn't expose usable tokens.
- **Rotation + reuse detection:** each refresh revokes the old token and issues a new one in the same "family". If a revoked token is presented again, someone else has a copy → revoke the entire family (log the user out everywhere).
- **Cookie flags** protect the refresh token from XSS (`httpOnly`), network sniffing (`secure`), and CSRF (`sameSite`, narrow `path`).
- `cookie-parser` middleware is assumed for `req.cookies`.

---

## Real-World Example

Many companies use an identity provider (Auth0, Okta, Keycloak, AWS Cognito) that issues **RS256** JWTs. Node.js APIs verify them using the provider's public keys from a **JWKS URL** (libraries: `jose`, `jwks-rsa`), so the APIs never need the signing key.

---

## Interview Tip

- Explain the **three parts** and that the payload is **readable by anyone**.
- Discuss **stateless vs revocation trade-off** and why **short-lived access + rotating refresh tokens** solves it.
- Mention **where to store tokens** (httpOnly cookie vs localStorage and the XSS risk).
- Mention **algorithm pinning** and **HS256 vs RS256** — signs of security awareness.
