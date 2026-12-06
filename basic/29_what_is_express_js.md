# Question 29: What is Express.js, and why is it used?

**Difficulty:** Basic

---

## Answer

**Express.js** is a minimal, unopinionated **web framework** for Node.js built on top of the `node:http` module. It is the most widely used Node.js web framework.

Express adds what the raw `http` module lacks:

| Feature | Raw `http` | Express |
| --- | --- | --- |
| **Routing** by method and path with parameters | Manual `if` + regex | `app.get('/users/:id', handler)` |
| **Middleware** pipeline | None | `app.use(fn)` |
| **Body parsing** | Read stream manually | `express.json()`, `express.urlencoded()` |
| **Response helpers** | `writeHead` + `end` | `res.json()`, `res.status()`, `res.redirect()`, `res.sendFile()` |
| **Query parsing** | Manual `URL` parsing | `req.query` |
| **Error handling** | Manual | Error-handling middleware `(err, req, res, next)` |
| **Static files** | Manual | `express.static('public')` |
| **Modular routes** | Manual | `express.Router()` |

**Unopinionated** means Express doesn't force a project structure, ORM, or validation library — you choose.

### Express 5

**Express 5** became the stable `latest` version in 2024. Key changes:

- **Rejected Promises in async handlers are automatically passed to the error handler** (no more wrappers needed).
- Updated path-matching syntax (e.g., wildcards must be named: `/*splat`).
- Removed deprecated methods (`res.send(status)`, `req.param()`, etc.).
- Requires Node.js 18+.

### Alternatives

- **Fastify** — faster, schema-based validation and serialization, built-in logging (pino).
- **NestJS** — opinionated, Angular-like architecture with dependency injection, TypeScript-first (uses Express or Fastify underneath).
- **Koa** — by the original Express team, smaller, async-first.
- **Hono** — lightweight, runs on many runtimes (Node, Bun, Deno, edge).

---

## How it works

```mermaid
flowchart LR
    A["HTTP request"] --> B["express.json()<br/>parse body"]
    B --> C["Logger middleware"]
    C --> D["Auth middleware"]
    D --> E{"Router: match<br/>method + path"}
    E -->|"GET /users/:id"| F["Route handler"]
    E -->|"no match"| G["404 handler"]
    F --> H["res.json()"]
    F -->|"throw / next(err)"| I["Error handler<br/>(err, req, res, next)"]
    G --> H
    I --> H
    H --> J["HTTP response"]
```

**How to read it:** an Express app is a **pipeline of middleware functions**. Each request flows through them in the order they were registered. A route handler sends the response. If no route matches, the 404 handler runs. If anything throws or calls `next(err)`, Express skips to the error handler.

---

## Code Example

```javascript
// app.js
import express from 'express';

const app = express();

// 1. Built-in middleware
app.use(express.json({ limit: '100kb' }));

// 2. Simple request logger
app.use((req, res, next) => {
  const start = performance.now();
  res.on('finish', () => {
    console.log(`${req.method} ${req.originalUrl} ${res.statusCode} ${(performance.now() - start).toFixed(1)}ms`);
  });
  next();
});

// 3. Modular router
const usersRouter = express.Router();
const users = [{ id: '1', name: 'Ava' }];

usersRouter.get('/', (req, res) => {
  const { search = '' } = req.query;
  res.json(users.filter((u) => u.name.toLowerCase().includes(String(search).toLowerCase())));
});

usersRouter.get('/:id', async (req, res) => {
  const user = users.find((u) => u.id === req.params.id);
  if (!user) return res.status(404).json({ error: 'User not found' });
  res.json(user);
});

app.use('/api/users', usersRouter);

// 4. 404 for unknown routes
app.use((req, res) => res.status(404).json({ error: 'Route not found' }));

// 5. Centralized error handler (4 parameters!)
app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.statusCode ?? 500).json({ error: err.expose ? err.message : 'Internal Server Error' });
});

export default app;

// index.js
// import app from './app.js';
// app.listen(process.env.PORT ?? 3000, () => console.log('Server started'));
```

## Code Explanation

- `express()` creates the application. Internally it's a function you could pass to `http.createServer(app)`; `app.listen()` does exactly that.
- `express.json({ limit: '100kb' })` reads the body stream, parses JSON, and sets `req.body`. Malformed JSON produces a `400` error passed to the error handler.
- The logger middleware listens to `res`'s `'finish'` event so it can log the **final** status code and duration, then calls `next()` to continue.
- `express.Router()` groups related routes; `app.use('/api/users', usersRouter)` mounts them under a prefix.
- `req.query` holds query-string values (always strings or arrays — validate them).
- The 404 middleware is registered **after** all routes, so it only runs when nothing matched.
- The error handler is recognized by its **four parameters**. `err.expose` (set by Express's HTTP errors for 4xx) decides whether the message is safe to show to the client.
- Exporting `app` separately from `listen()` lets tests (Supertest) use the app without opening a port.

---

## Real-World Example

A typical Express project structure:

```text
src/
  app.js            # create app, register middleware & routes
  index.js          # start server, graceful shutdown
  config.js         # validated env config
  routes/           # routers per resource
  controllers/      # HTTP layer: read req, call service, send res
  services/         # business logic
  repositories/     # database access
  middleware/       # auth, validation, error handler
```

---

## Interview Tip

- Describe Express as **"minimal routing + middleware on top of `node:http`."**
- Mention **Express 5's automatic async error handling** — interviewers notice up-to-date knowledge.
- Know why to **separate `app` from `listen`** (testability).
- Be ready to compare with **Fastify** and **NestJS**.
