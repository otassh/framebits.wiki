# Deployment

Single VPS running Docker Compose: `caddy`, `api`, `postgres` (internal only),
`web`. Automatic HTTPS via Caddy. Postgres is never exposed publicly.

## Layout on the VPS

```
/var/www/releases/<git-sha>/registry/   (builder output)
/var/www/registry -> releases/<live-sha>/registry   (atomic symlink)
/var/backups/framebits/                 (pg_dump files)
```

## Caching

- `index.json`, `<slug>.json`: `max-age=300, stale-while-revalidate=86400`
- `<slug>@<version>.json`: `max-age=31536000, immutable`
- Registry reads carry `Access-Control-Allow-Origin: *` (public data).

## Operations

```sh
bash deploy/deploy.sh [--allow-degraded] [<sha>]  # idempotent deploy
bash deploy/rollback.sh                           # previous release live
bash deploy/backup.sh                             # nightly pg_dump, 7-day retention
```

CI deploys over SSH are currently **disabled** (manual-only workflow) —
deploys run from the VPS for now.

Local verification: `docker compose -f deploy/docker-compose.local.yml up -d --build`,
then `bash scripts/verify-registry-headers.sh http://localhost:8080`.

Full runbook: `deploy/README.md` in the repo (VPS setup, hardening, restore).
