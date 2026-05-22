# Multi-Stage Pipeline — Build → Test → Publish → Deploy

## Overview

A four-stage Azure Pipeline that gates each promotion: code must build before it can be tested, tests must pass before staging deploy, and staging must succeed before production — with a manual approval gate on the production environment.

## Stage Flow

```
[1] Build ──→ [2] Test ──→ [3] Publish (Staging) ──→ [4] Deploy (Production)
                                                          ↑
                                              Manual approval required
```

## Configure Environment Approvals

In Azure DevOps Portal:
1. Pipelines → Environments → `production`
2. **Approvals and checks** → Add → **Approvals**
3. Add required approvers
4. Set timeout (e.g. 24 hours)

When the pipeline reaches Stage 4, it pauses and emails approvers. The pipeline resumes only after approval.

## Set Pipeline Variables

In Azure DevOps → Pipelines → Edit → Variables:

| Variable | Value | Secret? |
|----------|-------|---------|
| `STAGING_HOST` | staging-server-ip | No |
| `PROD_HOST` | production-server-ip | No |

---

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| No `dependsOn` between stages | `dependsOn: PreviousStage` + `condition: succeeded()` | Without explicit dependencies, stages run in parallel. The test stage must depend on build; deploy must depend on test. |
| No environment in deployment job | `environment: production` on deployment job | Environments unlock approval gates, deployment history, and resource tracking in Azure DevOps. Regular jobs cannot use approval checks. |
| Secrets in pipeline YAML | Pipeline variables marked as secret | Never put passwords, tokens, or keys in `azure-pipelines.yml`. Use Azure DevOps secret variables or link a variable group to Azure Key Vault. |

---

## Key Learnings

- `deployment` job type (not `job`) is required to use environment-based approval gates
- `condition: succeeded('StageName')` explicitly gates a stage on a named predecessor — safer than implicit ordering
- Environment approvals create an audit trail: who approved what, when — essential for regulated industries
- `dependsOn: []` makes a stage run in parallel (no dependency) — omit to use Azure DevOps' default sequential execution when stages depend on each other
