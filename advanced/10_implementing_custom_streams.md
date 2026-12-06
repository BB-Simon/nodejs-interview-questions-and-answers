# Question 10: How do you implement custom Readable, Writable, and Transform streams correctly, including backpressure and error handling?

**Difficulty:** Advanced

---

## Answer

Custom streams let you plug any data source or destination into Node's streaming ecosystem (`pipeline`, `zlib`, HTTP responses, files) with **bounded memory** and **automatic backpressure**. The key is implementing the **underscore methods** correctly and respecting the stream contract.

### What to implement

| Stream | Implement | Contract |
| --- | --- | --- |
| **Readable** | `_read(size)` | Call `this.push(chunk)` to provide data; `push()` returns `false` when the buffer is full → **stop producing** until `_read` is called again. `push(null)` = end of stream. |
| **Writable** | `_write(chunk, encoding, callback)` (+ optional `_writev` for batches) | Call `callback()` when the chunk is fully handled, or `callback(err)`. **Don't call it until done** — that's how backpressure propagates. |
| **Transform** | `_transform(chunk, encoding, callback)` + optional `_flush(callback)` | `this.push()` output, then call `callback()`; `_flush` emits remaining data at the end. |
| **All** | `_destroy(err, callback)` | Release resources (DB cursors, file handles, sockets) on errors or early termination. |
| **Writable** | `_final(callback)` | Called before `'finish'` — flush buffered data, commit batches. |
| **Readable/Writable** | `_construct(callback)` | Async initialization (open a file/connection) before any `_read`/`_write`. |

### Rules that prevent bugs

1. **Never ignore `push()`'s return value** in a Readable — or you'll buffer unboundedly.
2. **Call `callback` exactly once** per `_write`/`_transform`.
3. **Report errors via `callback(err)` or `this.destroy(err)`**, not by throwing asynchronously.
4. **Clean up in `_destroy`** — it runs on success-end-and-destroy, errors, and when a consumer stops early (e.g., HTTP client disconnects).
5. **Use `objectMode`** for non-binary data; set a sensible `highWaterMark` (number of objects).
6. **Prefer simpler alternatives** when possible: `Readable.from(asyncIterable)`, async generators in `pipeline`, or `stream.compose()`.

---

## How it works

```mermaid
sequenceDiagram
    participant C as Consumer (pipeline)
    participant R as Custom Readable (DB cursor)
    participant DB as Database

    C->>R: _read(size) - "I want data"
    R->>DB: fetch next batch (100 rows)
    DB-->>R: rows
    loop for each row
        R->>C: push(row) returns true
    end
    R->>C: push(row) returns false (buffer full)
    Note over R: stop fetching, wait for next _read
    C->>R: _read() again (consumer drained buffer)
    R->>DB: fetch next batch
    DB-->>R: [] no more rows
    R->>C: push(null) - end
    Note over R: _destroy closes the cursor
```

---

## Code Example

### 1. Readable: paginate a database (or API) without loading everything

```javascript
// db-cursor-readable.js
import { Readable } from 'node:stream';

export class KeysetQueryStream extends Readable {
  #lastId = 0;
  #reading = false;

  constructor(pool, { batchSize = 500 } = {}) {
    super({ objectMode: true, highWaterMark: batchSize }); // buffer up to one batch of rows
    this.pool = pool;
    this.batchSize = batchSize;
  }

  async _read() {
    if (this.#reading) return; // a fetch is already in progress
    this.#reading = true;
    try {
      const { rows } = await this.pool.query(
        'SELECT id, email, created_at FROM users WHERE id > $1 ORDER BY id LIMIT $2',
        [this.#lastId, this.batchSize],
      );
      if (rows.length === 0) {
        this.push(null); // end of stream
        return;
      }
      this.#lastId = rows.at(-1).id;
      for (const row of rows) this.push(row); // may exceed hwm slightly; that's fine for a bounded batch
    } catch (error) {
      this.destroy(error); // propagate to pipeline
    } finally {
      this.#reading = false;
    }
  }
}
```

### 2. Transform: rows → CSV, with header and proper escaping

```javascript
// csv-transform.js
import { Transform } from 'node:stream';

const escapeCsv = (value) => {
  const text = value instanceof Date ? value.toISOString() : String(value ?? '');
  const safe = /^[=+\-@\t\r]/.test(text) ? `'${text}` : text; // prevent CSV/formula injection in Excel
  return /[",\n]/.test(safe) ? `"${safe.replaceAll('"', '""')}"` : safe;
};

export class CsvTransform extends Transform {
  #headerWritten = false;

  constructor(columns) {
    super({ writableObjectMode: true, readableObjectMode: false });
    this.columns = columns;
  }

