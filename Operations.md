# Operations

## Check the server

| Endpoint | What it tells you |
| --- | --- |
| `GET /live` | The process is running. |
| `GET /health` | PostgreSQL and Redis readiness. A failed readiness check returns 503. |
| `GET /health/diagnostics` | Redacted dependency errors. Master only. |
| `GET /metrics` | Event lag, webhook backlog and stream pressure. Master only. |

Use `/health` for readiness. A passing `/live` check says nothing about the database.

## Back up

- Back up **PostgreSQL, role grants and the webhook encryption key** together.
- Test a restore in a separate environment before relying on a backup.
- Keep the matching server version and migration files.

## Restore

1. **Stop every Keyzori replica.** Restore PostgreSQL and the matching grants and encryption key.
2. In a separate operator shell, point `KZ_MIGRATION_DATABASE_URL` at the restored database. Run:

   ```sh
   bun --no-env-file src/main.ts prepare-restore --confirm-restored-database
   ```

3. Start Keyzori. Re-sync clients from [a new event watermark](Events-and-Webhooks#event-feed).
4. Review and re-enable webhooks deliberately. Review delivery history and receiver deduplication before replaying anything.

> [!WARNING]
> Restore preparation disables webhooks and marks unfinished deliveries as having an unknown outcome. Re-enabling a webhook does not replay the time it was disabled. Restoring the database cannot undo work a receiver already did.

## More detail

- [Shutdown, request limits and verification](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#operations-and-verification)
- [Audit history and retention](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#audit-history)
- [Webhook recovery versus replay](Events-and-Webhooks#recover-or-replay)
