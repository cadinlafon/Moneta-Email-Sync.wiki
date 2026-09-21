# Node.js Example

The Worker is intended to be called from your application. A Node backend should forward a user's Firebase ID token rather than inventing a UID.

```ts
export async function syncEmail(firebaseIdToken: string) {
  const response = await fetch(`${process.env.EMAIL_WORKER_URL}/email/sync`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${firebaseIdToken}`,
    },
  });

  if (!response.ok) {
    throw new Error(`Email sync failed: ${response.status}`);
  }

  return response.json();
}
```

If you have a trusted server-side Firebase integration, you can obtain the user's ID token through your normal authenticated session flow and forward it to the Worker.