  _transform(row, encoding, callback) {
    try {
      if (!this.#headerWritten) {
        this.push(`${this.columns.join(',')}\n`);
        this.#headerWritten = true;
      }
      this.push(`${this.columns.map((c) => escapeCsv(row[c])).join(',')}\n`);
      callback();
    } catch (error) {
      callback(error);
    }
  }

  _flush(callback) {
    if (!this.#headerWritten) this.push(`${this.columns.join(',')}\n`); // empty export still has a header
    callback();
  }
}
```

### 3. Writable: batch inserts with `_writev` and `_final`

```javascript
// batch-insert-writable.js
import { Writable } from 'node:stream';

export class BatchInsertWritable extends Writable {
  #batch = [];

  constructor(pool, { table, batchSize = 1_000 } = {}) {
    super({ objectMode: true, highWaterMark: batchSize });
    this.pool = pool;
    this.table = table;
    this.batchSize = batchSize;
  }

  async #flushBatch() {
    if (this.#batch.length === 0) return;
    const rows = this.#batch;
    this.#batch = [];
    const values = rows.flatMap((r) => [r.id, r.email]);
    const placeholders = rows.map((_, i) => `($${i * 2 + 1}, $${i * 2 + 2})`).join(',');
    await this.pool.query(`INSERT INTO ${this.table} (id, email) VALUES ${placeholders} ON CONFLICT (id) DO NOTHING`, values);
  }

  _write(row, encoding, callback) {
    this.#batch.push(row);
    if (this.#batch.length < this.batchSize) return callback(); // accept more
    this.#flushBatch().then(() => callback(), callback); // callback only after the DB write -> backpressure
  }

  _final(callback) {
    this.#flushBatch().then(() => callback(), callback); // write the remaining partial batch
  }

  _destroy(error, callback) {
    this.#batch = []; // drop pending rows on error/abort
    callback(error);
  }
}
```

### 4. Wiring it all together

```javascript
import { pipeline } from 'node:stream/promises';
import { createGzip } from 'node:zlib';

// HTTP export: DB -> CSV -> gzip -> client, constant memory, aborts if client disconnects
app.get('/admin/users.csv.gz', async (req, res) => {
  res.set({ 'Content-Type': 'text/csv', 'Content-Encoding': 'gzip', 'Content-Disposition': 'attachment; filename="users.csv"' });
  await pipeline(new KeysetQueryStream(pool), new CsvTransform(['id', 'email', 'created_at']), createGzip(), res);
});

// Migration: copy users from one DB to another in batches
await pipeline(new KeysetQueryStream(sourcePool), new BatchInsertWritable(targetPool, { table: 'users' }));
```

## Code Explanation

- **`KeysetQueryStream`**:
  - `_read` is called whenever the consumer wants more data. We fetch one batch with **keyset pagination** (`id > lastId`), which stays fast for any table size.
  - The `#reading` flag prevents overlapping fetches if `_read` is called again before the query returns.
  - `push(null)` ends the stream; `destroy(error)` reports DB errors to `pipeline`.
  - Because `_read` isn't called again until the consumer drains the buffer, a slow HTTP client automatically slows down database reads.
- **`CsvTransform`**:
  - `writableObjectMode: true` (accepts row objects) but `readableObjectMode: false` (emits text) — mixed-mode transforms are common.
  - Escapes quotes/commas/newlines and neutralizes **CSV injection** (cells starting with `=`, `+`, `-`, `@` can execute formulas in spreadsheet apps).
  - `_flush` guarantees a header even for empty results.
- **`BatchInsertWritable`**:
  - Accumulates rows and calls `callback()` immediately until the batch is full; then it **delays `callback` until the INSERT completes**. While delayed, the writable's buffer fills, `write()` returns `false`, and `pipeline` pauses the source — **backpressure** all the way to the source database.
  - `_final` flushes the last partial batch before `'finish'`.
  - `_destroy` discards pending data on failure.
  - The table name is a trusted constant (identifiers can't be parameterized); values use placeholders.
- **`pipeline`** connects everything, propagates errors from any stage, and destroys all streams if the HTTP client disconnects.

---

## Real-World Example

A SaaS admin panel needed exports of up to 20 million rows. The original implementation (`SELECT *` → `res.json`) crashed pods with OOM. The streaming version above exported 20M rows in ~6 minutes with ~60 MB stable memory, and clients on slow connections no longer affected other users because backpressure throttled the DB cursor instead of buffering in memory.

---

## Interview Tip

- Know **which method to implement** for each stream type and **when to call `callback`/`push`**.
- Explain **how backpressure flows** through `push()` return values and delayed `callback()` calls.
- Mention **`_destroy`, `_final`, `_flush`, `_construct`** and **object mode** — details that prove hands-on experience.
- Mention simpler alternatives (`Readable.from`, async generators) and when a class is still worth it.
