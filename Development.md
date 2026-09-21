# Development

## Project structure

```text
worker/src/
├── index.ts
├── types.ts
├── middleware.ts
├── firebase-auth.ts
├── firestore.ts
├── connection.ts
├── crypto.ts
├── gmail.ts
├── imap-client.ts
├── imap-gmail.ts
├── mime.ts
├── ai.ts
├── categorize.ts
├── dedupe.ts
├── sync-core.ts
├── scheduled.ts
└── routes/
    ├── connect.ts
    ├── disconnect.ts
    ├── reprocess.ts
    ├── review.ts
    ├── scanned.ts
    ├── schedule.ts
    ├── search-settings.ts
    ├── status.ts
    └── sync.ts
```

## Main responsibilities

| File | Responsibility |
|---|---|
| `index.ts` | Routes, CORS, Worker entrypoint, cron entrypoint |
| `middleware.ts` | Authentication middleware and CORS origin checking |
| `firebase-auth.ts` | Firebase JWT verification |
| `firestore.ts` | Firestore REST client and transaction writes |
| `connection.ts` | Connection persistence and credential encryption/decryption |
| `crypto.ts` | AES-GCM helpers |
| `gmail.ts` | Gmail search/filter defaults |
| `imap-client.ts` | Low-level IMAP protocol |
| `imap-gmail.ts` | Gmail-specific IMAP session |
| `mime.ts` | Email/MIME parsing |
| `ai.ts` | Workers AI extraction |
| `categorize.ts` | Existing-category matching |
| `dedupe.ts` | Message and fuzzy transaction deduplication |
| `sync-core.ts` | Main synchronization pipeline |
| `scheduled.ts` | Scheduled synchronization |
| `routes/*` | HTTP endpoint handlers |

## Local workflow

```bash
cd worker
npm install
npm run typecheck
npm run dev
```

## Making changes

Keep endpoint contracts stable where possible. If you change a response or Firestore shape, update the wiki and frontend client together.

## Adding an institution

Prefer adding deterministic rules or test fixtures without coupling the core sync pipeline to one institution.

## AI changes

When changing the model or prompt:

1. Test known transaction emails.
2. Test non-transaction emails.
3. Test refunds and transfers.
4. Test ambiguous emails.
5. Verify JSON parsing/fallback behavior.
6. Review false positives before raising auto-import thresholds.
