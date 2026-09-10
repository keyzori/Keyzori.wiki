# HTTP API

The running server's /docs and /openapi.json are the authoritative schema-generated reference. All failures use { error: { code, message } }. Unknown body properties are rejected. Resource IDs are UUIDs, timestamps are ISO strings, and pages return { items, limit, offset, hasMore }. Limits are 1–100; offsets are 0–1000000.

All core administration requires X-Admin-Key. There are no admin accounts or login routes.

| Prefix | Operations |
| --- | --- |
| /admin/customers | GET/POST collection; GET/PUT/DELETE /:id |
| /admin/licenses | GET/POST collection; GET/PATCH /:id; PUT /:id/type; POST /:id/renew, /rotate, /revoke, /restore |
| /admin/access | GET/PATCH /:licenseId; PUT /:licenseId/allowlists; GET /:licenseId/devices or /ips; PATCH/DELETE registration paths |
| /admin/sessions | GET with licenseId; DELETE /:licenseId for all or /:licenseId/:sessionId for one |
| /admin/meters | GET with licenseId, POST; GET/PATCH /:id |
| /admin/usage | GET with licenseId and optional meterId |
| /admin/activity | GET; GET /statistics; POST /prune |

Create a license using { customerId, config: { type, ...typeFields }, metadata? }. Subscription config includes expiresAt; trial config includes durationSeconds. Policy updates accept maxDevices, maxIps, maxSessions, deviceAllowlistEnabled, and ipAllowlistEnabled. Allowlists are replaced with { devices: [], networks: [] }.

Meter creation accepts { licenseId, name, limit }; updating accepts { limit }. The new limit cannot be below used units. Activity filters include licenseId, customerId, action, source, from, and to. License filters include customerId and type.

Runtime: POST /sessions accepts { key, deviceId }. POST /sessions/heartbeat and /sessions/deactivate accept {}. POST /usage accepts { meter, units, eventId }. All subsequent runtime requests require a bearer session token and X-Device-Id.

/health is liveness; /ready probes dependencies. Both are public. Plugin administration is under /plugins/<name>/admin using the same key; plugin public routes have their own authentication. See [Plugins](Plugins).
