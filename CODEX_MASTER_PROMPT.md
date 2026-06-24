# Codex Master Prompt

Read `AGENTS.md` and all referenced specification files before coding.

Build the SLABAI frontend as a responsive Next.js application using TypeScript strict mode and Tailwind CSS. Apply the design tokens in `design/design-tokens.json`, use the supplied SLABAI logo, and reconstruct the supplied screen references as semantic, reusable components.

## Required workflow

1. Inspect the repository and write a short implementation plan.
2. Create or verify the project scaffold and folder architecture.
3. Wire design tokens into Tailwind/CSS before building feature pages.
4. Build shared primitives, AppShell, Sidebar, Topbar, form controls, cards, tables, calendar elements, wizard elements, alerts, skeletons, empty states, modal, and chart wrappers.
5. Implement routes in the order listed in `docs/09_ROUTES.md`.
6. Use mock JSON and typed mock service functions. Do not connect external systems.
7. Add responsive layouts according to `docs/08_RESPONSIVE_RULES.md`.
8. Add keyboard access, focus states, labels, semantic landmarks, reduced-motion support, and contrast compliance.
9. Add tests according to `docs/17_TEST_PLAN.md`.
10. Run lint, typecheck, tests, and production build.
11. Compare every implemented route against its PNG reference and fix the largest visual mismatches.
12. Report what is complete, what was assumed, and which TODOs remain.

## Hard constraints

- Display SLABAI branding throughout.
- Do not expose reference-brand text in the final UI.
- Do not embed screenshots as page backgrounds.
- Do not use arbitrary colors outside tokens.
- Do not implement real auth, integrations, email OTP, or billing.
- Do not invent missing Dashboard/Roadmap/Import Data designs; implement clearly marked conservative placeholders.
- Preserve Vietnamese-first copy, while keeping standard sports terms such as VO₂ Max and Zone where appropriate.
