# Question 11: How do you use CPU profiling and flame graphs to find performance bottlenecks in Node.js?

**Difficulty:** Advanced

---

## Answer

A **CPU profiler** answers: *"Where is my process spending CPU time?"* V8's profiler is a **sampling profiler**: at a fixed interval (default ~1 ms), it records the current JavaScript **call stack**. Functions that appear in many samples are where time is spent.

### Tools

| Tool | Notes |
| --- | --- |
| `node --cpu-prof` | Writes a `.cpuprofile` on exit; open in Chrome DevTools (Performance/JavaScript Profiler) or speedscope.app |
| `node --inspect` + Chrome DevTools | Record a profile interactively |
| `node:inspector` `Profiler` domain | Start/stop profiling programmatically (e.g., an internal admin endpoint) |
| **clinic.js** (`clinic flame`, `clinic doctor`, `clinic bubbleprof`) | Automated diagnosis + flame graphs |
| **0x** | Flame graphs from a single command |
| `perf` + `--perf-basic-prof` (Linux) | Includes native frames (V8, libuv, OpenSSL) — for deep issues |
| **Continuous profiling** (Datadog, Pyroscope/Grafana, Google Cloud Profiler) | Always-on, low-overhead profiling in production; compare deploys |

### Reading a flame graph

- **X-axis = proportion of samples (time)**, *not* chronological order. Wider = more CPU time.
- **Y-axis = stack depth**: a frame's parent (caller) is below it (in classic flame graphs; "icicle" graphs are inverted).
- **Self time**: time spent in the function itself — the **top edge** of a frame that has nothing above it. These "plateaus" are your hot spots.
- **Total time**: the frame's width, including everything it calls.
- Look for **wide plateaus at the top** (expensive leaf functions), **unexpected frames** (e.g., `JSON.stringify`, `RegExp`, `bcrypt`, `pbkdf2Sync`, GC), and **library frames** that indicate misuse (e.g., a logger formatting objects).

### Profiling methodology

1. **Reproduce realistic load** (`autocannon`/`k6`) against the endpoint.
2. **Profile during load** for 30–60 s.
3. Identify the **top self-time functions** and the **widest subtrees**.
4. Form a hypothesis, change **one** thing, re-run the same load, compare **throughput, p99 latency, and the new profile**.
5. Remember what CPU profiles **don't** show well: time **waiting** on I/O (the process isn't on CPU). For latency spent waiting, use **tracing** or `clinic bubbleprof`.

---

## How it works

```mermaid
flowchart BT
    A["(root) 100%"] --> B["processTicksAndRejections 95%"]
    B --> C["handleRequest 90%"]
    C --> D["buildReport 70%"]
    C --> E["authenticate 15%"]
    D --> F["JSON.stringify 45%<br/>WIDE PLATEAU"]
    D --> G["formatRows 20%"]
    G --> H["Intl.DateTimeFormat constructor 18%<br/>created per row!"]
    E --> I["jwt.verify 12%"]
```

### How to read this diagram (a simplified flame graph drawn bottom-up)

- `handleRequest` is wide because almost all CPU time happens under it — that's expected, not a problem by itself.
- **`JSON.stringify` (45%)** and **`Intl.DateTimeFormat` constructor (18%)** are wide **leaves** — that's where CPU is actually burned.
- The second hot spot reveals a classic bug: creating an expensive formatter **inside a loop** instead of once.

---

## Code Example

### 1. Profile a whole run

```bash
# Start with profiling enabled, run load, stop with Ctrl+C (SIGINT -> profile written)
node --cpu-prof --cpu-prof-dir=./profiles src/server.js &
npx autocannon -c 50 -d 30 http://localhost:3000/reports/daily
kill -INT %1
# Open ./profiles/*.cpuprofile in Chrome DevTools or https://www.speedscope.app

# Or let clinic generate an interactive flame graph
npx clinic flame --autocannon [ -c 50 -d 30 /reports/daily ] -- node src/server.js
```

