# SLABAI Codex Frontend Package

This package is a **frontend implementation contract** for Codex. It was assembled from:

- a local Figma copy;
- a one-page product-flow PDF;
- 19 exported screen references;
- one SLABAI logo asset;
- the approved SLABAI design-system tokens.

## Goal

Build a responsive, component-based SLABAI frontend that matches the supplied screen structures while applying the **SLABAI** brand. Several internal references show another product name; those references are for layout and information architecture only. The final implementation must display **SLABAI**, not the reference brand.

## Start here

Codex should read files in this order:

1. `AGENTS.md`
2. `CODEX_MASTER_PROMPT.md`
3. `docs/00_PRODUCT_BRIEF.md`
4. `docs/01_PRD.md`
5. `docs/02_SCREEN_INVENTORY.md`
6. `docs/04_SCREEN_SPECIFICATIONS.md`
7. `docs/05_DESIGN_SYSTEM.md`
8. `design/design-tokens.json`
9. `docs/09_ROUTES.md`
10. `docs/13_ACCEPTANCE_CRITERIA.md`

## Recommended implementation sequence

1. Project scaffold and token wiring.
2. Shared primitives and app shell.
3. Registration and login.
4. Plan Builder wizard.
5. Calendar.
6. Profiles & Zones.
7. Community.
8. Profile and settings.
9. Billing and help placeholders.
10. Responsive, accessibility, tests, final visual audit.

## Sources and gaps

The package contains all current source files under `design/source/`. Missing screenshots and missing assets are documented in `docs/15_ASSUMPTIONS_AND_TODOS.md`. Codex must use explicit placeholders rather than inventing unsupported product behavior.

## Intended output

A browser-verifiable frontend with:

- Next.js App Router;
- TypeScript strict mode;
- Tailwind CSS using supplied tokens;
- reusable components;
- local mock data and mocked services;
- responsive desktop/tablet/mobile layouts;
- loading, empty, error, success, and disabled states;
- automated smoke and interaction tests.
