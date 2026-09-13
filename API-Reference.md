# HTTP API

Use `/docs` on your running server to browse every request and response field. The same definitions are available as JSON at `/openapi.json`. This page explains authentication, common formats, and route groups for the rebuild.

## Authentication

| Request | What to send |
| --- | --- |
| Core admin routes under `/admin` | `X-Admin-Key: YOUR_ADMIN_KEY` |
| Plugin admin routes under `/plugins/<name>/admin` | The same `X-Admin-Key` header |
| `POST /sessions` | The license key and device ID in the JSON body |
| Heartbeat, deactivation, and usage | `Authorization: Bearer SESSION_TOKEN` and `X-Device-Id` |

There are no admin login routes or admin accounts. Keep the admin key out of licensed applications. Public plugin routes define their own authentication; Stripe webhooks use a Stripe signature.

## Request and response formats

Send `Content-Type: application/json` for JSON bodies. Unknown body fields are rejected. Most resource IDs are UUIDs; session IDs returned by admin session listing are 64-character hashes. Dates use ISO strings, such as `2030-01-01T00:00:00Z`.

List routes return:

```json
{
  "items": [],
  "limit": 50,
  "offset": 0,
  "hasMore": false
}
```

Use `limit` from `1` to `100` and `offset` from `0` to `1000000`. Defaults are `50` and `0`. When `hasMore` is true, add `limit` to `offset` to request the next page.

Errors handled by the API use this shape:

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "A valid X-Admin-Key is required."
  }
}
```

Use `error.code` to decide how to respond. Common HTTP statuses are `401` for authentication/session problems, `403` for denied access, `409` for conflicts or reached limits, `422` for invalid request format, `429` for rate limits, and `503` when the service cannot complete a request.

## Customers and licenses

Paths below are relative to the server URL. Replace `:id` with the relevant resource ID.

| Method | Path | Purpose |
| --- | --- | --- |
| GET / POST | `/admin/customers` | List or create customers. |
| GET / PUT / DELETE | `/admin/customers/:id` | Read, update, or delete a customer. |
| GET / POST | `/admin/licenses` | List or create licenses. |
| GET / PATCH | `/admin/licenses/:id` | Read a license, or change its customer/metadata. |
| PUT | `/admin/licenses/:id/type` | Replace the license type configuration. |
| POST | `/admin/licenses/:id/renew` | Extend a subscription's expiry. |
| POST | `/admin/licenses/:id/rotate` | Replace the secret key. |
| POST | `/admin/licenses/:id/revoke` | Add a manual access block. |
| POST | `/admin/licenses/:id/restore` | Remove the manual access block. |

Create or update a customer with `{"email":"owner@example.com","name":"Example Owner"}` and optional `metadata`. Customer updates require both email and name.

Create a license with:

```json
{
  "customerId": "00000000-0000-4000-8000-000000000001",
  "config": { "type": "trial", "durationSeconds": 604800 },
  "metadata": { "product": "Example App" }
}
```

Replace the example customer ID. License creation and key rotation return the full `key` once. Save it privately.

Type changes accept the config object directly, such as `{"type":"lifetime"}`. Renewal accepts `{"expiresAt":"2030-01-01T00:00:00Z"}`; the date must be in the future and later than the current expiry. Rotation and restoration accept `{}`. Revocation accepts `{}` or `{"reason":"Customer request"}`.

License lists can filter by `customerId` and `type`. See [Licensing model](Licensing-Model) for the effects of type changes and access restrictions.

## Access and sessions

Here, `:id` is the license ID. A `:registrationId` is the ID returned by the device or IP list.

| Method | Path | Purpose |
| --- | --- | --- |
| GET / PATCH | `/admin/access/:id` | Read access settings or change limits and allowlist switches. |
| PUT | `/admin/access/:id/allowlists` | Replace both device and network allowlists. |
| GET | `/admin/access/:id/devices` | List registered devices. |
| GET | `/admin/access/:id/ips` | List registered IPs. |
| PATCH / DELETE | `/admin/access/:id/devices/:registrationId` | Block/unblock or remove a device registration. |
| PATCH / DELETE | `/admin/access/:id/ips/:registrationId` | Block/unblock or remove an IP registration. |
| GET | `/admin/sessions?licenseId=LICENSE_ID` | List active sessions for a license. |
| DELETE | `/admin/sessions/:id` | Terminate all sessions for a license. |
| DELETE | `/admin/sessions/:id/:sessionId` | Terminate one session. |

An access update accepts any of `maxDevices`, `maxIps`, `maxSessions`, `deviceAllowlistEnabled`, and `ipAllowlistEnabled`. Replace allowlists with `{"devices":["example-installation"],"networks":["203.0.113.0/24"]}`.

Registration PATCH requests accept `{"blocked":true}` or `{"blocked":false}`. Removing a registration frees its slot; it does not prevent it from registering again.

## Meters, usage, and activity

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/admin/meters?licenseId=LICENSE_ID` | List a license's meters; optionally filter by `meterId`. |
| POST | `/admin/meters` | Create a meter with `licenseId`, `name`, and `limit`. |
| GET / PATCH | `/admin/meters/:id` | Read a meter or change its total limit with `{"limit":1000}`. |
| GET | `/admin/usage?licenseId=LICENSE_ID` | List saved usage receipts; optionally filter by `meterId`. |
| GET | `/admin/activity` | List activity records. |
| GET | `/admin/activity/statistics` | Count retained activity by action, with optional filters. |
| POST | `/admin/activity/prune` | Delete activity older than the retention setting; send `{}`. |

Activity filters are `licenseId`, `customerId`, `action`, `source`, `from`, and `to`. Date filters use ISO timestamps. Statistics returns `items` and `retentionDays`, rather than the standard list-page shape.

## Application runtime

| Method | Path | JSON body |
| --- | --- | --- |
| POST | `/sessions` | `{"key":"LIC_KEY","deviceId":"example-installation"}` |
| POST | `/sessions/heartbeat` | `{}` |
| POST | `/sessions/deactivate` | `{}` |
| POST | `/usage` | `{"meter":"exports","units":1,"eventId":"export-123"}` |

The last three require the session headers described above. See [Runtime flow](Runtime-Flow) for response examples, retries, and session expiry.

## Health and plugins

`GET /health` returns `{"status":"ok"}` while the server responds. `GET /ready` checks PostgreSQL and Redis and returns `{"status":"ready"}` on success. Both are public.

Enabled plugins add routes under `/plugins/<name>`. See [Plugins](Plugins) for the Stripe routes.
