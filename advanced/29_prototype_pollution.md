# Question 29: What is prototype pollution, how can it be exploited in Node.js, and how do you prevent it?

**Difficulty:** Advanced

---

## Answer

### Background: prototypes

Almost every JavaScript object inherits from **`Object.prototype`**. When you read `obj.isAdmin` and `obj` has no own property `isAdmin`, JavaScript looks it up the **prototype chain**. If someone adds `isAdmin` to `Object.prototype`, **every object** in the process suddenly "has" `isAdmin`.

### What prototype pollution is

**Prototype pollution** is a vulnerability where attacker-controlled input modifies `Object.prototype` (or another shared prototype) through keys like **`__proto__`**, **`constructor.prototype`**, or **`prototype`**. It typically happens in code that **recursively merges, clones, or sets nested paths** from user input:

```javascript
merge({}, JSON.parse('{"__proto__": {"isAdmin": true}}'));
({}).isAdmin; // true — every object is now "admin"
```

`JSON.parse` creates `__proto__` as a normal **own** property; the vulnerability appears when a naive merge **assigns** `target['__proto__'] = ...`, which invokes the `__proto__` setter or walks into `Object.prototype`.

### Why it's dangerous in Node.js

Because the polluted prototype is **process-wide** and long-lived:

- **Authorization bypass:** `if (user.isAdmin)` becomes true for users without that property.
- **Denial of service:** polluting `toString`, `hasOwnProperty`, or other properties crashes code paths everywhere.
- **Remote code execution (RCE) via gadgets:** libraries read options from objects that inherit polluted properties. Known historic gadget chains include template engines (polluting options like `outputFunctionName` in older EJS versions) and `child_process` options (`shell`, `env`, `NODE_OPTIONS` combined with `spawn`) to execute commands.
- **Logic corruption:** default config values silently changed for all requests.

Historic vulnerable packages: `lodash` (`merge`, `defaultsDeep`, `set`, `zipObjectDeep` before 4.17.x fixes), `jquery.extend`, `hoek`, `minimist`, `set-value`, `dot-prop`, `object-path`, query-string parsers.

### Prevention (defense in depth)

1. **Avoid deep-merging user input**. Validate input against a **strict schema** (Zod/AJV) that only allows known keys — unknown keys (including `__proto__`) are rejected or stripped.
2. **Block dangerous keys** in any merge/set/path utility: `__proto__`, `constructor`, `prototype`.
3. **Use prototype-less objects** for dictionaries: `Object.create(null)`, or better, **`Map`**.
4. **Check own properties** with `Object.hasOwn(obj, key)` instead of `obj[key]` or `in`.
5. **Freeze the prototype** at startup: `Object.freeze(Object.prototype)` (test thoroughly; some libraries break).
6. **Run Node with `--disable-proto=delete`** (or `throw`) to remove the `__proto__` accessor entirely.
7. **Keep dependencies updated** and scan (`npm audit`, Snyk, Socket).
8. When passing options to sensitive APIs (`spawn`, template rendering), build **fresh objects with explicit fields**, possibly with a null prototype.

---

## How it works

```mermaid
flowchart TD
    A["POST /settings<br/>{ '__proto__': { 'isAdmin': true } }"] --> B["express.json(): JSON.parse<br/>creates own key '__proto__'"]
    B --> C["naive deepMerge(userSettings, body)"]
    C --> D["target['__proto__'] is Object.prototype<br/>merge writes isAdmin there"]
    D --> E["Object.prototype.isAdmin = true"]
    E --> F["Every object now inherits isAdmin"]
    F --> G["Later request: if (req.user.isAdmin)<br/>-> true for ALL users"]
    F --> H["Library gadget reads polluted option<br/>-> DoS or RCE"]
```

**How to read it:** the payload itself is harmless JSON. The vulnerability is in the **merge** that treats `__proto__` as a normal path segment, walking into the shared prototype. From then on, the whole process is affected — not just the attacker's request.

---

## Code Example

### 1. The vulnerable pattern

```javascript
// ❌ Naive recursive merge
function deepMergeUnsafe(target, source) {
  for (const key in source) {
    if (typeof source[key] === 'object' && source[key] !== null) {
      if (!target[key]) target[key] = {};
      deepMergeUnsafe(target[key], source[key]); // target['__proto__'] === Object.prototype!
    } else {
      target[key] = source[key];
    }
  }
  return target;
}

const payload = JSON.parse('{"__proto__": {"isAdmin": true}}');
deepMergeUnsafe({}, payload);

const regularUser = { name: 'Liam' };
console.log(regularUser.isAdmin); // true  <- every object is polluted
delete Object.prototype.isAdmin;  // cleanup for the demo
```

### 2. A safe merge

