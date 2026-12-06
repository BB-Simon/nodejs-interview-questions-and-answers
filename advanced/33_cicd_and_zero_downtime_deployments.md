# Question 33: How do you design a CI/CD pipeline and achieve zero-downtime deployments for Node.js services?

**Difficulty:** Advanced

---

## Answer

### CI/CD goals

- **Continuous Integration (CI):** every change is automatically built, linted, type-checked, tested, and scanned, giving fast feedback and a deployable artifact.
- **Continuous Delivery/Deployment (CD):** that artifact is promoted through environments (staging → production) automatically or with an approval, safely and repeatably.

### A solid pipeline for a Node.js service

1. **Install:** `npm ci` with dependency caching; pinned Node version.
2. **Static checks:** ESLint, Prettier check, TypeScript `tsc --noEmit`.
3. **Tests:** unit tests; integration tests with real dependencies (Testcontainers/services); contract tests for APIs/events.
4. **Security:** `npm audit` / Snyk / Socket, secret scanning (gitleaks), SAST (CodeQL/Semgrep), license checks.
5. **Build image** once (immutable artifact tagged with the commit SHA), scan it (Trivy), sign it (cosign) and generate an SBOM.
6. **Deploy to staging** → run smoke tests/E2E → (optional manual approval).
7. **Progressive production rollout** (rolling, blue-green, or canary) with automated health/SLO checks.
8. **Automatic rollback** on failure signals.
9. **Post-deploy verification** and release markers in dashboards.

**Build once, deploy many:** the exact same image moves through environments; only configuration changes.

### Zero-downtime deployment strategies

| Strategy | How | Pros | Cons |
| --- | --- | --- | --- |
| **Rolling update** | Replace instances gradually (`maxUnavailable: 0`, `maxSurge: 1+`) | Default in Kubernetes; no extra capacity needed | Two versions run simultaneously; slower rollback |
| **Blue-green** | Deploy full new environment (green), switch traffic at once, keep blue for instant rollback | Instant switch and rollback | Double capacity during deploy; DB changes still must be compatible |
| **Canary** | Send 1% → 5% → 25% → 100% of traffic to the new version, analyzing metrics at each step | Limits blast radius; data-driven | Needs traffic splitting (service mesh, Argo Rollouts, Flagger, ALB weights) and good metrics |
| **Feature flags** | Deploy code dark, enable features separately | Decouples deploy from release; instant kill switch | Flag debt; needs a flag system |

### What makes zero downtime actually work

1. **Graceful shutdown** in the app (handle SIGTERM, drain connections, close resources).
2. **Readiness probes** so new instances only get traffic when ready; old instances stop receiving traffic before shutdown (plus a small `preStop` delay for endpoint propagation).
3. **Backward-compatible changes**: during a rolling/canary deploy, **old and new versions run at the same time** and share the same database, queues, and caches.
4. **Database migrations using expand/contract (parallel change):**
   - **Expand:** add new columns/tables (nullable or with defaults), deploy code that writes both old and new.
   - **Migrate:** backfill data in batches.
   - **Switch:** deploy code that reads the new structure.
   - **Contract:** remove old columns in a **later** release.
   - Never rename/drop a column in the same deploy that stops using it.
5. **API and event compatibility:** additive changes only; consumers tolerant of unknown fields; versioning for breaking changes.
6. **Cache/serialization compatibility:** new code must read entries written by old code (and vice versa) — or version cache keys.
7. **Automated rollback criteria:** error rate, p99 latency, saturation (event loop lag), business KPIs.

---

## How it works

```mermaid
flowchart LR
    PR["Pull request"] --> CI["CI: lint, typecheck,<br/>unit + integration tests,<br/>audit, secret scan"]
    CI --> IMG["Build image once<br/>tag = git SHA<br/>scan + sign + SBOM"]
    IMG --> STG["Deploy to staging<br/>run migrations (expand)<br/>smoke + E2E tests"]
    STG --> APR{"Approval /<br/>automated gate"}
    APR --> C1["Canary 5%"]
    C1 --> AN1{"Error rate, p99,<br/>ELU within SLO?"}
    AN1 -->|yes| C2["25% then 100%"]
    AN1 -->|no| RB["Automatic rollback"]
    C2 --> AN2{"Healthy?"}
    AN2 -->|yes| DONE["Release complete<br/>(contract migration in a later release)"]
    AN2 -->|no| RB
```

```mermaid
sequenceDiagram
    participant K8s as Kubernetes
    participant New as New pod (v2)
    participant LB as Service / LB
    participant Old as Old pod (v1)

    K8s->>New: start v2 (maxSurge)
    New->>New: warm up, connect DB/Redis
    K8s->>New: readiness probe OK
    K8s->>LB: add v2 to endpoints
    K8s->>LB: remove v1 from endpoints
    K8s->>Old: preStop sleep 5s, then SIGTERM
    Old->>Old: stop accepting, finish in-flight requests, close pools
    Old-->>K8s: exit 0 (before terminationGracePeriodSeconds)
```

---

## Code Example

### 1. GitHub Actions pipeline

