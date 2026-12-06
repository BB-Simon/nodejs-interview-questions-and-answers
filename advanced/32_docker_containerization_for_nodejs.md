# Question 32: How do you containerize a Node.js application for production with Docker? What are the best practices?

**Difficulty:** Advanced

---

## Answer

A production Node.js container should be **small, secure, reproducible, fast to build, and behave correctly under an orchestrator** (signals, health checks, resource limits).

### Best practices

**Image construction**

1. **Pin the base image** to a specific Node.js LTS version (e.g., `node:22.12-bookworm-slim` or by digest). Avoid `latest`.
2. **Choose a slim base:** `-slim` (Debian) is a safe default; `-alpine` is smaller but uses **musl libc** (some native modules behave differently or need rebuilding); **distroless** (`gcr.io/distroless/nodejs22`) has no shell or package manager — very small attack surface.
3. **Multi-stage builds:** install dev dependencies and compile (TypeScript/bundling) in a build stage; copy only production artifacts to the runtime stage.
4. **Layer caching:** copy `package.json` + lock file first, run `npm ci`, **then** copy source — dependency layers are reused when only code changes. Use BuildKit cache mounts for the npm cache.
5. **`npm ci --omit=dev`** for runtime dependencies, from the lock file.
6. **`.dockerignore`** to exclude `node_modules`, `.git`, `.env`, tests, local artifacts (smaller context, no secret leaks).

**Security**

7. **Run as non-root** (`USER node`); read-only root filesystem where possible.
8. **No secrets in images** (not in `ENV`, not in layers, not in build args). Inject at runtime; use BuildKit `--secret` for private registry tokens during builds.
9. **Scan images** (Trivy, Grype, Docker Scout) and rebuild regularly for base image patches.
10. **Minimal packages** — no compilers, curl, or shells in the final image if you can avoid them.

**Runtime behavior**

11. **Signals:** run `node` directly as the main process (exec form `CMD ["node", "dist/server.js"]`), not via `npm start` or a shell, so **SIGTERM** reaches Node. Node as PID 1 doesn't get default signal handlers for SIGTERM/SIGINT — your app must handle them (or use `--init`/`tini`, which also reaps zombie processes).
12. **Graceful shutdown** within the orchestrator's grace period.
13. **Memory:** set `--max-old-space-size` relative to the container limit (e.g., ~75%), leaving headroom for non-heap memory.
14. **CPU:** a Node process mainly uses one core for JS; size CPU requests accordingly and scale with replicas; `UV_THREADPOOL_SIZE` if thread-pool heavy.
15. **Health checks:** liveness/readiness endpoints (Kubernetes probes) — Docker `HEALTHCHECK` is mainly for plain Docker/Compose.
16. **Logs to stdout/stderr** in JSON.
17. **`NODE_ENV=production`**.

---

## How it works

```mermaid
flowchart LR
    subgraph Build["Stage 1: build (node:22-slim)"]
        A["COPY package*.json"] --> B["npm ci (all deps)<br/>cached layer"]
        B --> C["COPY src, tsconfig"]
        C --> D["npm run build -> dist/"]
        D --> E["npm prune --omit=dev"]
    end
    subgraph Runtime["Stage 2: runtime (distroless / slim)"]
        F["COPY --from=build node_modules (prod only)"]
        G["COPY --from=build dist/"]
        H["USER nonroot"]
        I["CMD node dist/server.js<br/>(PID 1 receives SIGTERM)"]
    end
    E --> F
    D --> G
    F --> H --> I
```

**How to read it:** the heavy build stage (compilers, dev dependencies, source) is discarded. The final image contains only Node.js, production dependencies, and compiled code — often 3–10× smaller and with far fewer vulnerabilities.

---

## Code Example

### `.dockerignore`

```text
node_modules
npm-debug.log
.git
.github
.env*
coverage
dist
test
*.md
Dockerfile*
docker-compose*.yml
```

### Multi-stage `Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1.7

############################
# Stage 1: build
############################
FROM node:22.12-bookworm-slim AS build
WORKDIR /app
ENV CI=true

# 1) Dependencies first (cached unless package files change)
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

# 2) Source and build
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

# 3) Remove dev dependencies, keep production node_modules
RUN npm prune --omit=dev

