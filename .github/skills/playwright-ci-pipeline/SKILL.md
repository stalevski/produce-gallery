---
name: playwright-ci-pipeline
description: "Add or repair a GitHub Actions CI workflow for a Playwright + TypeScript repo. USE FOR: creating a new ci.yml/playwright.yml, adding browser or dependency caching, splitting required vs informational (external/public-target) jobs, wiring report artifacts, adding a weekly health-check cron, or debugging \"works locally, fails in CI\" runs (missing browsers, timeouts, cancelled runs). DO NOT USE FOR: Dependabot PR grouping or auto-merge (use dependabot-automerge), or app deployment pipelines."
---

# Playwright CI pipeline

The same skeleton has been reused across every Playwright repo in this workspace
(`playwright-qa-portfolio`, `parabank-qa-framework`, `produce-gallery`,
`digital-banking-app`, `insurance-app`). Start from it rather than inventing a new layout.

## Non-negotiable pieces

1. **Node from `.nvmrc`**, never a hardcoded version:
   `uses: actions/setup-node@v7` with `node-version-file: .nvmrc` and `cache: npm`.
2. **Cache Playwright browsers by exact Playwright version**, not by lockfile hash.
3. **`install-deps` only on a cache hit** - the browser binaries are cached, the OS
   libraries are not.
4. **Split required from informational.** Tests against targets you do not own
   (demo sites, public APIs) run in their own job with `continue-on-error: true` and
   still upload artifacts. They must never gate merges.
5. **`concurrency` with `cancel-in-progress: true`** grouped on `ci-${{ github.ref }}`.
6. **Least privilege**: `permissions: contents: read` at workflow level; widen per job only.
7. **Per-job `timeout-minutes`** so a hung browser cannot burn the 6h default.

## Canonical jobs

```yaml
on:
  push:
    branches: [main, master]
  pull_request:
  workflow_dispatch:
  schedule:
    - cron: '0 6 * * 1'   # weekly drift check, Monday 06:00 UTC

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run format:check
      # Playwright transpiles without typechecking - a type error passes CI green otherwise.
      - run: npm run typecheck
```

```yaml
  test-local:
    runs-on: ubuntu-latest
    needs: lint
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - name: Get Playwright version
        id: playwright-version
        run: echo "version=$(node -p "require('@playwright/test/package.json').version")" >> "$GITHUB_OUTPUT"
      - name: Cache Playwright browsers
        id: playwright-cache
        uses: actions/cache@v6
        with:
          path: ~/.cache/ms-playwright
          key: playwright-${{ runner.os }}-${{ steps.playwright-version.outputs.version }}
      - name: Install Playwright browsers
        if: steps.playwright-cache.outputs.cache-hit != 'true'
        run: npx playwright install --with-deps
      - name: Install Playwright system deps only (cache hit)
        if: steps.playwright-cache.outputs.cache-hit == 'true'
        run: npx playwright install-deps
      - run: npm run test:local
      - name: Upload report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report-local
          path: playwright-report-local/
          retention-days: 14
      - name: Upload raw results
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-test-results-local
          path: test-results-local/
          retention-days: 14
```

Upload **both** the HTML report (`if: always()`) and the raw `test-results/` JSON on
failure. The JSON is what lets an agent parse failures instead of scraping HTML.

## Pitfalls that have already cost CI time

- **Install every browser the config references.** A project list containing
  `firefox`/`webkit` fails with "Executable doesn't exist" if the workflow only
  installs `chromium`. This hit the weekly health-check workflow separately from CI
  because the two files were edited independently - grep every `playwright.config*.ts`
  for `browserName` when touching either.
- **`--with-deps` vs `install-deps`**: the cache-hit branch needs the latter; using
  `install --with-deps` on every run throws away the cache benefit.
- **Keep the cron job's step list in sync with the main e2e job.** A scheduled run is
  the only thing that catches external rot; if it silently drifts, you lose the signal.
- **`npm run verify` (one command, one exit code) beats a list of separate steps** for
  the local suite - it is harder for a reviewer or agent to run only the fast half.
- **Serial specs must stay serial in CI.** A suite with `workers: 1` locally but
  `workers` unset in CI will flake on shared file-backed fixtures (lowdb/SQLite).
  Assert the config, not the workflow, controls this.

## Verification before declaring done

1. `npx tsc --noEmit` (or the repo's `typecheck`) - a green workflow with a type error
   is the most common silent regression.
2. Run the workflow's non-CI steps locally: `npm ci`, `npm run lint`, `npm run format:check`,
   then the same test command the job uses.
3. If you changed browser projects, confirm each referenced browser is installed by the
   workflow file, and check the scheduled workflow too.
