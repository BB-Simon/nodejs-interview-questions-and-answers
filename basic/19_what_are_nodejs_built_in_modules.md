# Question 19: What are Node.js built-in (core) modules? Name the most important ones.

**Difficulty:** Basic

---

## Answer

**Built-in (core) modules** ship with Node.js itself. You don't install them with npm. You import them by name, preferably with the **`node:` prefix**, which makes it explicit that it is a core module and prevents confusion with an npm package of the same name.

```javascript
import fs from 'node:fs';
const path = require('node:path');
```

### Most important core modules

| Module | Purpose |
| --- | --- |
| `node:fs` / `node:fs/promises` | File system: read, write, watch, stat files and directories |
| `node:path` | Build and parse file paths safely across operating systems |
| `node:http` / `node:https` / `node:http2` | HTTP servers and clients |
| `node:events` | `EventEmitter`, the base of many Node objects |
| `node:stream` / `node:stream/promises` | Streams and `pipeline` |
| `node:buffer` | Binary data |
| `node:crypto` | Hashing, encryption, random values, password key derivation |
| `node:os` | OS info: CPUs, memory, hostname, platform |
| `node:url` | URL parsing, `fileURLToPath` |
| `node:util` | `promisify`, `inspect`, `parseArgs`, `types`, `styleText` |
| `node:child_process` | Run other programs/processes |
| `node:worker_threads` | Run JavaScript in parallel threads |
| `node:cluster` | Run multiple Node processes sharing a port |
| `node:zlib` | gzip/brotli compression |
| `node:net` / `node:dgram` | TCP / UDP sockets |
| `node:dns` | DNS resolution |
| `node:timers/promises` | Promise-based `setTimeout`, `setInterval` |
| `node:readline` | Read input line by line (files or terminal) |
| `node:assert` | Assertions |
| `node:test` | Built-in test runner (stable since Node 20) |
| `node:async_hooks` | `AsyncLocalStorage` for request context |
| `node:perf_hooks` | Performance measurement, event loop delay monitoring |

---

## Code Example

A small utility that uses several core modules together:

```javascript
// system-report.mjs
import os from 'node:os';
import path from 'node:path';
import { createHash, randomUUID } from 'node:crypto';
import { writeFile, mkdir } from 'node:fs/promises';
import { setTimeout as sleep } from 'node:timers/promises';
import { promisify } from 'node:util';
import { gzip } from 'node:zlib';

const gzipAsync = promisify(gzip);

async function createSystemReport() {
  const report = {
    id: randomUUID(),
    hostname: os.hostname(),
    platform: `${os.platform()} ${os.release()}`,
    cpus: os.cpus().length,
    totalMemoryGB: (os.totalmem() / 1024 ** 3).toFixed(1),
    freeMemoryGB: (os.freemem() / 1024 ** 3).toFixed(1),
    loadAverage: os.loadavg(), // [0,0,0] on Windows
    createdAt: new Date().toISOString(),
  };

  const json = JSON.stringify(report, null, 2);
  const checksum = createHash('sha256').update(json).digest('hex');

  const outputDir = path.join(import.meta.dirname, 'reports');
  await mkdir(outputDir, { recursive: true });

  const compressed = await gzipAsync(json);
  const filePath = path.join(outputDir, `report-${report.id}.json.gz`);
  await writeFile(filePath, compressed);

  return { filePath, checksum, compressedBytes: compressed.length };
}

await sleep(100); // promise-based timer
console.log(await createSystemReport());
```

## Code Explanation

- `os` provides machine information. `os.cpus().length` is often used to decide how many worker processes or threads to start. (In containers, prefer `os.availableParallelism()`, which respects CPU limits better.)
- `crypto.randomUUID()` creates a unique ID; `createHash('sha256')` produces a checksum to verify file integrity.
- `path.join` builds paths with the correct separator (`/` on Linux/macOS, `\` on Windows) and normalizes `..` segments.
- `mkdir(..., { recursive: true })` creates parent folders and doesn't fail if the folder already exists.
- `promisify(gzip)` converts the callback-based `zlib.gzip` to a Promise function. Compression runs on the libuv thread pool.
- `node:timers/promises` gives `await`-able timers without wrapping `setTimeout` manually.

---

## Real-World Example

Before installing an npm package, check whether a core module already does the job:

- `uuid` package → `crypto.randomUUID()`
- `node-fetch` / `axios` for simple calls → global `fetch`
- `dotenv` → `node --env-file=.env` (Node 20.6+)
- `minimist`/`yargs` for simple CLIs → `util.parseArgs`
- `jest` for simple libraries → `node:test`
- `nodemon` → `node --watch` (Node 18.11+)

Fewer dependencies mean a smaller attack surface and fewer upgrades to maintain.

---

## Interview Tip

- Name at least **`fs`, `path`, `http`, `events`, `stream`, `crypto`, `os`, `util`, `child_process`, `worker_threads`**.
- Mention the **`node:` prefix** and why it is recommended.
- Show awareness of **modern built-ins that replace common packages** — interviewers like candidates who keep dependencies lean.
