# Automation and Sync

## Manual sync

Use:

```http
POST /email/sync
```

This performs one sync pass immediately.

## Scheduled sync

Cloudflare triggers the Worker every five minutes:

```cron
*/5 * * * *
```

The Worker then checks every stored Gmail connection and determines whether it is due.

## Available schedules

```text
manual
5min
10min
15min
30min
hourly
2h
daily
custom
```

Custom intervals are 5 minutes to 7 days.

## Incremental search

After the first sync, the Worker uses the last sync timestamp as a starting point with a one-day overlap. This protects against Gmail search/date granularity issues.

## Idempotency

Repeated scans are safe because processed message IDs and fuzzy transaction matching prevent duplicate imports.

## Failure behavior

If a scheduled sync fails, that connection is marked `error` and the failure is logged. The scheduler continues to other users.

## Operational recommendations

- Monitor sync errors.
- Monitor imported/reviewed counts.
- Test schedule changes.
- Keep the cron cadence at or below the shortest supported interval.
- Avoid unnecessarily aggressive sync schedules for large mailboxes.
