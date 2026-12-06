# Question 7: What are child processes in Node.js? Explain `spawn`, `exec`, `execFile`, and `fork`.

**Difficulty:** Intermediate

---

## Answer

The **`node:child_process`** module lets a Node.js program start **other processes** — any executable (e.g., `ffmpeg`, `git`, `python`, `ImageMagick`) or another Node.js script. Each child is a **separate OS process** with its own memory and its own CPU scheduling, so it runs **in parallel** with the parent.

### The four main functions

| Function | Shell? | Output | Best for |
| --- | --- | --- | --- |
| `spawn(cmd, args)` | No (by default) | **Streams** (`stdout`, `stderr`) | Long-running processes, large output (e.g., `ffmpeg`) |
| `execFile(file, args)` | No | **Buffered**, delivered at the end | Short commands with small output, safe argument passing |
| `exec(command)` | **Yes** | Buffered | Quick shell one-liners with **trusted** input only (pipes, globs) |
| `fork(modulePath)` | No | Streams + **IPC channel** | Running another **Node.js** script with `send()`/`'message'` communication |

Each has a `*Sync` version (`execSync`, `spawnSync`) that **blocks** the event loop — only for scripts/CLIs.

### Security: avoid command injection

`exec` runs the string through a shell (`/bin/sh` or `cmd.exe`). If user input is included, an attacker can inject commands:

```javascript
exec(`ls ${userInput}`); // userInput = "; rm -rf /"  -> disaster
```

Use **`execFile`** or **`spawn`** with an **arguments array** — arguments are passed directly to the program and are not interpreted by a shell.

### Buffer limits

`exec`/`execFile` buffer all output in memory, with a default `maxBuffer` of **1 MB** (since Node 12). Exceeding it kills the child and returns an error. Use `spawn` for large outputs.

---

## How it works

```mermaid
flowchart LR
    P["Parent Node.js process"] -->|"spawn / execFile"| C1["Child: ffmpeg<br/>(separate process)"]
    C1 -->|"stdout / stderr streams"| P
    P -->|"stdin stream"| C1
    P -->|"fork"| C2["Child: Node.js script<br/>(separate V8 + event loop)"]
    P <-->|"IPC channel:<br/>send() / 'message'"| C2
```

**How to read it:** `spawn`/`execFile` connect via **standard I/O streams** (pipes). `fork` additionally creates an **IPC (inter-process communication) channel** for sending JSON-serializable messages between Node processes.

---

## Code Example

### `spawn`: stream output of a long-running command

```javascript
import { spawn } from 'node:child_process';

function transcodeVideo(inputPath, outputPath) {
  return new Promise((resolve, reject) => {
    const ffmpeg = spawn('ffmpeg', ['-y', '-i', inputPath, '-vf', 'scale=1280:-2', outputPath]);

    ffmpeg.stderr.on('data', (chunk) => {
      // ffmpeg writes progress to stderr
      process.stdout.write(`.`);
    });

    ffmpeg.once('error', reject); // e.g. ENOENT: ffmpeg not installed
    ffmpeg.once('close', (code) => {
      if (code === 0) resolve(outputPath);
      else reject(new Error(`ffmpeg exited with code ${code}`));
    });
  });
}
```

### `execFile` with Promises: safe, short commands

```javascript
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';

const execFileAsync = promisify(execFile);

async function getGitCommit() {
  const { stdout } = await execFileAsync('git', ['rev-parse', '--short', 'HEAD'], { timeout: 5_000 });
  return stdout.trim();
}

console.log('Commit:', await getGitCommit());
```

### `fork`: run a Node.js worker process with IPC

```javascript
// report-child.js
process.on('message', async ({ reportId }) => {
  // heavy work in its own process
  const rows = Array.from({ length: 1e6 }, (_, i) => i).filter((n) => n % 7 === 0).length;
  process.send({ reportId, rows });
  process.exit(0);
});
```

```javascript
// parent.js
import { fork } from 'node:child_process';

const child = fork(new URL('./report-child.js', import.meta.url));

child.on('message', (result) => console.log('Report ready:', result));
child.on('exit', (code) => console.log('Child exited with', code));
child.send({ reportId: 'r-42' });
```

### Cancelling with `AbortSignal`

```javascript
const controller = new AbortController();
const child = spawn('sleep', ['60'], { signal: controller.signal });
child.on('error', (error) => console.log(error.name)); // 'AbortError'
setTimeout(() => controller.abort(), 1_000);
```

## Code Explanation

- **`spawn('ffmpeg', [...args])`** — the command and arguments are separate, so file names with spaces or special characters are safe. Progress is streamed — memory stays low even if ffmpeg prints a lot.
- `'error'` fires if the process **couldn't start** (missing binary). `'close'` fires when the process has exited **and** its stdio streams are closed — the right moment to check the exit code.
- **`execFile` + `promisify`** returns `{ stdout, stderr }`. The `timeout` option kills the child if it hangs.
- **`fork`** starts a new Node.js process running `report-child.js`. `process.send()` and `process.on('message')` exist only in forked children. Messages are serialized (JSON-like) — not shared memory.
- **`AbortSignal`** lets you kill a child process cleanly (e.g., when the HTTP client disconnects).

---

## Real-World Example

- A video platform's upload service uses `spawn('ffmpeg', ...)` to transcode videos in a background worker.
- CI tools and CLIs (like `create-react-app`, `npm` itself) spawn `git`, `npm install`, and compilers.
- Legacy systems call a Python ML script via `spawn('python3', ['predict.py'])`, streaming JSON lines in and out.

---

## Interview Tip

- Know the **four functions and when to use each**, especially **`exec` vs `execFile`** (shell vs no shell).
- Mention **command injection** and the **`maxBuffer`** limit.
- Compare with worker threads: **processes are heavier but fully isolated and can run any program**; worker threads are lighter but only run JavaScript in the same process.
