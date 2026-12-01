# Operations

Monitor readiness separately from liveness. Back up PostgreSQL, restore its role grants, and keep the webhook encryption key with the matching database backup. Review [Configuration](Configuration) before exposing operator endpoints.

## Audit history

`GET /audits` requires `audits:read` and applies current group restrictions. Records contain actor, action, target, request ID, reason, timestamp and meaningful changed fields. Audit history is separate from integration events and JSON operational logs. Failed-validation evidence is rate-gated rather than a promise to retain every rejected request. Secret values and hashes are excluded from audit changes.

Audit records and accepted-usage operations are retained indefinitely, including after associated entities are deleted; their stable identity and historical authority context survive deletion. The runtime role cannot update or delete that evidence. Webhook lifecycle audit views show the destination origin rather than its callback path or query. The operational endpoint configuration still contains the full URL. Event retention is indefinite unless `KZ_EVENT_RETENTION_DAYS` is configured; maintenance prunes only a contiguous published prefix already passed by every enabled webhook. Webhook history defaults to 30 days **from the terminal transition** through `webhookHistoryDays`; null disables that pruning. Pending deliveries are not pruned. Administrative receipts expire independently and never replace accepted-operation deduplication.

## Operations and verification

Terminate remote traffic with HTTPS. Keep master/API credentials on trusted backends. Use separate database roles, back up persistent data and webhook encryption material, and monitor database growth, failed deliveries, expired cursors and dependency health. Do not remove persistent volumes as a recovery shortcut.

After restoring PostgreSQL from backup, keep all server replicas stopped and restore the matching webhook encryption material and database role grants. In a separate operator environment, set `KZ_MIGRATION_DATABASE_URL` explicitly to the restored database and prepare it before starting a replica:

```sh
bun --no-env-file src/main.ts prepare-restore --confirm-restored-database
```

The offline command verifies exact schema history, atomically changes the event epoch, disables webhook endpoints, cancels unfinished delivery/attempt state with unknown-outcome evidence, and records an audit entry. It does not run during ordinary startup. After starting the service, re-synchronize clients through `/events/watermark`, review current endpoint authority and receiver deduplication, and deliberately enable/recover/replay the appropriate webhook work. Enabling an endpoint does not automatically replay the interval while it was disabled. Restoring an old backup cannot undo side effects already processed by receivers.

Admission caps apply before expensive authenticated work. HTTP bodies are limited to 1 MiB, URLs to 8192 characters, and aggregate header text to 16384 characters. Validation defaults to 120 requests per resolved client IP per minute; administration defaults to 300 per principal/client-IP pair per minute, configurable in settings. The pre-authentication peer cap remains independent and is shared by clients behind the same immediate proxy. Bound batch sizes and timeouts protect service capacity; they do not establish a throughput promise.

Shutdown stops admission and new work, closes streams with a reconnect signal, cancels in-flight webhook transport and allows up to 25 seconds for active work to drain, with 29 seconds total including final cleanup. On a handled shutdown signal the process exits `0` for a clean drain, `2` for forced termination at the deadline, and `1` for failure. A cancelled send has an unknown receiver outcome; it remains retryable within its existing delivery budget. Endpoint-local failures back off separately from shared dependency failures.

Use `bun doctor`, `bun check --types`, native `bun lint`, native `bun fmt <paths>` and focused `bun run test <paths>`. `bun run format:check` checks formatting without writing; lint fixes are a separate `bun lint --fix <paths>` operation. Configure both native tools in `bunfig.toml`, with indentation supplied by `.editorconfig`. `bun check` includes lint and formatting checks and needs Docker; `bun run db:check` compares fresh generated SQL with committed migrations in isolated databases. Runtime checks are `bun run smoke:source`, `bun run smoke:container` and `bun run smoke:compose`. Follow active approval/validation limits. These commands describe coverage to run, not an assertion that the current checkout passed.

The [CI workflow](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/.github/workflows/server.yml) targets Linux AMD64/ARM64. The pinned Windows Bun runtime forcibly terminates a child sent `SIGTERM`, so Windows source smoke verifies bounded termination rather than graceful signal handling. Linux source/container smoke requires WebSocket restart notification and a clean drain. Other operating-system runtime behavior is not established by type checks. `v3` pushes run checks only. [Release policy](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/.github/RELEASE_POLICY.md) uses versioned source/container releases without automatic latest promotion.
