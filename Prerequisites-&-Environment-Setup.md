Complete every item on this page before executing any steps in the deployment plan.
If any prerequisite cannot be met, stop and resolve it before continuing.

---

## VM & Infrastructure

- **OS:** Ubuntu 22.04 LTS installed and running on the target VM
- **Minimum hardware specs:**
  - CPU: 2 vCPU (minimum)
  - RAM: 8GB (minimum)
  - Disk: 100GB available
- Ensure the VM has a **static IP or hostname assigned** — required for Apache `ServerName` and n8n `WEBHOOK_URL` configuration

## Network & Firewall

The following ports must be open at the network/hypervisor level **before** deployment begins.
Confirm with your infrastructure team if you do not manage the firewall yourself.

| Port | Service | Notes |
|------|---------|-------|
| 22   | SSH     | Required for deployment access |
| ex. 3000  | Apache2 | Custom port |
| ex. 5678  | n8n     | Custom port |

## Access & Credentials

- Ensure your SSH private key is available on your machine, or confirm password authentication is enabled on the VM
- Verify your account has `sudo` privileges by running `sudo whoami`; the command should return `root`
- Verify Git is installed on the VM by running `git --version`
- Clone the repository to the VM, or confirm your deploy key or credentials are ready if the repository is private

> **Repo URL:** `https://github.com/saltysquatch04/beijing-flower-inc/`

> **Target branch:** `main`

> **Clone command:** `git clone https://github.com/saltysquatch04/beijing-flower-inc/`

## Azure Requirements

- Confirm you have an active Azure subscription with permission to create resources in Azure AI Foundry
- Verify GPT-4.1 quota is available in your target Azure region
- Confirm you can sign in to the Azure Portal at [portal.azure.com](https://portal.azure.com)

> **Important:** GPT-4.1 quota requests can take time to be approved. Confirm quota availability **before** deployment day.

## Packages to Verify

Verify the following packages are already available on the VM. Install anything missing before continuing.
Apache2, MySQL, and n8n will be installed in their own pages later.

```bash
# Verify these are installed
git --version
curl --version
sudo ufw status
```

Install any missing packages with:

```bash
sudo apt update && sudo apt install -y git curl ufw
```

---

## Pre-Deployment Go/No-Go Checklist

Do not proceed to [[VM & OS Configuration]] until you complete every item below.

- [ ] Confirm you can SSH into the VM from your machine
- [ ] Verify `sudo whoami` returns `root`
- [ ] Verify the VM can reach the internet by running `curl -I https://example.com`
- [ ] Clone the repository to the VM
- [ ] Confirm the custom Apache and n8n ports are open at the network level
- [ ] Confirm Azure subscription access and GPT-4.1 quota availability in the target region