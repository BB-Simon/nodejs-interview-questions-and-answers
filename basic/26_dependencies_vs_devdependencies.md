# Question 26: What is the difference between `dependencies`, `devDependencies`, and `peerDependencies`?

**Difficulty:** Basic

---

## Answer

| Field | Meaning | Installed in production? | Examples |
| --- | --- | --- | --- |
| **`dependencies`** | Needed for the application to **run** | Yes | `express`, `pg`, `mongoose`, `zod`, `pino`, `jsonwebtoken` |
| **`devDependencies`** | Needed only for **development, testing, and building** | No (with `npm ci --omit=dev`) | `jest`, `vitest`, `supertest`, `eslint`, `prettier`, `typescript`, `@types/*` |
| **`peerDependencies`** | "My package works **with** this package, but the **host project** must install it" — used by **libraries/plugins** | Installed by the host project | A React component library declares `react` as a peer; an ESLint plugin declares `eslint` |
| **`optionalDependencies`** | Install if possible; installation failure doesn't fail `npm install` | If installable | Platform-specific native binaries |

### Why the split matters

1. **Smaller production images** — no test frameworks or linters in the Docker image.
2. **Smaller attack surface** — fewer packages in production means fewer potential vulnerabilities.
3. **Faster deployments** — less to download and install.
4. **Clear intent** — anyone reading `package.json` sees what the app needs at runtime.

### Common mistakes

- Putting `typescript` in `dependencies` when the app is compiled before deployment (it's a build tool → `devDependencies`).
- Putting a runtime package (e.g. `dotenv`, `express`) in `devDependencies`. It works locally but crashes in production with `Cannot find module`.
- A library bundling its own copy of `react` instead of declaring it as a peer → two Reacts in one app → bugs.

---

## Code Example

```bash
npm install express pg            # -> dependencies
npm install --save-dev vitest eslint supertest   # -> devDependencies (-D)
npm ci --omit=dev                 # production install: skip devDependencies
```

`package.json` for a library (plugin) using peer dependencies:

```json
{
  "name": "express-request-id-middleware",
  "version": "2.0.0",
  "type": "module",
  "exports": "./index.js",
  "peerDependencies": {
    "express": "^4.18.0 || ^5.0.0"
  },
  "devDependencies": {
    "express": "^5.1.0",
    "supertest": "^7.0.0"
  }
}
```

Multi-stage Dockerfile that keeps dev dependencies out of the final image:

```dockerfile
# Stage 1: build (needs devDependencies, e.g. TypeScript)
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: runtime (only production dependencies)
FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/index.js"]
```

## Code Explanation

- `-D` / `--save-dev` records a package under `devDependencies`.
- `npm ci --omit=dev` installs only `dependencies` (the older flag `--production` is deprecated).
- The plugin declares `express` as a **peer** with a range covering Express 4 and 5, so it uses the **app's** Express instead of installing its own copy. It also lists `express` in `devDependencies` so its own tests can run. Since npm 7, peer dependencies are installed automatically, and npm reports conflicts.
- In the Dockerfile, the build stage installs everything to compile TypeScript; the final stage installs only production dependencies and copies the compiled output. The final image is smaller and safer. `USER node` runs the app as a non-root user.

---

## Real-World Example

A team's production image shrank from **900 MB to 180 MB** after moving `jest`, `typescript`, `ts-node`, and `@types/*` to `devDependencies` and using a multi-stage build. Vulnerability scanner findings dropped too, because test tooling packages were no longer shipped.

---

## Interview Tip

- Give a **clear rule**: "If the running app imports it, it's a dependency; if only tests/build/lint use it, it's a devDependency."
- Mention **`npm ci --omit=dev`** and **multi-stage Docker builds**.
- Explain **peerDependencies** for libraries and plugins — this shows you've thought about package authoring.
