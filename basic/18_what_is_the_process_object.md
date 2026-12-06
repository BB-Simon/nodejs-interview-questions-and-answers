# Question 18: What is the `process` object in Node.js?

**Difficulty:** Basic

---

## Answer

`process` is a **global object** that gives information about, and control over, the **currently running Node.js process**. It is also an **EventEmitter**, so you can listen to process-level events.

### Most important properties and methods

| Member | What it does |
| --- | --- |
| `process.env` | Environment variables (always **strings** or `undefined`) |
| `process.argv` | Command-line arguments array: `[nodePath, scriptPath, ...args]` |
| `process.exit(code)` | Ends the process immediately with an exit code |
| `process.exitCode` | Sets the exit code to use when the process ends naturally (safer than `exit()`) |
| `process.pid` | Process ID |
| `process.platform`, `process.arch` | OS and CPU architecture (`linux`, `x64`) |
| `process.version`, `process.versions` | Node.js and dependency versions |
| `process.cwd()` | Current working directory |
| `process.uptime()` | Seconds since the process started |
| `process.memoryUsage()` | Memory statistics (`rss`, `heapUsed`, `heapTotal`, `external`) |
| `process.cpuUsage()` | CPU time used |
| `process.hrtime.bigint()` | High-resolution time for measuring durations |
| `process.nextTick(cb)` | Schedules a callback before other microtasks |
| `process.stdin`, `stdout`, `stderr` | Standard input/output streams |

### Important events

| Event | When it fires |
| --- | --- |
| `'SIGINT'`, `'SIGTERM'` | OS signals: Ctrl+C, or a stop request from Docker/Kubernetes |
| `'exit'` | Process is about to exit (only **synchronous** code runs here) |
| `'beforeExit'` | Event loop is empty, before exiting (async work allowed; not fired on `process.exit()`) |
| `'uncaughtException'` | A thrown error was not caught |
| `'unhandledRejection'` | A rejected Promise had no handler |
| `'warning'` | Node.js emitted a warning (e.g., deprecation, too many listeners) |

### Exit codes

- `0` — success.
- `1` — uncaught fatal exception or general failure.
- Other codes can signal specific failures to scripts/CI.

---

## Code Example

```javascript
// cli.mjs — run with: node cli.mjs --name=Ava --verbose
const args = Object.fromEntries(
  process.argv.slice(2).map((arg) => {
    const [key, value = 'true'] = arg.replace(/^--/, '').split('=');
    return [key, value];
  }),
);

console.log('Arguments:', args); // { name: 'Ava', verbose: 'true' }
console.log('Environment:', process.env.NODE_ENV ?? 'development');
console.log(`PID ${process.pid} on ${process.platform}/${process.arch}, Node ${process.version}`);

// Measure how long an operation takes
const start = process.hrtime.bigint();
await new Promise((resolve) => setTimeout(resolve, 50));
const durationMs = Number(process.hrtime.bigint() - start) / 1e6;
console.log(`Took ${durationMs.toFixed(1)} ms`);

// Memory report
const { rss, heapUsed } = process.memoryUsage();
console.log(`RSS ${(rss / 1e6).toFixed(1)} MB, heap used ${(heapUsed / 1e6).toFixed(1)} MB`);

// Validate required configuration
if (!process.env.DATABASE_URL) {
  console.error('DATABASE_URL is not set');
  process.exitCode = 1; // let pending output flush, then exit with code 1
}

process.on('exit', (code) => {
  // Only synchronous work here — the event loop is stopping
  console.log(`Exiting with code ${code}`);
});
```

Handling shutdown signals:

```javascript
import http from 'node:http';

const server = http.createServer((req, res) => res.end('ok'));
server.listen(3000);

function shutdown(signal) {
  console.log(`${signal} received, closing server...`);
  server.close(() => {
    console.log('All connections closed');
    process.exit(0);
  });
  // Force exit if it takes too long
  setTimeout(() => process.exit(1), 10_000).unref();
}

process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
```

## Code Explanation

- `process.argv.slice(2)` removes the Node binary path and script path, leaving only user arguments. (For real CLIs use `util.parseArgs` from `node:util`, which is built in.)
- `process.env.NODE_ENV ?? 'development'` provides a default when the variable is missing.
- `process.hrtime.bigint()` gives nanosecond precision and is not affected by system clock changes, unlike `Date.now()`.
- **`process.exitCode = 1` vs `process.exit(1)`:** `exit()` stops immediately and can cut off pending async writes (like logs sent to stdout pipes). Setting `exitCode` lets the process finish naturally.
- The `'exit'` handler can only run synchronous code because the event loop is no longer running.
- In the shutdown example, `server.close()` stops accepting new connections and waits for active ones. The timer has `.unref()` so it does not keep the process alive by itself.

---

## Real-World Example

When Kubernetes stops a pod, it sends **`SIGTERM`**, waits for a grace period (30 seconds by default), and then sends **`SIGKILL`**. A production Node.js service listens for `SIGTERM`, stops accepting requests, finishes in-flight requests, closes database pools, and exits — this is **graceful shutdown**.

---

## Interview Tip

- Mention `process.env`, `argv`, `exit`/`exitCode`, `memoryUsage`, `nextTick`, and signal events.
- Explain why **`process.exitCode` is often better than `process.exit()`**.
- Know that **environment variables are always strings** — `process.env.ENABLE_CACHE === 'false'` is truthy as a string!
