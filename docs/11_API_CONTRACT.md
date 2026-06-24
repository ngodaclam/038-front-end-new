# 11 — Mock API Contract

All endpoints are frontend mock contracts. They may be implemented using local functions, MSW, route handlers, or a simple in-memory repository.

## Authentication

### `POST /api/auth/request-code`
Request:
```json
{ "email": "demo@slabai.app", "intent": "register" }
```
Response:
```json
{ "requestId": "otp_demo_01", "retryAfterSeconds": 60 }
```

### `POST /api/auth/verify-code`
Request:
```json
{ "requestId": "otp_demo_01", "code": "123456", "remember": true }
```
Response:
```json
{ "session": { "userId": "usr_demo", "authenticated": true, "remember": true } }
```

## Plan Builder

- `GET /api/plan/preferences`
- `PUT /api/plan/preferences`
- `POST /api/plan/generate`
- `GET /api/plan/current`

Generation response:
```json
{ "planId": "plan_demo_01", "status": "generated", "calendarStart": "2026-06-22" }
```

## Calendar and insights

- `GET /api/calendar?from=YYYY-MM-DD&to=YYYY-MM-DD`
- `GET /api/insights/pace-profile?sport=running&range=6w`

## Community

- `GET /api/community/feed?filter=following`
- `POST /api/community/follow/:userId`

## Profile/settings

- `GET /api/me`
- `PATCH /api/me`
- `GET /api/settings/ai-coach`
- `PATCH /api/settings/ai-coach`

## Integrations

- `GET /api/integrations`
- `POST /api/integrations/:provider/connect`
- `POST /api/integrations/:provider/disconnect`

## Billing/help

- `GET /api/billing`
- `POST /api/billing/payment-methods` — mock only
- `GET /api/help/categories`
- `GET /api/help/search?q=...`

## Error shape

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Vui lòng kiểm tra lại thông tin.",
    "fieldErrors": { "email": "Email không hợp lệ." }
  }
}
```
