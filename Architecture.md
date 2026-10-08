# Architecture

```
Git: /registry ──▶ packages/builder ──▶ static /r/*.json on disk ──▶ apps/cli
                                                                          │
Caddy ──▶ static files                                                    ▼
  ├──▶ reverse_proxy api:3001 ──▶ apps/api ──▶ Postgres (packages/db)      │
  └──▶ reverse_proxy web:3000 ──▶ apps/web (static SPA)                    │
```

## Monorepo layout

| Path | Description | Status |
| ---- | ----------- | ------ |
| `apps/api` | Hono server (events, stats) | Planned (stub) |
| `apps/cli` | `@framebits/cli` (`init`, `add`) | Ready |
| `apps/web` | React + Vite catalog + docs | Ready |
| `packages/shared` | Zod schemas, single source of truth | Ready |
| `packages/db` | Drizzle schema, migrations, sync | Planned (stub) |
| `packages/builder` | Registry build pipeline | Ready |
| `registry/` | Component sources (data, never executed by CLI/API/site) | Ready |
| `deploy/` | Docker Compose, Caddyfile, scripts | Placeholder |

## Key contracts

- `meta.json` (human-written) → validated by `MetaSchema`.
- Builder emits `/r/<slug>.json`, `/r/<slug>@<version>.json` (immutable),
  `/r/index.json`, `/search-index.json`, `/build-manifest.json`.
- `registry/registry.lock.json` maps slug → `{ version, hash }`. New slugs
  start at `1.0.0`; content changes bump patch automatically.
- Only `published`/`deprecated` items leave the builder; drafts never do.

Details: `docs/CONTRACTS.md` and `docs/BUILDER.md` in the repo.
