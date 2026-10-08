# Roadmap

Tracked normatively in `docs/MASTER_PROMPT.md` §14. Status as of
October 2026 — one task ships per PR, strictly in order.

## Shipped ✅

| Task | What landed |
|---|---|
| 1. Monorepo skeleton | pnpm + Turborepo, shared configs, Vitest, CI |
| 2. `packages/shared` | Zod contracts, canonical hashing, JSON schemas |
| 3. Component generator | `pnpm new-component`, refuses overwrites |
| 4. Builder (+4a/4b) | Full pipeline: validate → hash → version → emit + search index |
| 5a/5b. CLI `init` + `add` | Hash verification, rollback, Tailwind v3/v4, `--dry-run` |
| 5c. Website | Static catalog, detail/code views, sandboxed playground |
| 13. Previews *(early)* | Playwright WebP captures, hash-keyed cache |

## Up next 🔜

| Task | Scope |
|---|---|
| 6. Deploy | Docker/Caddy hardening verification, VPS runbook |
| 7. Database | Drizzle schema, migrations, `db:sync`, seed |
| 8. API | Health, events buffer, popular stats, likes, newsletter, RSS |
| 9. CLI part 2 | Telemetry, `list`, `search`, `diff`, `update` |
| 10. Admin | Token auth, stats, announcements, reindex, audit log |
| 11–14. Quality & polish | SSR smoke test, size budgets, props docs, monitoring, load tests |

## Definition of done

A new component goes from `pnpm new-component` → PR → CI → merge →
deploy → `npx @framebits/cli add <slug>` with no manual steps — while
`https://framebits.dev/r/index.json` stays fast even if the API and
database are down.
