# Cloudflare Example

The backend is a Cloudflare Worker and is deployed with Wrangler.

## Install

```bash
cd worker
npm install
```

## Local development

```bash
npm run dev
```

## Login

```bash
npx wrangler login
```

## Secrets

```bash
npx wrangler secret put FIREBASE_SERVICE_ACCOUNT
npx wrangler secret put FIREBASE_PROJECT_ID
npx wrangler secret put TOKEN_ENCRYPTION_KEY
```

## Deploy

```bash
npx wrangler deploy
```

## Workers AI

The Worker uses the `AI` binding configured in `wrangler.toml`:

```toml
[ai]
binding = "AI"
```

The default model is:

```text
@cf/meta/llama-3.1-8b-instruct-fast
```

## Cron

The Worker checks scheduled connections every five minutes:

```toml
[triggers]
crons = ["*/5 * * * *"]
```

This does not mean every account syncs every five minutes. Each account's stored schedule determines whether it is due.
