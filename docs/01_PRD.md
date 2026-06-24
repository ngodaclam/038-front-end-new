# 01 — Product Requirements Document

## 1. Objective

Create a high-fidelity, responsive frontend prototype that demonstrates the complete SLABAI journey from registration through training-plan configuration and ongoing athlete management.

## 2. Success criteria

- All P0 routes are reachable and functional with mock data.
- The main happy path can be completed without dead ends.
- The UI consistently uses the SLABAI design system.
- Desktop, tablet, and mobile layouts are usable.
- Pages expose realistic loading, empty, error, and success states.
- Codex-generated code remains maintainable and ready for backend integration.

## 3. Primary user journey

1. Open registration landing.
2. Register by Google mock or email.
3. Verify a mocked six-digit code.
4. Select sport.
5. Select race or fitness goal.
6. Select training volume and schedule.
7. Optionally tune thresholds.
8. Review and generate a mock plan.
9. Land on Dashboard placeholder or Calendar.
10. Browse workouts, zones, community, and account settings.

## 4. Functional requirements

### Authentication
- Email format validation.
- Six-digit OTP input.
- Countdown and resend interaction.
- Remember-login checkbox.
- Mock Google registration/login.
- Successful verification creates a local mock session.

### Plan Builder
- Persist wizard state across routes and refresh during the session.
- Support Running, Cycling, and Swimming.
- Support race-goal and fitness-goal modes.
- Race mode supports multiple races and priorities A/B/C.
- Fitness mode supports focus and duration.
- Schedule supports low/mid/high volume and AI-optimized scheduling.
- Advanced step supports threshold and progression inputs.
- Review step summarizes all decisions and provides edit links.
- Generate-plan action stores a generated mock plan and routes to Calendar.

### Calendar
- Display month grid and workout events.
- Distinguish activity types and rest days.
- Support date navigation, today, search, filter, add, and view switch as frontend interactions.
- Display a right-side community activity rail on large screens.
- Collapse or reposition the rail on narrower screens.

### Insights
- Display pace profile cards and chart.
- Support sport and time-range selection.
- Provide no-data and chart-error states.
- Insights navigation contains only Profiles & Zones in this scope.

### Community
- Show user summary, following feed, activity details, map placeholder, challenges, clubs, and suggestions.
- Support empty feed and loading states.

### Account and support
- Profile editing and autosave simulation.
- AI Coach personality settings and autosave simulation.
- Integration connect/configure/disconnect simulation.
- Billing empty state and mock add-payment interaction.
- Help search and categories.

## 5. Non-functional requirements

- TypeScript strict.
- No inaccessible click-only divs.
- No screenshot embedding as final UI.
- No personal data copied from references.
- No hardcoded design values outside token files.
- Performance suitable for a frontend prototype.
- Charts and maps may be deterministic mock visualizations.

## 6. Safety and trust

- AI Coach copy must not claim diagnosis or guaranteed performance improvement.
- Show a discreet disclaimer in settings/help: training guidance is informational and users should seek qualified medical advice for health concerns.
- Do not expose access tokens or provider secrets in the browser.
