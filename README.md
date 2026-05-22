# Azure DevOps — CI/CD Pipelines

> Build production-quality CI/CD pipelines on Azure DevOps: self-hosted agents, multi-stage YAML pipelines progressing from build through test to publish and deploy, with environment approval gates.

Part of the **DMI Cohort 2** internship — [DevOps Micro Internship by Pravin Mishra](https://pravinmishra.com/dmi)

---

## Projects

| # | Project | Focus | Level |
|---|---------|-------|-------|
| [01](./01-self-hosted-agent/) | Self-Hosted Agent Setup on Azure VM | Agent pool, PAT, service | Intermediate |
| [02](./02-ci-pipeline-nodejs/) | CI Pipeline — Node.js Build + Test | YAML trigger, jobs, steps | Beginner |
| [03](./03-multi-stage-pipeline/) | Multi-Stage Pipeline — Build→Test→Publish→Deploy | Stages, environments, approvals | Intermediate |
| [04](./04-pipeline-docker-aks/) | Full Pipeline — Docker Build + Push + AKS Deploy | ACR, kubectl, Helm | Advanced |

---

## Tech Stack

- **CI/CD:** Azure Pipelines (YAML)
- **Agent:** Azure-hosted and self-hosted (Ubuntu VM)
- **Artifact storage:** Azure Artifacts / ACR
- **Deploy targets:** Azure VM, AKS

---

## Key Skills Demonstrated

- YAML pipeline syntax: `trigger`, `pool`, `stages`, `jobs`, `steps`
- Self-hosted agent registration and service setup
- Multi-stage pipeline with environment promotion and approval gates
- Conditional steps with `condition:` expressions
- Pipeline variables and variable groups (Azure Key Vault-linked)
- Docker build and push to Azure Container Registry (ACR)
- Rolling deployment to AKS with `kubectl` and Helm
