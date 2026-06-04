---
name: n8n-render-deploy-design
description: Design spec for deploying self-hosted n8n to Render using Postgres Blueprint
metadata:
  type: project
---

# n8n Render Deployment Design

**Date:** 2026-06-03
**Reference:** https://render.com/docs/deploy-n8n

## Goal

Create a minimal Git repository that deploys a self-hosted n8n instance to Render via Render's Blueprint system, using managed PostgreSQL for workflow data storage.

## Decisions Made

| Decision | Choice | Reason |
|----------|--------|--------|
| Storage | Render Postgres | Free to start, enables zero-downtime deploys and future scaling |
| n8n version | Pinned (2.23.2) | Deliberate upgrades; a bad release won't silently break workflows |
| Starting plan | Free | Evaluate before committing to paid; must upgrade both services within 30 days |
| Webhooks | Yes — `WEBHOOK_URL` placeholder included | Workflows will need to receive incoming HTTP triggers |
| Repo delivery | Local files only | User pushes to their own GitHub account |

## Repository Structure

```
n8n-render/           (or current working dir)
├── render.yaml       — Render Blueprint config
└── README.md         — Deploy instructions and upgrade reminder
```

No build step, no custom Dockerfile. Render pulls the official `n8nio/n8n` image directly.

## render.yaml

```yaml
services:
  - type: web
    plan: free
    runtime: image
    name: n8n
    image:
      url: docker.io/n8nio/n8n:2.23.2   # bump this tag to upgrade n8n

    envVars:
      - key: N8N_ENCRYPTION_KEY
        generateValue: true
      - key: WEBHOOK_URL
        sync: false                       # set in Render dashboard after first deploy
      - key: DB_TYPE
        value: postgresdb
      - key: DB_POSTGRESDB_DATABASE
        fromDatabase:
          name: n8n-db
          property: database
      - key: DB_POSTGRESDB_HOST
        fromDatabase:
          name: n8n-db
          property: host
      - key: DB_POSTGRESDB_PASSWORD
        fromDatabase:
          name: n8n-db
          property: password
      - key: DB_POSTGRESDB_USER
        fromDatabase:
          name: n8n-db
          property: user

databases:
  - name: n8n-db
    plan: free
```

`sync: false` on `WEBHOOK_URL` means Render won't block the deploy waiting for it.

## Deploy Steps

1. Push this repo to GitHub
2. In the Render dashboard: **New → Blueprint**
3. Connect GitHub and select this repo
4. Name the blueprint and click **Deploy Blueprint**
5. After the service is live, copy the `.onrender.com` URL and set `WEBHOOK_URL` in the service's Environment tab
6. **Before 30 days:** update both `plan` fields in `render.yaml` to paid tiers (`starter` for web service, `basic-256mb` for Postgres) and push to trigger redeployment

## Upgrade Path (Before 30-Day Free Tier Expiry)

```yaml
services:
  - plan: starter        # was: free

databases:
  - plan: basic-256mb    # was: free
```

Push the change — Render Blueprint sync handles the rest.

## Out of Scope

- Custom n8n nodes or plugins (can be added later via a custom Dockerfile)
- Authentication / SSO configuration
- Horizontal scaling / queue mode (requires paid plan + additional config)
- CI/CD automation for version bumps
