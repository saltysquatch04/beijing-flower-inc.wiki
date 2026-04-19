This page covers the initial configuration of a freshly provisioned Ubuntu 22.04 LTS VM.
Complete these steps before installing any application components.

---

## Set the Hostname

Set a hostname that identifies this machine. It can be anything descriptive.

```bash
sudo hostnamectl set-hostname <your-hostname>
```

Verify the change took effect:

```bash
hostnamectl
```

---

## Clone the Repository (if not already done)

Clone the project repository to `/opt/<project>`. This directory will be referenced
by both the Frontend Deployment and n8n configuration steps later.

```bash
sudo git clone https://github.com/saltysquatch04/beijing-flower-inc.git /opt/<project>
```

Verify the clone succeeded and the expected directories are present:

```bash
ls /opt/<project>
```

You should see the `frontend/`, `backend/`, and `esp32/` directories.

---

## Configure the Firewall

Enable `ufw` and open only the ports required by Apache and n8n.
Replace `[APACHE_PORT]` and `[N8N_PORT]` with the actual port numbers confirmed
with the dev team in the Prerequisites step.

```bash
# Allow SSH so you don't lock yourself out
sudo ufw allow 22/tcp

# Allow Apache and n8n ports
sudo ufw allow [APACHE_PORT]/tcp
sudo ufw allow [N8N_PORT]/tcp

# Enable the firewall
sudo ufw enable
```

Verify the rules are active:

```bash
sudo ufw status verbose
```

The output should list port 22, `[APACHE_PORT]`, and `[N8N_PORT]` as `ALLOW`.

> **Warning:** Do not run `sudo ufw enable` before allowing port 22.
> Enabling the firewall without an SSH rule will lock you out of the VM.

---

## Verify the Setup

Run the following checks before moving to the next page.

```bash
# Confirm OS version
lsb_release -a

# Confirm hostname
hostnamectl

# Confirm firewall status
sudo ufw status verbose

# Confirm repo is cloned
ls /opt/<project>
```

---

## Checklist

Do not proceed to [[Apache2 Installation & Configuration]] until every item below is complete.

- [ ] Run the full system update and reboot
- [ ] Set the hostname and verify it with `hostnamectl`
- [ ] Clone the repository to `/opt/<project>` and confirm all expected directories are present
- [ ] Configure `ufw` with SSH, Apache, and n8n ports open and verify with `sudo ufw status verbose`