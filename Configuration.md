# Configuration

## `wrangler.toml`

The reference configuration contains:

```toml
name = "email-sync-worker"
main = "src/index.ts"
compatibility_date = "2024-11-01"
compatibility_flags = ["nodejs_compat"]
```

### Workers AI

```toml
[ai]
binding = "AI"
```

### Cron

```toml
[triggers]
crons = ["*/5 * * * *"]
```

### Variables

| Variable | Purpose | Example |
|---|---|---|
| `ALLOWED_ORIGINS` | CORS allowlist | `https://app.example.com,http://localhost:5173` |
| `CONFIDENCE_AUTO_IMPORT` | Automatic import threshold | `0.90` |
| `CONFIDENCE_REVIEW` | Review threshold | `0.70` |
| `AI_MODEL` | Workers AI model | `@cf/meta/llama-3.1-8b-instruct-fast` |

## Secrets

Never put these in `wrangler.toml`:

| Secret | Purpose |
|---|---|
| `FIREBASE_SERVICE_ACCOUNT` | Server-side Firestore access |
| `FIREBASE_PROJECT_ID` | Firebase token verification/project identity |
| `TOKEN_ENCRYPTION_KEY` | AES-GCM key for stored App Passwords |

## Encryption key

Generate once:

```bash
openssl rand -base64 32
```

Treat this key as long-lived. Existing encrypted App Passwords cannot be decrypted if the key is lost or rotated without a migration/reconnection strategy.

## Sync frequency

Supported values:

- `manual`
- `5min`
- `10min`
- `15min`
- `30min`
- `hourly`
- `2h`
- `daily`
- `custom`

Custom intervals are accepted from **5 minutes through 7 days (10080 minutes)**.

## Search configuration

Each connection stores:

- Gmail folder
- Sender keywords
- Subject keywords

Each sender/keyword is trimmed, lowercased, deduplicated, and limited to 80 characters. Up to 50 items per list are retained.
