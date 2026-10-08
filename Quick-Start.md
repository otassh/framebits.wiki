# Quick Start

Requires Node >= 20 to use the CLI (Node >= 22 + pnpm to develop the repo).

```sh
# One-shot, no install:
npx @framebits/cli init
npx @framebits/cli add aurora-text

# Or install globally:
npm i -g @framebits/cli
framebits add aurora-text --dry-run   # preview the plan, change nothing
```

`framebits init` detects your package manager, framework, TypeScript setup,
Tailwind version, and import aliases, then writes `framebits.json`.
`framebits add <slug>` fetches the component JSON, verifies its SHA-256 hash,
resolves registry dependencies (e.g. `aurora-text` pulls in `cn`), writes the
files, patches your Tailwind CSS, installs missing npm packages, and records
the install in `framebits.json`.

Browse the catalog on the site (`/components`) or with the API-free static
registry at `https://framebits.dev/r/index.json`.

See [[CLI Reference]] for all commands, flags, and exit codes.
