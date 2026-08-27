# 🌐 HTTP API reference

Keyzori exposes three families of routes.

| Family | Prefix | Audience | Auth |
| :--: | :-- | :-- | :-- |
| 🩺 System | `/health`, `/ready`, `/docs` | Anyone / your orchestrator | None |
| 💻 Runtime | `/v1/*` | Licensed products | License secret, then session token |
| 🔐 Admin | `/admin/*` | Instance operators | `X-Admin-Key` |

> [!CAUTION]
> The `/admin/*` routes are **exclusively** for instance operators. Licensed-product users do not receive admin credentials, license secrets, or access to administrative APIs. These routes expose private customer, access, and billing data — restrict them at the network layer as well as authenticating them.

> [!TIP]
> Interactive Scalar documentation is available at `/docs`, with its OpenAPI document at `/docs/openapi.json`, when `KEYZORI_OPENAPI_ENABLED=true`.

---

## 📐 Conventions

| Rule | Detail |
| :-- | :-- |
| Content type | JSON requests use `Content-Type: application/json`. |
| Admin auth | Every `/admin/*` request requires `X-Admin-Key`. |
| Secret usage | **Only `/v1/activate` accepts a `licenseKey`.** Other runtime routes use the server-issued `sessionToken` and the same `deviceId`. |
| Timestamps | ISO 8601 strings. |
| Limits | Integers from `0` to `2147483647`. `0` = unlimited for `maxIps`, `maxDevices`, `maxSessions`. |
| Error shape | `{ "error": "message", "code": "STABLE_CODE" }` |
| Rate limits | HTTP `429` + `Retry-After` + code `RATE_LIMITED`. Runtime budgets are isolated **per endpoint**, so usage traffic cannot consume heartbeat or deactivation capacity. |
| Caching | API responses are non-cacheable and include restrictive security headers. |

---

## 🎬 End-to-end example

Creates a customer and lifetime license, activates it, refreshes the session, and deactivates it.

> [!WARNING]
> Store the one-time `licenseKey` securely and avoid placing production secrets in shell history.

```bash
# 1. Create a customer and copy its id.
curl --fail-with-body https://licenses.example.com/admin/customers \
  -H "X-Admin-Key: $KEYZORI_ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  --data '{"email":"customer@example.com","name":"Example Customer"}'

# 2. Create a license and copy the one-time licenseKey.
curl --fail-with-body https://licenses.example.com/admin/licenses \
  -H "X-Admin-Key: $KEYZORI_ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  --data '{"customerId":"CUSTOMER_ID","type":"lifetime","maxDevices":1,"maxSessions":1}'

# 3. Activate and copy sessionToken.
curl --fail-with-body https://licenses.example.com/v1/activate \
  -H "Content-Type: application/json" \
  --data '{"licenseKey":"lic_FULL_SECRET","deviceId":"stable-device-id"}'

# 4. Refresh the session.
curl --fail-with-body https://licenses.example.com/v1/heartbeat \
  -H "Content-Type: application/json" \
  --data '{"sessionToken":"SERVER_ISSUED_TOKEN","deviceId":"stable-device-id"}'

# 5. Release the session.
curl --fail-with-body https://licenses.example.com/v1/deactivate \
  -H "Content-Type: application/json" \
  --data '{"sessionToken":"SERVER_ISSUED_TOKEN","deviceId":"stable-device-id"}'
```

---

## 🩺 System routes

| Route | Purpose | Success |
| :-- | :-- | :-- |
| `GET /health` | Process liveness; does not query dependencies. | `200 { "status": "ok" }` |
| `GET /ready` | PostgreSQL and Redis readiness. | `200 { "status": "ready" }` or `503 { "status": "unavailable" }` |
| `GET /docs` | Interactive API documentation, when enabled. | `200` |
| `GET /docs/openapi.json` | Generated OpenAPI document, when enabled. | `200` |

---

## 💻 Runtime license API

