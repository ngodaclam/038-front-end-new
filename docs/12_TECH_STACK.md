# 12 — Technical Stack

## Required

- Next.js with App Router.
- React.
- TypeScript strict mode.
- Tailwind CSS.
- CSS custom properties generated from SLABAI tokens.
- React Hook Form.
- Zod.
- Lucide icons or a similarly consistent open icon set.
- Recharts for pace/profile charts.
- date-fns for date calculations and localization.
- Vitest and Testing Library for unit/component tests.
- Playwright for route and happy-path tests.

## Suggested

- shadcn/ui primitives may be used where they accelerate accessible dialogs, menus, tabs, and form controls, but their appearance must be adapted to SLABAI tokens.
- MSW may be used for mocked network behavior.
- Zustand may be used for Plan Builder/session state if React context becomes unwieldy. Avoid global state for simple local UI state.

## Avoid

- Multiple competing UI kits.
- Inline arbitrary hex colors.
- Heavy animation libraries for basic transitions.
- A real database or external integration in this phase.
- Version-specific experimental APIs unless necessary.
