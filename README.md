# Evangelion UI (EVA-UI)

Downloaded from https://www.ff.bio/ui/evangelion (HN id 50842081) on 2026-12-10.

MIT licensed (per the site). The upstream publishes no git repository —
the source is distributed as shadcn registry JSON at https://www.ff.bio/r/.
This directory is a mirror of those registry files.

## Contents

- `components/evangelion/` — 41 React components (shell, theme, fonts, sfx,
  styles, sync instruments, charts, post-processing) in plain React 19 + CSS.
- `components/evangelion/post/` — optional WebGPU bloom/grain pass (needs `vgpu@0.6.0`).

## Usage

Copy `components/evangelion/` into a project (e.g. `@components/`) and import:

```tsx
import { EvaShell } from "@/components/evangelion/shell";
```

Or use the shadcn CLI upstream:

```sh
npx shadcn@latest add https://www.ff.bio/r/eva-all.json
# or just the base:
npx shadcn@latest add https://www.ff.bio/r/eva-ui.json
```

The first npm-specific file is `components/evangelion/fonts.ts` (Next.js
`next/font/google`). In Vite/other setups load the fonts in HTML instead.

Optional post-processing (Modern/Mono themes): see
`components/evangelion/post/post-layer.tsx`; requires `vgpu`.

## License

MIT. See https://www.ff.bio/ui/evangelion and the in-file headers
(`License: MIT`).
