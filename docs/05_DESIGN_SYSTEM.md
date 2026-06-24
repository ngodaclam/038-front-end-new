# 05 — Design System

## Brand direction

SLABAI combines two visual ideas:

- **AI precision:** luminous blue, light lavender backgrounds, clean cards, structured data.
- **Sport/community energy:** orange accent, strong photography, high-contrast calls to action.

## Core colors

- Brand Blue 600: `#2E21FC`
- Brand Blue 500: `#5147FF`
- Brand Orange 600: `#E24907`
- Brand Orange 500: `#F3662A`
- Text Primary: `#111827`
- Text Secondary: `#667085`
- Background: `#F8F7FC`
- Muted Background: `#EFEDFA`
- Surface: `#FFFFFF`
- Border: `#D0CEDC`

The machine-readable source is `design/design-tokens.json`.

## Typography

- Font family: Inter, with Arial/sans-serif fallback.
- Display: 56/64, 700–800.
- H1: 40/48, 700.
- H2: 32/40, 700.
- H3: 24/32, 700.
- Body large: 18/28, 400.
- Body: 16/24–26, 400.
- Label/button: 14–16, 600–700.

## Spacing

Use the 4px token scale, with most layout spacing using 8, 12, 16, 24, 32, 48, and 64px.

## Radius

- Inputs and buttons: 12–14px.
- Standard cards: 16–20px.
- Prominent cards/dialogs: 24–28px.
- Badges/pills: fully rounded.

## Gradient

The blue-to-orange brand gradient is reserved for:

- primary marketing CTA;
- important active emphasis;
- selected hero actions.

Do not use it on every internal-app button. Internal application UI should primarily use solid SLABAI blue.

## App-shell translation rule

Internal screenshots use a reference product's visual identity. Translate them as follows:

- replace reference logo/name with SLABAI;
- preserve sidebar width, topbar hierarchy, card density, tables, wizard structure, and chart placement;
- replace reference navy/blue states with SLABAI blue tokens;
- use orange sparingly for secondary sports emphasis and warnings;
- keep large surfaces light and calm.

## Image and map policy

- Do not crop screenshots into final pages.
- Use CSS gradients, deterministic mock maps, or neutral placeholders until original photography/map assets are supplied.
- Keep placeholders visually intentional and clearly non-production.
