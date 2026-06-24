# 04 — Screen Specifications

All pages use typed mock services. Exact pixel dimensions are references, not fixed browser sizes.


## AUTH-01 — Register Options

- **Route:** `/register`
- **Priority:** P0
- **Reference:** `design/screens/01-Register-Options.png`
- **Purpose:** Landing and registration-choice screen that introduces SLABAI and offers Google or email registration.

### Required components
- `MarketingHeader`
- `HeroPanel`
- `CommunityPanel`
- `RegistrationCard`
- `SocialProofBar`
- `BrandLogo`
- `PrimaryButton`
- `SecondaryButton`

### User actions
- Open Google registration mock
- Navigate to /register/email
- Navigate to /login
- Open AI Coach, Community, and About navigation anchors

### Required states
- `default`
- `google-loading`
- `navigation-hover`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## AUTH-02 — Register by Email

- **Route:** `/register/email`
- **Priority:** P0
- **Reference:** `design/screens/02-Register-Email.png`
- **Purpose:** Collect an email address or begin a mocked Google sign-up flow.

### Required components
- `AuthShell`
- `GoogleButton`
- `EmailField`
- `PrimaryButton`
- `LegalLinks`

### User actions
- Submit email
- Navigate to /register/verify
- Start Google registration mock
- Navigate to /login

### Required states
- `default`
- `invalid-email`
- `submitting`
- `server-error`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## AUTH-03 — Register Email Verification

- **Route:** `/register/verify`
- **Priority:** P0
- **Reference:** `design/screens/03-Register-Email-Code.png`
- **Purpose:** Verify a six-digit one-time code after email registration.

### Required components
- `AuthShell`
- `BackButton`
- `OtpInput`
- `Countdown`
- `PrimaryButton`
- `SecondaryButton`

### User actions
- Enter six-digit code
- Resend code after countdown
- Continue to /plan-builder/sport
- Return to email registration

### Required states
- `default`
- `invalid-code`
- `expired-code`
- `resending`
- `verified`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## AUTH-04 — Login by Email

- **Route:** `/login`
- **Priority:** P0
- **Reference:** `design/screens/04-Login-Email.png`
- **Purpose:** Sign in with Google or email using a passwordless verification-code flow.

### Required components
- `AuthShell`
- `GoogleButton`
- `EmailField`
- `Checkbox`
- `PrimaryButton`
- `LegalLinks`

### User actions
- Submit email
- Navigate to /login/verify
- Toggle remember login
- Start Google login mock
- Navigate to /register

### Required states
- `default`
- `invalid-email`
- `submitting`
- `server-error`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## AUTH-05 — Login Email Verification

- **Route:** `/login/verify`
- **Priority:** P0
- **Reference:** `design/screens/05-Login-Email-Code.png`
- **Purpose:** Verify a six-digit code and enter the authenticated application.

### Required components
- `AuthShell`
- `BackButton`
- `OtpInput`
- `Countdown`
- `PrimaryButton`

### User actions
- Enter code
- Resend code after countdown
- Continue to /dashboard
- Return to login

### Required states
- `default`
- `invalid-code`
- `expired-code`
- `resending`
- `verified`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## TRAIN-01 — Calendar

- **Route:** `/calendar`
- **Priority:** P0
- **Reference:** `design/screens/06-Calendar.png`
- **Purpose:** Display planned workouts and recorded activities in a monthly calendar with a social activity rail.

### Required components
- `AppShell`
- `Sidebar`
- `Topbar`
- `CalendarToolbar`
- `MonthGrid`
- `WorkoutEventCard`
- `RestDay`
- `CommunityActivityRail`
- `FloatingCoachButton`

### User actions
- Change date
- Jump to today
- Add workout
- Search
- Filter
- Change calendar view
- Open workout detail
- Open activity detail
- Open user menu

### Required states
- `month-default`
- `loading`
- `empty-month`
- `filtered`
- `workout-selected`
- `activity-panel-open`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## COMM-01 — Community Feed

- **Route:** `/community`
- **Priority:** P1
- **Reference:** `design/screens/07-Community-Feed.png`
- **Purpose:** Show the user profile summary, followed athletes, activity feed, challenges, clubs, and friend suggestions.

### Required components
- `CommunityShell`
- `UserSummaryCard`
- `FeedFilter`
- `ActivityPost`
- `RouteMap`
- `ChallengeCard`
- `ClubStrip`
- `FriendSuggestionList`

### User actions
- Change feed filter
- Open activity
- Open athlete profile
- Open challenge list
- Open club list
- Follow suggested user
- Open activity menu

### Required states
- `default`
- `loading`
- `empty-feed`
- `feed-error`
- `following-filter`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## PLAN-01 — Plan Builder – Sport

