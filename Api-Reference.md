# API Reference

All `/email/*` endpoints require:

```http
Authorization: Bearer <Firebase ID token>
```

The Worker verifies the token and derives the user ID from its verified `sub` claim.

## `GET /`

Health check. Does not require Firebase authentication.

### Response

```json
{"ok":true,"service":"moneta-email-worker"}
```

## `POST /email/connect`

Connect a Gmail account.

```json
{
  "email": "user@example.com",
  "appPassword": "abcdefghijklmnop"
}
```

The Worker verifies the credentials against Gmail IMAP before storing them.

### Responses

`200`:

```json
{"ok":true}
```

`400`: missing credentials.

`401`: Gmail rejected the credentials.

## `GET /email/status`

Returns connection and sync information.

Possible disconnected response:

```json
{"status":"not_connected"}
```

Connected responses include `email`, `provider`, `lastSyncedAt`, `lastSyncError`, counters, schedule, folder, senders, and keywords.

## `POST /email/sync`

Runs one sync pass.

```http
POST /email/sync
Authorization: Bearer <token>
```

If no connection exists, returns `400`.

The returned sync result contains the discovered/imported/reviewed outcomes produced by the sync core.

## `POST /email/disconnect`

Deletes the stored Gmail connection. Existing imported transactions and review history are kept.

```json
{"ok":true}
```

## `POST /email/schedule`

```json
{
  "frequency": "hourly"
}
```

For custom schedules:

```json
{
  "frequency": "custom",
  "customMinutes": 120
}
```

Custom values must be between 5 and 10080 minutes.

## `POST /email/search-settings`

```json
{
  "folder": "INBOX",
  "senders": ["bank.com", "paypal.com"],
  "keywords": ["purchase", "payment", "receipt"]
}
```

At least one sender or keyword is required. Changing these settings resets `last_synced_at` so the next sync can search older messages under the new criteria.

## `GET /email/scanned`

Returns up to 100 recently processed email records.

Each item includes:

```json
{
  "id": "message-id",
  "from": "sender@example.com",
  "subject": "Payment received",
  "outcome": "imported",
  "processedAt": "2026-09-21T20:00:00.000Z"
}
```

## `POST /email/reprocess`

Re-classifies a previously scanned message.

```json
{"messageId":"abc123"}
```

Useful when an email was previously ignored or classified incorrectly.

## `GET /email/review`

Returns pending review transactions, newest first.

## `POST /email/review/:id/approve`

Approves a review item and creates the real transaction.

Optional overrides:

```json
{
  "amount": 42.50,
  "type": "expense",
  "occurred_on": "2026-09-21",
  "merchant": "Example Store",
  "description": "Purchase",
  "category_id": "groceries",
  "account_id": "checking"
}
```

## `POST /email/review/:id/reject`

Marks the review item rejected without creating a ledger transaction.

```json
{"ok":true}
```

## Common status codes

| Code | Meaning |
|---:|---|
| `200` | Successful request |
| `400` | Invalid request or missing connection |
| `401` | Missing/invalid Firebase token or Gmail credentials |
| `404` | Resource not found |
| `409` | Review item already decided |
| `502` | Sync failed upstream |
| `500` | Unexpected Worker error |
