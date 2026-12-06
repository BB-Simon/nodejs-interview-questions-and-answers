# Question 22: What is CORS, and how do you configure it correctly in a Node.js API?

**Difficulty:** Intermediate

---

## Answer

**CORS (Cross-Origin Resource Sharing)** is a **browser** security mechanism that controls whether JavaScript running on one **origin** can read responses from another origin.

An **origin** = **scheme + host + port**. `https://app.example.com` and `https://api.example.com` are **different origins**; so are `http://localhost:3000` and `http://localhost:5173`.

### The Same-Origin Policy

By default, browsers block frontend JavaScript from **reading** cross-origin responses. CORS is the way a server **opts in** to allow specific origins, using response headers.

### Key points people get wrong

- CORS is enforced **by browsers only**. `curl`, Postman, mobile apps, and other servers ignore it. **CORS is not an authentication or API protection mechanism.**
- The server **still receives and processes** simple cross-origin requests; the browser just hides the response from JavaScript. That's why CSRF protection is a separate concern.
- `Access-Control-Allow-Origin: *` **cannot** be combined with credentials (cookies/Authorization via `credentials: 'include'`).

### Simple vs preflighted requests

- **Simple requests** (GET/HEAD/POST with only "simple" headers and content types like `application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`) are sent directly.
- **Everything else** — `PUT`, `PATCH`, `DELETE`, `Content-Type: application/json`, custom headers like `Authorization` — triggers a **preflight**: the browser first sends an **`OPTIONS`** request asking for permission.

### Important headers

| Header | Purpose |
| --- | --- |
| `Access-Control-Allow-Origin` | Which origin may read the response (exact origin or `*`) |
| `Access-Control-Allow-Methods` | Allowed methods (preflight response) |
| `Access-Control-Allow-Headers` | Allowed request headers (preflight response) |
| `Access-Control-Allow-Credentials: true` | Allow cookies/credentials |
| `Access-Control-Expose-Headers` | Response headers JS may read (e.g., `X-Total-Count`) |
| `Access-Control-Max-Age` | How long the browser may cache the preflight result |
| `Vary: Origin` | Tells caches the response differs per origin (needed when echoing origins) |

---

## How it works

```mermaid
sequenceDiagram
    participant B as Browser (app.example.com)
    participant API as API (api.example.com)

    Note over B: fetch PATCH /orders/1 with JSON + Authorization
    B->>API: OPTIONS /orders/1<br/>Origin: https://app.example.com<br/>Access-Control-Request-Method: PATCH<br/>Access-Control-Request-Headers: authorization, content-type
    API-->>B: 204<br/>Access-Control-Allow-Origin: https://app.example.com<br/>Access-Control-Allow-Methods: GET,POST,PATCH,DELETE<br/>Access-Control-Allow-Headers: authorization, content-type<br/>Access-Control-Max-Age: 600
    Note over B: preflight OK, send real request
    B->>API: PATCH /orders/1 (Origin header included)
    API-->>B: 200 + Access-Control-Allow-Origin: https://app.example.com
    Note over B: JS can read the response
```

**How to read it:** the browser asks permission with `OPTIONS` before sending a non-simple request. If the server's answer doesn't match (wrong origin, method, or header), the browser blocks the real request and logs a CORS error in the console — your server-side code never sees the actual `PATCH`.

---

## Code Example

### Using the `cors` package with an allowlist

```javascript
import express from 'express';
import cors from 'cors';

const app = express();

const allowedOrigins = new Set(
  (process.env.CORS_ORIGINS ?? 'https://app.example.com,https://admin.example.com').split(','),
);
if (process.env.NODE_ENV !== 'production') allowedOrigins.add('http://localhost:5173');

const corsOptions = {
  origin(origin, callback) {
    // No Origin header: same-origin requests, curl, server-to-server -> allow (CORS doesn't apply)
    if (!origin) return callback(null, true);
    if (allowedOrigins.has(origin)) return callback(null, true);
    callback(null, false); // omit CORS headers -> browser blocks it
  },
  credentials: true,                                  // allow cookies
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization', 'X-Request-Id'],
  exposedHeaders: ['X-Total-Count', 'X-Request-Id'],
  maxAge: 600,                                        // cache preflight 10 min
};

app.use(cors(corsOptions)); // also answers OPTIONS preflights

app.get('/api/orders', (req, res) => {
  res.set('X-Total-Count', '42').json([]);
});

app.listen(3000);
```

### What the package does, written by hand

```javascript
function manualCors(req, res, next) {
  const origin = req.get('origin');
  if (origin && allowedOrigins.has(origin)) {
    res.set('Access-Control-Allow-Origin', origin);       // echo the specific origin
    res.set('Access-Control-Allow-Credentials', 'true');
    res.append('Vary', 'Origin');                         // caches must key on Origin
  }

  if (req.method === 'OPTIONS') {
    res.set('Access-Control-Allow-Methods', 'GET,POST,PUT,PATCH,DELETE');
    res.set('Access-Control-Allow-Headers', 'Content-Type,Authorization');
    res.set('Access-Control-Max-Age', '600');
    return res.status(204).end();
  }
  next();
}
```

### Frontend call that requires these settings

```javascript
await fetch('https://api.example.com/api/orders', {
  method: 'GET',
  credentials: 'include', // send cookies -> server must not use "*"
  headers: { Authorization: `Bearer ${accessToken}` },
});
```

## Code Explanation

- **Allowlist from environment variables** — production origins only; localhost added in development.
- **`origin` callback:** requests with no `Origin` header are not cross-origin browser requests, so CORS doesn't apply. Unknown origins get **no** CORS headers, and the browser blocks the response.
- **Never reflect any origin blindly** (`callback(null, true)` for everything) when `credentials: true` — that lets *any* website make authenticated requests on behalf of your logged-in users and read the responses.
- **`exposedHeaders`** — by default, JS can only read a few "safe" response headers; custom ones like `X-Total-Count` must be exposed.
- **`maxAge`** reduces the number of preflight requests (each costs a round trip).
- **`Vary: Origin`** prevents a CDN from caching a response with one origin's CORS header and serving it to another origin.

---

## Real-World Example

A team "fixed" CORS errors by setting `origin: true` (reflect any origin) with `credentials: true`. A security review flagged it: a malicious site could call `GET /api/me` with the victim's cookies and read their profile. They replaced it with an environment-based allowlist. Another common alternative: serve the frontend and API from the **same origin** (e.g., `/api` behind the same domain via a reverse proxy), which avoids CORS entirely.

---

## Interview Tip

- Define **origin** precisely and explain that **CORS is enforced by the browser**.
- Explain **preflight requests** and what triggers them.
- Mention the **`*` + credentials** restriction and the **danger of reflecting arbitrary origins**.
- Clarify that **CORS is not authentication** and doesn't stop `curl` or server-to-server calls.
