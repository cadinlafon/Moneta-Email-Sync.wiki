# Testing

## Type checking

```bash
cd worker
npm run typecheck
```

## Local Worker

```bash
npm run dev
```

## Recommended test account

Use a dedicated Gmail account with synthetic/test financial emails. Do not test against a mailbox containing data you cannot safely expose to a development environment.

## Test matrix

### Authentication

- No Authorization header → `401`
- Invalid token → `401`
- Expired token → `401`
- Valid token → request reaches endpoint

### Connection

- Missing email → `400`
- Missing App Password → `400`
- Invalid Gmail credentials → `401`
- Valid credentials → connection stored

### Sync

- No connection → `400`
- No matching emails → zero imports
- High-confidence transaction → automatic import
- Medium-confidence transaction → review item
- Low-confidence/non-transaction → ignored
- Same message twice → no duplicate
- Fuzzy duplicate → no duplicate

### Review

- Approve → transaction created + balance updated
- Reject → no ledger transaction
- Approve twice → `409`

### Scheduling

- Manual schedule → never auto-sync
- Custom <5 minutes → reject
- Custom >10080 minutes → reject
- Due scheduled account → sync
- Failed account → other accounts continue

## Parser regression tests

Whenever an institution's email format changes, add a sanitized fixture and verify extracted fields before changing production rules.
