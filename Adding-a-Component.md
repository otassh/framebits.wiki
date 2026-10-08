# Adding a Component

Scaffolds only — never create component folders by hand.

```sh
pnpm new-component <slug> --category=<category> [--title="..."] [--description="..."] [--type=component|lib|hook]
```

- `<slug>`: kebab-case, 2–64 chars, unique across the whole registry.
- `--category` (components): `text-animations`, `backgrounds`, `cursors`,
  `buttons`, `scroll`, `3d`, `layout`, `utilities`.
- New components start as `status: "draft"` with today's date. Replace the
  placeholder description (10–200 chars) and add tags where useful.

## Rules for component sources

- SSR-safe: no `window`/`document` at module scope or during render.
- Honor reduced motion (`useReducedMotion` from `motion/react`).
- Only allowlisted npm dependencies (see `packages/shared`).
- The generator refuses to overwrite; passing `pnpm build:registry --check`
  is required.

## PR checklist

- [ ] Scaffold created via `pnpm new-component` (no hand-made folders)
- [ ] Placeholder description replaced; tags added
- [ ] `pnpm preview:install` once per machine, then `pnpm generate:previews`;
      commit the new hash-keyed file under `registry/previews/`
- [ ] `pnpm build:registry --check` passes
- [ ] Reviewer read the full source of every new/changed component file

Never delete a component: set `status: "deprecated"` instead (stats must survive).
After changing a component, run `pnpm build:registry --write-lock` and commit
the lock. New slugs start at `1.0.0`.

Full guide: `CONTRIBUTING.md` in the repo.
