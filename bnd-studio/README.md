# BND.STUDIO — Stage 4 Local Foundation

A real local Next.js foundation prototype for the BND.STUDIO platform interface. This is not the final website and does not include production services, final 3D media or complete interactive domain logic.

## Requirements

- Node.js >= 20.9
- npm
- Chromium for Playwright visual tests (the included config uses `/usr/bin/chromium`; adjust `executablePath` on another machine or install Playwright Chromium)

## Install

```bash
npm install
```

## Development

```bash
npm run dev
```

`predev` regenerates SCSS variables from `docs/specs/BND_STAGE_3_TOKENS.json`.

## Validation

```bash
npm run tokens:build
npm run lint
npm run typecheck
npm run test
npm run build
npm run test:e2e
npm run test:visual
```

## Visual overlay

```bash
npm run visual:overlay -- tests/visual/references/hero.png tests/visual/actual/hero-1630x965.png hero
```

The script keeps originals untouched and creates a 50/50 overlay plus a difference image.

## Main structure

- `src/app` — App Router routes and composition.
- `src/components` — layout, HUD, Hero, panels, configurator and section foundations.
- `src/data` — deterministic fixture content; no JSX.
- `src/domain` — framework-independent contracts and IDs.
- `src/styles/foundations` — generated tokens, reset, typography, layout and accessibility.
- `src/tests` — unit, E2E and visual tests.
- `tests/visual` — reference, actual, overlay and diff images.
- `docs/specs` — accepted Stage 1–3 source specifications.

## Current limitations

- Hero Core is a replaceable CSS media shell, not a Blender render.
- Problem Explorer and Product Assembler show honest static fixture states; resolvers are not active.
- Configurator shows step 1 foundation only; no state machine or submission.
- External services, backend, Supabase and Telegram are disabled.
- Project cases are intentionally not invented.
- Preliminary font roles use fallback stacks until approved web fonts are available.


## Delivered execution status

The source foundation is present, but the generation environment's internal npm registry returned HTTP 503. Therefore this archive intentionally does not claim a successful install/build and does not contain `package-lock.json`. See `docs/BND_STAGE_4_FOUNDATION_REPORT.md` and rerun the documented validation sequence after registry access is restored.
