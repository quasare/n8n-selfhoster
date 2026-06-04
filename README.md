# n8n on Render

Self-hosted n8n using Render's Blueprint system with managed PostgreSQL.

## Deploy

1. Push this repo to GitHub
2. In Render dashboard: **New → Blueprint**
3. Connect GitHub, select this repo, click **Deploy Blueprint**
4. Once live, copy your `.onrender.com` URL and set `WEBHOOK_URL` in the service's **Environment** tab

## Before 30 days (free tier expiry)

Update both `plan` fields in `render.yaml` and push:

```yaml
services:
  - plan: starter        # was: free

databases:
  - plan: basic-256mb    # was: free
```

## Upgrade n8n

Change the image tag in `render.yaml` and push:

```yaml
image:
  url: docker.io/n8nio/n8n:X.X.X
```
