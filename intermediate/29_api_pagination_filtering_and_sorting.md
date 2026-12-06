# Question 29: How do you implement pagination, filtering, and sorting in a REST API?

**Difficulty:** Intermediate

---

## Answer

Returning **all** records from a list endpoint doesn't scale: responses become huge, the database works hard, and clients get slow. List endpoints need **pagination**, plus safe **filtering** and **sorting**.

### Pagination strategies

| Strategy | Request | How it queries | Pros | Cons |
| --- | --- | --- | --- | --- |
| **Offset / limit** | `?page=3&limit=20` | `LIMIT 20 OFFSET 40` | Simple; jump to any page; easy total count | **Slow on deep pages** (DB still scans skipped rows); **inconsistent** when rows are inserted/deleted between requests (duplicates/missing items) |
| **Cursor / keyset** | `?limit=20&cursor=eyJ...` | `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 20` | **Fast at any depth** (uses index); **stable** under inserts | Can't jump to page N; cursor tied to the sort order |

**Rule of thumb:** offset pagination for small admin tables with page numbers; **cursor pagination** for feeds, infinite scroll, large tables, and public APIs.

### Filtering

- Use explicit, documented query parameters: `?status=paid&minTotal=100&createdFrom=2026-01-01`.
- **Allowlist** filterable fields and validate types.
- Never pass raw query objects to the database (NoSQL injection) or concatenate into SQL (SQL injection).

### Sorting

- `?sort=-createdAt` (minus = descending) or `?sort=createdAt&order=desc`.
- **Allowlist** sortable columns and map them to real column names — never interpolate user input into `ORDER BY`.
- Always add a **unique tie-breaker** (e.g., `id`) so ordering is deterministic.
- Make sure common filter + sort combinations are **indexed**.

### Response format

Include metadata so clients can navigate:

```json
{
  "data": [ ... ],
  "pagination": { "limit": 20, "nextCursor": "eyJjcmVhdGVkQXQiOi...", "hasMore": true }
}
```

---

## How it works

```mermaid
flowchart TD
    A["GET /orders?status=paid&sort=-createdAt&limit=20&cursor=abc"] --> B["Validate query:<br/>allowlisted filters, sort fields,<br/>limit max 100, decode cursor"]
    B --> C["Build parameterized SQL:<br/>WHERE status = $1<br/>AND (created_at, id) < ($2, $3)<br/>ORDER BY created_at DESC, id DESC<br/>LIMIT 21"]
    C --> D[("Index: (status, created_at DESC, id DESC)")]
    D --> E{"Got 21 rows?"}
    E -->|yes| F["hasMore = true<br/>return first 20<br/>nextCursor from row 20"]
    E -->|no| G["hasMore = false<br/>nextCursor = null"]
```

**How to read it:** the API validates everything, builds a parameterized query that seeks directly to the cursor position using an index, and fetches **one extra row** to know whether another page exists — without an expensive `COUNT(*)`.

---

## Code Example

### Cursor pagination with PostgreSQL