Runtime sessions are bound to the source IP and `deviceId`. A heartbeat or usage call re-evaluates the current license type, status, expiry, allowlists, metadata, and session revision.

> [!NOTE]
> Policy changes take effect on the **next** request. `maxIps` and `maxDevices` gate future *registrations*, while `maxSessions` gates future *activations* — lowering a limit does not silently eject an existing valid session. Sessions expire after the returned TTL unless heartbeats refresh them.

### 🔄 The integration loop

There is no cookie, header, or server-side handle to manage. `sessionToken` is a plain field in the activate response body, and you echo it back in the body of every later call.

```mermaid
flowchart LR
    A["1️⃣ activate<br/><i>licenseKey + deviceId</i>"] --> B["2️⃣ hold sessionToken<br/><i>in memory</i>"]
    B --> C["3️⃣ heartbeat<br/><i>before TTL elapses</i>"]
    C --> B
    B --> D["usage / deactivate<br/><i>sessionToken + deviceId</i>"]
    D -.->|403 SESSION_INVALID_OR_EXPIRED| A

    style A fill:#fff3cd,stroke:#d39e00,color:#000
    style B fill:#d1ecf1,stroke:#0c5460,color:#000
```

| Step | Call | Carries |
| :--: | :-- | :-- |
| 1 | `POST /v1/activate` | `licenseKey` + `deviceId` — **the only call that takes the secret** |
| 2 | — | Hold the returned `sessionToken`; it expires in `sessionTtlSeconds`. |
| 3 | `POST /v1/heartbeat` | `sessionToken` + `deviceId`. Returns the **same** token with a reset TTL. |
| 4 | `POST /v1/usage` | `sessionToken` + `deviceId` + meter fields. |
| 5 | `POST /v1/deactivate` | `sessionToken` + `deviceId`. Releases the session slot immediately. |

> [!IMPORTANT]
> `deviceId` must be **byte-identical** on every call, and the source IP must not change. Both are part of the session binding — a mismatch returns `SESSION_INVALID_OR_EXPIRED`, not a subtler error.

**When the session lapses**, the next call returns `403 SESSION_INVALID_OR_EXPIRED`. Recovery is step 1 again with the license key. Treat that as routine, not as an error path — it also fires after an operator revoke, rotation, or session termination.

<details>
<summary><b>One-shot clients</b> — scripts, cron jobs, serverless functions</summary>

<br/>

A caller that reports a single usage event and exits still needs three round trips: activate → usage → deactivate.

> [!TIP]
> Do not skip the `deactivate`. Without it the session slot is held until its TTL expires. That is harmless at the default `maxSessions: 0` (unlimited), but with a session cap a burst of short-lived callers will exhaust it and later ones will get `CONCURRENT_SESSION_LIMIT`.

</details>

> [!CAUTION]
> Keyzori does not terminate TLS — a reverse proxy does. Over cleartext `http://`, both the license key and the session token are exposed on the wire, and IP/device binding will not protect a token from an attacker sharing the client's egress IP. The SDK refuses non-loopback `http://` for this reason; a direct HTTP client has no such guard.

### 🔓 `POST /v1/activate`

Validates the full secret, registers the IP/device when allowed, starts a new trial on its first successful activation, and creates a session.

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

Revalidates current policy and refreshes the bound session.

```json
{
  "sessionToken": "SERVER_ISSUED_TOKEN",
  "deviceId": "stable-device-id"
}
```

Response `200` has the same shape as activation, and may contain a **changed** `licenseType` or `metadata`.

### 📊 `POST /v1/usage`

Atomically consumes a positive number of units from a named meter.

> [!IMPORTANT]
> Activation and heartbeats **never** debit meters. Only this route does.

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

`eventId` is required and unique per license.

| Call | Result |
| :-- | :-- |
| Identical retry (same meter, units, ID) | ✅ Original result, **no second debit** |
| Same ID, different meter or units | ❌ `409 USAGE_EVENT_CONFLICT` |