- **Route:** `/plan-builder/sport`
- **Priority:** P0
- **Reference:** `design/screens/08-Plan-Builder-Sport.png`
- **Purpose:** Select running, cycling, or swimming as the primary sport for a generated plan.

### Required components
- `AppShell`
- `PlanBuilderHeader`
- `StepTabs`
- `SportOptionCard`
- `InfoPanel`
- `WizardFooter`

### User actions
- Select sport
- Review sport description
- Continue to goals
- End plan

### Required states
- `running-selected`
- `cycling-selected`
- `swimming-selected`
- `validation-error`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## PLAN-02A — Plan Builder – Race Goals

- **Route:** `/plan-builder/goals?mode=race`
- **Priority:** P0
- **Reference:** `design/screens/09-Plan-Builder-Goals-Races.png`
- **Purpose:** Configure one or more target races, dates, names, and priorities.

### Required components
- `PlanBuilderHeader`
- `StepTabs`
- `SegmentedControl`
- `RaceForm`
- `PrioritySelector`
- `ValidationSummary`
- `WizardFooter`

### User actions
- Select race-goal mode
- Add race
- Remove race
- Set event type/date/name/priority
- Continue despite warning
- Return to sport

### Required states
- `empty-race`
- `invalid-race`
- `one-race`
- `multiple-races`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## PLAN-02B — Plan Builder – Fitness Goals

- **Route:** `/plan-builder/goals?mode=fitness`
- **Priority:** P0
- **Reference:** `design/screens/10-Plan-Builder-Goals-Fitness.png`
- **Purpose:** Configure a fitness-building focus and plan duration instead of a target race.

### Required components
- `PlanBuilderHeader`
- `StepTabs`
- `SegmentedControl`
- `SelectField`
- `NumberField`
- `WizardFooter`

### User actions
- Select fitness mode
- Choose focus
- Set duration
- Continue to schedule
- Return to sport

### Required states
- `default`
- `invalid-duration`
- `ready`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## PLAN-03 — Plan Builder – Schedule

- **Route:** `/plan-builder/schedule`
- **Priority:** P0
- **Reference:** `design/screens/11-Plan-Builder-Schedule.png`
- **Purpose:** Choose weekly training volume and an AI-optimized schedule.

### Required components
- `PlanBuilderHeader`
- `StepTabs`
- `VolumeCard`
- `ScheduleOption`
- `InfoPanel`
- `WizardFooter`

### User actions
- Select low/mid/high volume
- Choose AI-optimized schedule
- Continue to advanced
- Return to goals

### Required states
- `low-volume`
- `mid-volume`
- `high-volume`
- `custom-schedule-todo`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## PLAN-04 — Plan Builder – Advanced

- **Route:** `/plan-builder/advanced`
- **Priority:** P0
- **Reference:** `design/screens/12-Plan-Builder-Advanced.png`
- **Purpose:** Fine-tune performance thresholds and plan build progression.

### Required components
- `PlanBuilderHeader`
- `StepTabs`
- `ThresholdFields`
- `SportTabs`
- `ProgressionSelector`
- `InfoPanel`
- `WizardFooter`

### User actions
- Set heart-rate threshold
- Set pace threshold
- Set power threshold
- Change sport threshold tab
- Choose build progression
- Continue to review
- Return to schedule

### Required states
- `default`
- `invalid-threshold`
- `ready`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## PLAN-05 — Plan Builder – Review

- **Route:** `/plan-builder/review`
- **Priority:** P0
- **Reference:** `design/screens/13-Plan-Builder-Review.png`
- **Purpose:** Review all plan preferences, edit earlier sections, and generate a plan.

### Required components
- `PlanBuilderHeader`
- `ReviewSection`
- `EditLink`
- `ReadyBanner`
- `WizardFooter`

### User actions
- Edit sport/profile
- Edit goals
- Edit schedule
- Edit advanced settings
- Generate plan
- Return to advanced

### Required states
- `default`
- `saving`
- `generation-loading`
- `generation-error`
- `success`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## INSIGHT-01 — Profiles & Zones

- **Route:** `/insights/profiles-zones`
- **Priority:** P0
- **Reference:** `design/screens/14-Insights-Zone.png`
- **Purpose:** Visualize running pace profile and training zones across aerobic threshold, threshold, VO₂ max, and sprint ranges.

### Required components
- `AppShell`
- `PageHeader`
- `ProfileTabs`
- `CoachBanner`
- `MetricCard`
- `PaceProfileChart`
- `TimeRangeTabs`
- `SportSelect`

