# Runtime flow

Use validation to read current eligibility. Use a separate, scoped API credential on your backend for writes. V3 does not use the earlier activation, heartbeat or session-token routes.

## Validation and key exposure

`POST /validate` requires only the licence credential in its JSON body. It does not consume usage, register devices or register IPs. An eligibility decision returns HTTP 200 with `data:{valid,code,reason,evaluatedAt,license}`. An unknown credential produces `LICENSE_INVALID` and `license:null`. A known key returns its full view even when disabled, expired or rejected for the expected group. Infrastructure failures return an error such as 503, never a successful validity decision.

`expectedGroupId` has three meanings:

| Input        | Accepted association                     |
| ------------ | ---------------------------------------- |
| Omitted      | Any group or no group; no purpose check. |
| `null`       | Ungrouped keys only.                     |
| A group UUID | Only that group.                         |

Use the expected group when a credential should serve one purpose. Optional `userId` checks the linked user; optional `hardwareId` identifies a previously registered device. Expiry is exclusive: a key is expired when database time is greater than or equal to `expiresAt`.

**Possession of the key grants access to all validation data.** The view includes IDs, enabled/disabled state and reason, expiry, associated group/user names and metadata, licence metadata, key format, creator/updater IDs and timestamps, all named counters and limits/reset schedules, device/IP caps, allowed IP rules, raw registered hardware IDs and registered IPs. It excludes administrative notes on the licence and nested group/user records, plaintext credentials, credential hashes, master/API secrets and webhook secrets. Metadata remains bearer-visible; notes belong to authorised administrative views.

An exhausted counter does not change `valid`. Your integration decides how to use returned usage data. Keyzori cannot stop an integration from ignoring a decision, sharing a key or storing it insecurely; protect the credential at the integration boundary.

With a null device/IP cap, validation does not require that kind of registration. A zero cap admits no registrations. Storage is bounded to 1,000 registered devices and 1,000 registered IPs per licence even when eligibility is uncapped. Lowering a positive cap preserves existing registrations and prevents new ones until there is capacity. Register through `POST /licenses/hardware/register` with `licenseId` and `hardwareId`, or `POST /licenses/ips/register` with `licenseId` and `ip`. Each route requires the relevant registration permission. A hardware ID is an identifier, not proof of a physical device.

## Usage counters and retries

Define optional named counters with `meters:{upsert:[...],remove:[...]}` on licence creation/update. At most 128 counters exist per key. New counters start at zero, default to integer precision 0, have unlimited capacity when `limit` is omitted/null, and never reset when `schedule` is omitted/null. A limit of `"0"` accepts no positive consumption. Decimal mode defaults to precision 6 and supports an explicit precision from 0 to 6.

Values, limits and increments are decimal **strings**, with at most `15 - precision` integer digits and `precision` significant fractional digits. Integer counters therefore allow 15 integer digits; precision-6 counters allow nine integer and six fractional digits. Keyzori uses exact PostgreSQL numeric arithmetic and rejects excess precision instead of rounding. Changing precision must preserve already recorded usage. Upserting an existing counter preserves omitted fields and its value.

Example monthly counter:

```json
{
  "meters": {
    "upsert": [
      {
        "name": "requests",
        "limit": "1000",
        "schedule": {
          "interval": "month",
          "day": 1,
          "time": "00:00",
          "timezone": "UTC"
        }
      }
    ]
  }
}
```

`POST /licenses/consume` requires an enabled **API key** with `usage:consume`, access to the licence's group and a unique `Idempotency-Key` for that logical operation. The environment master retains unrestricted access, including consumption. Licence credentials alone cannot consume:

```json
{ "licenseId": "<id>", "usage": { "requests": "1" } }
```