### 🔒 `POST /v1/deactivate`

Immediately releases the bound session. **Idempotent**, including for an unknown or already removed session.

```json
{
  "sessionToken": "SERVER_ISSUED_TOKEN",
  "deviceId": "stable-device-id"
}
```

Response `200`: `{ "success": true }`

---

## 🚨 Stable runtime error codes

| Code | Status | Meaning |
| :-- | :--: | :-- |
| `INVALID_REQUEST` | `400` | Invalid body, or operation invalid for the current license type. |
| `LICENSE_INVALID` | `403` | The activation secret is unknown. |
| `LICENSE_REVOKED` | `403` | Manual or billing revocation blocks access. |
| `LICENSE_EXPIRED` | `403` | A subscription or trial is no longer valid. |
| `IP_NOT_ALLOWED` | `403` | The restrictive IP allowlist rejected the source IP. |
| `DEVICE_NOT_ALLOWED` | `403` | The restrictive device allowlist rejected `deviceId`. |
| `SESSION_INVALID_OR_EXPIRED` | `403` | Session missing, expired, or mismatched against its IP/device binding. |
| `CONCURRENT_SESSION_LIMIT` | `403` | `maxSessions` is reached. |
| `IP_REGISTRATION_LIMIT` | `403` | `maxIps` is reached. |
| `DEVICE_REGISTRATION_LIMIT` | `403` | `maxDevices` is reached. |
| `METER_NOT_FOUND` | `404` | The named meter does not exist. |
| `METER_ARCHIVED` | `409` | The named meter is archived. |
| `METER_EXHAUSTED` | `403` | The meter lacks enough units. |
| `USAGE_EVENT_CONFLICT` | `409` | An `eventId` was reused with different usage data. |
| `RATE_LIMITED` | `429` | The request budget is exhausted. |
| `INTERNAL_ERROR` | `500` | An unexpected server failure occurred. |

---

## 🔐 Administrative authentication

Send the primary or rotation credential on every `/admin/*` request:

```http
X-Admin-Key: your-random-administrator-secret
```

Missing or invalid credentials return `401`:

```json
{ "error": "Unauthorized", "code": "UNAUTHORIZED" }
```

---

## 👤 Customers

Customer fields are `id`, `email`, `name`, `metadata`, `createdAt`, and `updatedAt`. Email is normalized and unique.

> [!NOTE]
> Customer metadata is **operator data**. Only *license* metadata is returned to a licensed product.

| Route | Body or behavior |
| :-- | :-- |
| `POST /admin/customers` | Create with `{ email, name, metadata? }`; returns `201`. |
| `GET /admin/customers` | List customers. |
| `GET /admin/customers/:id` | Get one customer. |
| `PATCH /admin/customers/:id` | Update one or more of `email`, `name`, `metadata`. |
| `DELETE /admin/customers/:id` | ⚠️ Permanently delete the customer **and cascaded licenses**; returns `204`. |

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

| Field | Required / default | Meaning |
| :-- | :-- | :-- |
| `customerId` | **Required** | Existing customer ID. |
| `type` | **Required** | `lifetime`, `subscription`, `metered`, or `trial`. |
| `maxIps` | `0` | Maximum registered IP slots; `0` is unlimited. |
| `maxDevices` | `0` | Maximum registered device slots; `0` is unlimited. |
| `maxSessions` | `0` | Maximum active sessions; `0` is unlimited. |
| `metadata` | `{}` | JSON returned by activation and heartbeat. ⚠️ **Do not store secrets here.** |
| `expiresAt` | Type-specific | Future timestamp required by `subscription`. |
| `trialDurationMinutes` | Type-specific | Positive duration required by `trial`. |
| `meters` | Type-specific | At least one unique `{ name, balance, reason }` required by `metered`. |

### Type behavior

