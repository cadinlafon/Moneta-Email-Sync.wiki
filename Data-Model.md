# Data Model

The Worker expects data under:

```text
users/{uid}/...
```

## Existing application collections

### `accounts`

Required fields:

```text
name
current_balance
```

### `categories`

Required fields:

```text
name
kind = income | expense
```

### `transactions`

Imported transactions use fields including:

```text
account_id
 to_account_id
category_id
type
amount
occurred_on
description
merchant
notes
receipt_url
created_at
email_message_id
```

## Worker-owned collections

### `email_connections/gmail`

Stores connection state, encrypted App Password material, schedule, search settings, timestamps, and counters.

### `processed_emails/{messageId}`

Stores the outcome and minimal metadata for a processed email.

### `review_transactions/{id}`

Stores AI suggestions waiting for user approval/rejection.

## Review transaction

```ts
{
  id: string;
  message_id: string;
  type: TransactionType;
  amount: number;
  currency: string;
  occurred_on: string;
  merchant: string | null;
  description: string | null;
  institution: string | null;
  category_id: string | null;
  account_id: string | null;
  email_subject: string;
  email_from: string;
  confidence: number;
  status: "pending" | "approved" | "rejected";
  created_at: string;
}
```

## Adapting to another app

If your app uses different collection names or transaction shapes, update `worker/src/firestore.ts` and `worker/src/sync-core.ts` while preserving the public API if possible.
