# Question 31: What are the request and response objects in Express?

**Difficulty:** Basic

---

## Answer

Express gives every route handler and middleware two objects:

- **`req` (request)** — information about the incoming HTTP request. It extends Node's `http.IncomingMessage` (a readable stream).
- **`res` (response)** — methods to build and send the HTTP response. It extends Node's `http.ServerResponse` (a writable stream).

### Most-used `req` properties

| Property | Example request | Value |
| --- | --- | --- |
| `req.params` | `GET /users/42` on route `/users/:id` | `{ id: '42' }` |
| `req.query` | `GET /products?page=2&sort=price` | `{ page: '2', sort: 'price' }` |
| `req.body` | JSON body (requires `express.json()`) | Parsed object |
| `req.headers` / `req.get(name)` | `Authorization: Bearer abc` | `req.get('authorization')` |
| `req.method` | | `'GET'` |
| `req.path` / `req.originalUrl` | `/api/users?x=1` | `/users` (within router) / `/api/users?x=1` |
| `req.ip` | | Client IP (configure `trust proxy` behind load balancers) |
| `req.cookies` | Requires `cookie-parser` | `{ sessionId: '...' }` |

**All values from `params`, `query`, and `headers` are strings** (or arrays/objects for query). Always validate and convert them.

### Most-used `res` methods

| Method | Purpose |
| --- | --- |
| `res.status(code)` | Set status code (chainable) |
| `res.json(data)` | Send JSON with correct `Content-Type` |
| `res.send(data)` | Send string/Buffer/object |
| `res.set(header, value)` / `res.get` | Set/read response headers |
| `res.cookie(name, value, options)` / `res.clearCookie` | Set/clear cookies |
| `res.redirect([status,] url)` | Redirect |
| `res.sendFile(path)` / `res.download(path)` | Send files |
| `res.end()` | End without a body (e.g., `204`) |
| `res.locals` | Store data for the rest of this request (e.g., templates) |
| `res.headersSent` | `true` if the response has already started |

**You can only send one response per request.** Calling `res.json()` twice causes the error `Cannot set headers after they are sent to the client`.

---

## Code Example

```javascript
import express from 'express';

const app = express();
app.use(express.json());
app.set('trust proxy', 1); // behind one proxy/load balancer: req.ip uses X-Forwarded-For

const products = [
  { id: '1', name: 'Keyboard', price: 49, category: 'accessories' },
  { id: '2', name: 'Monitor', price: 199, category: 'displays' },
  { id: '3', name: 'Mouse', price: 25, category: 'accessories' },
];

// req.query: filtering + pagination
app.get('/api/products', (req, res) => {
  const page = Math.max(1, Number.parseInt(req.query.page ?? '1', 10) || 1);
  const limit = Math.min(50, Math.max(1, Number.parseInt(req.query.limit ?? '10', 10) || 10));
  const category = typeof req.query.category === 'string' ? req.query.category : undefined;

  const filtered = category ? products.filter((p) => p.category === category) : products;
  const data = filtered.slice((page - 1) * limit, page * limit);

  res.set('Cache-Control', 'public, max-age=60').json({ data, page, limit, total: filtered.length });
});

// req.params
app.get('/api/products/:id', (req, res) => {
  const product = products.find((p) => p.id === req.params.id);
  if (!product) {
    return res.status(404).json({ error: 'Product not found' }); // return prevents double send
  }
  res.json(product);
});

// req.body + req.get + req.ip
app.post('/api/feedback', (req, res) => {
  const { message, rating } = req.body ?? {};
  if (typeof message !== 'string' || !Number.isInteger(rating) || rating < 1 || rating > 5) {
    return res.status(400).json({ error: 'message (string) and rating (1-5) are required' });
  }

  const feedback = {
    id: crypto.randomUUID(),
    message: message.trim().slice(0, 1000),
    rating,
    userAgent: req.get('user-agent'),
    ip: req.ip,
  };

  res.status(201).json(feedback);
});

// Cookies and redirects
app.post('/logout', (req, res) => {
  res.clearCookie('session', { httpOnly: true, secure: true, sameSite: 'lax' });
  res.redirect(303, '/login');
});

app.listen(3000);
```

## Code Explanation

- **Query parsing:** `req.query.page` is a string like `'2'` (or even an array if `?page=1&page=2`). We parse it, fall back to defaults with `|| 1`, and clamp `limit` to a maximum of 50 so clients can't request a million rows.
- `typeof req.query.category === 'string'` guards against array/object values (a common source of bugs and injection risks).
- `res.set(...).json(...)` — methods are chainable because they return `res`.
- **`return res.status(404).json(...)`** — without `return`, the code would continue to `res.json(product)` and cause "headers already sent".
- `req.get('user-agent')` reads headers case-insensitively.
- `app.set('trust proxy', 1)` tells Express to trust the first proxy's `X-Forwarded-For` header so `req.ip` shows the real client IP instead of the load balancer's.
- `res.redirect(303, '/login')` — 303 tells the browser to follow up with a GET.

---

## Real-World Example

Common production bugs related to these objects:

- `req.body` is `undefined` → forgot `express.json()`, or the client didn't send `Content-Type: application/json`.
- `Cannot set headers after they are sent` → a missing `return`, or calling `next()` after sending a response.
- Rate limiter blocks everyone at once → `trust proxy` not configured, so all requests appear to come from the load balancer's IP.

---

## Interview Tip

- Know **params vs query vs body** and that they are **untrusted strings**.
- Know the **"headers already sent"** error and how to avoid it.
- Mention `res.locals`, `res.headersSent`, and `trust proxy` — details that show real experience.