```javascript
const FORBIDDEN_KEYS = new Set(['__proto__', 'constructor', 'prototype']);

function isPlainObject(value) {
  if (value === null || typeof value !== 'object') return false;
  const proto = Object.getPrototypeOf(value);
  return proto === Object.prototype || proto === null;
}

export function deepMergeSafe(target, source, depth = 0) {
  if (depth > 20) throw new Error('Object too deeply nested');
  for (const key of Object.keys(source)) {          // own enumerable keys only
    if (FORBIDDEN_KEYS.has(key)) continue;           // drop dangerous keys
    const value = source[key];
    if (isPlainObject(value)) {
      const next = Object.hasOwn(target, key) && isPlainObject(target[key]) ? target[key] : {};
      target[key] = deepMergeSafe(next, value, depth + 1);
    } else {
      target[key] = value;
    }
  }
  return target;
}
```

### 3. Best: validate with a strict schema (no merge of unknown keys at all)

```javascript
import { z } from 'zod';

const settingsSchema = z
  .object({
    theme: z.enum(['light', 'dark']).optional(),
    notifications: z
      .object({ email: z.boolean().optional(), sms: z.boolean().optional() })
      .strict()
      .optional(),
  })
  .strict(); // rejects "__proto__", "constructor", and any other unknown key

app.patch('/settings', authenticate, async (req, res) => {
  const parsed = settingsSchema.safeParse(req.body);
  if (!parsed.success) return res.status(400).json({ error: 'Invalid settings' });
  const updated = await settingsRepo.update(req.user.id, parsed.data);
  res.json(updated);
});
```

### 4. Process-level hardening

```javascript
// At the very top of the entry file (after imports that need to patch prototypes, if any)
Object.freeze(Object.prototype);
Object.freeze(Array.prototype);
Object.freeze(Function.prototype);
```

```bash
# Remove the __proto__ accessor entirely
node --disable-proto=delete server.js
```

### 5. Safer dictionaries and option objects

```javascript
// Dictionary keyed by user input: no prototype -> no inherited properties
const counts = Object.create(null);
counts[userSuppliedKey] = (counts[userSuppliedKey] ?? 0) + 1;

// Or simply use Map
const countsMap = new Map();

// Explicit options for sensitive APIs: don't spread untrusted objects into them
import { spawn } from 'node:child_process';
const child = spawn('convert', [inputPath, outputPath], {
  shell: false,
  env: { PATH: process.env.PATH }, // explicit, minimal environment
});

// Own-property checks
if (Object.hasOwn(req.user, 'isAdmin') && req.user.isAdmin === true) { /* ... */ }
```

## Code Explanation

- **Unsafe merge:** `for...in` iterates the own key `__proto__` created by `JSON.parse`. `target['__proto__']` returns `Object.prototype` (via the accessor), and the recursive call writes `isAdmin` onto it. After that, `regularUser.isAdmin` is `true` via inheritance.
- **Safe merge:** iterates only **own** keys (`Object.keys`), **skips** `__proto__`/`constructor`/`prototype`, only recurses into **plain objects**, and limits depth (also mitigating stack-exhaustion DoS).
- **Schema validation** is the strongest control for request bodies: only known fields pass, so a pollution payload is rejected at the boundary.
- **Freezing prototypes** turns pollution attempts into no-ops (or `TypeError`s in strict mode). Some older libraries modify built-in prototypes, so test before enabling.
- **`--disable-proto=delete`** removes the `__proto__` getter/setter from `Object.prototype`, closing the most common vector (`constructor.prototype` paths must still be blocked by code).
- **`Object.create(null)` / `Map`** avoid inherited properties entirely; **explicit options objects** for `spawn` prevent polluted defaults like `shell` or `env` from being inherited.

---

## Real-World Example

Several real RCE chains combined prototype pollution with gadgets: e.g., polluting template-engine options so that rendering any page executed attacker code, or polluting `child_process` options so a later `spawn` call ran with an attacker-controlled `shell`/`NODE_OPTIONS`. In one bug-bounty report against a Node.js SaaS, a "save dashboard layout" endpoint deep-merged JSON from the client with an old `lodash.merge`; polluting `Object.prototype.isAdmin` granted admin access to every session until the process restarted. Upgrading lodash, adding schema validation, and running with `--disable-proto=delete` closed it.

---

## Interview Tip

- Explain **prototype chain lookup** and **why pollution is process-wide** in Node.js.
- Show the **vulnerable merge** and how `__proto__` reaches `Object.prototype`.
- Mention **impact beyond auth bypass**: DoS and **RCE gadgets**.
- List **layered defenses**: schema validation, key blocking, `Object.create(null)`/`Map`, `Object.hasOwn`, freezing prototypes, `--disable-proto`, dependency updates.
