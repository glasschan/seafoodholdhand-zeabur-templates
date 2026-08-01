# Multica for Zeabur

One-click deploy [Multica](https://github.com/multica-ai/multica) on Zeabur.

[![Deploy on Zeabur](https://zeabur.com/button.svg)](https://seafoodholdhand.com/recommends/zeabur-multica/)

## Architecture

```
[Zeabur LB] → Caddy Gateway (:3000)
                   ├─ /health     → backend:8080
                   ├─ /readyz     → backend:8080
                   ├─ /ws         → backend:8080
                   ├─ /api/*      → backend:8080
                   ├─ /auth/*     → backend:8080
                   ├─ /uploads/*  → backend:8080
                   └─ /*          → frontend:3000
```

4 services: PostgreSQL 18 (pgvector) → Backend (Go) → Frontend (Next.js) → Caddy Gateway

## Why Caddy?

Prebuilt frontend images can't bake runtime env vars like `NEXT_PUBLIC_WS_URL`. Caddy solves this by putting everything behind one domain — WebSocket, API, and web all share the same origin. No CORS issues, no cross-origin WebSocket problems.

## Login

Only a **domain** is required to deploy — no email service needed. Log in with your email and get the 6-digit verification code:

- **Default (no email service):** check Backend service logs for `[DEV] Verification code for`
- **With Resend (recommended):** after deploy, go to **Zeabur Dashboard → Backend → Variables**, add `RESEND_API_KEY` + `RESEND_FROM_EMAIL`, restart the Backend service, and codes are emailed to you

## After Deployment

```bash
# Install CLI
brew install multica-ai/tap/multica

# Configure — both URLs point to the same domain
multica setup self-host \
  --server-url https://your-multica-domain.zeabur.app \
  --app-url https://your-multica-domain.zeabur.app
```

## Create by SEAFOODHOLDHAND

[seafoodholdhand.com](https://seafoodholdhand.com)
