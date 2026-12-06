# Question 28: What are the common HTTP methods and status codes used in REST APIs?

**Difficulty:** Basic

---

## Answer

### HTTP methods

| Method | Purpose | Safe? | Idempotent? | Has body? | Example |
| --- | --- | --- | --- | --- | --- |
| **GET** | Read a resource | Yes | Yes | No | `GET /users/42` |
| **POST** | Create a resource or trigger an action | No | **No** | Yes | `POST /users` |
| **PUT** | **Replace** a resource completely | No | Yes | Yes | `PUT /users/42` |
| **PATCH** | **Partially update** a resource | No | Not necessarily | Yes | `PATCH /users/42` |
| **DELETE** | Remove a resource | No | Yes | Usually no | `DELETE /users/42` |
| **HEAD** | Like GET but headers only | Yes | Yes | No | Check if a file exists / its size |
| **OPTIONS** | Ask what is allowed (used by CORS preflight) | Yes | Yes | No | Browser preflight |

- **Safe** — does not change server state.
- **Idempotent** — making the same request **once or many times has the same effect** on the server. `DELETE /users/42` twice → user is still deleted. `POST /orders` twice → **two orders** (not idempotent). This matters for **retries**: idempotent requests can be retried safely after a timeout.

### Status code classes

| Class | Meaning |
| --- | --- |
| **1xx** | Informational |
| **2xx** | Success |
| **3xx** | Redirection |
| **4xx** | **Client** error — the request is wrong |
| **5xx** | **Server** error — the server failed |

### Most important status codes

| Code | Name | When to use |
| --- | --- | --- |
| **200** | OK | Successful GET, PUT, PATCH |
| **201** | Created | Resource created (POST); include `Location` header |
| **202** | Accepted | Request accepted for async processing (e.g., queued job) |
| **204** | No Content | Success with no body (often DELETE) |
| **301 / 308** | Moved Permanently | Resource moved (308 keeps the method) |
| **304** | Not Modified | Cached version is still valid (ETag / If-None-Match) |
| **400** | Bad Request | Malformed request or validation failed |
| **401** | Unauthorized | **Not authenticated** — missing/invalid credentials |
| **403** | Forbidden | **Authenticated but not allowed** |
| **404** | Not Found | Resource doesn't exist |
| **405** | Method Not Allowed | e.g. DELETE on a read-only resource |
| **409** | Conflict | Duplicate email, version conflict |
| **413** | Payload Too Large | Body exceeds limit |
| **415** | Unsupported Media Type | Wrong `Content-Type` |
| **422** | Unprocessable Content | Well-formed but semantically invalid (some teams use this for validation errors) |
| **429** | Too Many Requests | Rate limit exceeded; include `Retry-After` |
| **500** | Internal Server Error | Unexpected bug |
| **502** | Bad Gateway | Upstream service returned an invalid response |
| **503** | Service Unavailable | Overloaded or in maintenance; include `Retry-After` |
| **504** | Gateway Timeout | Upstream service didn't respond in time |

---

## Code Example

An Express router that uses methods and status codes correctly:

```javascript
import express from 'express';

const router = express.Router();
const products = new Map();

// GET collection -> 200
router.get('/products', (req, res) => {
  res.status(200).json({ data: [...products.values()] });
});

// GET one -> 200 or 404
router.get('/products/:id', (req, res) => {
  const product = products.get(req.params.id);
  if (!product) return res.status(404).json({ error: 'Product not found' });
  res.json(product); // 200 is the default
});

// POST -> 201 + Location, 400 on invalid input, 409 on duplicate
router.post('/products', (req, res) => {
  const { sku, name, price } = req.body ?? {};
  if (!sku || !name || typeof price !== 'number' || price < 0) {
    return res.status(400).json({ error: 'sku, name and a non-negative price are required' });
  }
  if ([...products.values()].some((p) => p.sku === sku)) {
    return res.status(409).json({ error: `Product with sku ${sku} already exists` });
  }
  const product = { id: crypto.randomUUID(), sku, name, price };
  products.set(product.id, product);
  res.status(201).location(`/products/${product.id}`).json(product);
});

// PATCH -> partial update, 200
router.patch('/products/:id', (req, res) => {
  const product = products.get(req.params.id);
  if (!product) return res.status(404).json({ error: 'Product not found' });
  const { name, price } = req.body ?? {};
  if (name !== undefined) product.name = name;
  if (price !== undefined) product.price = price;
  res.json(product);
});

// DELETE -> 204 (idempotent: deleting a missing product is still 204 here)
router.delete('/products/:id', (req, res) => {
  products.delete(req.params.id);
  res.status(204).end();
});

const app = express();
app.use(express.json());
app.use(router);
app.listen(3000);
```

## Code Explanation

- `res.status(201).location(...)` tells the client where the new resource lives — a REST convention for creation.
- **400 vs 409:** 400 means the input itself is invalid; 409 means the input is valid but conflicts with the current state (duplicate SKU).
- `PATCH` only updates provided fields. A `PUT` would require the full object and replace it.
- `DELETE` returns `204` with no body. Some APIs return `404` when the item doesn't exist — both are acceptable if consistent; returning `204` keeps the operation idempotent from the client's perspective.
- `res.json()` defaults to status 200 and sets `Content-Type: application/json`.

---

## Real-World Example

A mobile app retries requests on network timeouts. `PUT /users/42/settings` is retried safely. But `POST /payments` retried after a timeout could **charge the customer twice** — which is why payment APIs (like Stripe) require an **`Idempotency-Key` header** on POST requests (covered in the advanced section).

---

## Interview Tip

- Know **401 vs 403** — the most commonly confused pair.
- Know **PUT vs PATCH** and **which methods are idempotent**.
- Know **4xx = client's fault, 5xx = server's fault**. Returning 500 for validation errors is a red flag.
- Never return `200` with `{ "error": "..." }` — status codes are how clients, proxies, and monitoring understand outcomes.
