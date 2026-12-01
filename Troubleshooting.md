# Troubleshooting

| Symptom | Check |
| --- | --- |
| The service will not start after updating | Confirm the image and migration job use the same v3 version. Inspect the migration job, then server logs. Do not edit applied SQL or remove persistent volumes. |
| `/live` succeeds but `/health` returns 503 | Check PostgreSQL, Redis and the dependency probe age. The master-only `/health/diagnostics` can provide redacted causes. |
| HTTP 401 or 403 | Verify the bearer credential, key state, action scopes and group selection. Never add broad access just to suppress a denial. |
| `/validate` returns 200 but `valid` is false | Read the decision code. Check licence/parent state, expiry, expected group and applicable device/IP eligibility. |
| An issuance response was lost | Retry with the identical body and idempotency key. If the server says the secret was already issued, use its resource IDs to locate the record and rotate deliberately. |
| A usage response was lost | Retry with the same body and key, or perform an authorised [receipt lookup](Runtime-Flow#usage-counters-and-retries). Do not submit a new idempotency key for the same work. |
| An event cursor expired | Rebuild from a new watermark. See [Events and webhooks](Events-and-Webhooks). |
| A webhook fails | Inspect redacted delivery/attempt status and confirm the endpoint, encryption configuration and receiver response. Check the delivery budget before deciding between recovery and replay. |
| `/docs`, `/ready` or `/sessions` returns 404 | These are older routes. Use [the v3 API](API-Reference). |
