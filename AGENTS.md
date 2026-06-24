# AGENTS.md — Rules for Codex

## Non-negotiable rules

1. Read the package before changing code.
2. The final brand is **SLABAI**. Replace every visible `ATHLETICA` reference with `SLABAI`.
3. Use `design/design-tokens.json` or generated CSS variables. Do not hardcode arbitrary colors, radii, shadows, spacing, or breakpoints in page components.
4. Treat screenshots as visual contracts, not as images to embed. Rebuild UI with semantic HTML and reusable components.
5. Do not add product features that are absent from the PRD.
6. Do not implement real Google OAuth, email delivery, Garmin/Strava integrations, payment processing, or medical recommendations in this frontend phase. Use typed mock services.
7. Keep mock data outside UI components.
8. Do not store personal-looking email addresses or dates from reference screenshots. Use neutral demo data.
9. Every asynchronous page must support loading, empty, error, and success states where applicable.
10. Every interactive control must be keyboard accessible and have a visible focus state.
11. Do not use `any`. Keep TypeScript strict.
12. Do not create a single giant page component. Shared components belong under `src/components`; route-specific components belong next to routes or in feature folders.
13. Preserve the information hierarchy and data density of the screenshots while applying SLABAI colors and logo.
14. The app navigation under **Insights** contains only **Profiles & Zones** for the current scope.
15. Sport Selection must contain **Running, Cycling, and Swimming**.

## Source-of-truth priority

When files disagree, use this order:

1. `AGENTS.md` and `docs/01_PRD.md`
2. `docs/04_SCREEN_SPECIFICATIONS.md`
3. `design/design-tokens.json` and `docs/05_DESIGN_SYSTEM.md`
4. supplied PNG screen references
5. product-flow PDF
6. reasonable engineering defaults

Document any unavoidable assumption in the final implementation report.

## Architecture expectations

- Use feature-oriented folders.
- Use route-level loading and error boundaries when appropriate.
- Use typed repository/service functions that can later be replaced by real API calls.
- Use React Hook Form and Zod for non-trivial forms.
- Use a single chart library for all charts.
- Centralize route constants, menu configuration, copy, and mock fixtures.
- Prefer server components for static shells and client components only where interaction is required.

## Definition of acceptable completion

The work is not complete merely because pages render. It is complete when routes, navigation, responsive behavior, forms, states, accessibility, tests, and visual consistency satisfy `docs/13_ACCEPTANCE_CRITERIA.md`.
