# Question 11: What is backpressure in streams, and how do you handle it?

**Difficulty:** Intermediate

---

## Answer

**Backpressure** is what happens when data is **produced faster than it can be consumed**. For example:

- Reading a file from a fast SSD (1 GB/s) and uploading it to a slow network client (1 MB/s).
- Reading rows from a database faster than you can write them to a file.

Without backpressure handling, the extra data piles up in **memory buffers** until the process runs out of memory or the garbage collector thrashes.

### How Node.js signals backpressure

Every writable stream has an internal buffer with a threshold called **`highWaterMark`**:

1. `writable.write(chunk)` adds the chunk to the buffer and returns:
   - `true` → buffer is below `highWaterMark`; keep writing.
   - `false` → buffer is **full**; **stop writing**.
2. When the buffer drains, the writable emits **`'drain'`** → it's safe to write again.

`highWaterMark` is a **threshold, not a hard limit**. If you ignore `false` and keep calling `write()`, Node keeps buffering — memory grows without bound.

### Who handles it for you

- `pipeline()` and `.pipe()` handle backpressure **automatically** (they pause the readable when `write()` returns `false`, and resume on `'drain'`).
- `for await (const chunk of readable)` respects backpressure on the **reading** side.
- If you call `write()` **manually** in a loop, **you** must handle it.

---

## How it works

```mermaid
sequenceDiagram
    participant R as Readable (fast file)
    participant W as Writable (slow socket)
    participant B as W internal buffer (highWaterMark 16 KB)

    R->>W: write(chunk 1)
    W->>B: buffered (8 KB)
    W-->>R: returns true
    R->>W: write(chunk 2)
    W->>B: buffered (16 KB, threshold reached)
    W-->>R: returns false
    Note over R: PAUSE reading
    B->>B: socket slowly sends data
    B-->>W: buffer empty
    W-->>R: 'drain' event
    Note over R: RESUME reading
    R->>W: write(chunk 3)
```

### How to read this diagram

1. The readable writes chunks; the writable stores them in its buffer.
2. When the buffer reaches `highWaterMark`, `write()` returns `false`, and the producer **pauses**.
3. The writable flushes its buffer to the slow destination.
4. When empty, it emits `'drain'`, and the producer **resumes**.

Memory usage stays bounded at roughly `highWaterMark` per stream.

---

## Code Example

### ❌ Ignoring backpressure

```javascript
import { createWriteStream } from 'node:fs';

const out = createWriteStream('./big-output.txt');
for (let i = 0; i < 10_000_000; i++) {
  out.write(`line ${i}\n`); // return value ignored -> millions of chunks buffered in memory
}
out.end();
```

Memory spikes to hundreds of MB or more, because the loop produces data far faster than the disk writes it.

### ✅ Manual handling with `'drain'`

```javascript
import { createWriteStream } from 'node:fs';
import { once } from 'node:events';

async function writeLines(path, count) {
  const out = createWriteStream(path);
  try {
    for (let i = 0; i < count; i++) {
      const canContinue = out.write(`line ${i}\n`);
      if (!canContinue) {
        await once(out, 'drain'); // pause until the buffer empties
      }
    }
  } finally {
    out.end();
  }
  await once(out, 'finish'); // all data flushed to the OS
}

await writeLines('./big-output.txt', 10_000_000);
console.log('Heap used MB:', (process.memoryUsage().heapUsed / 1e6).toFixed(1));
```

### ✅ Let `pipeline` handle it (preferred)

```javascript
import { pipeline } from 'node:stream/promises';
import { Readable } from 'node:stream';
import { createWriteStream } from 'node:fs';

async function* generateLines(count) {
  for (let i = 0; i < count; i++) yield `line ${i}\n`;
}

await pipeline(Readable.from(generateLines(10_000_000)), createWriteStream('./big-output.txt'));
```

### ✅ Streaming a DB export to an HTTP client

```javascript
import { pipeline } from 'node:stream/promises';

app.get('/export/orders.ndjson', async (req, res) => {
  res.setHeader('Content-Type', 'application/x-ndjson');
  const cursor = orderRepository.streamAll(); // async iterable of rows
  await pipeline(
    cursor,
    async function* (rows) {
      for await (const row of rows) yield JSON.stringify(row) + '\n';
    },
    res,
  );
});
```

## Code Explanation

- **Bad version:** `write()` returns `false` very early, but the loop ignores it. Node keeps every chunk in memory until the disk catches up.
- **Manual version:** when `write()` returns `false`, `await once(out, 'drain')` pauses the loop. The `finally` ensures the stream is ended even if an error occurs. `once(out, 'finish')` waits until all data is flushed.
- **`Readable.from(asyncGenerator)`** creates a readable stream that only calls the generator for more data **when the consumer asks** — this is pull-based, so backpressure is natural.
- **HTTP export:** if a client downloads slowly (e.g., on mobile), `res.write()` returns `false`, `pipeline` stops pulling from the generator, which stops pulling rows from the database cursor. The **slow client controls the pace**, and memory stays flat.

---

## Real-World Example

A reporting service crashed with "JavaScript heap out of memory" when large customers exported data. It was loading rows in batches and calling `res.write()` without checking the return value. Slow clients caused the response buffer to grow to gigabytes. Switching to `pipeline` with a DB cursor fixed the crash and reduced memory from ~3 GB to ~80 MB per export.

---

## Interview Tip

- Define backpressure as **"producer faster than consumer → unbounded buffering."**
- Explain the mechanism: **`write()` returns `false` → wait for `'drain'`**.
- Mention that **`highWaterMark` is a threshold, not a limit**.
- Say that **`pipeline` handles it automatically**, and show you can handle it manually when needed.
