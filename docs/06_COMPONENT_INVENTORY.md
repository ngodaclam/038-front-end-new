# 06 — Component Inventory

## Foundations
- `Logo`
- `Icon`
- `Container`
- `Stack`
- `Inline`
- `VisuallyHidden`

## Actions
- `Button` — primary, secondary, ghost, destructive, icon; sizes sm/md/lg; states default/hover/pressed/disabled/loading.
- `LinkButton`
- `BackButton`
- `DropdownMenu`

## Forms
- `Field`
- `TextInput`
- `EmailInput`
- `NumberInput`
- `DateInput`
- `Select`
- `Textarea`
- `Checkbox`
- `RadioGroup`
- `Switch`
- `OtpInput`
- `FormError`
- `AutosaveStatus`

## Navigation
- `MarketingHeader`
- `AppShell`
- `Sidebar`
- `SidebarItem`
- `Topbar`
- `MobileNavDrawer`
- `Tabs`
- `SegmentedControl`
- `Breadcrumb`
- `Pagination`

## Display
- `Card`
- `MetricCard`
- `StatusBadge`
- `SportChip`
- `Alert`
- `EmptyState`
- `Skeleton`
- `Modal`
- `Toast`
- `DataTable`

## Training domain
- `SportOptionCard`
- `PlanBuilderHeader`
- `WizardStepTabs`
- `WizardFooter`
- `RaceForm`
- `PrioritySelector`
- `VolumeCard`
- `ThresholdFields`
- `ReviewSection`
- `WorkoutEventCard`
- `RestDay`
- `MonthGrid`

## Community and insights
- `ActivityPost`
- `RouteMapPlaceholder`
- `ChallengeCard`
- `ClubStrip`
- `CoachBanner`
- `PaceProfileChart`
- `TimeRangeTabs`

## Account
- `ProfilePhotoCard`
- `ChoiceCard`
- `ConnectionsTable`
- `IntegrationRow`
- `PaymentMethodCard`
- `HelpCategoryRow`

## Component rules

- A repeated visual pattern appearing in two routes becomes a component.
- Page-specific compositions should not leak feature-specific props into generic primitives.
- Every public component should have a typed props interface.
- Use variants rather than copied CSS classes.
