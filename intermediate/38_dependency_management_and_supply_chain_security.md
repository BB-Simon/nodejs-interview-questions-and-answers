# Question 38: How do you manage dependencies safely in a Node.js project?

**Difficulty:** Intermediate

---

## Answer

A typical Node.js application has a handful of **direct** dependencies but hundreds or thousands of **transitive** ones (dependencies of dependencies). Every package is code that runs with your application's full permissions. Dependency management is therefore both a **maintenance** and a **security** concern.

### Key practices

**1. Reproducible installs**

- Commit **`package-lock.json`** (or `pnpm-lock.yaml` / `yarn.lock`).
- Use **`npm ci`** in CI and Docker builds — it installs exactly the lock file and fails if it's out of sync.
- Pin the Node.js version (`.nvmrc`, `engines`, Docker base image tag).

**2. Keep dependencies updated**

- Use **Dependabot** or **Renovate** to open update PRs automatically; merge small updates often instead of rare, painful big upgrades.
- Read changelogs for **major** versions (breaking changes).
- Rely on tests and CI to validate updates.

**3. Scan for known vulnerabilities**

- `npm audit` (and `npm audit fix`), GitHub Dependabot alerts, Snyk, Socket, OSV-Scanner.
- Prioritize by **reachability and exposure**: a vulnerability in a dev-only tool is less urgent than one in your HTTP parser.
- Use **`overrides`** in `package.json` to force a patched version of a transitive dependency when the parent hasn't updated yet.

**4. Defend against supply-chain attacks**

Real incidents: `event-stream` (2018, malicious code injected after a maintainer handover), `ua-parser-js` and `coa` (2021, hijacked accounts published malware), typosquatting packages (`crossenv` vs `cross-env`), and the 2025 **Shai-Hulud** worm that spread through compromised npm maintainer tokens.

- **Evaluate new packages** before adding them: maintenance activity, download counts, number of maintainers, open issues, size, install scripts.
- **Prefer fewer dependencies** — use Node.js built-ins (`fetch`, `crypto.randomUUID`, `node:test`, `util.parseArgs`, `--env-file`) where possible.
- **Disable or restrict install scripts** (`npm ci --ignore-scripts`, or pnpm's approval of build scripts), since `postinstall` scripts run arbitrary code on install.
- **Verify provenance**: `npm audit signatures`; prefer packages published with **npm provenance** attestations.
- Use a **private registry/proxy** (Verdaccio, Artifactory, GitHub Packages) in larger organizations, possibly with a policy of a minimum package age before adoption.
- Protect your own publishing: **2FA**, granular tokens, trusted publishing from CI.

**5. Separate dev and production dependencies**

`npm ci --omit=dev` for production images reduces attack surface.

**6. Remove unused dependencies**

Tools like `knip` or `depcheck` find unused packages.

---

## How it works

```mermaid
flowchart LR
    Dev["Developer adds package"] --> Review["Review: maintainers, activity,<br/>size, install scripts, license"]
    Review --> Lock["package-lock.json committed"]
    Lock --> CI["CI: npm ci --ignore-scripts<br/>npm audit --omit=dev<br/>npm audit signatures<br/>tests"]
    CI --> Image["Docker: npm ci --omit=dev<br/>non-root user"]
    Bot["Renovate / Dependabot"] -->|"update PRs"| CI
    Scan["Vulnerability alerts<br/>(GitHub, Snyk, Socket)"] --> Bot
```

---

## Code Example

### `package.json` with engines, overrides, and scripts

```json
{
  "name": "orders-api",
  "private": true,
  "type": "module",
  "engines": { "node": ">=22.12 <23" },
  "scripts": {
    "audit:prod": "npm audit --omit=dev --audit-level=high",
    "audit:signatures": "npm audit signatures",
    "deps:unused": "npx knip"
  },
  "dependencies": {
    "express": "^5.1.0",
    "pg": "^8.13.1"
  },
  "devDependencies": {
    "vitest": "^3.0.0"
  },
  "overrides": {
    "path-to-regexp": "^8.2.0"
  }
}
```

### `.npmrc` hardening

```ini
# Refuse to install when the Node.js version doesn't match "engines"
engine-strict=true
# Don't run lifecycle scripts from dependencies by default
ignore-scripts=true
# Save exact versions when adding new dependencies (optional team policy)
save-exact=true
```

### CI job (GitHub Actions)

```yaml
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci --ignore-scripts
      - run: npm audit --omit=dev --audit-level=high
      - run: npm audit signatures
      - run: npm test
```

### Renovate configuration

```json
{
  "extends": ["config:recommended"],
  "minimumReleaseAge": "3 days",
  "packageRules": [
    { "matchUpdateTypes": ["patch", "minor"], "matchDepTypes": ["devDependencies"], "automerge": true },
    { "matchUpdateTypes": ["major"], "labels": ["major-upgrade"] }
  ]
}
```

## Code Explanation

- **`engines` + `engine-strict`** make installs fail on unsupported Node versions, preventing "works on my machine" issues.
- **`overrides`** forces all packages in the tree to use a patched version of a vulnerable transitive dependency (`path-to-regexp` had ReDoS CVEs in 2024).
- **`ignore-scripts=true`** prevents dependencies' `postinstall` scripts from running automatically — a common malware vector. Packages that genuinely need build steps (native modules like `bcrypt`, `sharp` prebuilt binaries) may then need explicit rebuilds (`npm rebuild bcrypt`), so teams allowlist them deliberately.
- **`npm audit --omit=dev --audit-level=high`** fails CI only for high/critical vulnerabilities in production dependencies, keeping the signal useful.
- **`npm audit signatures`** verifies registry signatures and provenance attestations of installed packages.
- **Renovate's `minimumReleaseAge`** waits a few days before proposing new versions — most malicious releases are detected and removed by the registry within hours or days.
- **Automerge** for low-risk dev dependency updates keeps the tree fresh with little effort; majors get manual review.

---

## Real-World Example

When a popular package was compromised and a malicious version was published, teams with **lock files + `npm ci`** were unaffected until they deliberately updated; teams with **`minimumReleaseAge`** never picked up the malicious version at all. Teams that ran `npm install` with loose ranges in their Docker builds pulled the malware directly into production images.

---

## Interview Tip

- Mention **lock files + `npm ci`**, **automated updates**, **vulnerability scanning**, and **supply-chain defenses** (install scripts, provenance, package vetting).
- Use **`overrides`** for transitive fixes — a practical detail many candidates don't know.
- Emphasize **fewer dependencies** and using **Node.js built-ins** where possible.
