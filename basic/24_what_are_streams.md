# Question 24: What are streams in Node.js, and why are they useful?

**Difficulty:** Basic

---

## Answer

A **stream** is a way to process data **piece by piece (in chunks)** as it becomes available, instead of loading all of it into memory first.

### Why streams matter

Imagine sending a 4 GB video file to a client:

- **Without streams:** `readFile` loads all 4 GB into memory, then sends it. Memory explodes, and the client waits until the whole file is read.
- **With streams:** Node reads ~64 KB, sends it, reads the next chunk, and so on. Memory stays small and constant, and the client starts receiving data immediately.

### Four types of streams

| Type | Description | Examples |
| --- | --- | --- |
| **Readable** | Source of data you read from | `fs.createReadStream`, HTTP `req` (server side), `process.stdin` |
| **Writable** | Destination you write to | `fs.createWriteStream`, HTTP `res`, `process.stdout` |
| **Duplex** | Both readable and writable (independent sides) | TCP `net.Socket` |
| **Transform** | Duplex that modifies data as it passes through | `zlib.createGzip()`, `crypto.createCipheriv()` |

All streams are **EventEmitters**. Common events: `data`, `end`, `error`, `finish`, `close`, `drain`.

### Connecting streams

- **`pipeline()`** (from `node:stream/promises`) — the recommended way. It connects streams, forwards errors, and **cleans up all streams** if one fails.
- `.pipe()` — older method. It does **not** forward errors or clean up properly, so avoid it in production code.

Streams also handle **backpressure** automatically when piped: if the destination is slower than the source, the source is paused until the destination catches up (covered in detail at the intermediate level).

---

## How it works

```mermaid
flowchart LR
    A["Readable<br/>fs.createReadStream('access.log')<br/>reads 64 KB chunks"] -->|chunk| B["Transform<br/>zlib.createGzip()<br/>compresses each chunk"]
    B -->|compressed chunk| C["Writable<br/>fs.createWriteStream('access.log.gz')<br/>writes to disk"]
    C -.->|"buffer full: pause"| A
    C -.->|"'drain': resume"| A
```

**How to read it:** data flows left to right in chunks. Only a few chunks are in memory at any time. The dotted arrows show **backpressure**: when the writer's internal buffer is full, the reader pauses; when the writer drains, reading continues.

---

## Code Example

### 1. Compress a large file with constant memory

```javascript
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip } from 'node:zlib';
import { pipeline } from 'node:stream/promises';

async function compressFile(inputPath) {
  await pipeline(
    createReadStream(inputPath),
    createGzip(),
    createWriteStream(`${inputPath}.gz`),
  );
  console.log(`Compressed ${inputPath}`);
}

try {
  await compressFile('./access.log');
} catch (error) {
  console.error('Compression failed:', error.message);
}
```

### 2. Stream a file as an HTTP response

```javascript
import http from 'node:http';
import { createReadStream } from 'node:fs';
import { stat } from 'node:fs/promises';
import { pipeline } from 'node:stream/promises';

http.createServer(async (req, res) => {
  const filePath = './videos/intro.mp4';
  try {
    const { size } = await stat(filePath);
    res.writeHead(200, { 'Content-Type': 'video/mp4', 'Content-Length': size });
    await pipeline(createReadStream(filePath), res);
  } catch (error) {
    if (!res.headersSent) {
      res.writeHead(error.code === 'ENOENT' ? 404 : 500);
      res.end();
    } else {
      res.destroy(error); // headers already sent: abort the connection
    }
  }
}).listen(3000);
```

### 3. Consume a readable stream with `for await`

```javascript
import { createReadStream } from 'node:fs';

let totalBytes = 0;
for await (const chunk of createReadStream('./big-file.bin')) {
  totalBytes += chunk.length; // chunk is a Buffer (64 KB by default for fs streams)
}
console.log(`Read ${totalBytes} bytes`);
```

## Code Explanation

- `createReadStream` reads the file in chunks (default `highWaterMark` 64 KB for file streams).
- `createGzip()` is a **Transform** stream: it receives raw chunks and outputs compressed chunks.
- `pipeline` from `node:stream/promises` returns a Promise that resolves when everything is written, or rejects if **any** stream fails — and it destroys the other streams so file descriptors aren't leaked.
- In the HTTP example, `res` is a writable stream, so we can pipe the file straight into it. The server uses only a few KB of memory per client, even for multi-GB videos.
- If an error happens **after** headers were sent, we can't change the status code anymore, so we destroy the socket.
- Readable streams are **async iterables**, so `for await...of` is a simple way to consume them; it also respects backpressure.

---

## Real-World Example

- Exporting a million database rows to CSV: read rows with a database cursor stream → transform to CSV lines → pipe to the HTTP response or S3 upload.
- Processing uploaded files without saving them fully in memory.
- Proxying responses from another service.
- Log processing and compression.

---

## Interview Tip

- Lead with the **memory benefit** and the **time-to-first-byte benefit**.
- Name all **four stream types** with an example of each.
- Recommend **`pipeline` over `.pipe()`** and explain why (error handling and cleanup).
- Mention **backpressure** — even at junior level, knowing the word and the idea is a plus.
