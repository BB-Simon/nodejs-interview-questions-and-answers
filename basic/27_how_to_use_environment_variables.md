# Question 27: What are environment variables, and how do you use them in Node.js?

**Difficulty:** Basic

---

## Answer

**Environment variables** are key-value pairs provided by the operating system (or a container platform) to a process. Node.js exposes them through **`process.env`**.

They are used to configure an application **without changing code**, which is one of the principles of the **Twelve-Factor App** methodology:

- Database URLs, Redis URLs
- API keys and secrets
- Port numbers
- Log levels
- Feature flags
- Environment name (`NODE_ENV=production`)

The same build (e.g., the same Docker image) can run in development, staging, and production with different environment variables.

### Important facts

- Values are **always strings** (or `undefined`). `PORT=3000` gives `'3000'`; `DEBUG=false` gives the string `'false'`, which is **truthy**.
- **Never commit secrets** to Git. Use a `.env` file locally (added to `.gitignore`) and a secret manager in production (AWS Secrets Manager, Vault, Kubernetes Secrets, GitHub Actions secrets).
- **Validate configuration at startup** and fail fast if something required is missing.
- `NODE_ENV=production` changes behavior of many libraries (Express disables detailed error pages and enables view caching).

### Loading `.env` files

- **Node.js 20.6+:** built-in `node --env-file=.env app.js` (and `--env-file-if-exists` in newer versions).
- **Node.js 21.7+:** `process.loadEnvFile()` from code.
- Older versions: the `dotenv` package.

---

## Code Example

`.env` (local only, **not committed**):

```bash
NODE_ENV=development
PORT=3000
DATABASE_URL=postgres://app:app@localhost:5432/orders
JWT_SECRET=change-me-locally-only-at-least-32-characters
ENABLE_CACHE=true
```

`.env.example` (committed, documents required variables without real values):

```bash
NODE_ENV=
PORT=
DATABASE_URL=
JWT_SECRET=
ENABLE_CACHE=
```

`src/config.js` — one central, validated config module:

```javascript
// src/config.js
function required(name) {
  const value = process.env[name];
  if (value === undefined || value === '') {
    throw new Error(`Missing required environment variable: ${name}`);
  }
  return value;
}

function toInt(name, fallback) {
  const raw = process.env[name];
  if (raw === undefined) return fallback;
  const parsed = Number.parseInt(raw, 10);
  if (Number.isNaN(parsed)) throw new Error(`${name} must be an integer, got "${raw}"`);
  return parsed;
}

function toBool(name, fallback = false) {
  const raw = process.env[name];
  if (raw === undefined) return fallback;
  return ['true', '1', 'yes'].includes(raw.toLowerCase());
}

export const config = Object.freeze({
  env: process.env.NODE_ENV ?? 'development',
  isProduction: process.env.NODE_ENV === 'production',
  port: toInt('PORT', 3000),
  databaseUrl: required('DATABASE_URL'),
  jwtSecret: required('JWT_SECRET'),
  enableCache: toBool('ENABLE_CACHE'),
});
```

`src/index.js`:

```javascript
import { config } from './config.js';
import express from 'express';

const app = express();
app.get('/health', (req, res) => res.json({ status: 'ok', env: config.env }));

app.listen(config.port, () => {
  console.log(`Listening on ${config.port} (cache ${config.enableCache ? 'on' : 'off'})`);
});
```

Run it:

```bash
node --env-file=.env src/index.js
# or set variables directly (Linux/macOS)
PORT=4000 NODE_ENV=production node src/index.js
```

## Code Explanation

- `required()` throws at startup if a variable is missing, so the app **fails fast** with a clear message instead of failing later with a confusing database error.
- `toInt()` and `toBool()` convert strings to the correct types. Without `toBool`, `ENABLE_CACHE=false` would be truthy.
- `Object.freeze` prevents accidental modification of the config at runtime.
- Importing `config` everywhere (instead of reading `process.env` all over the codebase) gives one place to see and validate all settings. Many teams use a schema library like **Zod** or **envalid** for this.
- `--env-file=.env` loads variables before the app starts. Variables already set in the real environment take precedence.

---

## Real-World Example

In Kubernetes, configuration is injected from a ConfigMap and secrets from a Secret:

```yaml
env:
  - name: NODE_ENV
    value: production
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: orders-db
        key: url
```

The same Docker image is promoted from staging to production; only the environment changes.

---

## Interview Tip

- Mention **values are strings**, **never commit secrets**, **validate at startup**, and **centralize config**.
- Mention the built-in **`--env-file`** flag — it shows up-to-date knowledge.
- Don't log the full `process.env` — it may leak secrets into log systems.
