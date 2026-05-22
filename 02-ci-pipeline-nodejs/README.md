# CI Pipeline — Node.js Build and Test

## Overview

A CI pipeline triggered on every push to `main` and `feature/*` branches. Installs dependencies using `npm ci` (deterministic from lockfile), runs linting and tests with coverage, publishes results, and builds and archives the production bundle — all in a single stage.

## Key Pipeline Features

- `npm ci` (not `npm install`) — installs exact versions from `package-lock.json`
- Linting enforced before tests — fail fast on style/syntax errors
- Test results published to Azure DevOps Tests tab
- Code coverage published to Azure DevOps Summary
- Build and archive only on `main` branch — PRs run lint+test only
- `continueOnError: false` — pipeline stops if lint fails

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| `npm install` in pipeline | `npm ci` | `npm install` may update `package-lock.json`, producing inconsistent builds. `npm ci` installs exactly what is in the lockfile — reproducible, faster, and safe for CI. |
| No test results publishing | `PublishTestResults@2` task | Without published results, Azure DevOps cannot show pass/fail trends, test history, or flaky test tracking. Always publish test results in CI. |

## Key Learnings

- `npm ci` is the CI-specific install command — it deletes `node_modules` first, then installs from the lockfile exactly
- `condition: always()` on publish tasks ensures test results are published even if tests fail — you need the failure report
- `condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')` scopes build+archive to main branch only — PRs run cheaper lint+test jobs
