# Supported Institutions

The project currently provides a **generic financial-email parser**, not a fixed institution-by-institution API catalog.

## How support works

An institution can work when its emails are searchable and contain enough information for the parser to extract transaction fields.

The default sender and keyword filters are intended to narrow Gmail searches toward common financial notifications. Users can customize them through `/email/search-settings`.

## Compatibility checklist

Before listing an institution as tested, verify:

| Capability | Tested |
|---|---|
| Sender filter | ☐ |
| Subject filter | ☐ |
| Amount extraction | ☐ |
| Merchant extraction | ☐ |
| Date extraction | ☐ |
| Transaction type | ☐ |
| Account identification | ☐ |
| Duplicate behavior | ☐ |
| Review behavior | ☐ |
| Refund behavior | ☐ |
| Transfer behavior | ☐ |

## Recommended test record

For every tested institution, document:

- Institution name
- Email sender domains
- Typical subject lines
- Transaction types tested
- Known fields that are missing
- Sample sanitized email
- Parser version
- Test date

Never publish real customer emails, account numbers, addresses, transaction IDs, or other private financial data.
