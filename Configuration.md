# Configuration (`framebits.json`)

Created by `framebits init` in your project root. The CLI reads it on every
run; `add` records installs in its `installed` map.

```jsonc
{
  "$schema": "https://framebits.dev/schema/config.json",
  "schemaVersion": 1,
  "registry": "https://framebits.dev/r",
  "framework": "next",          // next | vite | remix | other
  "typescript": true,
  "tailwind": {
    "version": 4,               // 3 | 4
    "config": "tailwind.config.ts",
    "css": "src/app/globals.css"
  },
  "aliases": {
    "components": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "installed": {
    "aurora-text": { "version": "1.0.0", "hash": "sha256:…" }
  }
}
```

## Fields

| Field | Required | Notes |
|---|---|---|
| `schemaVersion` | Yes | Currently `1`. The CLI refuses unknown future majors ("update framebits"). |
| `registry` | Yes | `https://` only (except localhost dev URLs). Overridable per-run / via env. |
| `framework` | Yes | `next` \| `vite` \| `remix` \| `other`. Drives install and style decisions. |
| `typescript` | Yes | Must be `true` today — JS variants are a planned later phase. |
| `tailwind.version` | Yes | `3` (config-file keyframes) or `4` (`@theme` CSS). |
| `tailwind.config` / `.css` | No | Only the one your Tailwind version uses. |
| `aliases.*` | Yes | Where each file kind lands. Must resolve inside the project root. |
| `timeoutSeconds` | No | Network timeout per attempt, 1–300 (default 10). |
| `installed` | No | Managed by `add`. Never hand-edit — it is the update/diff baseline. |

## Managed CSS blocks

When `add` merges styles, it writes fenced blocks into your CSS entry so
updates stay surgical:

```css
/* framebits:begin aurora-text */
…
/* framebits:end aurora-text */
```

Only the lines between a component's own markers are ever replaced.
If markers are malformed or a keyframe collides, the CLI prints exact manual
steps instead of touching your file.

Related: [[CLI Reference]] · [[FAQ]].