### User actions
- Switch pace/power profile
- Change sport
- Change time range
- Ask AI Coach
- Collapse chart section
- Hover chart points

### Required states
- `default`
- `loading`
- `insufficient-data`
- `chart-error`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## ACCOUNT-01 — Profile

- **Route:** `/profile`
- **Priority:** P1
- **Reference:** `design/screens/15-Profile.png`
- **Purpose:** Manage photo, personal information, athletic metrics, and password/security actions.

### Required components
- `AppShell`
- `ProfilePhotoCard`
- `FormSection`
- `TextField`
- `DateField`
- `SelectField`
- `AutosaveStatus`
- `SecondaryButton`

### User actions
- Upload/change photo
- Edit profile fields
- Change password
- Autosave changes

### Required states
- `default`
- `saving`
- `saved`
- `validation-error`
- `upload-error`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## ACCOUNT-02 — AI Coach Settings

- **Route:** `/settings/ai-coach`
- **Priority:** P1
- **Reference:** `design/screens/16-AI-Coach-Settings.png`
- **Purpose:** Configure coach personality and explanation style.

### Required components
- `AppShell`
- `SettingsTabs`
- `ChoiceCard`
- `AutosaveStatus`

### User actions
- Choose casual/professional coach vibe
- Choose explanation style
- Switch settings tab
- Autosave changes

### Required states
- `default`
- `saving`
- `saved`
- `save-error`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## ACCOUNT-03 — Devices & Apps

- **Route:** `/settings/devices-apps`
- **Priority:** P0
- **Reference:** `design/screens/17-Devices-Apps.png`
- **Purpose:** Review and manage mocked Garmin, Strava, and other integration connections.

### Required components
- `AppShell`
- `ConnectionsTable`
- `IntegrationLogo`
- `StatusBadge`
- `ActionButton`
- `ConfirmationDialog`

### User actions
- Configure connected app
- Connect disconnected app
- Disconnect app
- Review permissions

### Required states
- `default`
- `connecting`
- `connected`
- `not-connected`
- `connection-error`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## ACCOUNT-04 — Billing & Subscription

- **Route:** `/settings/billing`
- **Priority:** P2
- **Reference:** `design/screens/18-Billing-Subscription.png`
- **Purpose:** Manage payment methods and subscription information using mock UI only.

### Required components
- `AppShell`
- `EmptyState`
- `PaymentMethodCard`
- `SubscriptionCard`
- `PrimaryButton`

### User actions
- Add payment method mock
- View subscription section
- View invoice placeholder

### Required states
- `empty-payment-methods`
- `payment-method-present`
- `loading`
- `error`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


## SUPPORT-01 — Help Center

- **Route:** `/help`
- **Priority:** P2
- **Reference:** `design/screens/19-Help-Center.png`
- **Purpose:** Search support content and browse help categories.

### Required components
- `AppShell`
- `SearchField`
- `HelpCategoryRow`
- `HelpArticleList`
- `EmptyState`

### User actions
- Search topics
- Open category
- Open help article
- Clear search

### Required states
- `default`
- `search-results`
- `no-results`
- `loading`

### Implementation notes
- Use semantic landmarks and real form controls.
- Use neutral demo user data.
- Route transitions must preserve relevant wizard/session state.
- Match hierarchy, spacing, and density before micro-animation.


# Missing-design placeholders


## CORE-01 — Dashboard

- **Route:** `/dashboard`
- **Reason:** Visible in product navigation/flow, but no dedicated PNG was supplied. Build a conservative placeholder shell and replace later.
- Render inside the shared AppShell.
- Show page title, concise status message, and a primary link to `/calendar`.
- Do not invent complex charts or workflows until a design is supplied.


## TRAIN-02 — Roadmap

- **Route:** `/roadmap`
- **Reason:** Visible in sidebar but no dedicated PNG was supplied. Keep route and nav item behind a placeholder.
- Render inside the shared AppShell.
- Show page title, concise status message, and a primary link to `/calendar`.
- Do not invent complex charts or workflows until a design is supplied.


## TRAIN-03 — Import Data

- **Route:** `/import-data`
- **Reason:** Visible in sidebar but no dedicated PNG was supplied. Implement a small integration/import placeholder.
- Render inside the shared AppShell.
- Show page title, concise status message, and a primary link to `/calendar`.
- Do not invent complex charts or workflows until a design is supplied.


## ACCOUNT-05 — General Preferences

- **Route:** `/settings/preferences`
- **Reason:** Visible in some reference sidebars, but no dedicated PNG was supplied. Do not prioritize until a design is added.
- Render inside the shared AppShell.
- Show page title, concise status message, and a primary link to `/calendar`.
- Do not invent complex charts or workflows until a design is supplied.
