# Deployment

One VPS running Docker Compose. No managed services, no Redis, no Kubernetes —
putting a CDN/proxy in front later requires zero code changes.

## Services

| Service | Image | Notes |
|---|---|---|
| `caddy` | `caddy:2.10.2-alpine` | Automatic HTTPS, static `file_server`, reverse proxy |
| `api` | `node:22-slim` (built) | Hono on `:3001` (parks until Task 8 lands) |
| `postgres` | `postgres:16.9-bookworm` | Internal network only, never exposed |
| `web` | `nginx-unprivileged:1.29-alpine` | Static SPA on `:3000` |

All containers: non-root where possible, `restart: unless-stopped`,
healthchecks, pinned versions, named volumes.

## Routing (Caddy)

| Path | Target | Cache |
|---|---|---|
| `/r/*`, `/search-index.json`, `/schema/*` | `file_server /var/www/registry` | `index.json` + `<slug>.json`: 5 min + 1-day stale-while-revalidate; `<slug>@<version>.json`: 1 year immutable |
| `/api/*` | `reverse_proxy api:3001` | Dynamic, timeouts enforced |
| everything else | `reverse_proxy web:3000` | SPA |

Registry reads carry `Access-Control-Allow-Origin: *` (public data) with
`Content-Type: application/json; charset=utf-8`. Security headers (HSTS,
`X-Content-Type-Options`, `Referrer-Policy`) everywhere; JSON access logs.

## Releases on disk

```
/var/www/releases/<git-sha>/registry/   (builder output)
/var/www/registry -> releases/<live-sha>/registry   (atomic symlink)
/var/backups/framebits/                 (pg_dump archives)
```

## Operations

```sh
bash deploy/deploy.sh [--allow-degraded] [<sha>]  # idempotent: build → migrate → sync → flip symlink → health-check
bash deploy/rollback.sh                           # previous release live (auto-runs if health checks fail)
bash deploy/backup.sh                             # nightly pg_dump, 7-day retention, optional offsite copy
```

Keeps the last 5 releases; DB migrations are forward-only (never rolled back).

> **CI deploys over SSH are currently disabled** (manual-only workflow) —
> deploys run from the VPS for now.

## Verify locally first

```sh
pnpm install --frozen-lockfile && pnpm build:registry
docker compose -f deploy/docker-compose.local.yml up -d --build
bash scripts/verify-registry-headers.sh http://localhost:8080
```

Expect `PASS` per check (`Cache-Control`, CORS, content type), plus the SPA
at `/` and `/healthz`.

Full runbook — VPS setup, hardening checklist, restore procedure:
`deploy/README.md` in the repo.
