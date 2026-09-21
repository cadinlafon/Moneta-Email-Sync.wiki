# How It Works

## End-to-end flow

```text
Firebase user signs in
        |
        v
Browser receives Firebase ID token
        |
        v
Browser calls Cloudflare Worker
        |
        v
Worker verifies token with Google's Firebase certificates
        |
        v
Worker identifies uid from verified token subject
        |
        v
Worker decrypts stored Gmail App Password
        |
        v
Worker opens Gmail IMAP TLS session
        |
        v
Search folder using sender/keyword filters
        |
        v
Fetch candidate message headers
        |
        v
Skip already processed message IDs
        |
        v
Fetch body for remaining candidates
        |
        v
Workers AI extracts transaction fields
        |
        +---- confidence >= 0.90 ---> import transaction
        |
        +---- confidence >= 0.70 ---> review queue
        |
        +---- otherwise ------------> ignore
```

## Search strategy

Each sync searches the selected Gmail folder. The default search uses known financial sender/subject keywords. When a connection has a previous sync timestamp, the Worker overlaps the search window by one day. This allows Gmail's day-granularity `after:` behavior to be safe while Firestore deduplication prevents re-imports.

## AI extraction

The AI receives email content and returns structured fields including:

- `isTransaction`
- `type`
- `amount`
- `currency`
- `date`
- `merchant`
- `description`
- `institution`
- `accountHint`
- `confidence`

The Worker clamps confidence to `0..1` and uses the configured thresholds.

## Category matching

The Worker does not invent categories. It checks merchant/description keywords against categories that already exist in the user's Firestore data. If no matching category exists, the transaction remains uncategorized.

## Balance updates

When a transaction is created, the Worker updates the matching account balance atomically with the transaction write.

- `expense`: subtract amount
- `transfer`: no balance delta
- `income`: add amount
- `reimbursement`: add amount
- `refund`: add amount

## Scheduled syncing

Cloudflare wakes the Worker every five minutes. That five-minute cron is only a scheduler check; users can select longer intervals. The Worker checks every `email_connections` document and runs only connections whose selected interval is due.

## Failure isolation

A scheduled sync failure for one user is caught and recorded without preventing other users' connections from being checked.
