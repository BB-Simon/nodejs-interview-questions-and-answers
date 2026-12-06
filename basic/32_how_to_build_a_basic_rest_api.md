# Question 32: What is a REST API, and how do you build a basic one with Node.js and Express?

**Difficulty:** Basic

---

## Answer

**REST (Representational State Transfer)** is an architectural style for designing networked APIs. A **REST API** exposes **resources** (users, orders, products) at **URLs** and uses **HTTP methods** to act on them.

### Core REST principles

1. **Resources identified by URLs** — use **nouns**, not verbs: `/users/42`, not `/getUser?id=42`.
2. **HTTP methods express the action** — GET (read), POST (create), PUT/PATCH (update), DELETE (remove).
3. **Stateless** — each request contains everything needed (e.g., auth token). The server doesn't store client session state between requests. This makes horizontal scaling easy.
4. **Representations** — resources are sent as JSON (usually).
5. **Standard status codes** — 200, 201, 204, 400, 404, 500...
6. **Uniform, predictable structure** — consistent naming, errors, and pagination.

### Typical resource routes

| Method | URL | Action | Success status |
| --- | --- | --- | --- |
| GET | `/api/v1/books` | List books | 200 |
| GET | `/api/v1/books/:id` | Get one book | 200 |
| POST | `/api/v1/books` | Create a book | 201 |
| PATCH | `/api/v1/books/:id` | Update some fields | 200 |
| PUT | `/api/v1/books/:id` | Replace a book | 200 |
| DELETE | `/api/v1/books/:id` | Delete a book | 204 |
| GET | `/api/v1/authors/:id/books` | Nested: books by author | 200 |

---

## How it works

```mermaid
flowchart LR
    Client["Client<br/>(web / mobile)"] -->|"HTTP + JSON"| Router["Express Router<br/>/api/v1/books"]
    Router --> Controller["Controller<br/>reads req, validates,<br/>sends res"]
    Controller --> Service["Service<br/>business rules"]
    Service --> Repo["Repository<br/>data access"]
    Repo --> DB[("Database")]
```

**How to read it:** keeping layers separate makes the API easier to test and change. The **controller** handles HTTP details, the **service** contains business logic, and the **repository** talks to the database. For a small example, we'll keep everything in one file, but the same separation applies.

---

## Code Example

A complete in-memory Books API with validation and centralized errors:

```javascript
// books-api.js
import express from 'express';

class HttpError extends Error {
  constructor(statusCode, message) {
    super(message);
    this.statusCode = statusCode;
  }
}

// --- Repository (in-memory for the example) ---
const books = new Map();

// --- Validation ---
function validateBook(input, { partial = false } = {}) {
  const errors = [];
  const { title, author, year } = input ?? {};

  if (!partial || title !== undefined) {
    if (typeof title !== 'string' || title.trim().length < 1) errors.push('title must be a non-empty string');
  }
  if (!partial || author !== undefined) {
    if (typeof author !== 'string' || author.trim().length < 1) errors.push('author must be a non-empty string');
  }
  if (year !== undefined && (!Number.isInteger(year) || year < 0 || year > new Date().getFullYear())) {
    errors.push('year must be a valid integer year');
  }

  if (errors.length) throw new HttpError(400, errors.join('; '));
  return { title: title?.trim(), author: author?.trim(), year };
}

// --- Routes ---
const router = express.Router();

router.get('/', (req, res) => {
  const author = typeof req.query.author === 'string' ? req.query.author.toLowerCase() : null;
  const list = [...books.values()].filter((b) => !author || b.author.toLowerCase().includes(author));
  res.json({ data: list, total: list.length });
});

router.get('/:id', (req, res) => {
  const book = books.get(req.params.id);
  if (!book) throw new HttpError(404, 'Book not found');
  res.json(book);
});

router.post('/', (req, res) => {
  const data = validateBook(req.body);
  const book = { id: crypto.randomUUID(), ...data, createdAt: new Date().toISOString() };
  books.set(book.id, book);
  res.status(201).location(`${req.baseUrl}/${book.id}`).json(book);
});

router.patch('/:id', (req, res) => {
  const book = books.get(req.params.id);
  if (!book) throw new HttpError(404, 'Book not found');
  const changes = Object.fromEntries(
    Object.entries(validateBook(req.body, { partial: true })).filter(([, v]) => v !== undefined),
  );
  const updated = { ...book, ...changes, updatedAt: new Date().toISOString() };
  books.set(book.id, updated);
  res.json(updated);
});

router.delete('/:id', (req, res) => {
  if (!books.delete(req.params.id)) throw new HttpError(404, 'Book not found');
  res.status(204).end();
});

// --- App ---
const app = express();
app.use(express.json({ limit: '50kb' }));
app.use('/api/v1/books', router);

app.use((req, res) => res.status(404).json({ error: 'Route not found' }));

app.use((err, req, res, next) => {
  const status = err.statusCode ?? err.status ?? 500;
  if (status >= 500) console.error(err);
  res.status(status).json({ error: status >= 500 ? 'Internal Server Error' : err.message });
});

app.listen(3000, () => console.log('Books API on http://localhost:3000/api/v1/books'));
```

Try it:

```bash
curl -X POST localhost:3000/api/v1/books -H "Content-Type: application/json" \
  -d '{"title":"Clean Code","author":"Robert C. Martin","year":2008}'
curl localhost:3000/api/v1/books?author=martin
curl -X PATCH localhost:3000/api/v1/books/<id> -H "Content-Type: application/json" -d '{"year":2009}'
curl -X DELETE localhost:3000/api/v1/books/<id> -i
```

## Code Explanation

- **`HttpError`** carries a status code so any layer can signal "this is a 404" or "this is a 400" just by throwing.
- **`validateBook`** checks types and required fields. With `partial: true` (for PATCH), only provided fields are validated. In real projects you'd use a schema library like Zod or Joi.
- **Throwing inside handlers:** synchronous `throw` is caught by Express (4 and 5) and sent to the error handler. In Express 5, rejected Promises from `async` handlers are also caught.
- `req.baseUrl` is the mount path (`/api/v1/books`), used to build the `Location` header.
- The PATCH handler removes `undefined` fields so they don't overwrite existing values.
- `DELETE` returns `404` if nothing was deleted (a valid design choice) and `204` on success.
- **`/api/v1`** — versioning in the URL lets you introduce breaking changes in `/v2` without breaking existing clients.

---

## Real-World Example

In production you'd replace the `Map` with a database (PostgreSQL via `pg`/Prisma, or MongoDB), add authentication, rate limiting, request logging, pagination limits, and an OpenAPI (Swagger) specification so frontend and mobile teams can generate clients.

---

## Interview Tip

- Explain REST with **resources + methods + statelessness + status codes**.
- Use **plural nouns** and **no verbs** in URLs.
- Mention **validation, consistent error format, versioning, and pagination** — interviewers look for these "production habits" even in junior candidates.
