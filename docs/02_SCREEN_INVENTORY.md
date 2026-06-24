# 02 — Screen Inventory

## Supplied screen references

| ID | Screen | Route | Reference file | Priority | Status |
|---|---|---|---|---|---|
| AUTH-01 | Register Options | `/register` | `01-Register-Options.png` | P0 | ready |
| AUTH-02 | Register by Email | `/register/email` | `02-Register-Email.png` | P0 | ready |
| AUTH-03 | Register Email Verification | `/register/verify` | `03-Register-Email-Code.png` | P0 | ready |
| AUTH-04 | Login by Email | `/login` | `04-Login-Email.png` | P0 | ready |
| AUTH-05 | Login Email Verification | `/login/verify` | `05-Login-Email-Code.png` | P0 | ready |
| TRAIN-01 | Calendar | `/calendar` | `06-Calendar.png` | P0 | ready |
| COMM-01 | Community Feed | `/community` | `07-Community-Feed.png` | P1 | ready |
| PLAN-01 | Plan Builder – Sport | `/plan-builder/sport` | `08-Plan-Builder-Sport.png` | P0 | ready |
| PLAN-02A | Plan Builder – Race Goals | `/plan-builder/goals?mode=race` | `09-Plan-Builder-Goals-Races.png` | P0 | ready |
| PLAN-02B | Plan Builder – Fitness Goals | `/plan-builder/goals?mode=fitness` | `10-Plan-Builder-Goals-Fitness.png` | P0 | ready |
| PLAN-03 | Plan Builder – Schedule | `/plan-builder/schedule` | `11-Plan-Builder-Schedule.png` | P0 | ready |
| PLAN-04 | Plan Builder – Advanced | `/plan-builder/advanced` | `12-Plan-Builder-Advanced.png` | P0 | ready |
| PLAN-05 | Plan Builder – Review | `/plan-builder/review` | `13-Plan-Builder-Review.png` | P0 | ready-normalized |
| INSIGHT-01 | Profiles & Zones | `/insights/profiles-zones` | `14-Insights-Zone.png` | P0 | ready |
| ACCOUNT-01 | Profile | `/profile` | `15-Profile.png` | P1 | ready |
| ACCOUNT-02 | AI Coach Settings | `/settings/ai-coach` | `16-AI-Coach-Settings.png` | P1 | ready |
| ACCOUNT-03 | Devices & Apps | `/settings/devices-apps` | `17-Devices-Apps.png` | P0 | ready |
| ACCOUNT-04 | Billing & Subscription | `/settings/billing` | `18-Billing-Subscription.png` | P2 | ready |
| SUPPORT-01 | Help Center | `/help` | `19-Help-Center.png` | P2 | ready |

## Known routes without dedicated PNG references

| ID | Screen | Route | Reference | Implementation |
|---|---|---|---|---|
| CORE-01 | Dashboard | `/dashboard` | Missing | Placeholder |
| TRAIN-02 | Roadmap | `/roadmap` | Missing | Placeholder |
| TRAIN-03 | Import Data | `/import-data` | Missing | Placeholder |
| ACCOUNT-05 | General Preferences | `/settings/preferences` | Missing | Placeholder |

## Branding normalization

Several application references display `ATHLETICA`. This is not the target brand. Preserve the layout and information architecture, but render the final product as **SLABAI** using the supplied logo and tokens.

## Review-image correction

The originally exported Plan Builder Review image was horizontally mirrored. The package supplies a corrected reference named `13-Plan-Builder-Review.png` in `design/screens/` and preserves the original source separately.