| Type | Behavior |
| :-- | :-- |
| ♾️ `lifetime` | No type-level expiry or usage balance. |
| 📅 `subscription` | Expires at `expiresAt`; renewed manually or via an optional Stripe link. |
| 📊 `metered` | Debited **only** by explicit usage calls. |
| ⏳ `trial` | Starts its duration on first activation. Converting an active license to trial starts a fresh trial immediately. |

> [!TIP]
> Changing type keeps the same secret, customer, common limits, allowlists, and registered devices. Type-specific settings remain in `typeDrafts` for later switching. A Stripe-linked subscription requires `confirmStripeUnlink: true` when changing to another type.

> [!WARNING]
> Every normal license response contains `keyPrefix`, **never** the complete secret. Only successful creation and key rotation add `licenseKey`. New secrets start with `lic_` — store them immediately, because the server stores only their hash.

### Effective status object

```json
{
  "status": "revoked",
  "reason": "manual_revocation"
}
```

| Field | Values |
| :-- | :-- |
| `status` | `active`, `expired`, `revoked` |
| `reason` | `manual_revocation`, `billing_revocation`, `subscription_expired`, `trial_expired`, or `null` |

### Core routes and actions

| Route | Body or behavior |
| :-- | :-- |
| `POST /admin/licenses` | Create; returns `201` and the one-time `licenseKey`. |
| `GET /admin/licenses` | List licenses using `keyPrefix`. |
| `GET /admin/licenses/:id` | Get one license using `keyPrefix`. |
| `PATCH /admin/licenses/:id` | Update mutable fields or change type. Applies on the next runtime request. |
| `DELETE /admin/licenses/:id` | ⚠️ Permanently delete and terminate sessions; returns `204`. |
| `POST /admin/licenses/:id/actions/renew` | Manually renew a subscription with `{ "expiresAt": "..." }`. |
| `POST /admin/licenses/:id/actions/revoke` | Manually revoke with `{ "reason": "..." }` and terminate sessions. |
| `POST /admin/licenses/:id/actions/restore` | Clear **only** the manual revocation. |
| `POST /admin/licenses/:id/actions/rotate-key` | Replace the secret, terminate sessions, return the new one-time `licenseKey`. |
| `POST /admin/licenses/:id/actions/terminate-sessions` | Terminate sessions; returns `{ "terminated": number }`. |
| `POST /admin/licenses/:id/actions/reset-devices` | Clear all registered slots and terminate sessions; returns `{ "removed": number }`. |

---

## 🔓 Access, allowlists, and registrations

> [!CAUTION]
> Registered IP/device slots are **separate** from explicit allowlists. An empty allowlist is unrestricted; adding its first entry makes that dimension restrictive and returns a warning. Removing registrations frees slots but does not change allowlists.

| Route | Body or behavior |
| :-- | :-- |
| `GET /admin/licenses/:id/access` | 🔒 The protected view containing **exact identifiers** — allowed IPs/devices, registered devices, attempted IP/device summaries. |
| `POST /admin/licenses/:id/allowlists/ips` | Add `{ "ip": "203.0.113.10" }`; returns the entry, `restrictionEnabled`, and warning. |
| `DELETE /admin/licenses/:id/allowlists/ips/:ip` | Remove an allowed IP. URL-encode the path value. |
| `POST /admin/licenses/:id/allowlists/devices` | Add `{ "deviceId": "stable-device-id" }`; returns the entry, `restrictionEnabled`, and warning. |
| `DELETE /admin/licenses/:id/allowlists/devices/:deviceId` | Remove an allowed device. URL-encode the path value. |
| `DELETE /admin/licenses/:id/registrations/ips/:ip` | Remove matching registrations, terminate sessions when any are removed; returns `{ "removed": number }`. |
| `DELETE /admin/licenses/:id/registrations/devices/:deviceId` | Same, for devices. |

---

## 📊 Meters and usage ledger

