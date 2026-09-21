# Troubleshooting

## "Missing authorization header"

Make sure the request includes:

```http
Authorization: Bearer <Firebase ID token>
```

## "Invalid or expired session"

Refresh the Firebase ID token:

```ts
const token = await auth.currentUser?.getIdToken(true);
```

Also verify `FIREBASE_PROJECT_ID` matches the Firebase project used by the frontend.

## Gmail connection rejected

Check:

1. Gmail address is correct.
2. 2-Step Verification is enabled.
3. The App Password is current.
4. Spaces in the App Password are harmless because the Worker strips whitespace.
5. The account permits the IMAP login.

## No transactions found

Check:

- `searchFolder`
- sender keywords
- subject keywords
- the email actually exists in the selected folder
- the email has readable text
- AI model configuration
- `processed_emails` does not already contain the message

Use `/email/scanned` to see which messages were evaluated and their outcomes.

## Transaction went to review

This is expected when confidence is between the review and auto-import thresholds. Adjust thresholds only after testing your email population carefully.

## Duplicate transaction concern

Check both `processed_emails` and the fuzzy duplicate logic. A bank can send multiple notifications for one transaction.

## Sync fails after key rotation

If `TOKEN_ENCRYPTION_KEY` was changed, previously stored encrypted App Passwords may no longer decrypt. Users may need to reconnect their Gmail account unless you have implemented a key migration.

## CORS error

Add the exact browser origin to `ALLOWED_ORIGINS`, for example:

```text
https://app.example.com,http://localhost:5173
```

Do not add a trailing slash to the origin.

## Firestore permission confusion

The Worker uses the Firebase service account and Firestore REST API. Browser Firestore rules do not authorize Worker service-account writes. They still matter for direct browser access to your app's Firestore data.
