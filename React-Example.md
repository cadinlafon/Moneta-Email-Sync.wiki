# React Example

```tsx
import { useQuery } from "@tanstack/react-query";
import { EmailConnectionCard } from "./components/email-connection-card";
import { SyncEmailButton } from "./components/sync-email-button";

export function EmailSettingsPage() {
  const status = useQuery({
    queryKey: ["email-status"],
    queryFn: async () => {
      const token = await auth.currentUser?.getIdToken();
      const res = await fetch(`${import.meta.env.VITE_EMAIL_WORKER_URL}/email/status`, {
        headers: { Authorization: `Bearer ${token}` },
      });
      if (!res.ok) throw new Error("Unable to load email status");
      return res.json();
    },
  });

  return (
    <div className="space-y-6">
      <EmailConnectionCard />
      <SyncEmailButton />
      <pre>{JSON.stringify(status.data, null, 2)}</pre>
    </div>
  );
}
```

Mount the review component on a route such as `/needs-review`, or change the link inside the supplied connection card to your own route.
