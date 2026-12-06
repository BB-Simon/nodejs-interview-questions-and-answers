# Question 34: How do you manage configuration across development, staging, and production environments?

**Difficulty:** Intermediate

---

## Answer

Configuration is everything that **varies between deployments**: database URLs, credentials, feature flags, log levels, external service endpoints, timeouts, pool sizes. Good configuration management means:

1. **Config lives outside the code** (Twelve-Factor App, factor III) — the **same build artifact** (e.g., one Docker image) is promoted from staging to production with different configuration.
2. **One validated, typed config module** — the rest of the code never reads `process.env` directly.
3. **Fail fast at startup** if required configuration is missing or invalid.
4. **Secrets are handled differently from ordinary config:**
   - Stored in a **secret manager** (AWS Secrets Manager, GCP Secret Manager, HashiCorp Vault, Kubernetes Secrets with encryption, Doppler, 1Password).
   - Never committed to Git, never baked into Docker images, never logged.
   - **Rotatable** without code changes.
5. **Sensible defaults for development**, but **no silent defaults for production-critical values** (e.g., don't default `JWT_SECRET` to `"secret"`).
6. **Feature flags** for behavior changes, so you can enable features gradually and roll back without redeploying.

### Layers of configuration (typical precedence, highest first)

1. Environment variables set by the platform (Kubernetes, ECS, CI).
2. Secrets injected at runtime from a secret manager.
3. `.env` file (local development only).
4. Defaults in code (safe, non-secret values only).

### `NODE_ENV`

`NODE_ENV=production` should mean "optimized, production-safe behavior" (libraries like Express use it for caching templates and hiding error details). **Don't** use it as your environment name (staging vs production) — use a separate variable like `APP_ENV` or `DEPLOY_ENV`. Staging should run with `NODE_ENV=production` so it behaves like production.

---

## How it works

```mermaid
flowchart LR
    A["Secret manager<br/>(Vault / AWS SM)"] -->|"injected at deploy<br/>or fetched at startup"| E["process.env"]
    B["Platform env vars<br/>(K8s ConfigMap, CI)"] --> E
    C[".env file<br/>(local dev only)"] -->|"node --env-file"| E
    E --> V["config.js<br/>schema validation (Zod)<br/>type coercion, defaults"]
    V -->|"invalid"| X["Crash at startup<br/>with clear error"]
    V -->|"valid"| F["Frozen, typed config object"]
    F --> G["App modules import config"]
```

**How to read it:** all sources end up in `process.env`. A single module validates and converts them once, at startup. If anything is wrong, the app refuses to start — far better than failing on the first customer request.

---

## Code Example

```javascript
// src/config.js
import { z } from 'zod';

const booleanString = z
  .enum(['true', 'false', '1', '0'])
  .transform((value) => value === 'true' || value === '1');

const schema = z
  .object({
    NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
    APP_ENV: z.enum(['local', 'staging', 'production']).default('local'),
    PORT: z.coerce.number().int().min(1).max(65535).default(3000),
    LOG_LEVEL: z.enum(['fatal', 'error', 'warn', 'info', 'debug', 'trace']).default('info'),

    DATABASE_URL: z.string().url(),
    DB_POOL_MAX: z.coerce.number().int().min(1).max(100).default(10),
    REDIS_URL: z.string().url(),

    JWT_SECRET: z.string().min(32, 'JWT_SECRET must be at least 32 characters'),
    PAYMENT_API_KEY: z.string().min(1),
    PAYMENT_API_TIMEOUT_MS: z.coerce.number().int().positive().default(5_000),

    CORS_ORIGINS: z
      .string()
      .default('http://localhost:5173')
      .transform((value) => value.split(',').map((origin) => origin.trim())),

    FEATURE_NEW_CHECKOUT: booleanString.default('false'),
  })
  .superRefine((env, ctx) => {
    if (env.APP_ENV === 'production' && env.CORS_ORIGINS.some((o) => o.includes('localhost'))) {
      ctx.addIssue({ code: 'custom', path: ['CORS_ORIGINS'], message: 'localhost is not allowed in production' });
    }
  });

function loadConfig() {
  const result = schema.safeParse(process.env);
  if (!result.success) {
    const problems = result.error.issues.map((i) => `  - ${i.path.join('.')}: ${i.message}`).join('\n');
    // Print variable NAMES and problems only — never values (they may be secrets)
    console.error(`Invalid configuration:\n${problems}`);
    process.exit(1);
  }

  const env = result.data;
  return Object.freeze({
    nodeEnv: env.NODE_ENV,
    appEnv: env.APP_ENV,
    isProduction: env.NODE_ENV === 'production',
    port: env.PORT,
    logLevel: env.LOG_LEVEL,
    db: Object.freeze({ url: env.DATABASE_URL, poolMax: env.DB_POOL_MAX }),
    redis: Object.freeze({ url: env.REDIS_URL }),
    auth: Object.freeze({ jwtSecret: env.JWT_SECRET }),
    payment: Object.freeze({ apiKey: env.PAYMENT_API_KEY, timeoutMs: env.PAYMENT_API_TIMEOUT_MS }),
    cors: Object.freeze({ origins: env.CORS_ORIGINS }),
    features: Object.freeze({ newCheckout: env.FEATURE_NEW_CHECKOUT }),
  });
}

export const config = loadConfig();
```

Usage:

```javascript
import { config } from './config.js';

const pool = new pg.Pool({ connectionString: config.db.url, max: config.db.poolMax });

app.post('/checkout', (req, res, next) =>
  config.features.newCheckout ? newCheckoutHandler(req, res, next) : legacyCheckoutHandler(req, res, next),
);
```

Kubernetes deployment (config + secrets):

```yaml
env:
  - name: NODE_ENV
    value: production
  - name: APP_ENV
    value: staging
  - name: DB_POOL_MAX
    valueFrom:
      configMapKeyRef: { name: orders-api-config, key: dbPoolMax }
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef: { name: orders-api-secrets, key: databaseUrl }
```

Local development:

```bash
cp .env.example .env    # fill in local values; .env is in .gitignore
node --env-file=.env --watch src/index.js
```

## Code Explanation

- **Zod schema** documents every variable, converts strings to numbers/booleans/arrays, and applies defaults only where safe.
- **`booleanString`** avoids the classic bug where `"false"` is truthy.
- **No default for secrets** (`JWT_SECRET`, `PAYMENT_API_KEY`, `DATABASE_URL`) — missing values stop the app at startup.
- **`superRefine`** adds cross-field rules (e.g., no localhost CORS in production).
- **Error output** lists variable names and problems, **not values**, so secrets aren't printed to logs.
- **`Object.freeze`** prevents runtime mutation; the nested structure (`config.db.url`) groups related settings.
- **Feature flag** `FEATURE_NEW_CHECKOUT` toggles behavior per environment. For per-user or percentage rollouts, teams use services like LaunchDarkly, Unleash, or OpenFeature.
- **Kubernetes:** non-sensitive values come from a ConfigMap, sensitive values from a Secret (ideally synced from a secret manager via External Secrets Operator).

---

## Real-World Example

A staging deploy accidentally used the **production** database URL because a developer copied an `.env` file. Writes from QA tests appeared in production data. After the incident, the team: removed all `.env` files from servers, moved secrets to AWS Secrets Manager with per-environment IAM permissions (staging pods physically **cannot** read production secrets), and added a startup check that `APP_ENV` matches the database's environment tag.

---

## Interview Tip

- Mention the **Twelve-Factor** principle: **same build, different config**.
- Emphasize **validation at startup**, **secrets in a secret manager**, **no secret defaults**, and **never logging values**.
- Clarify **`NODE_ENV` vs environment name** — a subtle point that shows real experience.
- Mention **feature flags** as part of configuration strategy.
