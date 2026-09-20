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