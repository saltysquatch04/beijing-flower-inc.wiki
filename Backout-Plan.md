This page describes the steps to take if the deployment fails and cannot be resolved.
Since the VM is provisioned fresh every time, the primary backout procedure is to
reprovision the VM and restart the deployment from the beginning.

---

## When to Trigger a Rollback

Trigger a rollback if any of the following occur:

- A component fails to install or configure correctly and cannot be resolved through troubleshooting
- The integration verification in [[System Integration & Verification]] fails and cannot be resolved
- The deployment reaches a state where it is unclear how to proceed safely

---

## Step 1: Document What Failed

Before doing anything else, record the following:

- Which deployment page and step the failure occurred on
- The exact command that was run
- The full error message or unexpected output
- Any troubleshooting steps already attempted

Keep this information for the next deployment attempt so the same issue can be
anticipated and avoided.

---

## Step 2: Stop All Running Services

If any services were started during the deployment, stop them cleanly before
reprovisioning:

```bash
# Stop Apache
sudo systemctl stop apache2

# Stop MySQL
sudo systemctl stop mysql

# Stop n8n (if it was started)
sudo docker compose stop n8n
```

---

## Step 3: Reprovision the VM

Since the VM is provisioned fresh for every deployment, the cleanest and fastest
recovery is a full reprovision rather than attempting to undo individual steps
on a partially configured machine.

1. Destroy the current VM instance through your hypervisor or cloud provider
2. Provision a fresh Ubuntu 22.04 LTS VM
3. Return to [[Prerequisites & Environment Setup]] and begin the deployment again

> **Estimated time for a full reprovision and redeployment:** ~2 hours

---

## Step 4: Address the Failure Before Retrying

Review the notes from Step 1 before starting the next deployment attempt.
Identify the root cause of the failure and confirm a resolution before proceeding
past the step where the previous attempt failed.

---

## Checklist

- [ ] Document the failure. Step, command, error message, and troubleshooting attempted
- [ ] Stop all running services cleanly
- [ ] Destroy the current VM instance
- [ ] Provision a fresh Ubuntu 22.04 LTS VM
- [ ] Review failure notes and confirm a resolution before retrying the failed step
- [ ] Return to [[Prerequisites & Environment Setup]] and restart the deployment