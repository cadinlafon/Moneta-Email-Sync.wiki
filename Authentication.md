# Authentication

## Application authentication

The frontend authenticates users with Firebase Authentication. For every protected Worker request, send the current Firebase ID token:

```http
Authorization: Bearer <Firebase ID token>
```

## Token verification

The Worker does not trust a UID supplied by the browser. It:

1. Reads the Bearer token.
2. Decodes its JWT header to obtain the signing key ID.
3. Downloads Google's published Firebase signing certificates.
4. Verifies the JWT signature using RS256.
5. Checks the issuer against `https://securetoken.google.com/<project-id>`.
6. Checks the audience against the configured Firebase project ID.
7. Uses the verified `sub` claim as the user's UID.

## Frontend example

```ts
const user = auth.currentUser;
if (!user) throw new Error("Not signed in");

const token = await user.getIdToken();

const response = await fetch(`${WORKER_URL}/email/status`, {
  headers: {
    Authorization: `Bearer ${token}`,
  },
});
```

## Gmail authentication

The current Gmail connector uses:

```text
Gmail IMAP + Google App Password
```

It does not use OAuth.

The App Password is sent only during the connect request, verified by an IMAP login, then encrypted before storage.

## CORS

The Worker only permits origins listed in `ALLOWED_ORIGINS`. Keep this list narrow and do not use `*` for a production financial-data application.