Every increment must be positive. All named increments either commit together or fail together; concurrent requests cannot spend the same remaining capacity. Consumption checks current key eligibility, consumption-start instants and registrations, then atomically records counter changes, audit evidence, an integration event and an accepted-usage receipt. `data` includes the operation ID, timestamp, `replayed`, and per-counter before/after/limit values, stable `counterId`, `definitionRevision`, `resetGeneration`, `periodId` and period bounds. A rejection rolls back due-reset writes and every requested counter together.

Reuse the same idempotency key and identical body when retrying. Consumption deduplicates permanently by `(licenseId, API-principal ID, idempotency key)` while its accepted-usage ledger is retained. Counter resets and credential rotation do not erase that identity. Changed input conflicts. Current authentication, permissions and key eligibility are still checked on replay, so an earlier acceptance does not grant future authority. Use a different identity for a genuinely new operation. `GET /usage/operations/:id` retrieves accepted historical evidence using `usage:read` and current authority over its retained group context, including after the licence is deleted. If a response was lost, `GET /usage/operations?licenseId=<id>` with the original `Idempotency-Key` looks up the caller's original accepted operation without attempting consumption again.

Other administrative operations use expiring idempotency receipts: **24 hours by default**, configurable with `idempotencyRetentionSeconds`. After expiry, a repeated key may execute again. Issuance and rotation require an idempotency key; retries never re-disclose secrets and return `SECRET_ALREADY_ISSUED` with recovery resource IDs. Replay of administrative operations also checks current authority and request fingerprint. Licence rotation changes the credential, not the licence ID or counters.

`POST /licenses/meters/adjust` requires `usage:adjust` and an explicit action: `set`, `increment`, `decrement` or `reset`. Only `reset` omits the value. A schedule requires its interval; an existing counter retains its numeric mode and precision when a partial definition edit omits them. Licence/API-key expiry and counter start instants are stored to millisecond precision; supply at most three fractional digits on writes. Query cutoffs may be more precise.

## Reset boundaries

A schedule specifies `interval` (`day`, `week`, `month` or `year`) and uses `UTC` unless a supported PostgreSQL timezone name is supplied. Define calendar fields with `time` (`HH:mm`): weekly schedules require `dayOfWeek` 1–7, Monday through Sunday; monthly schedules require `day`; yearly schedules require `month` and `day`. Alternatively provide `anchorAt`, a local date/time such as `2028-02-29T09:00:00` without an offset, interpreted in the schedule's timezone. It supplies the recurring calendar phase in both directions; do not combine it with `time`/`dayOfWeek`/`day`/`month`. Extra interval-specific fields are rejected.

Periods are half-open: `[previous boundary, next boundary)`. At the next boundary, usage belongs to the new period. A monthly day beyond the month's end clamps to its last day, then returns to the requested day in later months; yearly February 29 clamps to February 28 outside leap years. Calendar periods are not fixed-duration rolling windows.

Optional counter-level `startsAt` is an absolute timestamp with an explicit UTC offset. Consumption is rejected before that instant and allowed at it. Omitted/null means no consumption-start restriction. It does not invalidate the licence or change the calendar phase. `schedule.anchorAt` defines recurring reset boundaries, not when spending begins. For example, a monthly January-31 anchor can recur on February's last day and return to March 31 while an independent future `startsAt` blocks consumption until the chosen activation instant.

PostgreSQL resolves local-time DST gaps using the offset immediately before the forward jump, and repeated times using the offset immediately after the backward jump. This can shift a nonexistent wall time forward and selects one occurrence of a repeated time. Calendar days may therefore last 23 or 25 hours. See [PostgreSQL's timestamp rules](https://www.postgresql.org/docs/current/datetime-invalid-input.html).

Validation projects overdue counters as zero without writing resets. Consumption/administrative updates and bounded maintenance materialise resets under locks. After downtime, missed periods collapse to the current period rather than generating one write per missed interval. `nextResetAt`, `lastScheduledResetAt` and `lastResetAt` distinguish planned boundaries from the time a reset was persisted.
