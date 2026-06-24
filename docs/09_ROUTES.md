# 09 — Routes

| Route | Page | Screen ID | Priority |
|---|---|---|---|
| `/register` | Register Options | AUTH-01 | P0 |
| `/register/email` | Register by Email | AUTH-02 | P0 |
| `/register/verify` | Register Email Verification | AUTH-03 | P0 |
| `/login` | Login by Email | AUTH-04 | P0 |
| `/login/verify` | Login Email Verification | AUTH-05 | P0 |
| `/calendar` | Calendar | TRAIN-01 | P0 |
| `/community` | Community Feed | COMM-01 | P1 |
| `/plan-builder/sport` | Plan Builder – Sport | PLAN-01 | P0 |
| `/plan-builder/goals?mode=race` | Plan Builder – Race Goals | PLAN-02A | P0 |
| `/plan-builder/goals?mode=fitness` | Plan Builder – Fitness Goals | PLAN-02B | P0 |
| `/plan-builder/schedule` | Plan Builder – Schedule | PLAN-03 | P0 |
| `/plan-builder/advanced` | Plan Builder – Advanced | PLAN-04 | P0 |
| `/plan-builder/review` | Plan Builder – Review | PLAN-05 | P0 |
| `/insights/profiles-zones` | Profiles & Zones | INSIGHT-01 | P0 |
| `/profile` | Profile | ACCOUNT-01 | P1 |
| `/settings/ai-coach` | AI Coach Settings | ACCOUNT-02 | P1 |
| `/settings/devices-apps` | Devices & Apps | ACCOUNT-03 | P0 |
| `/settings/billing` | Billing & Subscription | ACCOUNT-04 | P2 |
| `/help` | Help Center | SUPPORT-01 | P2 |
| `/dashboard` | Dashboard | CORE-01 | TODO |
| `/roadmap` | Roadmap | TRAIN-02 | TODO |
| `/import-data` | Import Data | TRAIN-03 | TODO |
| `/settings/preferences` | General Preferences | ACCOUNT-05 | TODO |

## Suggested App Router groups

```text
src/app/
├── (marketing)/register
├── (auth)/register/email
├── (auth)/register/verify
├── (auth)/login
├── (auth)/login/verify
└── (app)/
    ├── dashboard
    ├── calendar
    ├── community
    ├── roadmap
    ├── import-data
    ├── plan-builder/[step]
    ├── insights/profiles-zones
    ├── profile
    ├── settings/ai-coach
    ├── settings/preferences
    ├── settings/devices-apps
    ├── settings/billing
    └── help
```

## Route guards

- Marketing and auth routes are public.
- Application routes require a local mock session.
- When no session exists, redirect to `/login`.
- Verification success creates the mock session.
- A development-only mock-login helper may be available, but must not appear in the user-facing UI.
