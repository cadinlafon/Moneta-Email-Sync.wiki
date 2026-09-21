# Releases and Changelog

## Versioning

Use semantic versioning when the project becomes a published package/API:

```text
MAJOR.MINOR.PATCH
```

- **MAJOR** — breaking API/data behavior
- **MINOR** — backwards-compatible features
- **PATCH** — backwards-compatible fixes

## Current extracted project

The Worker package currently declares:

```json
{
  "name": "email-sync-worker",
  "version": "0.1.0"
}
```

## Release checklist

- [ ] Run typecheck
- [ ] Test authentication
- [ ] Test Gmail connection
- [ ] Test manual sync
- [ ] Test review approval/rejection
- [ ] Test deduplication
- [ ] Test scheduling
- [ ] Review Firestore changes
- [ ] Review security-sensitive changes
- [ ] Update wiki
- [ ] Update README
- [ ] Record breaking changes

## Changelog

### 0.1.0

Initial extracted Moneta Email Sync implementation with:

- Gmail IMAP/App Password connection
- Firebase ID token verification
- Firestore REST integration
- Workers AI transaction extraction
- Confidence-based import/review flow
- Search settings
- Scheduled sync
- Deduplication
- Review queue
- React frontend components
