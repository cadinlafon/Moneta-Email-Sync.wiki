# Moneta Email Sync

> Connect a Gmail inbox to your application, detect financial emails, extract transaction data with AI, and import or review the results.

**Moneta Email Sync** is a drop-in backend/frontend integration built with **Cloudflare Workers, Workers AI, Firebase Authentication, Firestore, Gmail IMAP, Hono, React, and TypeScript**.

## What it does

1. Authenticates the signed-in user with a Firebase ID token.
2. Connects the user's Gmail account through IMAP using a Google App Password.
3. Searches selected folders using sender and subject keywords.
4. Reads candidate email bodies in memory.
5. Uses Cloudflare Workers AI to identify and extract transactions.
6. Applies confidence thresholds.
7. Automatically imports high-confidence transactions.
8. Sends medium-confidence results to a review queue.
9. Ignores low-confidence/non-transaction emails.
10. Prevents duplicate imports and keeps account balances synchronized.

## Quick links

- [[Quick Start]] — get a working deployment running.
- [[Integration]] — understand what you need to wire into your application.
- [[API Reference]] — endpoint-by-endpoint reference.
- [[Data Model]] — Firestore collections and transaction shapes.
- [[Security and Privacy]] — important security requirements.
- [[Examples]] — copy-paste frontend/backend examples.
- [[Troubleshooting]] — common problems and fixes.

## Architecture

```text
Your React App
     |
     | Firebase ID token
     v
Cloudflare Worker
     |
     +--> Gmail IMAP
     |      |
     |      +--> Search candidate messages
     |      +--> Fetch message body
     |
     +--> Workers AI
     |      |
     |      +--> Transaction extraction
     |      +--> Confidence score
     |
     +--> Firestore REST API
            |
            +--> Accounts
            +--> Categories
            +--> Transactions
            +--> Email connection
            +--> Review queue
            +--> Processed emails
```

## Important limitation

The current implementation uses **Gmail IMAP + Google App Passwords**, not OAuth. It is intentionally simple to deploy and does not require a Google Cloud OAuth consent screen, but OAuth is the intended future direction. See [[Email Providers]] and [[Roadmap]].

## Requirements

- Firebase Authentication + Firestore
- Cloudflare Workers
- Cloudflare Workers AI
- Node.js 18+
- Gmail account with 2-Step Verification and an App Password

## License

See [[License and Legal]].
