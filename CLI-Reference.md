# CLI Reference

Binary: `framebits` · Package: `@framebits/cli` · Usage: `npx @framebits/cli ...`

## Commands

| Command | What it does |
| ------- | ------------ |
| `init [--yes] [--cwd] [--registry]` | Detect project setup, write `framebits.json`. Never touches `tsconfig`. Idempotent. |
| `add <slug...> [--overwrite] [--dry-run] [--yes] [--no-install] [--no-styles]` | Install components with hash verification, dependency resolution, Tailwind patching, rollback on failure. |

Planned (not built yet): `list`, `search`, `diff`, `update`, telemetry.

## Exit codes

- `0` success · `1` generic failure (conflicts, install failed) ·
  `2` invalid usage/config · `3` network error · `4` integrity failure
  (hash mismatch, non-allowlisted dependency, path escape).

## Registry URL precedence

`--registry` flag → `FRAMEBITS_REGISTRY_URL` env → `framebits.json` →
default `https://framebits.dev/r`. Must be `https://` (except
`http://localhost` for development).

## Safety model

- Every item is validated with shared Zod schemas and its SHA-256 hash is
  recomputed before anything touches disk — mismatch aborts with exit 4.
- Resolved file paths must stay inside the project root (path traversal
  rejected). Writes are atomic (temp file + rename) with rollback.
- Registry content is data: the CLI only writes files and merges config —
  it never executes registry code.

Full details: `docs/CLI.md` in the repo.
