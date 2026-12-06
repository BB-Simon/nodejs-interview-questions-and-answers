# Question 16: What is the difference between `module.exports` and `exports`?

**Difficulty:** Basic

---

## Answer

In CommonJS, every module has a `module` object. **`module.exports` is the value that `require()` returns.**

`exports` is just a **shortcut variable** that initially points to the **same object** as `module.exports`:

```javascript
let exports = module.exports; // conceptually, at the start of every CJS module
```

So:

- **Adding properties** to `exports` works, because you are modifying the shared object: `exports.add = add;`
- **Reassigning** `exports` breaks the link: `exports = { add }` only changes the local variable. `module.exports` is still the original empty object, so `require` returns `{}`.

**Rule:** if you want to export a single function, class, or a new object, assign to **`module.exports`**. Use `exports.name = ...` only to add properties.

> This question applies to **CommonJS only**. ES Modules use `export` / `export default` and have no `exports` object.

---

## How it works

Node.js wraps every CommonJS file in a function before running it (the **module wrapper**):

```javascript
(function (exports, require, module, __filename, __dirname) {
  // your module code here
});
```

It calls the wrapper with `exports` set to `module.exports`. When your module finishes, `require()` returns **`module.exports`** — never the `exports` variable.

```mermaid
flowchart LR
    subgraph Start["At start of module"]
        E1["exports"] --> O1["{ } shared object"]
        M1["module.exports"] --> O1
    end
    subgraph After["After exports = { add }"]
        E2["exports"] --> O3["{ add } new object<br/>(ignored)"]
        M2["module.exports"] --> O2["{ } original object<br/>(returned by require)"]
    end
```

**How to read it:** at first both names point to one object. Reassigning `exports` makes it point to a new object, but `require` still returns what `module.exports` points to.

---

## Code Example

```javascript
// ✅ logger.cjs — adding properties via exports works
exports.info = (message) => console.log(`[INFO] ${message}`);
exports.error = (message) => console.error(`[ERROR] ${message}`);
```

```javascript
// ✅ UserService.cjs — exporting a class: must use module.exports
class UserService {
  constructor(db) {
    this.db = db;
  }

  async findById(id) {
    return this.db.users.find((user) => user.id === id) ?? null;
  }
}

module.exports = UserService;
```

```javascript
// ❌ broken.cjs — reassigning exports breaks the link
exports = {
  greet: () => 'hello',
};
```

```javascript
// app.cjs
const logger = require('./logger.cjs');
const UserService = require('./UserService.cjs');
const broken = require('./broken.cjs');

logger.info('App started');                       // [INFO] App started
const service = new UserService({ users: [{ id: 1, name: 'Ava' }] });
service.findById(1).then((user) => logger.info(user.name)); // [INFO] Ava
console.log(broken);                              // {}  <- surprise!
```

### Mixing both (another pitfall)

```javascript
exports.helper = () => 'helper';
module.exports = { main: () => 'main' };
// require() returns { main }; "helper" is lost because module.exports was replaced
```

## Code Explanation

- In `logger.cjs`, `exports.info = ...` mutates the shared object, so `require` returns `{ info, error }`.
- In `UserService.cjs`, we want `require` to return the **class itself**, so we must assign `module.exports = UserService`.
- In `broken.cjs`, `exports = {...}` only rebinds a local variable. The module returns the original empty object `{}`.
- In the mixing example, replacing `module.exports` discards anything previously attached through `exports`.

---

## Real-World Example

Many older Express codebases have files like `routes/users.js` that end with `module.exports = router;`. If a developer writes `exports = router;` instead, `app.use('/users', require('./routes/users'))` receives `{}` and Express throws `Router.use() requires a middleware function but got a Object`. Knowing this difference helps you debug that error quickly.

---

## Interview Tip

- One-line answer: **"`exports` is a reference to `module.exports`; `require` returns `module.exports`, so never reassign `exports`."**
- Mention the **module wrapper function** — it explains *why* `exports`, `require`, `module`, `__filename`, and `__dirname` exist in every CommonJS file.
- Mention that ES Modules replace this with `export` syntax.
