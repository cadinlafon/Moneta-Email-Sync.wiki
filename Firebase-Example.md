# Firebase Example

Moneta Email Sync is designed around Firebase Authentication and Firestore.

## Authentication

```ts
import { getAuth } from "firebase/auth";

const auth = getAuth(app);
const token = await auth.currentUser?.getIdToken();
```

Send the token to the Worker:

```ts
await fetch(`${WORKER_URL}/email/status`, {
  headers: {
    Authorization: `Bearer ${token}`,
  },
});
```

## Firestore structure

The Worker expects:

```text
users/{uid}/accounts
users/{uid}/categories
users/{uid}/transactions
users/{uid}/email_connections/gmail
users/{uid}/processed_emails/{messageId}
users/{uid}/review_transactions/{id}
```

## Rules

Use the included `firestore.rules.example` as a starting point. Browser access should be restricted to the authenticated user's own `users/{uid}` tree, and credential-containing connection documents should remain server-only.
