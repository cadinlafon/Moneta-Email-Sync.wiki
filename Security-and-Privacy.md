# Security and Privacy

This integration handles financial email data. Treat it as sensitive infrastructure.

## Credentials

### Firebase service account

The service account JSON is server-only. Store it as a Worker secret.

### Gmail App Password

The App Password:

- is supplied only during connection
- is verified by Gmail IMAP
- is encrypted with AES-GCM before Firestore storage
- is decrypted only when the Worker needs to open an IMAP session
- must never be logged

### Encryption key

`TOKEN_ENCRYPTION_KEY` protects stored App Passwords. Losing the key means existing encrypted credentials cannot be decrypted.

## Authentication

Every `/email/*` request requires a verified Firebase ID token. The Worker derives the UID from the verified token rather than trusting a UID supplied by the browser.

## CORS

Set `ALLOWED_ORIGINS` to only the origins that should call the Worker.

## Email bodies

Full email bodies are processed in memory. The Worker does not intentionally maintain an email archive.

## Firestore rules

The Worker uses a service account and therefore does not depend on browser Firestore rules for its server-side writes. Browser rules should still prevent a user from accessing another user's data.

The browser should not directly read the `email_connections` document because it contains encrypted credential material.

## Logging

Never log:

- App Passwords
- service account JSON
- full email bodies
- sensitive account numbers
- authentication tokens

Keep production logs limited to operational errors and non-sensitive identifiers.

## Recommended production controls

- Use separate Firebase projects for development and production.
- Restrict Cloudflare Worker secrets.
- Review Firestore security rules.
- Keep dependencies updated.
- Rotate compromised credentials immediately.
- Use a dedicated test Gmail account for development.
- Publish only sanitized example emails.

## Current authentication limitation

Gmail uses App Password authentication rather than OAuth in this version. OAuth should be considered for a future production-grade provider experience.
