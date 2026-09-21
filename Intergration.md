# Integration Guide

## What you copy

From `frontend/`:

```text
lib/email-connection.ts
components/email-connection-card.tsx
components/sync-email-button.tsx
components/email-review-list.tsx
components/string-list-editor.tsx
components/empty-state.tsx
```

From `worker/`:

```text
src/
wrangler.toml
package.json
tsconfig.json
.dev.vars.example
```

## Frontend wiring

1. Copy the frontend client/components.
2. Change Firebase Auth imports to your project.
3. Set `VITE_EMAIL_WORKER_URL`.
4. Render `EmailConnectionCard` in settings.
5. Render `SyncEmailButton` wherever manual sync belongs.
6. Render `EmailReviewList` on a review route.
7. Update query invalidation to refresh your own transaction/account pages.

## Backend wiring

1. Create the Worker.
2. Configure Workers AI.
3. Configure Firebase secrets.
4. Set `ALLOWED_ORIGINS`.
5. Deploy.
6. Put the Worker URL into the frontend.

## Existing application contract

The Worker assumes your app already has user-scoped:

```text
accounts
categories
transactions
```

If your schema differs, adapt the data-access layer.

## Recommended user flow

```text
Settings
  ↓
Connect Gmail
  ↓
Verify credentials
  ↓
Save encrypted connection
  ↓
Sync now / scheduled sync
  ↓
Automatic transaction OR review item
  ↓
User corrects/approves review item
  ↓
Transaction appears in normal ledger
```
