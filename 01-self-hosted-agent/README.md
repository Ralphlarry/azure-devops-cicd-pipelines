# Self-Hosted Azure Pipelines Agent on Ubuntu VM

## Overview

A self-hosted agent runs pipeline jobs on infrastructure you control — useful when Microsoft-hosted agents can't reach your private network, don't have the right tools installed, or you need persistent state between runs. This guide sets up a self-hosted agent on an Ubuntu VM as a systemd service.

## Prerequisites

- Azure DevOps organisation and project
- Ubuntu VM (Azure VM, EC2, or on-premises)
- Personal Access Token (PAT) with **Agent Pools (Read & Manage)** scope

## Step-by-Step

### 1. Create an Agent Pool in Azure DevOps

Azure DevOps Portal → Organization Settings → Agent Pools → **New Agent Pool**
- Type: Self-hosted
- Name: `dmi-selfhosted`
- Grant access permission to all pipelines: ✓

### 2. Generate a PAT

Azure DevOps Portal → User Settings → Personal Access Tokens → **New Token**
- Scopes: **Agent Pools (Read & Manage)**
- Expiration: 90 days (renew before expiry)

### 3. Connect to the VM and download the agent

```bash
ssh azureuser@<VM_PUBLIC_IP>

# Create a dedicated directory for the agent
mkdir -p ~/azagent && cd ~/azagent

# Download the latest agent (check https://github.com/microsoft/azure-pipelines-agent/releases for current version)
curl -o vsts-agent-linux-x64.tar.gz \
  https://vstsagentpackage.azureedge.net/agent/3.236.1/vsts-agent-linux-x64-3.236.1.tar.gz

tar -zxf vsts-agent-linux-x64.tar.gz
```

### 4. Configure the agent

```bash
./config.sh \
  --url https://dev.azure.com/YOUR_ORGANISATION \
  --auth pat \
  --token YOUR_PAT_TOKEN \
  --pool dmi-selfhosted \
  --agent $(hostname) \
  --acceptTeeEula
```

### 5. Install as a systemd service

```bash
sudo ./svc.sh install azureuser
sudo ./svc.sh start
sudo ./svc.sh status
```

### 6. Verify the agent is online

Azure DevOps Portal → Organization Settings → Agent Pools → `dmi-selfhosted`

The agent should appear with status **Online**.

### 7. Use the agent in a pipeline

```yaml
pool:
  name: dmi-selfhosted
```

---

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| Running the agent interactively with `./run.sh` | Install as systemd service with `./svc.sh install` | `./run.sh` stops when the SSH session closes. A systemd service survives reboots and disconnects. `./svc.sh start/stop/status` manages it like any other system service. |
| PAT with full access scope | PAT scoped to **Agent Pools (Read & Manage)** only | Least-privilege principle — the agent only needs permission to register itself. A full-access PAT is a significant security risk if the token is exposed. |
| Agent running as root | `./svc.sh install azureuser` (non-root user) | Running the agent as root gives every pipeline job root access to the VM. Always run the agent as a dedicated non-root user. |

---

## Key Learnings

- Self-hosted agents persist tool installations between runs — Docker images, npm packages, and build caches survive across pipeline executions
- The PAT is only used during agent registration — after that, the agent communicates with Azure DevOps using a generated credential stored in `.credentials`
- `sudo ./svc.sh status` shows the systemd service state — equivalent to `systemctl status vsts.agent.*`
- For production, use a managed identity on an Azure VM instead of a PAT — no token rotation required
