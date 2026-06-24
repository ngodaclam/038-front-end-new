# 15 — Assumptions and TODOs

## Assumptions made in this package

1. The final brand is SLABAI even though some application screenshots show a reference brand.
2. The MVP uses passwordless email verification rather than a password form.
3. Google registration/login is mocked.
4. Successful registration proceeds directly into Plan Builder.
5. Successful login proceeds to Dashboard placeholder.
6. Plan generation is mocked and routes to Calendar.
7. Default UI language is Vietnamese; source screenshot copy is translated or centralized.
8. Billing, device connections, maps, and charts use deterministic mock behavior.

## Missing screen designs

- Dashboard.
- Roadmap.
- Import Data.
- General Preferences.

Implementation rule: create conservative AppShell placeholders only.

## Missing assets

Currently supplied:
- SLABAI logo PNG.

Still useful later:
- transparent SVG logo and wordmark;
- hero athlete image;
- community running image;
- robot illustration;
- provider logos with usage permission;
- original sport/menu icon set;
- avatar and club placeholders;
- map style/reference assets.

## Source-quality issues

- Plan Builder Review was exported mirrored; a normalized copy is supplied.
- Screen dimensions vary and should not be treated as literal viewport dimensions.
- Internal references mix Vietnamese and English.
- Application screenshots come from a reference UI and require brand translation.

## Product decisions still open

- Whether Roadmap is part of MVP.
- Whether General Preferences remains in account navigation.
- Exact billing plans and pricing.
- Exact Google/Garmin/Strava integration permissions.
- Whether Community is inside the authenticated AppShell or uses a wider social layout.
- Final mobile designs.
