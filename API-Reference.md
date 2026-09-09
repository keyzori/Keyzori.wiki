# 🌐 HTTP API reference

Three families of routes.

| Family | Prefix | For | Auth |
| :--: | :-- | :-- | :-- |
| 🩺 System | `/health`, `/ready`, `/docs` | Anyone, your orchestrator | None |
| 💻 Runtime | `/v1/*` | Your apps | License key, then session token |
| 🔐 Admin | `/admin/*` | You | `X-Admin-Key` |

> [!CAUTION]
> Keep `/admin/*` credentials with the instance operator. Customers receive only the license keys intended for their applications. Admin routes expose private customer, access, and billing data, so restrict access at the network layer as well.

> [!TIP]
> When `KEYZORI_OPENAPI_ENABLED=true`, browse the API at `/docs` and fetch the spec from `/docs/openapi.json`.

**Jump to:** [Conventions](#-conventions) · [The loop](#-the-integration-loop) · [Runtime routes](#-runtime-license-api) · [Error codes](#-runtime-error-codes) · [Customers](#-customers) · [Licenses](#-licenses) · [Access](#-access-allowlists-and-registrations) · [Meters](#-meters-and-usage-ledger) · [Activity](#-activity-and-statistics) · [Stripe](#-stripe-routes)

---

## 📐 Conventions

| | |
| :-- | :-- |
| Content type | `application/json` |
| Admin auth | `X-Admin-Key` on every `/admin/*` request |
| Runtime credentials | Only `/v1/activate` takes a `licenseKey`. The other three runtime routes take `sessionToken` + the same `deviceId`. Admin routes use `X-Admin-Key`. |
| Timestamps | ISO 8601 |
| Limits | `0` to `2147483647`. `0` means unlimited. |
| Errors | Runtime and admin errors generally use `{ "error": "message", "code": "STABLE_CODE" }`. Stripe intake has its own response format, described below. |
| Rate limits | `429` with `Retry-After` and code `RATE_LIMITED`. Runtime caller budgets are per endpoint, with an additional shared per-IP ceiling. |
| Caching | Responses are non-cacheable and carry strict security headers. |

Replace path placeholders such as `:id` with the actual resource ID. URL-encode IP addresses, device IDs, and meter names used in path segments. Request objects reject unknown fields; PATCH requests need at least one accepted field. `metadata` is a JSON object and an update replaces that whole object rather than merging individual keys.

| Input | Accepted size or range |
| :-- | :-- |
| `licenseKey`, HTTP `deviceId`, meter name, `eventId`, resource ID | 1–128 characters |
| `sessionToken` | 32–512 characters; always use the token returned by the server |
| Customer `name` | 1–200 characters, nonblank after trimming |
| Customer `email` | Valid email, at most 254 characters |
| Operator `reason` | 1–500 characters, nonblank after trimming |
| `units`, `trialDurationMinutes` | Integers from 1 to 2147483647 |
| Meter `balance`, `maxIps`, `maxDevices`, `maxSessions` | Integers from 0 to 2147483647; only the three `max*` fields use 0 for unlimited |
| `delta` | Nonzero integer from -2147483647 to 2147483647; resulting balance must remain in range |

Clients send a stable device ID themselves. Device allowlists must use the exact value sent over HTTP.

---

## 💻 Runtime license API

Sessions are tied to the source IP and `deviceId`. Heartbeat and usage re-read the license type, status, expiry, allowlists, metadata, and session revision.

> [!NOTE]
> Changes land on the **next** call. `maxIps` and `maxDevices` gate new registrations; `maxSessions` gates new activations. Lowering a limit never kicks off a live session. Sessions expire after the returned TTL unless a heartbeat renews them.

### 🔄 The integration loop

There is no cookie and no header to manage. `sessionToken` is a field in the activate response, and you send it back in the body of every later call.

```mermaid
flowchart LR
    A["1️⃣ activate<br/>licenseKey + deviceId"] --> B["2️⃣ hold the token"]
    B --> C["3️⃣ heartbeat<br/>before it expires"]
    C --> B
    B --> D["usage / deactivate<br/>sessionToken + deviceId"]
    D -.->|403 SESSION_INVALID_OR_EXPIRED| A

    style A fill:#fff3cd,stroke:#d39e00,color:#000
    style B fill:#d1ecf1,stroke:#0c5460,color:#000
```

| Step | Call | Sends |
| :--: | :-- | :-- |
| 1 | `POST /v1/activate` | `licenseKey` + `deviceId` — **the only call that takes the key** |
| 2 | — | Keep the token. It expires in `sessionTtlSeconds`. |
| 3 | `POST /v1/heartbeat` | `sessionToken` + `deviceId`. Returns the **same** token, timer reset. |
| 4 | `POST /v1/usage` | `sessionToken` + `deviceId` + the meter fields. |
| 5 | `POST /v1/deactivate` | `sessionToken` + `deviceId`. Frees the session now. |

> [!IMPORTANT]
> `deviceId` and source IP must match the activation binding. A mismatch on heartbeat or usage returns `SESSION_INVALID_OR_EXPIRED`. Deactivation still returns success for an absent or nonmatching session, but it does not remove a session whose binding does not match.

After expiry, heartbeat or usage returns `403 SESSION_INVALID_OR_EXPIRED`. A new activation can recover from a timeout or terminated session if the license still allows access. A revoked license remains blocked, and a rotated license requires its new key. Deactivation is idempotent and returns success even when the session is already absent.

<details>
<summary><b>One-shot clients</b> — scripts, cron jobs, serverless functions</summary>

<br/>

Reporting a single usage event takes three calls: activate → usage → deactivate.

> [!TIP]
> Do not skip the deactivate. Without it the session slot is held for 45 seconds. That is fine at the default `maxSessions: 0`, but with a cap a burst of short-lived callers will hit `CONCURRENT_SESSION_LIMIT`.

</details>

> [!CAUTION]
> Keyzori does not do TLS — your reverse proxy does. Over plain `http://`, both the key and the token are readable on the wire, and IP binding will not stop someone sharing the client's egress IP. Clients must reject non-loopback `http://` endpoints.

### 🔓 `POST /v1/activate`

Checks the key, takes a device slot if needed, starts the trial on first use, and opens a session.

<table>
<tr><th>Request</th><th>Response <code>200</code></th></tr>
<tr>
<td valign="top">

```json
{
  "licenseKey": "lic_FULL_SECRET",
  "deviceId": "stable-device-id"
}
```

</td>
<td valign="top">

```json
{
  "success": true,
  "licenseType": "lifetime",
  "metadata": { "tier": "pro" },
  "sessionToken": "SERVER_ISSUED_TOKEN",
  "sessionTtlSeconds": 45
}
```

</td>
</tr>
</table>

### 💓 `POST /v1/heartbeat`

Re-checks the license and resets the session timer.

```json
{
  "sessionToken": "SERVER_ISSUED_TOKEN",
  "deviceId": "stable-device-id"
}
```

Same response shape as activation. `licenseType` and `metadata` may have changed.

### 📊 `POST /v1/usage`

Spends whole units from a meter.

> [!IMPORTANT]
> Activation and heartbeat never spend a meter. Only this route does.

<table>
<tr><th>Request</th><th>Response <code>200</code></th></tr>
<tr>
<td valign="top">

```json
{
  "sessionToken": "SERVER_ISSUED_TOKEN",
  "deviceId": "stable-device-id",
  "meter": "exports",
  "units": 2,
  "eventId": "export-job-018f"
}
```

</td>
<td valign="top">

```json
{
  "success": true,
  "meter": "exports",
  "units": 2,
  "eventId": "export-job-018f",
  "remaining": 98
}
```

</td>
</tr>
</table>

`eventId` must be unique per license.

Usage is valid only for a `metered` license. It refreshes the Redis session TTL before checking license policy and spending, but returns no TTL field. Keep sending heartbeats and track session lifetime from activation and heartbeat responses. Save the event ID before sending the request, and reuse it if a timeout leaves the result uncertain.

| Call | Result |
| :-- | :-- |
| Same meter, units, and ID again | ✅ The original result, no second debit |
| Same ID, different meter or units | ❌ `409 USAGE_EVENT_CONFLICT` |

### 🔒 `POST /v1/deactivate`

Frees the session. Safe to call twice, or on a session that is already gone.

```json
{
  "sessionToken": "SERVER_ISSUED_TOKEN",
  "deviceId": "stable-device-id"
}
```

Response `200`: `{ "success": true }`

---

## 🩺 System routes

| Route | Does | Success |
| :-- | :-- | :-- |
| `GET /health` | Says the process is up. Touches no dependencies. | `200 { "status": "ok" }` |
| `GET /ready` | Checks PostgreSQL and Redis. | `200 { "status": "ready" }` or `503 { "status": "unavailable" }` |
| `GET /docs` | Browsable API docs, when enabled. | `200` |
| `GET /docs/openapi.json` | The OpenAPI document, when enabled. | `200` |

---

## 🚨 Runtime error codes

| Code | Status | Means |
| :-- | :--: | :-- |
| `INVALID_REQUEST` | `400` | Bad body, or the wrong operation for this license type. |
| `LICENSE_INVALID` | `403` | Unknown key. |
| `LICENSE_REVOKED` | `403` | Revoked by you or by billing. |
| `LICENSE_EXPIRED` | `403` | The subscription or trial is over. |
| `IP_NOT_ALLOWED` | `403` | The IP allowlist rejected this IP. |
| `DEVICE_NOT_ALLOWED` | `403` | The device allowlist rejected this `deviceId`. |
| `SESSION_INVALID_OR_EXPIRED` | `403` | Missing, expired, or the IP/device does not match. |
| `CONCURRENT_SESSION_LIMIT` | `403` | `maxSessions` is full. |
| `IP_REGISTRATION_LIMIT` | `403` | `maxIps` is full. |
| `DEVICE_REGISTRATION_LIMIT` | `403` | `maxDevices` is full. |
| `METER_NOT_FOUND` | `404` | No such meter. |
| `METER_ARCHIVED` | `409` | That meter is archived. |
| `METER_EXHAUSTED` | `403` | Not enough units. |
| `USAGE_EVENT_CONFLICT` | `409` | That `eventId` was reused with different data. |
| `RATE_LIMITED` | `429` | Out of budget. |
| `INTERNAL_ERROR` | `500` | Something broke. |

---

## 🔐 Admin authentication

Send your key, or a rotation key, on every `/admin/*` request:

```http
X-Admin-Key: your-random-administrator-secret
```

Missing or wrong gets `401`:

```json
{ "error": "Unauthorized", "code": "UNAUTHORIZED" }
```

For admin routes, a missing customer/license commonly returns 404 with `INVALID_REQUEST`, and a conflicting change commonly returns 409 with `INVALID_REQUEST`. Check HTTP status and the message together; not every admin failure has a distinct code. Stripe integration additionally uses codes such as `LICENSE_TYPE_INVALID` (422), `LICENSE_ALREADY_LINKED` (409), `SUBSCRIPTION_ALREADY_LINKED` (409), and `SUBSCRIPTION_PERIOD_MISSING` (422).

### 🎬 Full example

Create a customer and a lifetime license, activate it, heartbeat, then release it.

These commands use Bash, not PowerShell. Set `KEYZORI_ADMIN_PASS` securely in the shell first. Replace `CUSTOMER_ID`, `lic_FULL_SECRET`, and `SERVER_ISSUED_TOKEN` with values returned by the preceding requests. Send heartbeat before the 45-second session expires; copying the steps slowly can require a new activation.

> [!WARNING]
> Save the one-time `licenseKey` somewhere safe, and keep production secrets out of shell history.

```bash
# 1. Create a customer. Copy its id.
curl --fail-with-body https://licenses.example.com/admin/customers \
  -H "X-Admin-Key: $KEYZORI_ADMIN_PASS" \
  -H "Content-Type: application/json" \
  --data '{"email":"customer@example.com","name":"Example Customer"}'

# 2. Create a license. Copy the licenseKey.
curl --fail-with-body https://licenses.example.com/admin/licenses \
  -H "X-Admin-Key: $KEYZORI_ADMIN_PASS" \
  -H "Content-Type: application/json" \
  --data '{"customerId":"CUSTOMER_ID","type":"lifetime","maxDevices":1,"maxSessions":1}'

# 3. Activate. Copy the sessionToken.
curl --fail-with-body https://licenses.example.com/v1/activate \
  -H "Content-Type: application/json" \
  --data '{"licenseKey":"lic_FULL_SECRET","deviceId":"stable-device-id"}'

# 4. Keep it alive.
curl --fail-with-body https://licenses.example.com/v1/heartbeat \
  -H "Content-Type: application/json" \
  --data '{"sessionToken":"SERVER_ISSUED_TOKEN","deviceId":"stable-device-id"}'

# 5. Release it.
curl --fail-with-body https://licenses.example.com/v1/deactivate \
  -H "Content-Type: application/json" \
  --data '{"sessionToken":"SERVER_ISSUED_TOKEN","deviceId":"stable-device-id"}'
```

---

## 👤 Customers

Fields: `id`, `email`, `name`, `metadata`, `createdAt`, `updatedAt`. Email is normalized and unique.

> [!NOTE]
> Customer `metadata` is yours. Only *license* `metadata` reaches an app.

| Route | Does |
| :-- | :-- |
| `POST /admin/customers` | Create with `{ email, name, metadata? }`. Returns `201`. |
| `GET /admin/customers` | List them. |
| `GET /admin/customers/:id` | Get one. |
| `PATCH /admin/customers/:id` | Change `email`, `name`, or `metadata`. |
| `DELETE /admin/customers/:id` | ⚠️ Deletes the customer **and their licenses**. Returns `204`. |

---

## 🎫 Licenses

### Create

```json
{
  "customerId": "CUSTOMER_ID",
  "type": "metered",
  "maxIps": 2,
  "maxDevices": 2,
  "maxSessions": 1,
  "metadata": { "plan": "pro" },
  "meters": [
    { "name": "exports", "balance": 100, "reason": "Initial allocation" }
  ]
}
```

| Field | Default | Means |
| :-- | :-- | :-- |
| `customerId` | **Required** | An existing customer. |
| `type` | **Required** | `lifetime`, `subscription`, `metered`, or `trial`. |
| `maxIps` | `0` | IP slots. `0` is unlimited. |
| `maxDevices` | `0` | Device slots. `0` is unlimited. |
| `maxSessions` | `0` | Concurrent sessions. `0` is unlimited. |
| `metadata` | `{}` | JSON your app reads. ⚠️ **No secrets.** |
| `expiresAt` | Type-specific | Required by `subscription`. Must be in the future. |
| `trialDurationMinutes` | Type-specific | Required by `trial`. |
| `meters` | Type-specific | Required by `metered`. At least one `{ name, balance, reason }`. |

> [!TIP]
> Changing type keeps the key, customer, limits, allowlists, and devices. Old settings are parked in `typeDrafts`. Moving a Stripe-linked license needs `confirmStripeUnlink: true`.

> [!WARNING]
> Normal responses carry `keyPrefix`, never the full secret. Only create and rotate return `licenseKey`. Save it — the server keeps only a hash.

### Status

The license response contains a nested `status` object. For example, the following is the value of `license.status`, not the entire license response:

```json
{
  "status": "revoked",
  "reason": "manual_revocation"
}
```

| Field | Values |
| :-- | :-- |
| `status` | `active`, `expired`, `revoked` |
| `reason` | `manual_revocation`, `billing_revocation`, `subscription_expired`, `trial_expired`, `null` |

Create, get, update, renew, revoke, restore, and rotate return a license object. Its fields are `id`, `keyPrefix`, `customerId`, `type`, the three `max*` limits, `trialDurationMinutes`, `trialStartedAt`, `metadata`, `expiresAt`, `typeDrafts`, `manualRevokedAt`, `manualRevocationReason`, `billingRevokedAt`, `status`, `createdAt`, and `updatedAt`. Create and rotate add `licenseKey`. Dates without a value are `null`; serialized dates are ISO timestamps. Customer and license list routes return JSON arrays without a pagination envelope.

PATCH can change `customerId`, `type`, limits, metadata, and the fields appropriate to the destination type. Supply only that type's expiry, trial, or meter settings. Switching back to a subscription requires a future expiry, even if its saved draft has expired. A Stripe-linked subscription's expiry cannot be edited manually while linked. Restoring manual access does not clear billing revocation or extend an expired license.

### Routes

| Route | Does |
| :-- | :-- |
| `POST /admin/licenses` | Create. Returns `201` and the one-time `licenseKey`. |
| `GET /admin/licenses` | List, with `keyPrefix`. |
| `GET /admin/licenses/:id` | Get one, with `keyPrefix`. |
| `PATCH /admin/licenses/:id` | Change fields or type. Lands on the next call. |
| `DELETE /admin/licenses/:id` | ⚠️ Delete and drop sessions. Returns `204`. |
| `POST /admin/licenses/:id/actions/renew` | `{ "expiresAt": "..." }` |
| `POST /admin/licenses/:id/actions/revoke` | `{ "reason": "..." }`, and drops sessions. |
| `POST /admin/licenses/:id/actions/restore` | Clears **only** the manual revocation. |
| `POST /admin/licenses/:id/actions/rotate-key` | New key, sessions dropped, key shown once. |
| `POST /admin/licenses/:id/actions/terminate-sessions` | Returns `{ "terminated": number }`. |
| `POST /admin/licenses/:id/actions/reset-devices` | Frees every slot and drops sessions. Returns `{ "removed": number }`. |

---

## 🔓 Access, allowlists, and registrations

> [!CAUTION]
> Slots and allowlists are separate. An empty allowlist allows everything; the first entry makes it restrictive, and the response says so. Freeing a slot does not change an allowlist.

The access response has five arrays: `allowedIps`, `allowedDevices`, `registeredDevices`, `attemptedIps`, and `attemptedDevices`. Registrations contain the `(ip, deviceId)` pair and creation/last-seen timestamps. Attempts contain `value`, `attemptCount`, `firstAttemptedAt`, and `lastAttemptedAt` within the activity retention window. IP allowlists accept individual IPv4/IPv6 addresses, not CIDR ranges.

Adding an allowlist entry returns `{ entry, restrictionEnabled, warning }`. Here `restrictionEnabled: true` means this operation changed an empty list into a restrictive list; it is not the current on/off state for every response. Removing an allowlist entry returns the JSON boolean `true` or `false`, not 204. Removing the last entry allows all values in that dimension again, subject to registration limits.

| Route | Does |
| :-- | :-- |
| `GET /admin/licenses/:id/access` | 🔒 The only view with **exact** IPs and device IDs. |
| `POST /admin/licenses/:id/allowlists/ips` | `{ "ip": "203.0.113.10" }`. Returns the entry, `restrictionEnabled`, and a warning. |
| `DELETE /admin/licenses/:id/allowlists/ips/:ip` | Remove one. URL-encode the value. |
| `POST /admin/licenses/:id/allowlists/devices` | `{ "deviceId": "stable-device-id" }`. Same response. |
| `DELETE /admin/licenses/:id/allowlists/devices/:deviceId` | Remove one. URL-encode the value. |
| `DELETE /admin/licenses/:id/registrations/ips/:ip` | Free the slot, drop sessions if any went. Returns `{ "removed": number }`. |
| `DELETE /admin/licenses/:id/registrations/devices/:deviceId` | Same, for devices. |

---

## 📊 Meters and usage ledger

> [!IMPORTANT]
> Names cannot change. Balances never go negative. Every operator change needs a reason and writes a ledger entry.

| Route | Does |
| :-- | :-- |
| `GET /admin/licenses/:id/meters?includeArchived=false` | List meters. |
| `POST /admin/licenses/:id/meters` | `{ "name": "exports", "balance": 100, "reason": "initial allocation" }` |
| `POST /admin/licenses/:id/meters/:name/actions/archive` | `{ "reason": "retired feature" }`. A metered license must keep one active meter. |
| `POST /admin/licenses/:id/meters/:name/actions/top-up` | `{ "units": 100, "reason": "renewal" }` |
| `POST /admin/licenses/:id/meters/:name/actions/adjust` | `{ "delta": -5, "reason": "correction" }`. Cannot be zero. |
| `GET /admin/licenses/:id/usage-ledger?meter=exports` | Every create, spend, top-up, adjustment, and archive. |

Meter routes return `{ id, licenseId, name, balance, archivedAt, createdAt, updatedAt }`, or an array of those objects for list. Creating a meter returns 200. Ledger entries carry `id`, `licenseId`, `meterId`, `eventId`, `kind`, `delta`, `balanceBefore`, `balanceAfter`, `reason`, and `createdAt`; the ledger endpoint returns an array. Operator entries use an `operator:` event ID, and consume entries have `reason: null`. Archived names cannot be reused or unarchived through this API.

> [!NOTE]
> For app usage, the ledger `eventId` is a SHA-256 hash, not the value you sent.

---

## 📈 Activity and statistics

| Route | Returns |
| :-- | :-- |
| `GET /admin/activity` | Detailed events, newest first. |
| `GET /admin/statistics` | Lifetime totals, minute buckets, recent events. |

Both take `licenseId`, `customerId`, `type`, `from`, `to`, and `limit`. `type` is an activity event name such as `license.activation_rejected`, not a license type. Use ISO timestamps for dates. `limit` defaults to 100 and accepts 1–1000; it limits detailed/recent events, not totals or buckets.

`/admin/activity` returns an array. `/admin/statistics` returns `{ totals, buckets, recent }`. Date filters apply to buckets and recent events; totals remain lifetime counts. For aggregate scope, `licenseId` takes precedence over `customerId`; omit both for global totals. Heartbeats contribute to counters and minute buckets but are not stored as individual detailed events. Retention prunes detailed events and buckets, not totals.

Events cover customer and license changes, activation attempts and outcomes, heartbeats, deactivation, meter changes, usage, and Stripe.

> [!CAUTION]
> These feeds leave out exact IPs and device IDs — use the per-license access route for those. Keys and session tokens are never recorded.

---

## 💳 Stripe routes

> [!NOTE]
> These exist only when both Stripe variables are set. Setting one is a startup error.

| Route | Does |
| :-- | :-- |
| `GET /admin/licenses/:id/stripe` | The current link, or `null`. |
| `POST /admin/licenses/:id/actions/link-stripe` | `{ "subscriptionId": "sub_..." }`. `subscription` licenses only. |
| `POST /admin/licenses/:id/actions/unlink-stripe` | `{ "confirm": true }`. Stripe is untouched. |
| `POST /admin/licenses/:id/actions/sync-stripe` | Re-read Stripe now. |
| `POST /webhooks/stripe` | Signed webhook intake. Uses `Stripe-Signature`, **not** `X-Admin-Key`. |

A link record shows the subscription and customer IDs, status, paid-through time, cancel-at-period-end flag, price ID, billing revocation time, last sync, and last error.

| Stripe state | Access |
| :-- | :--: |
| `active`, with a future paid-through time | ✅ |
| `trialing`, with a future paid-through time | ✅ |
| `past_due`, still paid through | ✅ |
| Cancelling at period end, before that time | ✅ |
| Terminal or unpaid | ❌ Billing revocation |

`paidThrough` is the earliest current-period end among the subscription's items. Missing or elapsed periods block access too. `incomplete`, `incomplete_expired`, `paused`, `unpaid`, and `canceled` do not grant access. Other license policy still applies.

Link and sync return `{ link, license }`; sync returns `null` if no link exists. Their license object is the stored license shape with its session revision removed, not the normal admin license presentation with a derived `status` object. Unlink returns a boolean. `GET .../stripe` returns the link object or `null`.

Webhook success is `200 { "received": true, "duplicate": false, "eventId": "evt_..." }`; duplicates set `duplicate` to `true`. Missing or invalid signatures return `400 { "received": false, "error": "..." }`. Storage/acceptance failures return 500 with the same failure shape. A 200 acknowledges durable intake; access updates happen in the background.

> [!WARNING]
> A manual revocation always wins. A recovered payment clears only the Stripe one.

Keyzori builds no Checkout sessions, customer portals, claim flows, or end-user key views.

---

## ➡️ Related

[CLI reference](CLI-Reference) · [Licensing model](Licensing-Model) · [Runtime flow](Runtime-Flow)
