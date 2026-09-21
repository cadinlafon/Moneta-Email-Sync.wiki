# Quick Start

This guide gets the reference implementation running with the fewest steps.

## 1. Prerequisites

Install:

- Node.js 18 or newer
- npm
- A Firebase project with Authentication and Firestore
- A Cloudflare account with Workers AI available
- A Gmail account for testing

## 2. Configure Firebase

Create or use a Firebase project and enable:

- Firebase Authentication
- Firestore Database

Create a Firebase service account:

**Firebase Console → Project settings → Service accounts → Generate new private key**

Keep the downloaded JSON private.

## 3. Configure the Worker

```bash
cd worker
npm install
cp .dev.vars.example .dev.vars
```

Set these values in `.dev.vars`:

```text
FIREBASE_SERVICE_ACCOUNT=<your service-account JSON on one line>
FIREBASE_PROJECT_ID=<your Firebase project ID>
TOKEN_ENCRYPTION_KEY=<32-byte base64 key>
```

Generate the encryption key with:

```bash
openssl rand -base64 32
```

## 4. Configure allowed origins

Edit `worker/wrangler.toml`:

```toml
[vars]
ALLOWED_ORIGINS = "https://your-app.example.com,http://localhost:5173"
CONFIDENCE_AUTO_IMPORT = "0.90"
CONFIDENCE_REVIEW = "0.70"
AI_MODEL = "@cf/meta/llama-3.1-8b-instruct-fast"
```

## 5. Run locally

```bash
npm run dev
```

The Worker normally runs at `http://localhost:8787`.

## 6. Configure the frontend

Copy the files under `frontend/` into your React application and set:

```env
VITE_EMAIL_WORKER_URL=http://localhost:8787
```

The included components expect Firebase Auth, TanStack Query, Sonner, Lucide React, and shadcn/ui. See [[Installation]] for the full list.

## 7. Create a Gmail App Password

1. Turn on 2-Step Verification on the Gmail account.
2. Open Google's App Passwords page.
3. Create an App Password.
4. Copy the generated password.
5. Enter the Gmail address and App Password in your app's connection UI.

Do not put a user's App Password in your frontend source code or `.env` file.

## 8. Deploy

```bash
cd worker
npx wrangler login
npx wrangler secret put FIREBASE_SERVICE_ACCOUNT
npx wrangler secret put FIREBASE_PROJECT_ID
npx wrangler secret put TOKEN_ENCRYPTION_KEY
npx wrangler deploy
```

Then update `ALLOWED_ORIGINS` with your production app origin and deploy again.

## 9. Test

After connecting Gmail:

```http
GET /email/status
```

Then:

```http
POST /email/sync
```

Check the returned counts and the review queue.

## Next steps

- [[Configuration]]
- [[API Reference]]
- [[Data Model]]
- [[Security and Privacy]]
