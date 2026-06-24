# 07 — UI States

## Global asynchronous states

### Loading
- Use route skeletons for first load.
- Keep sidebar/topbar stable.
- Match the geometry of final cards and tables.

### Empty
- Explain why content is empty.
- Provide one useful next action.
- Avoid celebratory or alarming copy for neutral empty states.

### Error
- Use concise, human-readable text.
- Offer retry when retry is meaningful.
- Preserve user-entered form values.

### Success
- Use toast for lightweight saves.
- Use page-level confirmation for plan generation and connection changes.

### Disabled
- Preserve readable contrast.
- Explain disabled reason through nearby copy or accessible description when not obvious.

## Feature-specific states

### OTP
- 6 empty cells.
- Partially entered.
- Complete and submitting.
- Incorrect.
- Expired.
- Resend countdown.

### Plan Builder
- Valid step.
- Step with warnings that can continue.
- Step with blocking required-field errors.
- Saving state.
- Generate-plan loading and failure.

### Integrations
- Connected.
- Not connected.
- Connecting.
- Connection failed.
- Disconnect confirmation.

### Calendar
- Populated month.
- Empty month.
- Filtered no results.
- Selected workout.
- Add-workout modal.

### Profile/settings
- Clean.
- Dirty.
- Saving.
- Saved.
- Save error.
