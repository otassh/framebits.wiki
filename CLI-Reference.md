# CLI Reference

Binary **`framebits`** · npm package **`@framebits/cli`** · one-shot usage
`npx @framebits/cli ...` · requires Node >= 20.

## `init`

Detect the project and write `framebits.json`. Interactive by default;
`--yes` accepts detected values non-interactively.

```sh
framebits init [--yes] [--cwd <dir>] [--registry <url>]
```

- Detects: package manager (lockfile), framework (Next.js app/pages, Vite,
  Remix, other), TypeScript (`tsconfig.json`), Tailwind v3 (config file) vs v4
  (`@import "tailwindcss"`), `src/` layout, import aliases from `tsconfig` paths.
- Never modifies `tsconfig` or any file besides `framebits.json`. Installs nothing.
- Idempotent: running twice keeps `installed` entries and confirms changes.

## `add`

Install one or more components with full verification.

```sh
framebits add <slug...> [--overwrite] [--dry-run] [--yes] [--no-install] [--no-styles]
```

| Flag | Effect |
|---|---|
| `--overwrite` | Replace conflicting files without prompting. |
| `--dry-run` | Print the plan + manual steps. Touches nothing (no disk, no network writes, no telemetry). |
| `--yes` | Answer "yes" to install prompts. Does **not** imply `--overwrite`. |
| `--no-install` | Skip `npm/pnpm install`; print the manual install command instead. |
| `--no-styles` | Skip Tailwind/CSS merging; print the manual snippet instead. |
| `--registry <url>` | Override the registry for this run. |
| `--cwd <dir>` | Run as if in another project root. |
| `--debug` | Full stack traces. Default output is concise with a `Hint:` line. |

Pinned versions work too: `framebits add aurora-text@1.0.3`.

> **Coming later:** `list`, `search` (offline from cached index), `diff`,
> `update`, and anonymous telemetry — all with the same opt-out guarantees.

## Exit codes

| Code | Meaning | Examples |
|---|---|---|
| `0` | Success | Installed, already installed, dry-run plan. |
| `1` | Generic failure | File conflicts, user abort, installer failure (rolls back). |
| `2` | Usage / config | Bad flags, missing `framebits.json`, missing `package.json`/`tsconfig`, no alias configured. |
| `3` | Network | Offline, DNS, timeout, 429/5xx after retries. |
| `4` | Integrity / security | Hash mismatch, future `schemaVersion`, non-allowlisted dependency, path escape, redirect violations. |

## Registry URL

Precedence: `--registry` flag → `FRAMEBITS_REGISTRY_URL` env →
`framebits.json` → default `https://framebits.dev/r`.

Must be `https://`, except `http://localhost` / `127.0.0.1` / `[::1]` for
development. Requests time out after 10 s with 2 retries on 5xx/network errors.

## Non-interactive / CI use

When stdin/stdout is not a TTY (or in CI), the CLI never prompts: combine
`--yes` with `--overwrite` as needed, or it fails with a clear message
instead of hanging. `--dry-run` is safe to run on every PR.

## Safety model

- Schema-validated with shared Zod contracts; hash recomputed **before** any
  disk write — mismatch aborts, nothing written.
- Every target path is asserted inside the project root (traversal and
  symlink escapes refused). Writes use temp-file + rename with full rollback.
- Registry content is **data**: the CLI writes files and merges config. It
  never executes registry code.

See [[Configuration|Configuration (framebits.json)]] for the config file,
and `docs/CLI.md` in the repo for the complete specification.