```javascript
// orders.list.js
import { z } from 'zod';
import { pool } from './db.js';

const SORTS = {
  createdAt: { column: 'created_at', type: 'date' },
  total: { column: 'total_cents', type: 'number' },
};

const querySchema = z.object({
  limit: z.coerce.number().int().min(1).max(100).default(20),
  cursor: z.string().max(200).optional(),
  sort: z.enum(['createdAt', '-createdAt', 'total', '-total']).default('-createdAt'),
  status: z.enum(['pending', 'paid', 'shipped', 'cancelled']).optional(),
  minTotal: z.coerce.number().int().min(0).optional(),
});

const encodeCursor = (obj) => Buffer.from(JSON.stringify(obj)).toString('base64url');
const decodeCursor = (str) => {
  try {
    return JSON.parse(Buffer.from(str, 'base64url').toString('utf8'));
  } catch {
    throw Object.assign(new Error('Invalid cursor'), { status: 400 });
  }
};

export async function listOrders(customerId, rawQuery) {
  const query = querySchema.parse(rawQuery);
  const descending = query.sort.startsWith('-');
  const { column } = SORTS[query.sort.replace('-', '')];
  const direction = descending ? 'DESC' : 'ASC';
  const comparator = descending ? '<' : '>';

  const params = [customerId];
  const where = ['customer_id = $1'];

  if (query.status) {
    params.push(query.status);
    where.push(`status = $${params.length}`);
  }
  if (query.minTotal !== undefined) {
    params.push(query.minTotal);
    where.push(`total_cents >= $${params.length}`);
  }
  if (query.cursor) {
    const { value, id } = decodeCursor(query.cursor);
    params.push(value, id);
    // Row-value comparison: continue strictly after the last seen (value, id)
    where.push(`(${column}, id) ${comparator} ($${params.length - 1}, $${params.length})`);
  }

  params.push(query.limit + 1); // fetch one extra row to detect "has more"
  const sql = `
    SELECT id, status, total_cents, created_at
      FROM orders
     WHERE ${where.join(' AND ')}
     ORDER BY ${column} ${direction}, id ${direction}
     LIMIT $${params.length}`;

  const { rows } = await pool.query(sql, params);
  const hasMore = rows.length > query.limit;
  const page = hasMore ? rows.slice(0, query.limit) : rows;
  const last = page.at(-1);

  return {
    data: page,
    pagination: {
      limit: query.limit,
      hasMore,
      nextCursor: hasMore ? encodeCursor({ value: last[column], id: last.id }) : null,
    },
  };
}
```

```javascript
// route
app.get('/api/orders', async (req, res) => {
  res.json(await listOrders(req.user.id, req.query));
});
```

Supporting index:

```sql
CREATE INDEX idx_orders_customer_created ON orders (customer_id, created_at DESC, id DESC);
```

### Offset pagination (simple admin table)

```javascript
const page = Math.max(1, Number(req.query.page) || 1);
const limit = Math.min(100, Math.max(1, Number(req.query.limit) || 20));
const [{ rows }, { rows: [{ count }] }] = await Promise.all([
  pool.query('SELECT * FROM users ORDER BY id LIMIT $1 OFFSET $2', [limit, (page - 1) * limit]),
  pool.query('SELECT count(*)::int FROM users'),
]);
res.json({ data: rows, pagination: { page, limit, total: count, totalPages: Math.ceil(count / limit) } });
```

## Code Explanation

- **Schema validation:** `limit` is capped at 100, `sort` and `status` are enums, and the cursor length is bounded.
- **`SORTS` map:** user input (`total`) maps to a **known column name** (`total_cents`). The column name is inserted into SQL only from this allowlist; all **values** are parameters (`$1`, `$2`...).
- **Cursor:** an opaque Base64URL string containing the last row's sort value and `id`. Clients treat it as a token and don't need to understand it. (Some APIs sign cursors with HMAC to prevent tampering.)
- **Row-value comparison** `(created_at, id) < ($2, $3)` correctly handles ties in `created_at` by using `id` as a tie-breaker.
- **Precision trap:** PostgreSQL `timestamptz` stores microseconds, but a JavaScript `Date` keeps only milliseconds. If you put a `Date` in the cursor, rows within the same millisecond can be skipped or repeated. Store the timestamp as text in the cursor (e.g. `SELECT created_at::text AS cursor_ts`), or sort by a strictly increasing column such as a bigint or UUIDv7 `id`.
- **`LIMIT limit + 1`** detects whether there's another page without `COUNT(*)`, which is slow on large tables.
- **Index** `(customer_id, created_at DESC, id DESC)` lets PostgreSQL jump straight to the cursor position — page 10,000 is as fast as page 1.
- **Offset version** runs the page and count queries concurrently. It's fine for small tables but degrades with deep offsets.

---

## Real-World Example

A social feed using `OFFSET` took 3 s at page 500 because PostgreSQL had to scan and discard 10,000 rows, and users saw duplicates when new posts arrived while scrolling. Switching to keyset pagination made every page ~5 ms and fixed duplicates. **Stripe**, **Slack**, **GitHub GraphQL**, and **Twitter/X** APIs all use cursor-based pagination.

---

## Interview Tip

- Compare **offset vs cursor** with their **performance and consistency trade-offs**.
- Emphasize **allowlisting sort/filter fields** (SQL injection via `ORDER BY` is a classic bug), **max limit**, and **indexes**.
- Mention the **"fetch limit + 1"** trick and avoiding expensive `COUNT(*)`.
