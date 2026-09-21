# Examples

The frontend package is designed to be copied into an existing React application.

## Minimal frontend setup

```tsx
import { EmailConnectionCard } from "./components/email-connection-card";
import { SyncEmailButton } from "./components/sync-email-button";
import { EmailReviewList } from "./components/email-review-list";

export function EmailSettings() {
  return (
    <>
      <EmailConnectionCard />
      <SyncEmailButton />
    </>
  );
}
```

## Worker request

```ts
const token = await auth.currentUser?.getIdToken();

await fetch(`${import.meta.env.VITE_EMAIL_WORKER_URL}/email/sync`, {
  method: "POST",
  headers: {
    Authorization: `Bearer ${token}`,
  },
});
```

## Review page

```tsx
export function ReviewPage() {
  return <EmailReviewList />;
}
```

The supplied review component approves/rejects suggestions through the Worker API. Add your application's transaction/account query keys to its invalidation logic so other screens refresh after approval.

## More examples

See:

- [[JavaScript Example]]
- [[TypeScript Example]]
- [[React Example]]
- [[Node.js Example]]
- [[Firebase Example]]
- [[Cloudflare Example]]
