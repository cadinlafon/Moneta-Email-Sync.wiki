# Webhooks and Events

The current implementation does **not** expose a public outbound webhook endpoint. Events are represented through HTTP responses and Firestore state.

## Current event-like states

- Sync started/completed through `/email/sync`
- Sync failure through `last_sync_error`
- Transaction review through `review_transactions`
- Processed email outcome through `processed_emails`
- Connection status through `email_connections/gmail`

## Building a webhook layer

If your application needs push notifications, a safe pattern is:

```text
Email Sync
   |
   v
Firestore transaction/review write
   |
   v
Your notification worker
   |
   +--> Web Push
   +--> In-app notification
   +--> Email
```

Suggested events:

```text
email.sync.started
email.sync.completed
email.sync.failed
email.transaction.imported
email.transaction.needs_review
email.transaction.rejected
email.connection.connected
email.connection.disconnected
```

## Webhook security recommendations

If you add outbound webhooks:

- Sign payloads with an HMAC secret.
- Include a timestamp.
- Include an event ID.
- Reject stale timestamps.
- Make consumers idempotent.
- Retry transient failures.
- Never include full email bodies in webhook payloads.
