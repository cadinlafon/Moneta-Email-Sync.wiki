# JavaScript Example

```js
async function emailSyncRequest(path, options = {}) {
  const user = auth.currentUser;
  if (!user) throw new Error("You must be signed in");

  const token = await user.getIdToken();

  const response = await fetch(`${import.meta.env.VITE_EMAIL_WORKER_URL}${path}`, {
    ...options,
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${token}`,
      ...(options.headers || {}),
    },
  });

  const data = await response.json();
  if (!response.ok) throw new Error(data.error || "Request failed");
  return data;
}

const status = await emailSyncRequest("/email/status");
console.log(status);

const result = await emailSyncRequest("/email/sync", { method: "POST" });
console.log(result);
```

## Connect Gmail

```js
await emailSyncRequest("/email/connect", {
  method: "POST",
  body: JSON.stringify({
    email: gmailAddress,
    appPassword,
  }),
});
```

Do not store the App Password in local storage, source control, analytics, or logs.
