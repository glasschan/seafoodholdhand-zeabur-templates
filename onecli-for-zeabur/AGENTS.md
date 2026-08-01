# AGENTS.md — OneCLI template

## Purpose

One-click Zeabur deploy template for [OneCLI](https://github.com/onecli/onecli) — open-source credential gateway and vault for AI agents. Agents get placeholder keys; the gateway swaps in real credentials on outbound HTTP calls. Deliverable is `onecli.yaml`; `README.md` is deploy notes + architecture diagram.

## Ownership

Owned by SEAFOODHOLDHAND. Repo-wide rules live in the root `AGENTS.md`.

## Local Contracts

### Services (2)

| Service | Image | Role |
|---------|-------|------|
| PostgreSQL | `postgres:18-alpine` | DB (agents, encrypted secrets, audit logs) |
| onecli | `ghcr.io/onecli/onecli:latest` | App; `domainKey: PUBLIC_DOMAIN` |

> **postgres 18+ volume rule:** 18+ moved PGDATA to `/var/lib/postgresql/<major>/docker`, so the `pg-data` volume **must** mount at the parent `/var/lib/postgresql` (NOT `/var/lib/postgresql/data` — that path makes the image refuse to start with *"there appears to be PostgreSQL data in: /var/lib/postgresql/data (unused mount/volume)"*, docker-library/postgres#37/#1259). Do not mount at the old data path.
>
> **Use alpine, not trixie (hard-won):** the official onecli `docker/docker-compose.yml` pins `postgres:18-alpine`. We previously used `18-trixie` (the 18 default base), but OneCLI's fresh-DB Prisma `migrate deploy` fails on trixie with `P3009` on the `1_add_audit_source` migration (while `0_init` is recorded as applied → permanent `P3008`/`P3009` crash loop). On `18-alpine` the same migrations apply cleanly (`All migrations have been successfully applied`). Pinned by e2e retest 2026-08-01. Stay on alpine unless the official compose changes.

### Single image, two processes, two ports

`ghcr.io/onecli/onecli:latest` bundles:
- **Next.js dashboard** on port `10254` (UI, agent/secret management) — port-id `web`
- **Rust gateway** on port `10255` (transparent credential-injection proxy, MITM HTTPS) — port-id `gateway`
- **Prisma migrations** run automatically via entrypoint on container start
- **`SECRET_ENCRYPTION_KEY`** auto-generated on first start, persisted to `/app/data/` (AES-256-GCM)

Both ports are HTTP and exposed by the onecli service. Volume `onecli-data` mounts `/app/data`.

### Critical: the encryption-key volume

`SECRET_ENCRYPTION_KEY` lives only in `/app/data/`. **Losing this volume makes every stored secret unrecoverable.** Do not remove or change the `onecli-data` volume.

### Auth modes (driven by NEXTAUTH_SECRET)

- Empty `NEXTAUTH_SECRET` → single-user/local mode, no login (dashboard opens directly). **This is the deploy default.**
- `NEXTAUTH_SECRET` set → Google OAuth multi-user mode, **but only together with `GOOGLE_CLIENT_ID` + `GOOGLE_CLIENT_SECRET`**.

> **Auth is all-or-nothing.** The app's middleware (`proxy.ts`) explicitly guards: if `NEXTAUTH_SECRET` is set but `GOOGLE_CLIENT_ID` is empty, **every page redirects to `/setup-error?code=oauth-misconfigured`**. So never set the secret alone (e.g. don't default it to `${PASSWORD}` the way some other apps do — that bricks this dashboard). Default all three to `""`; deployers who want OAuth set all three together in the Dashboard, then restart.

### ⚠️ Production security stance (intentional, documented choice)

**The deploy default is single-user/local mode: the dashboard opens with no login on a public URL.** For a credential vault this is unsafe to expose on the public internet — anyone reaching the dashboard domain can read/manage every stored key. We (SEAFOODHOLDHAND) chose to ship this default anyway because:

- Local mode is the **only** working zero-input default (the all-or-nothing auth rule means we can't auto-secure with just `${PASSWORD}`).
- Forcing OAuth at deploy time would break true one-click deploy and conflicts with the official-template "domains only" convention.

**Mitigation (required, surfaced to the deployer):** every readme — English `spec.readme` and all 5 localized readmes — carries a prominent `⚠️ Security` section instructing the deployer to, before storing real secrets, **either** (a) lock the dashboard behind Google OAuth (set all three auth vars + restart) **or** (b) keep the dashboard on a private/non-public domain. The gateway domain being public is fine — it authenticates per-agent. If you ever weaken or remove these readme warnings, you must replace them with an equivalent safeguard; do not ship silent no-auth-on-public-vault.

`AUTH_TRUST_HOST=true` is required because the app sits behind Zeabur's proxy.

### `spec.variables` — domains only (Outline/Plane convention)

Per the official Zeabur template convention (see Outline, Plane), `spec.variables` declares **only deployer-required inputs** — here just the two domains:

```yaml
spec.variables: [PUBLIC_DOMAIN (DOMAIN), GATEWAY_DOMAIN (DOMAIN)]
```

Everything else is an **env default** on the service, not a user-facing variable:
- `NEXTAUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` → `default: ""` on the onecli service (set via Dashboard for OAuth; see auth rule above).
- `POSTGRES_USER`, `POSTGRES_DB` → `default: onecli` + `expose: true` on PostgreSQL (single-tenant to this app; not deployer-facing).
- `POSTGRES_PASSWORD` → `${PASSWORD}` (auto-generated).
- `SECRET_ENCRYPTION_KEY` + gateway CA → **auto-generated by the image entrypoint** into `/app/data/` on first boot (verified on running container: `secret-encryption-key`, `gateway/ca.key`, `gateway/ca.pem`). The volume is the source of truth.

This keeps one-click deploy zero-input (only domains) and matches the official templates. Each `localization.<locale>.variables` block lists exactly the same keys as `spec.variables`.

### Two domains, two ports (multi-port domainKey)

The onecli service exposes two HTTP ports and **each gets its own public domain** via the multi-port `domainKey`:

```yaml
domainKey:
  - port: web       # 10254 — Next.js dashboard
    variable: PUBLIC_DOMAIN
  - port: gateway    # 10255 — Rust gateway
    variable: GATEWAY_DOMAIN
```

**Why two domains:** Zeabur only exposes a port externally when a domain is bound to it, and `domainKey: <single-var>` binds only the first port. With a single domain the gateway (10255) is unreachable from outside — agents got `connection refused` at `https://<domain>:10255`. Binding `GATEWAY_DOMAIN` to the `gateway` port is the only way to expose it (the CLI `domain create` has no `--port` flag, so this can only be done in-template). Pinned by e2e test 2026-07-31; do not collapse back to a single-domain `domainKey`.

`GATEWAY_DOMAIN` is declared in `spec.variables` and **every** `localization.<locale>.variables` block (all 6 locales must list the same keys).

### URL env wiring

- `APP_URL` / `NEXTAUTH_URL` → `https://${ZEABUR_WEB_DOMAIN}` (dashboard domain)
- `GATEWAY_API_URL` → `https://${GATEWAY_DOMAIN}` (the gateway's own domain — **no `:10255`**; the domain gives it clean HTTPS)
- `INTERNAL_API_URL` → `http://localhost:10254` — **must be set** (matches official docker-compose). The gateway reaches the Node API over loopback (both run in the one container). Without it, the image falls back to `APP_URL` (public) and routes internal vault calls out over the internet, which breaks. The official compose sets this explicitly for exactly this reason.

Agents call the gateway at `https://<GATEWAY_DOMAIN>/v1/chat/completions` with `Authorization: Bearer <agent-access-token>`. The dashboard injects `GATEWAY_API_URL` into the page as `window.__GATEWAY_API_URL__`.

### DB URL

`DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_HOST}:${POSTGRES_PORT}/${POSTGRES_DB}` — all four consumed from the PostgreSQL service's exposed vars.

### Localizations present

en (in `spec`), zh-TW, zh-CN, ja-JP, id-ID, es-ES.

## Work Guidance

- `spec.variables` is **domains only** (`PUBLIC_DOMAIN`, `GATEWAY_DOMAIN`). Auth + DB name/user are env defaults, not user variables (Outline/Plane convention). Keep it that way.
- The gateway needs its **own domain** (`GATEWAY_DOMAIN`) bound via the multi-port `domainKey` — see above. Never revert to a single-domain `domainKey` or agents can't reach the gateway.
- **Never** default `NEXTAUTH_SECRET` to `${PASSWORD}` — it bricks the dashboard (oauth-misconfigured). All-or-nothing with Google creds; default `""`.
- Both services have a `healthCheck` (PostgreSQL → `database` port, onecli → `web` port). The PostgreSQL healthCheck gates onecli startup so Prisma doesn't race the DB — keep it.
- Agent-facing docs/readme URLs use `https://<GATEWAY_DOMAIN>/...`, **not** `https://<domain>:10255/...`. The `:10255` form does not work (no domain bound to that port).
- `GATEWAY_PORT` (default 10255) and the internal port are still real — just not part of any public URL.
- Prisma migrations are automatic; never add a manual migration step.
- A bare `GET /v1/chat/completions` returns HTTP 400 with empty body — that's the gateway working (it needs a valid agent token + configured secret mapping). `GET /healthz → 200` is the liveness check.
- **Known benign log noise** (do not chase): on the very first `GET /v1/auth/session` after boot, the app logs one `level:error` `"session sync failed"` / Prisma `P2002` `organizations_slug_key` duplicate — two concurrent first-session requests race to create the default org; one wins, the other logs the unique-constraint error. It fires exactly once, does not recur, and the dashboard still returns 200. This is app-level lazy-bootstrap behavior, not a template or DB issue. Other benign logs: postgres `initdb: warning: enabling "trust" authentication` (local-socket only) and `WARNING: no usable system locales were found` (alpine).

## Verification

Static YAML, no build/test step. E2E deploy verified 2026-07-31 on server `67a8f62f4f4effe7cb4d0476`: both domains provision, dashboard returns 200, gateway `/healthz` returns 200, Prisma migrations apply, CA + encryption key persist to `/app/data/`, zero crash-loops/restarts on either service. Only log noise is the one-time first-boot `session sync failed` race noted above.

## Child DOX Index

None — leaf folder.