> [!IMPORTANT]
> Meter names are immutable. Balances never become negative. Operator meter lifecycle and balance changes require a reason and create durable ledger entries.

| Route | Body or behavior |
| :-- | :-- |
| `GET /admin/licenses/:id/meters?includeArchived=false` | List meters; set `includeArchived=true` to include archived ones. |
| `POST /admin/licenses/:id/meters` | Create `{ "name": "exports", "balance": 100, "reason": "initial allocation" }`. |
| `POST /admin/licenses/:id/meters/:name/actions/archive` | Archive with `{ "reason": "retired feature" }`. An active metered license must retain **at least one** active meter. |
| `POST /admin/licenses/:id/meters/:name/actions/top-up` | Add units with `{ "units": 100, "reason": "renewal" }`. |
| `POST /admin/licenses/:id/meters/:name/actions/adjust` | Apply a **non-zero signed** change with `{ "delta": -5, "reason": "correction" }`. |
| `GET /admin/licenses/:id/usage-ledger?meter=exports` | List create, consume, top-up, adjustment, and archive entries; omit `meter` for all. |

Ledger entries include `eventId`, `kind`, `delta`, `balanceBefore`, `balanceAfter`, `reason`, and `createdAt`.

> [!NOTE]
> For application consumption, the ledger `eventId` is the stored **SHA-256 digest**, not the caller-provided idempotency value.

---

## 📈 Activity and statistics

| Route | Response |
| :-- | :-- |
| `GET /admin/activity` | Retained detailed activity events, newest first. |
| `GET /admin/statistics` | Lifetime totals, minute buckets, and recent detailed events. |

Both accept `licenseId`, `customerId`, `type`, `from`, `to`, and `limit` query filters. Dates are ISO 8601 and `limit` is **1–1000**.

Event types include customer and license lifecycle changes, activation attempts and outcomes, heartbeats, deactivation, meter changes, usage outcomes, and Stripe changes.

> [!CAUTION]
> General activity responses omit exact IP and device identifiers — use the protected per-license access route when those are required. Full license secrets and session tokens are **never** recorded.

---

## 💳 Optional Stripe routes

> [!NOTE]
> Mounted only when **both** `KEYZORI_STRIPE_SECRET_KEY` and `KEYZORI_STRIPE_WEBHOOK_SECRET` are configured. Configuring only one is a startup error.

| Route | Body or behavior |
| :-- | :-- |
| `GET /admin/licenses/:id/stripe` | Return the current subscription link, or `null`. |
| `POST /admin/licenses/:id/actions/link-stripe` | Link an existing subscription with `{ "subscriptionId": "sub_..." }`; only valid for a `subscription` license. |
| `POST /admin/licenses/:id/actions/unlink-stripe` | Unlink with `{ "confirm": true }`; does not alter the Stripe subscription. |
| `POST /admin/licenses/:id/actions/sync-stripe` | Retrieve and reconcile the current Stripe subscription state. |
| `POST /webhooks/stripe` | Accept a Stripe-signed raw webhook, persist its event ID, queue reconciliation. Uses `Stripe-Signature`, **not** `X-Admin-Key`. |

Link records expose the subscription/customer IDs, status, paid-through time, cancellation-at-period-end flag, price ID, billing revocation time, last synchronization time, and last error.

### Access by Stripe state

| State | Access |
| :-- | :--: |
| `active` | ✅ |
| `trialing` | ✅ |
| `past_due`, within paid-through time | ✅ |
| Cancelling at period end, before that time | ✅ |
| Terminal or expired billing state | ❌ Billing revocation |

> [!WARNING]
> **Manual revocation always wins.** Payment recovery clears only a Stripe-originated billing revocation.

Keyzori does not create Checkout sessions, customer portals, claim flows, or end-user key views.

---

## ➡️ Related

[SDK reference](SDK-Reference) · [CLI reference](CLI-Reference) · [Licensing model](Licensing-Model) · [Runtime flow](Runtime-Flow)
