# Operations

## Check server health

| Endpoint | A successful response means… |
| --- | --- |
| `GET /health` | The HTTP server responds. |
| `GET /ready` | The server is ready and can reach PostgreSQL and Redis. |

Use `/ready` for service monitoring. A working `/health` alone does not show that database access works.

For Compose:

```powershell
docker compose ps -a
docker compose logs --tail 100 server migrate
```

Remove private values before sharing logs. See [Troubleshooting](Troubleshooting) for common errors.

## Activity history

Activity records describe actions such as license creation, heartbeat, and usage. They contain resource IDs and event names instead of full request bodies.

Records are kept for 30 days by default. Change `KEYZORI_ACTIVITY_RETENTION_DAYS` to choose another period. Cleanup runs at startup and daily. Statistics cover only the records still retained.

```powershell
bun run cli -- activity list --limit 20
bun run cli -- activity statistics
bun run cli -- activity prune
```

The last command immediately deletes records older than the configured retention period. It does not clear recent activity.

## Backups and recovery

Back up the complete PostgreSQL database, including the `keyzori_migrations` schema and all plugin tables. Keep backups encrypted and test restoring them into a separate database before relying on them.

Keep the matching application version and migration files with your recovery plan. Keyzori checks applied migration names and contents at startup; missing or edited files prevent startup.

Redis holds sessions and rate counters. Losing its state requires clients to activate again, but does not remove licenses, registrations, meters, or usage receipts from PostgreSQL.

After a PostgreSQL restore, discard old Keyzori session state in its dedicated Redis instance before resuming service. This avoids using sessions created against a different database state. Check `/ready`, confirm license and meter records, and test an activation.

Compose uses named volumes for both databases. Removing containers does not remove those volumes. Do not use `docker compose down -v` during a normal upgrade: it deletes them.

## Key rotation and access changes

Rotate a license key with `licenses rotate <id>` in the CLI. Save the returned key and provide it privately to the application owner. The old key stops working, and existing sessions must activate again.

To replace the admin key, set a new `KEYZORI_ADMIN_KEY`, restart the server, and update admin clients. Only one admin key is accepted at a time.

License and access edits make earlier sessions unusable. This also applies when Redis cleanup is unavailable, because requests check the current license revision in PostgreSQL.

## Stripe processing

When Stripe is enabled, inspect queued events with:

```powershell
bun run cli -- stripe events
```

Use `stripe sync <licenseId>` to refresh a linked subscription. Use `stripe retry <eventId>` for an eligible failed event; the ID is Keyzori's event UUID from the listing, not Stripe's `evt_...` identifier.

Verified events are saved before Keyzori acknowledges them. Failed processing retries with increasing delays, up to 2,048 seconds (about 34 minutes). A worker's claim expires after 30 seconds so unfinished work can be picked up again.

Disabling Stripe leaves its stored restrictions in place. Unlink a subscription while the plugin is enabled if you intend to remove its billing block. Neither billing recovery nor unlinking removes a manual block.

## Updates and checks

Follow [Deployment](Deployment) for the migration and restart order. Never change applied migration SQL or its saved hashes to bypass a startup error.

Local tests use temporary services and a simulated Stripe provider. They do not verify your production backups, firewall, proxy settings, or real Stripe webhook delivery; check those in your own deployment.
