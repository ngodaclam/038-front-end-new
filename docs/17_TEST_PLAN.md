# 17 — Test Plan

## Unit tests

- Token and route configuration exports.
- Email validation.
- OTP parsing and completion.
- Plan Builder reducer/store transitions.
- Pace and duration formatting.
- Calendar date grouping.
- Mock repository error simulation.

## Component tests

- Button loading/disabled behavior.
- Form field label/error linkage.
- Segmented control keyboard operation.
- Sport selection.
- Race add/remove and priority selection.
- Autosave status transitions.
- Integration connect/disconnect dialog.

## Playwright flows

### Flow A — Register and generate plan
1. Open `/register`.
2. Choose email registration.
3. Enter valid email.
4. Enter mock OTP `123456`.
5. Choose Running.
6. Choose fitness goal and duration.
7. Choose volume/schedule.
8. Review and generate plan.
9. Confirm Calendar renders generated workouts.

### Flow B — Login and browse
1. Open `/login`.
2. Enter email and mock OTP.
3. Open Calendar.
4. Open Profiles & Zones.
5. Change time range.
6. Open Devices & Apps.
7. Simulate connecting Coros.

### Flow C — Responsive navigation
- Test 390px mobile drawer.
- Test 768px tablet sidebar.
- Test 1440px persistent sidebar.

## Visual checks

Capture screenshots for all P0 routes at 1440x900 and 390x844. Compare layout hierarchy to references; exact image-based pixel equality is not required because branding is intentionally translated.
