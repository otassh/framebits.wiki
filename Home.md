<p align="center">
  <img src="https://raw.githubusercontent.com/otassh/framebits/main/assets/framebits-logo.png" alt="Framebits" width="480" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/node-%3E%3D22-339933?logo=node.js&logoColor=white" alt="Node >= 22" />
  <img src="https://img.shields.io/badge/pnpm-only-F69220?logo=pnpm&logoColor=white" alt="pnpm" />
  <img src="https://github.com/otassh/framebits/actions/workflows/ci.yml/badge.svg" alt="CI" />
  <img src="https://img.shields.io/github/license/otassh/framebits" alt="License: MIT" />
</p>

# Framebits Wiki

**Curated animated React components — installed with one command.**

```sh
npx @framebits/cli init
npx @framebits/cli add aurora-text
```

| | |
|---|---|
| 🚀 **One-command install** | `init` detects your setup; `add` does the rest — files, styles, dependencies |
| 🛡️ **Safe by default** | SHA-256 hash verification, dependency allowlists, atomic writes with rollback |
| 🎨 **Zero-config styling** | Tailwind CSS patched automatically; `--dry-run` previews every change |
| 🧩 **Smart dependencies** | Registry dependencies resolve transitively (`aurora-text` pulls in `cn`) |
| ⚡ **Static-first registry** | Components served as static JSON — installs work even when the API is down |

> **Core principle:** Git is the source of truth. The database is only an
> index and a stats store. Static files on disk are the delivery mechanism.

## Start here

- **New to Framebits?** → [[Quick Start]] (5 minutes, first component installed)
- **Installing daily?** → [[CLI Reference]] and [[Configuration|Configuration (framebits.json)]]
- **Browsing components?** → [[Components|Component Catalog]]
- **Contributing a component?** → [[Adding a Component]]
- **Operating the platform?** → [[Architecture]], [[Deployment]], [[Security Model]]
- **Stuck?** → [[FAQ]] · **What's next?** → [[Roadmap]]

## Links

- Repository: https://github.com/otassh/framebits
- Changelog: https://otassh.github.io/framebits/
- Live catalog: `https://framebits.dev/components` _(placeholder domain)_
- Static registry: https://framebits.dev/r/index.json
- Issues & ideas: https://github.com/otassh/framebits/issues
