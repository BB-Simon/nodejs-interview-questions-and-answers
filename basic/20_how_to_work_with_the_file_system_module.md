# Question 20: How do you work with files using the `fs` module?

**Difficulty:** Basic

---

## Answer

The `fs` (file system) module lets Node.js read, write, update, delete, and watch files and directories. It offers **three API styles**:

| Style | Example | When to use |
| --- | --- | --- |
| **Promise-based** | `import { readFile } from 'node:fs/promises'` | **Default choice** in modern code |
| **Callback-based** | `fs.readFile(path, cb)` | Older code |
| **Synchronous** | `fs.readFileSync(path)` | Startup scripts, CLIs — **never inside request handlers** |

Plus **streams** (`fs.createReadStream`, `fs.createWriteStream`) for **large files**, so you don't load the whole file into memory.

### Common operations

| Task | Promise API |
| --- | --- |
| Read file | `readFile(path, 'utf8')` |
| Write (overwrite) | `writeFile(path, data)` |
| Append | `appendFile(path, data)` |
| Check info / existence | `stat(path)` / `access(path)` |
| Create directory | `mkdir(path, { recursive: true })` |
| List directory | `readdir(path, { withFileTypes: true })` |
| Rename / move | `rename(oldPath, newPath)` |
| Delete file | `unlink(path)` or `rm(path)` |
| Delete directory | `rm(path, { recursive: true, force: true })` |
| Copy | `copyFile(src, dest)` or `cp(src, dest, { recursive: true })` |

Most `fs` async operations run on the **libuv thread pool**.

---

## Code Example

```javascript
// file-service.mjs
import { readFile, writeFile, mkdir, readdir, stat, rm, rename } from 'node:fs/promises';
import path from 'node:path';

const DATA_DIR = path.join(import.meta.dirname, 'data');

// Read JSON safely
export async function readJson(fileName, fallback = null) {
  const filePath = path.join(DATA_DIR, fileName);
  try {
    const content = await readFile(filePath, 'utf8');
    return JSON.parse(content);
  } catch (error) {
    if (error.code === 'ENOENT') return fallback; // file does not exist
    throw error; // permission error, invalid JSON, etc.
  }
}

// Write JSON atomically: write to a temp file, then rename
export async function writeJson(fileName, data) {
  await mkdir(DATA_DIR, { recursive: true });
  const filePath = path.join(DATA_DIR, fileName);
  const tempPath = `${filePath}.${process.pid}.tmp`;

  await writeFile(tempPath, JSON.stringify(data, null, 2), 'utf8');
  await rename(tempPath, filePath); // rename is atomic on the same file system
}

// List files with their sizes
export async function listFiles() {
  const entries = await readdir(DATA_DIR, { withFileTypes: true });
  const files = entries.filter((entry) => entry.isFile());

  return Promise.all(
    files.map(async (file) => {
      const info = await stat(path.join(DATA_DIR, file.name));
      return { name: file.name, sizeBytes: info.size, modified: info.mtime };
    }),
  );
}

// Usage
await writeJson('settings.json', { theme: 'dark', itemsPerPage: 20 });
console.log(await readJson('settings.json'));
console.log(await readJson('missing.json', { default: true }));
console.log(await listFiles());
await rm(DATA_DIR, { recursive: true, force: true }); // cleanup
```

Large files: use streams instead of `readFile`:

```javascript
import { createReadStream } from 'node:fs';
import { createInterface } from 'node:readline';

async function countErrorLines(logPath) {
  const lines = createInterface({ input: createReadStream(logPath), crlfDelay: Infinity });
  let errors = 0;
  for await (const line of lines) {
    if (line.includes('ERROR')) errors += 1;
  }
  return errors;
}
```

## Code Explanation

- `fs/promises` functions return Promises, so they work naturally with `async/await`.
- `error.code === 'ENOENT'` means "no such file". Checking the **code** is reliable; checking `error.message` is not.
- **Atomic write pattern:** writing directly to `settings.json` could leave a half-written file if the process crashes. Writing to a temp file and then `rename`-ing replaces the file in one step.
- `readdir(..., { withFileTypes: true })` returns `Dirent` objects so we can check `isFile()` without extra `stat` calls.
- `Promise.all` runs the `stat` calls concurrently.
- `rm(..., { recursive: true, force: true })` deletes a directory tree and doesn't throw if it's missing.
- The stream example reads a multi-GB log file **line by line** with constant memory usage. `for await...of` consumes the async iterator from `readline`.

### Avoid this anti-pattern

```javascript
// ❌ Race condition: file may be deleted between the check and the read
if (await exists(file)) { await readFile(file); }

// ✅ Just try the operation and handle the error
try { await readFile(file); } catch (e) { if (e.code !== 'ENOENT') throw e; }
```

---

## Real-World Example

- Reading uploaded CSV files line by line and inserting records into a database.
- Writing generated PDF invoices to disk before uploading them to S3.
- Rotating log files.
- **Security:** when a file name comes from user input, validate it to prevent **path traversal** (`../../etc/passwd`). Resolve the path and confirm it stays inside the allowed directory.

---

## Interview Tip

- Prefer **`fs/promises`**, and say **why sync APIs are bad in request handlers**.
- Mention **streams for large files** — reading a 2 GB file with `readFile` can crash the process (buffers have size limits and memory is wasted).
- Mention **error codes** (`ENOENT`, `EACCES`, `EEXIST`) and the **check-then-act race condition**.
