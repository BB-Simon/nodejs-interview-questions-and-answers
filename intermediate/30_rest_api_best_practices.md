# Question 30: What are the best practices for designing production-quality REST APIs?

**Difficulty:** Intermediate

---

## Answer

A good API is **predictable, consistent, secure, and easy to evolve**. Key practices:

### 1. Resource-oriented URLs

- Plural nouns: `/users`, `/orders/123`, `/users/42/orders`.
- No verbs: ❌ `/getUsers`, ❌ `/createOrder`. Use HTTP methods instead.
- For actions that aren't CRUD, use a sub-resource: `POST /orders/123/cancel`, `POST /payments/abc/refunds`.
- Keep nesting shallow (max 1–2 levels).
- Consistent case: `kebab-case` paths, `camelCase` (or `snake_case`) JSON fields — pick one and stick to it.

### 2. Correct HTTP methods and status codes

- `GET` safe, `PUT`/`DELETE` idempotent, `POST` not idempotent (use **Idempotency-Key** headers for critical POSTs).
- `201` + `Location` for creation, `204` for no content, `400/401/403/404/409/422/429` for client errors, `5xx` only for server faults.

### 3. Consistent error format

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Invalid input", "details": [...], "requestId": "..." } }
```

Consider the standard **RFC 9457 Problem Details** format (`application/problem+json`).

### 4. Versioning

- URL versioning: `/api/v1/...` (most common, explicit).
- Header versioning: `Accept: application/vnd.example.v2+json` or a custom header.
- Avoid breaking changes in a version: **adding** fields is safe; **removing/renaming** fields or changing types is breaking.
- Announce deprecations with the `Deprecation` and `Sunset` headers and documentation.

### 5. Pagination, filtering, sorting

Always paginate list endpoints, cap `limit`, and allowlist filter/sort fields.

### 6. Security

HTTPS, authentication, **object-level authorization**, input validation, rate limiting, CORS allowlist, security headers, no sensitive data in URLs (they end up in logs).

### 7. Performance

- **Compression** (gzip/brotli), usually at the reverse proxy.
- **HTTP caching**: `Cache-Control`, `ETag` + `If-None-Match` → `304 Not Modified`.
- **Field selection** (`?fields=id,name`) or tailored endpoints for heavy resources.
- Avoid N+1 query patterns behind endpoints.

### 8. Documentation and contracts

- **OpenAPI (Swagger)** specification, ideally generated from or validated against code.
- Examples for every endpoint, error codes listed.
- Contract tests to prevent accidental breaking changes.

### 9. Observability

Request IDs (`X-Request-Id`), structured logs, metrics (rate, errors, duration per route), health endpoints (`/health/live`, `/health/ready`).

### 10. Long-running operations

Don't hold an HTTP request open for minutes. Return **`202 Accepted`** with a status URL (`/jobs/123`), and notify via polling, webhooks, or WebSockets.

---

## How it works

```mermaid
flowchart LR
    C["Client"] --> GW["Reverse proxy / gateway<br/>TLS, compression, rate limits"]
    GW --> MW["Middleware<br/>request ID, logging, auth,<br/>validation"]
    MW --> CTRL["Controller<br/>HTTP mapping only"]
    CTRL --> SVC["Service<br/>business rules"]
    SVC --> REPO["Repository<br/>data access"]
    CTRL -->|"consistent JSON +<br/>status codes + headers"| C
    MW -->|"errors"| EH["Central error handler<br/>problem+json format"]
    EH --> C
```

---

## Code Example

An endpoint applying many practices together — versioning, validation, ETags, `Location`, problem details, idempotency, and async jobs:

```javascript
import express from 'express';
import { createHash } from 'node:crypto';
import { z } from 'zod';

const v1 = express.Router();

// GET with ETag -> clients and CDNs can revalidate cheaply
v1.get('/products/:id', async (req, res) => {
  const product = await productService.get(req.params.id);
  if (!product) return problem(res, 404, 'NOT_FOUND', 'Product not found');

  const etag = `"${createHash('sha1').update(JSON.stringify(product)).digest('base64url')}"`;
  res.set({ ETag: etag, 'Cache-Control': 'private, max-age=0, must-revalidate' });
  if (req.get('if-none-match') === etag) return res.status(304).end();

  res.json(product);
});

// POST with Idempotency-Key -> safe client retries
const createOrderSchema = z.object({
  items: z.array(z.object({ sku: z.string(), quantity: z.number().int().positive() })).min(1),
});

v1.post('/orders', async (req, res) => {
  const idempotencyKey = req.get('idempotency-key');
  if (!idempotencyKey) return problem(res, 400, 'IDEMPOTENCY_KEY_REQUIRED', 'Idempotency-Key header is required');

  const parsed = createOrderSchema.safeParse(req.body);
  if (!parsed.success) return problem(res, 422, 'VALIDATION_ERROR', 'Invalid order', parsed.error.issues);

  const { order, replayed } = await orderService.createOnce(req.user.id, idempotencyKey, parsed.data);
  res
    .status(replayed ? 200 : 201)
    .location(`/api/v1/orders/${order.id}`)
    .json(order);
});

// Long-running operation -> 202 + status URL
v1.post('/reports', async (req, res) => {
  const job = await reportQueue.add('sales-report', { userId: req.user.id, range: req.body.range });
  res.status(202).location(`/api/v1/jobs/${job.id}`).json({ jobId: job.id, status: 'queued' });
});

// Deprecated endpoint -> signal clients
v1.get('/legacy/customers', (req, res) => {
  res.set({ Deprecation: 'true', Sunset: 'Wed, 01 Jul 2026 00:00:00 GMT', Link: '</api/v1/users>; rel="successor-version"' });
  res.json(legacyService.list());
});

// RFC 9457 Problem Details helper
function problem(res, status, code, detail, errors) {
  return res
    .status(status)
    .type('application/problem+json')
    .json({ type: `https://api.example.com/problems/${code.toLowerCase()}`, title: code, status, detail, errors });
}

const app = express();
app.use(express.json({ limit: '100kb' }));
app.use('/api/v1', v1);
```

## Code Explanation

- **ETag:** a hash of the representation. If the client sends `If-None-Match` with the same value, the server returns `304` with no body, saving bandwidth. (Express can generate weak ETags automatically for `res.json`; this explicit version shows the mechanism.)
- **Idempotency-Key:** the service stores the key with the result; a retried request with the same key returns the **original** order instead of creating a duplicate (`200` for a replay vs `201` for the first creation).
- **`422`** for semantic validation errors (some teams use `400` — be consistent).
- **`202 Accepted`** for work done in the background; the `Location` header points to a job-status endpoint.
- **Deprecation/Sunset headers** let clients detect deprecated endpoints programmatically.
- **Problem Details** gives a standard, machine-readable error structure.

---

## Real-World Example

Stripe's API is often cited as a model: consistent resource naming, versioning by date (pinned per account), idempotency keys on all POSTs, cursor pagination, expandable fields (`?expand[]=customer`), detailed error codes, and excellent documentation. Copying these practices makes internal APIs much easier for other teams to consume.

---

## Interview Tip

- Organize your answer into **naming, methods/status codes, errors, versioning, pagination, security, performance, documentation, observability**.
- Mention **idempotency keys**, **ETags**, and **202 for async work** — they show depth beyond CRUD.
- Emphasize **backward compatibility**: additive changes are safe, removals/renames are breaking.
