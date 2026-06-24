# 16 — Accessibility

## Baseline

Target WCAG 2.2 AA where practical for the prototype.

## Requirements

- One H1 per page.
- Semantic `header`, `nav`, `main`, `aside`, and `footer` landmarks.
- All inputs have programmatic labels.
- Form errors are linked with `aria-describedby`.
- OTP input supports paste and announces errors.
- Buttons use `button`, links use `a`/Next Link.
- Visible focus ring uses the focus token.
- Dialogs trap focus and restore it on close.
- Tables retain headers and accessible names.
- Charts include a text summary or accessible data table.
- Color is not the only carrier of workout/status meaning.
- Respect `prefers-reduced-motion`.
- Minimum touch target approximately 44x44px.
- Decorative images use empty alt text; meaningful images use concise alt text.

## Testing

- Keyboard-only pass for every P0 route.
- Automated axe scan for major pages.
- Contrast check for blue/orange on light and dark backgrounds.
