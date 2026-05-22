# Pipeline — Docker Build + Push to ACR + Deploy to AKS

## Overview

A two-stage pipeline that builds a Docker image, pushes it to Azure Container Registry (ACR), and deploys it to AKS using Helm. The image is tagged with the pipeline build number — providing a precise, traceable version for every deployment.

## Prerequisites

- ACR instance created: `dmiregistry.azurecr.io`
- AKS cluster running with ACR attached: `az aks update --attach-acr`
- Service connections in Azure DevOps:
  - `acr-service-connection` — Docker Registry type → Azure Container Registry
  - `azure-service-connection` — Azure Resource Manager type
- Helm chart at `./helm/epicbook`

## Setup Service Connections

Azure DevOps → Project Settings → Service Connections:

1. **New → Docker Registry → Azure Container Registry**
   - Name: `acr-service-connection`
   - Subscription + ACR: select your registry

2. **New → Azure Resource Manager → Service Principal (automatic)**
   - Name: `azure-service-connection`
   - Scope: subscription or resource group

## Image Tagging Strategy

Every run produces two tags:
- `$(Build.BuildNumber)` — e.g. `20260521.3` — immutable, traceable
- `latest` — always points to the most recent build

The Helm chart is upgraded with the specific build number tag — not `latest`. This ensures rollbacks are precise.

---

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| Deploying `latest` tag to AKS | Deploy with `$(Build.BuildNumber)` tag | `latest` is mutable — it always points to the newest image. In a rollback, `latest` still pulls the broken image. A specific build number tag is immutable and enables reliable rollback. |
| `kubectl apply -f` for every deploy | `helm upgrade --install` | `kubectl apply` requires managing YAML manifests manually. Helm provides versioned releases, rollback (`helm rollback`), value overrides, and templating — the correct tool for production Kubernetes deployments. |
| Storing kubeconfig in a pipeline variable | `az aks get-credentials` in pipeline step | A kubeconfig stored in a pipeline variable can be exposed in logs. `az aks get-credentials` retrieves it dynamically using the Azure service connection — no static secrets to manage. |

---

## Key Learnings

- `az aks update --attach-acr` grants the AKS managed identity pull access to ACR — no Docker registry secret needed in Kubernetes
- `kubectl rollout status --timeout=5m` blocks the pipeline until the deployment completes or fails — it catches broken deployments that `helm upgrade` alone would not
- Helm's `--install` flag on `upgrade` makes it idempotent: first run installs, subsequent runs upgrade
- `$(Build.BuildNumber)` is Azure DevOps' auto-generated unique ID per pipeline run — use it as the image tag for traceability