```yaml
# .github/workflows/ci-cd.yml
name: ci-cd
on:
  push: { branches: [main] }
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: test }
        ports: ["5432:5432"]
        options: --health-cmd "pg_isready" --health-interval 5s --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version-file: .nvmrc, cache: npm }
      - run: npm ci
      - run: npm run lint && npm run typecheck
      - run: npm test -- --coverage
        env: { TEST_DATABASE_URL: "postgres://postgres:test@localhost:5432/postgres" }
      - run: npm audit --omit=dev --audit-level=high

  build-and-deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions: { contents: read, id-token: write, packages: write }
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with: { registry: ghcr.io, username: "${{ github.actor }}", password: "${{ secrets.GITHUB_TOKEN }}" }
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: ghcr.io/acme/orders-api:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
      - name: Scan image
        uses: aquasecurity/trivy-action@0.28.0
        with: { image-ref: "ghcr.io/acme/orders-api:${{ github.sha }}", severity: "HIGH,CRITICAL", exit-code: "1" }
      - name: Deploy (GitOps)
        run: ./scripts/bump-image-tag.sh staging ${{ github.sha }}   # Argo CD syncs the change
```

### 2. Kubernetes rolling update + graceful termination

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: orders-api }
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxUnavailable: 0, maxSurge: 2 }   # never drop below full capacity
  minReadySeconds: 10                                     # new pod must stay ready 10s before continuing
  template:
    spec:
      terminationGracePeriodSeconds: 40
      containers:
        - name: api
          image: ghcr.io/acme/orders-api:3f1c9e2
          readinessProbe: { httpGet: { path: /health/ready, port: 3000 }, periodSeconds: 3 }
          lifecycle:
            preStop:
              exec: { command: ["sleep", "5"] }   # let endpoint removal propagate (requires a sleep binary)
```

(For distroless images without `sleep`, use the newer `preStop: { sleep: { seconds: 5 } }` lifecycle handler (Kubernetes 1.30+), or implement the delay in the app's SIGTERM handler.)

### 3. Canary with Argo Rollouts and automated analysis

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: { name: orders-api }
spec:
  strategy:
    canary:
      steps:
        - setWeight: 5
        - analysis: { templates: [{ templateName: error-rate-and-latency }] }
        - setWeight: 25
        - pause: { duration: 10m }
        - setWeight: 100
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata: { name: error-rate-and-latency }
spec:
  metrics:
    - name: error-rate
      interval: 1m
      failureLimit: 1
      successCondition: result[0] < 0.01
      provider:
        prometheus:
          address: http://prometheus:9090
          query: |
            sum(rate(http_request_duration_seconds_count{app="orders-api",version="canary",status_code=~"5.."}[2m]))
            / sum(rate(http_request_duration_seconds_count{app="orders-api",version="canary"}[2m]))
```

### 4. Expand/contract migration example (renaming `name` → `full_name`)

```javascript
// Release 1 (expand): add column, write both, read old
// migration
await db.query('ALTER TABLE customers ADD COLUMN IF NOT EXISTS full_name TEXT');
// code
await db.query('UPDATE customers SET name = $2, full_name = $2 WHERE id = $1', [id, fullName]);

// Backfill job (batches, throttled, idempotent)
let lastId = 0;
for (;;) {
  const { rows } = await db.query(
    `UPDATE customers SET full_name = name
      WHERE id IN (SELECT id FROM customers WHERE id > $1 AND full_name IS NULL ORDER BY id LIMIT 1000)
      RETURNING id`,
    [lastId],
  );
  if (rows.length === 0) break;
  lastId = Math.max(...rows.map((r) => r.id));
  await new Promise((r) => setTimeout(r, 100)); // avoid overloading the primary/replicas
}

// Release 2 (switch): read full_name, still write both
// Release 3 (contract): stop writing name; later migration drops the column
await db.query('ALTER TABLE customers DROP COLUMN name');
```

## Code Explanation

- **CI job** uses a real PostgreSQL service for integration tests, caches npm, and fails on high-severity vulnerabilities.
- **Image tagged with the commit SHA** = immutable, traceable artifact. Build cache (`type=gha`) speeds up builds. Trivy blocks vulnerable images. **GitOps** (Argo CD/Flux) applies the new tag declaratively.
- **Rolling update** with `maxUnavailable: 0` keeps full capacity; `minReadySeconds` catches pods that crash shortly after starting.
- **`preStop` delay + app graceful shutdown** prevent dropped requests while endpoints update.
- **Canary analysis** queries Prometheus: if the canary's 5xx ratio exceeds 1%, Argo Rollouts aborts and rolls back automatically.
- **Expand/contract** keeps every intermediate state compatible with **both** versions running during the rollout. The backfill runs in small batches with pauses to avoid long locks and replication lag.

---

## Real-World Example

A team deployed a release that renamed a column and updated the code in the same deploy. During the 4-minute rolling update, old pods (expecting the old column) threw errors for ~30% of requests. After adopting expand/contract migrations, canary releases with automated error-rate analysis, and graceful shutdown, they went from monthly "deploy windows" to 20+ production deploys per day with no user-visible downtime.

---

## Interview Tip

- Describe the **pipeline stages** and **build-once/promote** principle.
- Compare **rolling, blue-green, canary**, and **feature flags**.
- Stress that zero downtime requires **graceful shutdown, readiness probes, and backward-compatible DB/API changes (expand/contract)**.
- Mention **automated rollback based on SLO metrics** — what distinguishes senior answers.
