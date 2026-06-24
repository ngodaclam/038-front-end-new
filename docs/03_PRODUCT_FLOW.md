# 03 — Product Flow

```mermaid
flowchart TD
  A[Register options] --> B[Register by email]
  A --> D[Login]
  B --> C[Register OTP]
  C --> E[Plan Builder: Sport]
  D --> F[Login OTP]
  F --> G[Dashboard placeholder]
  E --> H{Goal mode}
  H --> I[Race goals]
  H --> J[Fitness goals]
  I --> K[Schedule]
  J --> K
  K --> L[Advanced]
  L --> M[Review]
  M --> N[Generate mock plan]
  N --> O[Calendar]
  G --> O
  O --> P[Profiles & Zones]
  O --> Q[Community]
  O --> R[Profile and settings]
  R --> S[Devices & Apps]
  R --> T[Billing]
  R --> U[Help Center]
```

## Global navigation

- Dashboard
- Training
  - Calendar
  - Roadmap — placeholder until design is supplied
  - Plan Builder
  - Import Data — placeholder until design is supplied
- Insights
  - Profiles & Zones
- Community
- Account
  - Profile
  - AI Coach Settings
  - Devices & Apps
  - Billing & Subscription
- Support
  - Help Center

## Navigation behavior

- Desktop uses persistent left sidebar and topbar.
- Tablet uses collapsible sidebar.
- Mobile uses a drawer opened from the topbar.
- Active navigation is derived from the current route.
- Unimplemented routes render a branded placeholder with a link back to Calendar or Dashboard.
