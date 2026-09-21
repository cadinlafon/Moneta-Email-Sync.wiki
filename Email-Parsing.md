# Email Parsing

## Pipeline

```text
Gmail message
   ↓
IMAP headers
   ↓
Candidate filter
   ↓
MIME/plain-text extraction
   ↓
Workers AI
   ↓
ExtractedTransaction
   ↓
Confidence gate
```

## Extracted transaction shape

```ts
export type ExtractedTransaction = {
  isTransaction: boolean;
  type: "income" | "expense" | "reimbursement" | "refund" | "transfer" | "other";
  amount: number | null;
  currency: string | null;
  date: string | null;
  merchant: string | null;
  description: string | null;
  institution: string | null;
  accountHint: string | null;
  confidence: number;
};
```

## Confidence gates

Default configuration:

```text
>= 0.90  -> automatic import
>= 0.70  -> review queue
<  0.70  -> ignored
```

The thresholds are configurable through Worker variables.

## Parsing principles

The parser should prefer information explicitly present in the email. If a field cannot be reliably extracted, it should remain null rather than being invented.

## MIME handling

The connector extracts readable message content from MIME email data. Full email bodies are processed in memory and are not stored as a permanent email archive by the Worker.

## Adding institution-specific logic

For deterministic improvements, add provider/institution rules before changing the AI prompt. Keep the final transaction schema stable so consuming applications do not have to change.
