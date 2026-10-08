# Security Model

## Trust boundaries

- **Registry content is data.** It is never executed by the CLI, the API, or
  the main site origin.
- **Catalog and home cards** render static WebP previews only — no registry
  code runs there.
- **Component detail page** may run the real demo, but only inside a sandboxed
  preview iframe: `sandbox="allow-scripts"`, no `allow-same-origin` (opaque
  origin), built at site-build time from the validated in-repo `registry/`
  tree. Heavy 3D/WebGL previews run only after clicking "Run live preview".

## Builder guards (mistake-guards, not boundaries)

Schemas (strict Zod), dependency allowlist, import analysis, AST security scan
(`eval`, `Function`, network/cookie access), typecheck, SHA-256 hashing, and
immutable versioned archives. **Human review of every component PR remains the
primary control.**

## Reporting

Found a vulnerability? Please open a private security advisory on GitHub
rather than a public issue. Dependabot alerts are triaged promptly; secrets
live only in `.env` and never in code, logs, or commits.

Details: `docs/SECURITY.md` in the repo.
