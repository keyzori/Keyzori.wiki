# Troubleshooting

Start with the exact error code or startup message. Check the server's `/docs` for request fields and [Configuration](Configuration) for setting names. These docs describe the rebuild; older API routes and environment names do not work.

## Startup and connection problems

| Symptom | What to check |
| --- | --- |
| `A fresh database is required` | Point the rebuild at a new, empty database. Keep the old database for backup; its tables cannot be reused by this rebuild. |
| `Pending migrations` | Run `bun run db:migrate`, or `docker compose run --rm migrate`, with the same settings and plugins as the server. Restart only after success. |
| `Missing or modified migration` | Restore the exact migration files that were applied. Check that the code/image matches the database. Do not edit saved migration hashes. |
| Migration service exits with an error | Read `docker compose logs migrate`. Check database access, settings, enabled plugins, and migration history before retrying. |
| Plugin startup is rejected | Check the plugin name, installed files, dependencies, required settings, and migrations. For a custom plugin, check its route prefix and admin guard against [Plugins](Plugins). |
| CLI cannot connect | Check the server address in `KEYZORI_URL`, including the host port. Inside the Compose server container, use port `3000`. |
| PostgreSQL password fails after editing `.env` | An existing volume keeps its original database password. Update the database user's password deliberately, then match the setting. |
| `/health` works but `/ready` returns `503` | Check PostgreSQL and Redis connectivity. The HTTP process can respond while a dependency is unavailable. |

## License and session errors

| Code | Meaning and next step |
| --- | --- |
| `UNAUTHORIZED` | Send `X-Admin-Key` matching the server's `KEYZORI_ADMIN_KEY`. |
| `LICENSE_INVALID` | Check the complete license key. If it was rotated, use the replacement. |
| `LICENSE_EXPIRED` | Renew the subscription or review the expired trial. Reconnecting does not reset a trial. |
| `LICENSE_BLOCKED` | Inspect `licenses get <id>` for all block sources. Manual restoration does not remove a Stripe block. |
| `SESSION_INVALID` | Activate again. The session may have expired, been terminated, or been lost from Redis. |
| `SESSION_STALE` | Activate again after a license or access change. |
| `SESSION_BINDING` | Send the same device ID and use the same client IP as activation. Check proxy settings if the IP is unexpected. |
| `DEVICE_LIMIT` / `IP_LIMIT` | Remove an unused registration or raise its limit. Ending a session does not remove registrations. |
| `SESSION_LIMIT` | Deactivate or terminate an unused session, wait for it to expire, or raise the limit. |
| `DEVICE_NOT_ALLOWED` / `IP_NOT_ALLOWED` | Add the device/network to its enabled allowlist, or disable that allowlist if it is not intended. An enabled empty list permits nobody. |
| `ACCESS_BLOCKED` | Unblock the specific device or IP registration if access should be restored. |

## Usage and request errors

| Code | Meaning and next step |
| --- | --- |
| `EVENT_CONFLICT` | The event ID was used with another meter or amount. Keep the original body for a retry; use a new ID for a new operation. |
| `METER_EXHAUSTED` | The request exceeds remaining units. Increase the meter's total limit if more usage should be allowed. |
| `INVALID_LIMIT` | A meter's new limit is below its used units. Set a limit at least as large as `used`. |
| `INVALID_TYPE` | The operation does not match the license type. Usage needs a metered license; renewal needs a subscription. |
| `VALIDATION_ERROR` | Check field names, types, required headers, and JSON syntax. Remove unknown fields; heartbeat/deactivation bodies should be `{}`. |
| `REFERENCE_CONFLICT` | A related record is missing or still in use. For example, a customer with licenses cannot be deleted. |
| `RATE_LIMITED` | Reduce request frequency and retry after the current 60-second window. Check whether clients share one IP. |
| `UNAVAILABLE` | Check dependencies and retry after recovery. For an uncertain usage result, keep the same event ID and body. |

For Stripe signature errors, verify `KEYZORI_STRIPE_WEBHOOK_SECRET` for that endpoint and preserve the original request body. For delayed billing updates, inspect `stripe events` and follow [Operations](Operations).
