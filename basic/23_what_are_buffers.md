# Question 23: What are Buffers in Node.js?

**Difficulty:** Basic

---

## Answer

A **Buffer** is a fixed-size chunk of memory that holds **raw binary data** (bytes). Node.js uses Buffers whenever it deals with data that isn't plain JavaScript text: files, network packets, images, compressed data, encryption output.

Key facts:

- `Buffer` is a **global** in Node.js and a subclass of the standard **`Uint8Array`**. Each element is a byte (0–255).
- Buffers have a **fixed length** — you can't grow them. To combine buffers, use `Buffer.concat`.
- Buffer memory is allocated **outside the V8 JavaScript heap** for large buffers (it shows as `external`/`arrayBuffers` in `process.memoryUsage()`).
- Buffers convert to and from strings using an **encoding**: `utf8` (default), `hex`, `base64`, `base64url`, `latin1`, `ascii`, `utf16le`.

### Why not just use strings?

JavaScript strings are text in UTF-16. Binary data (a PNG image, a gzip file) isn't valid text, and converting it to a string corrupts it. Buffers keep the exact bytes.

### Creating Buffers

| Method | Description |
| --- | --- |
| `Buffer.from('hello', 'utf8')` | From a string |
| `Buffer.from([0x48, 0x69])` | From bytes |
| `Buffer.alloc(10)` | 10 bytes, **zero-filled** (safe) |
| `Buffer.allocUnsafe(10)` | 10 bytes, **not initialized** — may contain old memory data; faster, only use if you overwrite all bytes |
| `new Buffer(...)` | **Deprecated and unsafe** — never use |

---

## How it works

```mermaid
flowchart LR
    A["String 'Hi €'"] -->|"Buffer.from(str, 'utf8')"| B["Bytes: 48 69 20 E2 82 AC<br/>(6 bytes)"]
    B -->|"buf.toString('base64')"| C["'SGkg4oKs'"]
    B -->|"buf.toString('hex')"| D["'486920e282ac'"]
    B -->|"buf.toString('utf8')"| A
```

**How to read it:** the string `Hi €` is 4 characters, but in UTF-8 the euro sign takes **3 bytes**, so the Buffer is 6 bytes long. The same bytes can be represented in different encodings (base64, hex). This is why `string.length` and byte length differ.

---

## Code Example

```javascript
import { open } from 'node:fs/promises';

// Strings <-> bytes
const greeting = Buffer.from('Hi €', 'utf8');
console.log(greeting);                       // <Buffer 48 69 20 e2 82 ac>
console.log('Hi €'.length, greeting.length); // 4 6
console.log(Buffer.byteLength('Hi €'));      // 6

// Encodings
const apiKey = 'user:secret';
const basicAuth = Buffer.from(apiKey).toString('base64');
console.log(`Authorization: Basic ${basicAuth}`); // dXNlcjpzZWNyZXQ=
console.log(Buffer.from(basicAuth, 'base64').toString('utf8')); // user:secret

// Safe allocation and writing numbers (binary protocols)
const header = Buffer.alloc(6);
header.writeUInt16BE(0xCAFE, 0); // 2-byte magic number, big-endian
header.writeUInt32BE(1024, 2);   // 4-byte payload length
console.log(header);             // <Buffer ca fe 00 00 04 00>
console.log(header.readUInt32BE(2)); // 1024

// Combining chunks (e.g. from a stream)
const chunks = [Buffer.from('{"id":'), Buffer.from('42}')];
const body = JSON.parse(Buffer.concat(chunks).toString('utf8'));
console.log(body.id); // 42

// slice/subarray SHARE memory
const original = Buffer.from('abcdef');
const view = original.subarray(0, 3);
view[0] = 0x7a; // 'z'
console.log(original.toString()); // zbcdef  <- original changed too!

// Detecting file types from magic bytes
async function isPng(filePath) {
  const file = await open(filePath, 'r');
  try {
    const { buffer } = await file.read(Buffer.alloc(8), 0, 8, 0);
    return buffer.equals(Buffer.from([0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a]));
  } finally {
    await file.close();
  }
}
```

## Code Explanation

- `Buffer.from('Hi €')` encodes the string as UTF-8. `.length` is 6 bytes even though the string has 4 characters.
- **Base64** turns bytes into ASCII text so binary data can travel in JSON, headers, or URLs. It is an **encoding, not encryption** — anyone can decode it.
- `writeUInt16BE` / `writeUInt32BE` write numbers in **big-endian** byte order — used for binary network protocols and file formats.
- `Buffer.concat` joins chunks. Stream data often arrives as several Buffers; concatenate **before** decoding to text, otherwise multi-byte characters split across chunks become corrupted (or use `string_decoder` / `setEncoding('utf8')`).
- `subarray` (and the deprecated-in-spirit `slice`) return a **view on the same memory**. Modifying the view modifies the original. Use `Buffer.from(view)` to copy.
- `isPng` reads only the first 8 bytes of a file to check its **magic number** — a much safer way to validate uploads than trusting the file extension. `finally` guarantees the file handle is closed.

---

## Real-World Example

- Validating uploaded images by magic bytes.
- Computing hashes and HMAC signatures (`crypto.createHmac(...).digest()` returns a Buffer) to verify webhooks from Stripe or GitHub, using `crypto.timingSafeEqual(bufA, bufB)` to compare securely.
- Building or parsing binary protocols (Redis RESP, MQTT, custom TCP protocols).

---

## Interview Tip

- Define a Buffer as **"a fixed-size sequence of raw bytes, a subclass of Uint8Array, used for binary data."**
- Know **`alloc` vs `allocUnsafe`** and that **`new Buffer()` is deprecated** for security reasons.
- Know that **string length ≠ byte length**.
- Mention that `subarray` shares memory — a subtle bug source.
