# Framebits Wiki

**Framebits** — curated animated React components, installed with one command:

```sh
npx @framebits/cli init
npx @framebits/cli add aurora-text
```

> Git is the source of truth. The database is only an index and a stats store.
> Static files on disk are the delivery mechanism — reading components never
> hits the API or database.

## Pages

- [[Quick Start]] — install the CLI and add your first component
- [[CLI Reference]] — `init`, `add`, flags, exit codes, config
- [[Adding a Component]] — generator, rules, PR checklist
- [[Architecture]] — monorepo layout, contracts, builder pipeline
- [[Deployment]] — VPS, Docker Compose, Caddy, backups
- [[Security Model]] — trust boundaries, sandboxing, reporting

## Source of truth

The normative spec lives in the repo at `docs/MASTER_PROMPT.md`, with
details in `docs/CONTRACTS.md`, `docs/CLI.md`, `docs/BUILDER.md`,
`docs/SECURITY.md`, and `docs/RELEASING.md`. If this wiki ever contradicts
those files, the repo wins — please open an issue.
