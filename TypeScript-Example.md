# TypeScript Example

```ts
type ApiOptions = RequestInit & { body?: BodyInit | null };

export async function emailApi<T>(path: string, options: ApiOptions = {}): Promise<T> {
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

  const data = (await response.json()) as T & { error?: string };
  if (!response.ok) throw new Error(data.error || "Request failed");
  return data;
}

export type EmailStatus =
  | { status: "not_connected" }
  | {
      status: "connected" | "error";
      email: string;
      provider: "gmail";
      lastSyncedAt: string | null;
      lastSyncError: string | null;
      emailsScannedTotal: number;
      transactionsFoundTotal: number;
      transactionsImportedTotal: number;
    };

const status = await emailApi<EmailStatus>("/email/status");
```
