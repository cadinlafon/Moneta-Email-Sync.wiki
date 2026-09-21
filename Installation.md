# Installation

## Repository layout

```text
Moneta-Email-Sync/
├── worker/
│   ├── src/
│   ├── package.json
│   ├── tsconfig.json
│   ├── wrangler.toml
│   └── .dev.vars.example
├── frontend/
│   ├── components/
│   ├── lib/email-connection.ts
│   └── .env.example
├── firestore.rules.example
├── README.md
└── SETUP.md
```

## Worker dependencies

The Worker uses:

- Hono
- jose
- Cloudflare Workers Types
- TypeScript
- Wrangler

Install with:

```bash
cd worker
npm install
```

## Frontend dependencies

The supplied React components assume:

- Firebase Auth
- TanStack Query
- Sonner
- Lucide React
- shadcn/ui components: Button, Card, Badge, Input, Label, Select, Dialog, Alert Dialog, Skeleton

If your project uses different libraries, replace the UI/query imports while keeping the API client behavior.

## Frontend Firebase import

The reference components expect:

```ts
import { auth } from "@/services/firebase";
```

Change that path to your Firebase Auth instance.

## Environment variables

Frontend:

```env
VITE_EMAIL_WORKER_URL=https://email-sync-worker.<your-subdomain>.workers.dev
```

Worker secrets:

```text
FIREBASE_SERVICE_ACCOUNT
FIREBASE_PROJECT_ID
TOKEN_ENCRYPTION_KEY
```

See [[Configuration]].

## Production deployment

```bash
cd worker
npx wrangler login
npx wrangler deploy
```

Set production secrets with `wrangler secret put` before deployment.
