# Transactions

## Transaction types

The Worker supports:

- `income`
- `expense`
- `reimbursement`
- `refund`
- `transfer`

## Amounts

Amounts are represented as positive numbers. Transaction `type` determines how the account balance changes.

| Type | Balance effect |
|---|---:|
| income | `+amount` |
| expense | `-amount` |
| reimbursement | `+amount` |
| refund | `+amount` |
| transfer | `0` |

## Automatic import

A transaction is automatically written when its AI confidence meets `CONFIDENCE_AUTO_IMPORT` and the extracted result passes the sync core's validation/deduplication checks.

## Review import

Medium-confidence transactions are stored as review items. Approval can optionally override:

- amount
- type
- date
- merchant
- description
- category
- account

## Account matching

The sync process uses the user's existing accounts and matching hints from the extracted email. If no account can be confidently matched, review/uncategorized handling should be used rather than inventing an account.

## Balance consistency

The Worker writes the transaction and account balance update together through a Firestore transaction. This is important because an imported transaction should not appear without its corresponding balance change.
