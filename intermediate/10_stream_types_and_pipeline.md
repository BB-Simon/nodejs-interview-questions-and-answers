# Question 10: Explain the stream types in depth, and why should you use `pipeline()` instead of `.pipe()`?

**Difficulty:** Intermediate

---

## Answer

### The four stream types (with internals)

| Type | Key methods/events | Internal buffer | Example |
| --- | --- | --- | --- |
| **Readable** | `read()`, `'data'`, `'end'`, `'readable'`, async iteration | Read buffer, filled by `_read()` until `highWaterMark` | File read, HTTP request (server), DB cursor |
| **Writable** | `write()` returns boolean, `end()`, `'drain'`, `'finish'` | Write buffer, emptied by `_write()` | File write, HTTP response, socket |
| **Duplex** | Readable + Writable, **independent** sides | Two buffers | TCP socket, WebSocket |
| **Transform** | Duplex where output is computed from input (`_transform`) | Two buffers | gzip, encryption, CSV → JSON |

### Readable stream modes

- **Paused mode (default):** data is pulled with `read()` or consumed via async iteration.
- **Flowing mode:** data is pushed via `'data'` events as fast as possible. Entered when you attach a `'data'` listener, call `resume()`, or `pipe()`.

### Object mode

By default, streams carry **Buffers/strings**. With `objectMode: true`, they carry **any JavaScript value** (e.g., database rows). `highWaterMark` then counts **objects** (default 16) instead of bytes (default 64 KB for fs read streams; 16 KB generally in Node ≤ 20, raised to 64 KB in Node 22).

### Why `pipeline()` beats `.pipe()`

`source.pipe(dest)` handles backpressure, but:

1. **Errors are not forwarded.** An error in `source` doesn't reach `dest`; you must attach `'error'` listeners to **every** stream.
2. **No cleanup.** If `dest` fails, `source` is **not destroyed** — file descriptors and sockets leak.
3. **No completion signal** for the whole chain.

`pipeline()` (from `node:stream/promises`):

- Connects all streams with backpressure.
- **Destroys all streams** if any one fails.
- Returns a **Promise** that resolves when done or rejects with the first error.
- Accepts **async generator functions** as transform steps.
- Supports an **`AbortSignal`** to cancel the whole chain.

---

## How it works

```mermaid
flowchart LR
    A["Readable<br/>createReadStream"] --> B["Transform<br/>parse CSV lines"]
    B --> C["Transform<br/>async generator: filter + map"]
    C --> D["Transform<br/>gzip"]
    D --> E["Writable<br/>createWriteStream"]
    X["Error in ANY stage"] -.->|"pipeline destroys ALL<br/>streams + rejects promise"| A
    X -.-> E
```

**How to read it:** data moves left to right in chunks. If any stage fails (bad input, disk full), `pipeline` tears down every stream and rejects its Promise, so you handle the failure in one `try/catch`.

---

## Code Example

Convert a large CSV of orders to compressed NDJSON (newline-delimited JSON), keeping only paid orders:

```javascript
// csv-to-ndjson.mjs
import { createReadStream, createWriteStream } from 'node:fs';
import { Transform } from 'node:stream';
import { pipeline } from 'node:stream/promises';
import { createGzip } from 'node:zlib';

// 1. Transform: split bytes into lines (handles lines split across chunks)
function splitLines() {
  let leftover = '';
  return new Transform({
    readableObjectMode: true, // output: strings (lines) as objects
    transform(chunk, encoding, callback) {
      const lines = (leftover + chunk.toString('utf8')).split('\n');
      leftover = lines.pop(); // last piece may be incomplete
      for (const line of lines) if (line.trim()) this.push(line);
      callback();
    },
    flush(callback) {
      if (leftover.trim()) this.push(leftover);
      callback();
    },
  });
}

// 2. Async generator transform: parse, filter, serialize
async function* toPaidOrderJson(lines) {
  let header;
  for await (const line of lines) {
    const values = line.split(',');
    if (!header) {
      header = values;
      continue;
    }
    const order = Object.fromEntries(header.map((key, i) => [key, values[i]]));
    if (order.status === 'paid') {
      yield JSON.stringify({ id: order.id, total: Number(order.total) }) + '\n';
    }
  }
}

export async function convert(inputPath, outputPath, { signal } = {}) {
  await pipeline(
    createReadStream(inputPath),
    splitLines(),
    toPaidOrderJson,
    createGzip(),
    createWriteStream(outputPath),
    { signal },
  );
}

try {
  await convert('./orders.csv', './paid-orders.ndjson.gz', { signal: AbortSignal.timeout(60_000) });
  console.log('Done');
} catch (error) {
  console.error('Conversion failed:', error.code ?? error.name, error.message);
}
```

Compare with the fragile `.pipe()` version:

```javascript
// ❌ If the read stream errors, the gzip and write streams stay open (leak),
//    and the error is unhandled unless you add listeners on every stream.
createReadStream('./orders.csv')
  .pipe(createGzip())
  .pipe(createWriteStream('./orders.csv.gz'));
```

## Code Explanation

- **`splitLines`** is a custom `Transform`. Chunks are arbitrary byte boundaries, so a line can be split between two chunks. We keep the incomplete last part in `leftover` and prepend it to the next chunk. `flush` emits the final line when input ends. (`readline` could also do this.)
- `readableObjectMode: true` means the output side emits strings as individual objects (one line per push), while the input side still receives Buffers.
- **`toPaidOrderJson`** is an **async generator**. `pipeline` passes the previous stream as an async iterable and treats whatever the generator `yield`s as the output stream. This is the simplest way to write transforms in modern Node.
- `createGzip()` compresses, and the write stream saves the file.
- `{ signal }` — if the timeout fires, the whole pipeline is aborted and all streams are destroyed.
- One `try/catch` handles errors from **any** stage.

---

## Real-World Example

- **Data exports:** stream rows from PostgreSQL with `pg-query-stream` → transform to CSV → `res` (HTTP response). Memory stays constant whether the export has 1,000 or 10 million rows.
- **ETL jobs:** download from S3 (readable) → gunzip → parse → batch insert into a database (writable in object mode).

---

## Interview Tip

- Describe each stream type with a **real example**, and mention **object mode** and **flowing vs paused** modes.
- Give **three concrete reasons** to prefer `pipeline()`: error propagation, cleanup, completion Promise.
- Mention **async generators in pipelines** — modern, concise, and impressive in interviews.
