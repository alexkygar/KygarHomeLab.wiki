# Automated Deployment Architecture (Git + Webhook)

This document outlines the automated deployment workflow for managing Docker containers on this host using GitHub and `adnanh/webhook`.

---

## Overview

Whenever changes are pushed to the `main` branch of this repository, GitHub triggers an automated webhook request to the Docker host. The host receives the payload, verifies the signature, pulls the latest compose configuration, and updates running containers with zero manual intervention.

```
┌─────────────┐        Git Push         ┌─────────────┐
│             │ ──────────────────────> │             │
│   GitHub    │                         │ Docker Host │
│ Repository  │  HTTP Post (Webhook)    │    (LXC)    │
│             │ ──────────────────────> │             │
└─────────────┘                         └──────┬──────┘
                                               │
                                      Triggers Script
                                               │
                                               ▼
                                      ┌─────────────────┐
                                      │  git pull       │
                                      │  docker compose │
                                      └─────────────────┘
```

---

## System Architecture & Setup

### 1. Webhook Engine (`adnanh/webhook`)
* **Service:** `webhook.service` running as a systemd background service.
* **Port:** `9000` (Reverse-proxied via Traefik with TLS).
* **Config Location:** `/etc/webhook/hooks.json`

### 2. File Structure on Host
* **Repository Path:** `/opt/docker-stacks/`
* **Deployment Script:** `/opt/docker-stacks/deploy.sh`

---

## Configuration Files

### `hooks.json`
Defines the endpoint rules and signature validation for incoming GitHub webhooks:

```json
[
  {
    "id": "redeploy-stacks",
    "execute-command": "/opt/docker-stacks/deploy.sh",
    "command-working-directory": "/opt/docker-stacks",
    "trigger-rule": {
      "match": {
        "type": "value",
        "value": "YOUR_SHARED_SECRET_TOKEN",
        "parameter": {
          "source": "header",
          "name": "X-Hub-Signature-256"
        }
      }
    }
  }
]
```

### Deployment Script (`deploy.sh`)
Automates resetting local tracking, pulling updated images, applying changes, and performing image cleanup:

```bash
#!/bin/bash
set -e

# Navigate to project root
cd /opt/docker-stacks

# Force pull latest changes from main branch
git fetch origin main
git reset --hard origin/main

# Pull updated container images and deploy changes
docker compose pull
docker compose up -d --remove-orphans

# Prune unused images to reclaim storage space
docker image prune -f
```

---

## GitHub Webhook Settings

To link the repository to this deployment pipeline, configure the following under **Repository Settings > Webhooks**:

* **Payload URL:** `https://webhook.kygar.net/hooks/redeploy-stacks`
* **Content Type:** `application/json`
* **Secret:** *(Matches `YOUR_SHARED_SECRET_TOKEN` defined in `hooks.json`)*
* **Events:** Just the `push` event.

---


## Run webhook as a Systemd Service
```bash
nano /etc/systemd/system/webhook.service
```

```bash
[Unit]
Description=GitHub Webhook Deployment Runner
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/bin/webhook -hooks /etc/webhook/hooks.json -port 9000 -verbose
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now webhook
```


## Maintenance & Troubleshooting

### Check Webhook Service Status
```bash
systemctl status webhook
```

### View Live Deployment Logs
```bash
journalctl -u webhook -f
```

### Test Deployment Manually
To test the deployment script manually from the LXC console:
```bash
/opt/docker-stacks/deploy.sh
```


---

## Authentication Setup (GitHub Deploy Keys)

To allow the LXC host to pull changes automatically without requiring passwords or personal access tokens, authentication is handled via a dedicated, read-only **SSH Deploy Key**.

### 1. Generate SSH Key on Host
In the LXC container console:
```bash
ssh-keygen -t ed25519 -C "proxmox-docker-lxc"
# Press Enter for default path and empty passphrase
```

### 2. Add Public Key to GitHub
Display and copy the public key:
```bash
cat /root/.ssh/id_ed25519.pub
```
1. Go to your repository on GitHub -> **Settings** > **Deploy keys**.
2. Click **Add deploy key**.
3. Set Title to `Proxmox Docker LXC`, paste the key, and leave **"Allow write access" unchecked**.

### 3. Switch Remote URL & Verify
Update the repository origin to use SSH format and test the connection:
```bash
cd /opt/docker-stacks
git remote set-url origin git@github.com:YOUR_USERNAME/YOUR_REPO.git
ssh -T git@github.com # Type 'yes' when prompted
```