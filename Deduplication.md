# Deduplication

Moneta Email Sync uses more than one duplicate defense.

## 1. Message ID deduplication

Every processed email is recorded under:

```text
users/{uid}/processed_emails/{messageId}
```

If the same message ID is encountered again, it is skipped.

## 2. Fuzzy transaction deduplication

Some financial institutions send multiple messages about the same transaction. The fuzzy check compares:

- transaction type
- amount within one cent
- transaction date within one day
- merchant similarity when merchant values exist

This catches cases where message IDs differ but the transaction looks materially identical.

## Why both?

Message IDs protect against rescanning the same email. Fuzzy matching protects against separate emails describing the same underlying transaction.

## Reprocessing

`POST /email/reprocess` allows a previously scanned message to be classified again. Reprocessing must continue to respect duplicate protections so a corrected classification does not create duplicate ledger entries.

## Search overlap

The sync intentionally overlaps the previous sync window by one day. This is safe because deduplication makes repeated scanning idempotent at the application level.
