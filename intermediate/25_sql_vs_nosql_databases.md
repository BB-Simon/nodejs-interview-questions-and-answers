# Question 25: What are the differences between SQL and NoSQL databases, and how do you choose one for a Node.js application?

**Difficulty:** Intermediate

---

## Answer

### SQL (relational) databases

Examples: **PostgreSQL, MySQL, MariaDB, SQL Server, SQLite**.

- Data stored in **tables** with rows and columns, defined by a **schema**.
- **Relationships** via foreign keys; data combined with **JOINs**.
- **ACID transactions** (Atomicity, Consistency, Isolation, Durability) across many rows and tables.
- Powerful query language (**SQL**) for ad-hoc queries, aggregations, reporting.
- Scale **vertically** easily; **horizontal** scaling via read replicas, partitioning, or sharding (more effort, or distributed SQL like CockroachDB, Yugabyte, Aurora).

### NoSQL databases

A broad category of non-relational databases:

| Type | Examples | Best for |
| --- | --- | --- |
| **Document** | MongoDB, Couchbase, Firestore | Flexible JSON-like documents, nested data read together |
| **Key-value** | Redis, DynamoDB, Valkey | Caching, sessions, counters, simple lookups by key |
| **Wide-column** | Cassandra, ScyllaDB, Bigtable | Massive write throughput, time-series, multi-region |
| **Graph** | Neo4j, Amazon Neptune | Highly connected data (social graphs, recommendations, fraud) |
| **Search** | Elasticsearch, OpenSearch | Full-text search, log analytics |

General characteristics:

- **Flexible or schema-less** structure (but your application still has a schema — it's just enforced in code).
- Designed for **horizontal scaling** (sharding/partitioning) from the start.
- Data is often **denormalized** — modeled around **access patterns** rather than normalized entities.
- Transactions vary: MongoDB supports multi-document ACID transactions (since 4.0); DynamoDB has limited transactions; Cassandra offers lightweight transactions only.
- Many offer **tunable consistency** (eventual vs strong).

### Comparison

| Aspect | SQL | NoSQL (document) |
| --- | --- | --- |
| Schema | Fixed, enforced by DB, migrations | Flexible, enforced in app |
| Relationships | JOINs, foreign keys | Embedding or references (manual joins / `$lookup`) |
| Transactions | Strong ACID, mature | Supported but with more constraints/cost |
| Query flexibility | Excellent ad-hoc queries | Best when queries are known in advance |
| Scaling writes | Harder (sharding is complex) | Built-in sharding |
| Typical Node.js libraries | `pg`, `mysql2`, Prisma, Drizzle, Knex, TypeORM, Sequelize | `mongodb` driver, Mongoose, DynamoDB SDK |

### How to choose

- **Default for most business applications: PostgreSQL.** Relational data (users, orders, payments, inventory) benefits from constraints, transactions, and JOINs. PostgreSQL also has `JSONB` for flexible fields.
- **Choose a document database** when data is naturally hierarchical and read as a whole (product catalogs with varied attributes, CMS content), the schema evolves rapidly, or you need easy horizontal scaling.
- **Use key-value stores** (Redis) **alongside** a primary database for caching, sessions, rate limiting, queues.
- **Wide-column** for huge write volumes (IoT, event logging, messaging at scale).
- Many systems use **polyglot persistence**: PostgreSQL + Redis + Elasticsearch, each for what it does best.

---

## Code Example

The same "order with items" modeled both ways.

### PostgreSQL (normalized, with a transaction)

```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  customer_id UUID NOT NULL REFERENCES customers(id),
  status TEXT NOT NULL CHECK (status IN ('pending', 'paid', 'shipped')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE order_items (
  order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id UUID NOT NULL REFERENCES products(id),
  quantity INT NOT NULL CHECK (quantity > 0),
  unit_price NUMERIC(10, 2) NOT NULL,
  PRIMARY KEY (order_id, product_id)
);
```

```javascript
import pg from 'pg';
const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

export async function getOrderWithItems(orderId) {
  const { rows } = await pool.query(
    `SELECT o.id, o.status, o.created_at,
            json_agg(json_build_object('productId', i.product_id, 'quantity', i.quantity, 'unitPrice', i.unit_price)) AS items
       FROM orders o
       JOIN order_items i ON i.order_id = o.id
      WHERE o.id = $1
      GROUP BY o.id`,
    [orderId],
  );
  return rows[0] ?? null;
}
```

### MongoDB (embedded document)

```javascript
import { MongoClient } from 'mongodb';

const client = new MongoClient(process.env.MONGO_URL);
await client.connect();
const orders = client.db('shop').collection('orders');

await orders.createIndex({ customerId: 1, createdAt: -1 });

await orders.insertOne({
  customerId: 'c-42',
  status: 'pending',
  items: [
    { productId: 'p-1', name: 'Keyboard', quantity: 1, unitPrice: 49.0 }, // name copied: denormalized
    { productId: 'p-2', name: 'Mouse', quantity: 2, unitPrice: 25.0 },
  ],
  createdAt: new Date(),
});

export async function getRecentOrders(customerId) {
  return orders.find({ customerId }).sort({ createdAt: -1 }).limit(20).toArray();
}
```

## Code Explanation

- **PostgreSQL:** constraints (`REFERENCES`, `CHECK`, `NOT NULL`) are enforced by the database — invalid data can't be inserted even if the app has a bug. `json_agg` builds the nested JSON response in one query. Parameterized `$1` prevents SQL injection.
- **MongoDB:** the order and its items are stored together in **one document**, so reading an order is a single lookup with no joins. The product name is **copied** into the order (denormalization) — good here, because an order should show the name at purchase time anyway. The compound index supports the "recent orders for a customer" query.
- Note the trade-off: in MongoDB, updating a product name doesn't update old orders (often desired), but for data that **must** stay consistent across documents you'd need extra work.

---

## Real-World Example

A startup built everything in MongoDB for speed. As features grew (refunds, invoices, inventory reservations, financial reports), they needed multi-entity transactions and complex reporting queries. They moved the financial core to **PostgreSQL**, kept MongoDB for the product catalog, and used **Elasticsearch** for search — a classic polyglot persistence architecture.

---

## Interview Tip

- Don't say "NoSQL is faster" or "SQL doesn't scale" — both are oversimplifications.
- Choose based on **data relationships, consistency needs, query patterns, and scale**.
- Mention **PostgreSQL JSONB** as a middle ground and **polyglot persistence**.
- Show you know **modeling for access patterns** (embedding vs referencing) in document databases.
