# Troubleshooting

| What happened? | Check this first |
| --- | --- |
| Won't start after an update | Check that the server and migration job use the same version. Read migration logs before restarting. |
| `/live` works, `/health` returns 503 | Check Postgres and Redis. Use `/health/diagnostics` with the master key for redacted details. |
| HTTP 401 or 403 | Check credential, enabled state, action scopes and group access. |
| Validation returns 200 but `valid` is false | Read the decision code. Check expiry, linked records and the expected group. |
| Lost the usage response | Retry with the same body and idempotency key, or [look up the receipt](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#usage-counters-and-retries). |
| Event cursor expired | Take a new snapshot and [re-sync](Events-and-Webhooks#event-feed). |
| `/docs`, `/ready` or `/sessions` returns 404 | These are older routes. See the [v3 API](API-Reference). |

Don't edit applied SQL or remove persistent volumes to get past a startup error. [See recovery steps](Operations#restore).