### 2. On-demand profiling in production (internal endpoint)

```javascript
// profiler.js
import { Session } from 'node:inspector/promises';
import { writeFile } from 'node:fs/promises';

let profiling = false;

export async function captureCpuProfile(durationMs = 30_000) {
  if (profiling) throw new Error('A profile is already being captured');
  profiling = true;
  const session = new Session();
  session.connect();
  try {
    await session.post('Profiler.enable');
    await session.post('Profiler.setSamplingInterval', { interval: 1_000 }); // microseconds
    await session.post('Profiler.start');
    await new Promise((resolve) => setTimeout(resolve, durationMs));
    const { profile } = await session.post('Profiler.stop');
    const file = `/tmp/cpu-${process.pid}-${Date.now()}.cpuprofile`;
    await writeFile(file, JSON.stringify(profile));
    return file;
  } finally {
    session.disconnect();
    profiling = false;
  }
}

// internal-admin.js (separate port, authenticated)
adminRouter.post('/cpu-profile', async (req, res) => {
  res.json({ file: await captureCpuProfile(Math.min(Number(req.query.ms) || 30_000, 120_000)) });
});
```

### 3. The bug from the flame graph, and the fix

```javascript
// ❌ Before: creates a formatter for every row (expensive ICU initialization)
function formatRowsSlow(rows) {
  return rows.map((row) => ({
    ...row,
    createdAt: new Intl.DateTimeFormat('en-US', { dateStyle: 'medium', timeStyle: 'short' }).format(row.createdAt),
  }));
}

// ✅ After: create once, reuse
const dateFormatter = new Intl.DateTimeFormat('en-US', { dateStyle: 'medium', timeStyle: 'short' });
function formatRows(rows) {
  return rows.map((row) => ({ ...row, createdAt: dateFormatter.format(row.createdAt) }));
}
```

### 4. Micro-benchmark to confirm (with care)

```javascript
const rows = Array.from({ length: 50_000 }, (_, i) => ({ id: i, createdAt: new Date() }));

for (const [name, fn] of [['slow', formatRowsSlow], ['fast', formatRows]]) {
  fn(rows); // warm-up for JIT
  const start = performance.now();
  fn(rows);
  console.log(name, `${(performance.now() - start).toFixed(0)} ms`);
}
```

## Code Explanation

- **`--cpu-prof`** writes the profile when the process exits (normally or via signals Node handles). `--cpu-prof-dir` controls the output location.
- **clinic flame** runs the server, applies load with autocannon, and opens an interactive flame graph highlighting hot functions.
- **Inspector-based profiler** lets you capture a profile from a running production instance without restarting it. Sampling at 1 ms has low overhead (a few percent), but still: use internal/authenticated access, one capture at a time, bounded duration.
- **The fix:** `Intl.DateTimeFormat` construction is expensive (locale data loading/ICU setup). Moving it out of the loop typically cuts that function's cost by orders of magnitude. Verify with a **warmed-up** benchmark and, more importantly, with the **same load test** that produced the profile.

---

## Real-World Example

After a release, a pricing API's CPU usage doubled. A continuous profiler's **diff flame graph** (before vs after deploy) showed a new wide frame in `lodash.cloneDeep`, called by a new middleware that deep-cloned the request context "for safety" on every request. Removing the deep clone restored CPU usage. Continuous profiling made the regression visible within minutes of the deploy.

---

## Interview Tip

- Explain that V8's profiler is **sampling-based** and how to **read a flame graph** (width = time, not chronology; look for wide plateaus).
- Know the tools: **`--cpu-prof`, DevTools, clinic.js, 0x, inspector API, continuous profilers**.
- Mention the limitation: CPU profiles don't show **I/O wait** — use tracing for that.
- Describe a **measure → hypothesize → change one thing → re-measure** loop.
