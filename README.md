# Evangelion UI (EVA-UI)

Mirrored from https://www.ff.bio/ui/evangelion (HN id 50842081) on 2026-12-10.

- Upstream publishes **no git repository** — the source is distributed as
  shadcn registry JSON at https://www.ff.bio/r/. This repo is a mirror of those
  files plus the site's fetched assets.
- GitHub mirror: https://github.com/kernelzeroday/evangelion-ui

**License:** MIT (per the site and the in-file headers). The site ships no
LICENSE file; the author's handle is `@spaces_sc` (soham — ff.bio), from the
site footer. The copyright line in `LICENSE` is therefore added from that
public site info, not DM-confirmed by the author (no browser session available
for that).

## Composition (41 components)

- **20 file-backed components** (sources in this tree): alert-flash, area-chart,
  bar-chart, connectors, countdown (seven-seg.tsx), emergency, emergency-hex,
  flow, hex-field, level-bars, line-chart, meter, offset-strips, phase-plot,
  progress, scope, stat-tile, status-plate, system-map, waveform
- **21 block components** (registry item = `registry:block`, no files; the
  markup lives on the docs page, deps `@ui-sdk/react@0.1.0-beta.24` +
  `@ui-sdk/core@0.1.0-beta.24`): accordion, alert, alert-dialog, badge, button,
  card, checkbox, collapsible, dialog, input, popover, radio,
  segmented-control, select, slider, switch, table, tabs, toast, toggle-group,
  tooltip
- **1 block:** sync-block (components/evangelion/sync/sync-block.tsx)
- **Base:** EvaShell, theme, fonts, sfx, base/theme stylesheets
- **Optional post-processing:** components/evangelion/post/* (WebGPU bloom/grain;
  needs `vgpu@0.6.0`)

## Usage

Copy `components/evangelion/` into a project (e.g. `@components/`) and import:

```tsx
import { EvaShell } from "@/components/evangelion/shell";
```

Or use the shadcn CLI upstream:

```sh
npx shadcn@latest add https://www.ff.bio/r/eva-all.json
```

The first npm-specific file is `components/evangelion/fonts.ts` (Next.js
`next/font/google`). In Vite/other setups load the fonts in HTML instead.
Fonts load at runtime from Google Fonts; the site itself also bundles
Inter + Newsreader (see `site/fonts/`).

## Site assets (under site/)

Fetched from the ff.bio site at mirror time (2026-12-10):

- `site/pages/` — every page of the site as fetched (overview homepage,
  docs/introduction, docs/installation, docs/theming, docs/motion-and-sound,
  typeset, components index + 41 component pages, blocks index + blocks/sync-block).
- `site/icons/` — site icons (`icon.svg`, `icon-512.png`, `icon-32.png`,
  `apple-touch-icon.png`, `favicon.ico`).
- `site/fonts/` — site bundled fonts (`5f402…woff2` = Newsreader 16pt,
  `83afe…woff2` = Inter, `9433d1…woff2` = Newsreader 16pt).
