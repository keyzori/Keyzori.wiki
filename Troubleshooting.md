# Troubleshooting

| Symptom | Action |
| --- | --- |
| Fresh database required | Provision a new database; do not erase the existing one automatically |
| Missing or modified migration | Restore the exact applied migration history; do not edit journal hashes |
| Plugin startup rejected | Check enabled names, class contract, constructor prefix, admin guard, dependency install, configuration, and migrations |
| UNAUTHORIZED | Send X-Admin-Key matching mandatory KEYZORI_ADMIN_KEY |
| SESSION_INVALID | Activate again; the session expired, was terminated, or Redis lost state |
| SESSION_STALE | Activate again after the license policy revision changed |
| SESSION_BINDING | Keep device identification and canonical client IP consistent |
| LICENSE_BLOCKED | Inspect all source-specific blocks; manual restoration does not clear billing restrictions |
| DEVICE_LIMIT / IP_LIMIT / SESSION_LIMIT | Inspect registrations or sessions and update the explicit limit |
| EVENT_CONFLICT | Use the same meter and units for a retry, or a new event ID for a new operation |
| METER_EXHAUSTED | Increase the meter's total limit through the admin API |
| UNAVAILABLE / readiness 503 | Check PostgreSQL/Redis connections; runtime fails closed |
| WEBHOOK_SIGNATURE | Verify the endpoint secret and unmodified raw request bytes |

Use the running /docs and /openapi.json for current schemas. Previous API paths and environment aliases are not supported.
