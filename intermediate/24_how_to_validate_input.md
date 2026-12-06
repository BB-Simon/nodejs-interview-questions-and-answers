# Question 24: How do you validate and sanitize input in a Node.js API?

**Difficulty:** Intermediate

---

## Answer

**Every value from outside your process is untrusted:** request body, query parameters, path parameters, headers, cookies, uploaded files, webhook payloads, even responses from third-party APIs and messages from queues.

### Validation vs sanitization

- **Validation** — check that data matches expectations (type, format, length, range, allowed values) and **reject** it if not (`400 Bad Request`).
- **Sanitization / normalization** — transform data into a safe, canonical form: trim whitespace, lowercase emails, strip unknown fields, coerce `"10"` to `10`, escape HTML when rendering.

### Principles

1. **Validate at the boundary** — in middleware or the controller, before business logic.
2. **Use a schema library** — **Zod**, **Joi**, **Yup**, **AJV** (JSON Schema, very fast; used by Fastify), **class-validator** (NestJS). Hand-written `if` checks get inconsistent.
3. **Allowlist, don't blocklist** — define what **is** allowed; strip or reject unknown fields. This prevents **mass assignment** (e.g., a user sending `"role": "admin"`).
4. **Limit sizes** — string lengths, array sizes, body size, numeric ranges, pagination limits.
5. **Validate types strictly** — `req.query.id` could be an array or object (`?id[$ne]=1`), enabling **NoSQL injection**.
6. **Return clear, structured errors** — field-level messages help clients.
7. **Validation is not a replacement for** parameterized queries, output encoding, or authorization — it's one layer of defense.

---

## How it works

```mermaid
flowchart LR
    A["Raw request<br/>body / query / params"] --> B["validate(schema) middleware"]
    B --> C{"schema.safeParse()"}
    C -->|"fails"| D["400 with field errors"]
    C -->|"succeeds"| E["req.validated = parsed data<br/>typed, coerced, unknown keys stripped"]
    E --> F["Controller uses ONLY<br/>req.validated"]
```

**How to read it:** raw input never reaches business logic. The middleware parses it against a schema, producing clean data (with defaults and type coercion) or a 400 error.

---

## Code Example

```javascript
// validation.js
import { z } from 'zod';

export function validate(schemas) {
  return (req, res, next) => {
    const errors = [];
    const validated = {};

    for (const part of ['params', 'query', 'body']) {
      if (!schemas[part]) continue;
      const result = schemas[part].safeParse(req[part] ?? {});
      if (result.success) {
        validated[part] = result.data;
      } else {
        for (const issue of result.error.issues) {
          errors.push({ location: part, field: issue.path.join('.'), message: issue.message });
        }
      }
    }

    if (errors.length) {
      return res.status(400).json({ error: { code: 'VALIDATION_ERROR', details: errors } });
    }
    req.validated = validated;
    next();
  };
}
```

```javascript
// orders.routes.js
import express from 'express';
import { z } from 'zod';
import { validate } from './validation.js';

const router = express.Router();

const createOrderBody = z
  .object({
    customerEmail: z.string().trim().toLowerCase().email().max(254),
    items: z
      .array(
        z.object({
          sku: z.string().regex(/^[A-Z0-9-]{3,32}$/, 'Invalid SKU format'),
          quantity: z.number().int().min(1).max(100),
        }),
      )
      .min(1)
      .max(50),
    couponCode: z.string().trim().max(20).optional(),
    deliveryDate: z.coerce.date().refine((d) => d > new Date(), 'Delivery date must be in the future'),
  })
  .strict(); // unknown keys like "status" or "totalPrice" -> error (prevents mass assignment)

const listOrdersQuery = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  status: z.enum(['pending', 'paid', 'shipped', 'cancelled']).optional(),
  sort: z.enum(['createdAt', '-createdAt', 'total', '-total']).default('-createdAt'),
});

const orderIdParams = z.object({ id: z.string().uuid() });

router.post('/orders', validate({ body: createOrderBody }), async (req, res) => {
  const order = await orderService.create(req.user.id, req.validated.body);
  res.status(201).json(order);
});

router.get('/orders', validate({ query: listOrdersQuery }), async (req, res) => {
  const { page, limit, status, sort } = req.validated.query; // typed numbers, safe enums
  res.json(await orderService.list(req.user.id, { page, limit, status, sort }));
});

router.get('/orders/:id', validate({ params: orderIdParams }), async (req, res) => {
  res.json(await orderService.get(req.user.id, req.validated.params.id));
});

export default router;
```

Example error response:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "details": [
      { "location": "body", "field": "items.0.quantity", "message": "Number must be less than or equal to 100" },
      { "location": "body", "field": "", "message": "Unrecognized key(s) in object: 'status'" }
    ]
  }
}
```

### NoSQL injection example

```javascript
// Request: GET /users?email[$ne]=x  -> Express query parser gives { email: { $ne: 'x' } }
// ❌ Returns the first user regardless of email
await User.findOne({ email: req.query.email });

// ✅ Schema guarantees a string
const { email } = z.object({ email: z.string().email() }).parse(req.query);
await User.findOne({ email });
```

## Code Explanation

- **`validate` middleware** validates `params`, `query`, and `body` with separate schemas and collects all errors at once (better UX than one error at a time). Clean data goes to `req.validated`, so controllers never touch raw input.
- **`.trim().toLowerCase()`** normalizes the email before storage and comparison.
- **SKU regex** is an allowlist of characters — simple patterns without nested quantifiers avoid ReDoS.
- **Limits on arrays and numbers** (`max(50)` items, `max(100)` quantity) protect against abuse and absurd values.
- **`z.coerce.number()`** converts query strings (`"2"`) into numbers; `.default()` fills missing values.
- **`z.enum` for `sort`** prevents users from sorting by arbitrary (possibly unindexed or sensitive) columns or injecting into `ORDER BY`.
- **`.strict()`** rejects unknown fields. Alternatively, Zod's default behavior **strips** unknown keys, which also prevents mass assignment.
- **NoSQL injection:** Express's query parser can produce objects from `?email[$ne]=x`. A schema requiring a string blocks the `$ne` operator. (Express 5 uses the simpler `node:querystring`-style "simple" parser by default, which reduces this risk, but validation is still necessary for JSON bodies.)

---

## Real-World Example

A user-profile endpoint did `User.update(req.user.id, req.body)`. An attacker sent `{"name":"x","isAdmin":true}` and became an administrator — a **mass assignment** vulnerability. A strict schema allowing only `name`, `bio`, and `avatarUrl` fixed it. Many teams also generate their **OpenAPI** documentation from the same Zod schemas (`zod-to-openapi`), keeping docs and validation in sync.

---

## Interview Tip

- Say **"validate at the boundary with a schema; allowlist fields; limit sizes; use parsed data only."**
- Mention **mass assignment** and **NoSQL injection via query objects** — practical, real-world risks.
- Clarify that validation **complements** parameterized queries, output encoding, and authorization.