############################
# Stage 2: runtime
############################
FROM gcr.io/distroless/nodejs22-debian12:nonroot AS runtime
WORKDIR /app
ENV NODE_ENV=production

COPY --from=build --chown=nonroot:nonroot /app/node_modules ./node_modules
COPY --from=build --chown=nonroot:nonroot /app/dist ./dist
COPY --from=build --chown=nonroot:nonroot /app/package.json ./package.json

EXPOSE 3000
# Distroless nodejs images use "node" as the entrypoint; pass the script and flags
CMD ["--enable-source-maps", "dist/server.js"]
```

Alternative runtime stage with a slim Debian image (has a shell for debugging, uses `tini`):

```dockerfile
FROM node:22.12-bookworm-slim AS runtime
RUN apt-get update && apt-get install -y --no-install-recommends tini && rm -rf /var/lib/apt/lists/*
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --from=build --chown=node:node /app/package.json ./
USER node
EXPOSE 3000
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "--enable-source-maps", "dist/server.js"]
```

### Kubernetes container spec (runtime settings)

```yaml
containers:
  - name: api
    image: registry.example.com/orders-api@sha256:3f1c...   # immutable digest
    ports: [{ containerPort: 3000 }]
    env:
      - { name: NODE_OPTIONS, value: "--max-old-space-size=384" }   # limit 512Mi
      - { name: UV_THREADPOOL_SIZE, value: "8" }
    resources:
      requests: { cpu: "250m", memory: "512Mi" }
      limits: { memory: "512Mi" }
    securityContext:
      runAsNonRoot: true
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
      capabilities: { drop: ["ALL"] }
    readinessProbe: { httpGet: { path: /health/ready, port: 3000 }, periodSeconds: 5 }
    livenessProbe: { httpGet: { path: /health/live, port: 3000 }, periodSeconds: 10, failureThreshold: 6 }
    volumeMounts:
      - { name: tmp, mountPath: /tmp }     # writable scratch space with a read-only root FS
volumes:
  - name: tmp
    emptyDir: {}
```

### Build and scan in CI

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t registry.example.com/orders-api:1.42.0 --push .
trivy image --severity HIGH,CRITICAL --exit-code 1 registry.example.com/orders-api:1.42.0
```

## Code Explanation

- **Layer ordering:** copying only `package.json`/`package-lock.json` before `npm ci` means dependency installation is cached across builds where only source changed — builds drop from minutes to seconds. `--mount=type=cache` keeps the npm cache between builds without storing it in the image.
- **`npm prune --omit=dev`** removes TypeScript, test frameworks, linters before copying `node_modules` to the runtime stage.
- **Distroless `nonroot`** image: no shell, no package manager, runs as a non-root user; the image's entrypoint is `node`, so `CMD` passes the script and flags. Because there's no shell, `docker exec` debugging is limited — some teams use `-slim` + `tini` (second variant) for easier troubleshooting.
- **`tini`** as PID 1 forwards signals properly and reaps zombie processes (relevant if you spawn child processes).
- **`--enable-source-maps`** makes stack traces point to TypeScript source lines.
- **Kubernetes spec:** immutable image digest; memory limit with `--max-old-space-size` at ~75%; non-root, read-only root filesystem, no capabilities; a writable `emptyDir` for `/tmp`; separate readiness and liveness probes.
- **Multi-arch builds** (`amd64` + `arm64`) support Graviton/Apple Silicon; **Trivy** fails the pipeline on high/critical vulnerabilities.

---

## Real-World Example

A team's original image (`FROM node:latest`, `COPY . .`, `npm install`, `CMD npm start`) was **1.3 GB**, contained a committed `.env` file in an early layer, ran as root, and ignored SIGTERM (npm didn't forward it), causing 30-second shutdowns and dropped requests on every deploy. The rebuilt image (multi-stage, distroless, `.dockerignore`, exec-form CMD) was **140 MB**, had 90% fewer CVEs, built in 40 s instead of 4 min thanks to caching, and shut down gracefully in ~3 s.

---

## Interview Tip

- Cover **multi-stage builds, layer caching, `npm ci`, `.dockerignore`, non-root, no secrets, image scanning**.
- Explain **PID 1 and signal handling** (exec form, `tini`, graceful shutdown) — a frequent production pitfall.
- Mention **memory flags vs container limits**, **probes**, and **slim vs alpine vs distroless** trade-offs.
