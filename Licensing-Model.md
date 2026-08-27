# 🔑 Licensing model

> *How Keyzori decides whether a given application, on a given machine, right now, is allowed to run.*

Keyzori separates **instance operators** from **licensed product users**. Operators manage customers and licenses through the authenticated admin API or local CLI. Product users receive no operator access; the licensed application uses the secret and session behind the scenes.

---

## 🎫 License types

Four types share a single row. Pick one at creation; switch later without rebuilding anything.

| | Type | Required policy | Runtime behavior |
| :--: | :-- | :-- | :-- |
| ♾️ | **`lifetime`** | None | Remains valid until manually revoked. |
| 📅 | **`subscription`** | Future `expiresAt` | Expires at that time. Renewed manually or synchronized from Stripe. |
| 📊 | **`metered`** | ≥ 1 active named meter | Activation and heartbeat are **free**. Only explicit usage reports debit balances. |
| ⏳ | **`trial`** | Positive `trialDurationMinutes` | Starts atomically on first activation. Converting an existing license to `trial` starts a fresh trial immediately. |

> [!TIP]
> A type change **preserves** the secret, customer, metadata, limits, allowlists, and registered devices. The new policy is enforced on the next runtime request, and the old type's configuration is retained as a dormant draft — so switching back later costs nothing.

---

## 🚦 Effective status

The server derives exactly one status and reason for every license.

```mermaid
flowchart TD
    L[License] --> C{Type policy<br/>satisfied?}
    C -->|yes| A["🟢 active"]
    C -->|subscription past expiresAt<br/>or trial deadline passed| E["🟠 expired"]
    C -->|manual or billing<br/>revocation present| R["🔴 revoked"]

    style A fill:#d4edda,stroke:#155724,color:#000
    style E fill:#fff3cd,stroke:#856404,color:#000
    style R fill:#f8d7da,stroke:#721c24,color:#000
```

| Status | Meaning |
| :-- | :-- |
| 🟢 `active` | The current type policy permits access. |
| 🟠 `expired` | A subscription expiry or started trial deadline has passed. |
| 🔴 `revoked` | A manual revocation or Stripe billing revocation is active. |

> [!WARNING]
> Manual and Stripe revocations are **independent** fields. Payment recovery can clear only a Stripe-originated revocation — it never lifts a manual one.

---

## 🖥️ Device, IP, and session controls

`maxIps`, `maxDevices`, and `maxSessions` are non-negative integers.

> [!NOTE]
> **`0` means unlimited**, not "zero allowed".

Registered IP and device slots record successful activation contexts. Operators can remove one IP or device registration, reset all registrations, and terminate active sessions.

### Registrations vs. allowlists

These are two different mechanisms, and confusing them is the most common source of surprise.

| | **Registrations** | **Allowlists** |
| :-- | :-- | :-- |
| Created by | The server, on successful activation | The operator, explicitly |
| Purpose | Consume a slot against `maxIps` / `maxDevices` | Restrict *which* IPs/devices are acceptable at all |
| Empty means | No slots used yet | **Unrestricted** |
| Removing an entry | Frees a slot | Narrows or widens what is accepted |

The allowlist semantics flip on first entry:

- an empty IP allowlist accepts **any** IP, subject to `maxIps`;
- once the first IP entry is added, **only listed IPs** are accepted;
- an empty device allowlist accepts **any** device, subject to `maxDevices`;
- once the first device entry is added, **only listed device IDs** are accepted.

> [!CAUTION]
> Enabling the first allowlist entry is intentionally restrictive — it can lock out every device that is not on the list. Registration is serialized per license so concurrent activations cannot overrun either limit.

### Sessions

Sessions are opaque server-issued tokens stored in Redis, bound to the activation IP and `deviceId`, and refreshed by heartbeat. The license secret is sent only for activation. Rotation and revocation terminate existing sessions.

---

## 📊 Named usage meters

Meter names are **immutable** within a license. Operators may create, archive, top up, or adjust a meter. Every operator meter lifecycle or balance change requires a reason and creates a durable ledger entry.

Applications consume usage through `POST /v1/usage` with a positive integer `units` value and a per-license `eventId`:

| Scenario | Result |
| :-- | :-- |
| First call with a given `eventId` | ✅ Debit + ledger insert, in **one atomic transaction** |
| Identical retry (same meter, units, `eventId`) | ✅ Returns the original result — **no second debit** |
| Same `eventId`, different meter or units | ❌ `USAGE_EVENT_CONFLICT` |
| Archived, missing, or exhausted meter | ❌ Rejected without changing a balance |

> [!IMPORTANT]
> The usage response echoes the caller's `eventId`, but the durable operator ledger stores only its **SHA-256 digest**.

---

## 🏷️ Metadata and secret handling

`metadata` is arbitrary JSON returned after successful activation and heartbeat.

> [!CAUTION]
> `metadata` **must not contain secrets**. Every licensed application holding the license can read it.

| Aspect | Behavior |
| :-- | :-- |
| New secret prefix | `lic_` |
| Full `licenseKey` returned | Only after **creation** or **rotation** |
| All later operator responses | Expose `keyPrefix` only |
| Storage | Hashed — the plaintext is never persisted |
| Legacy `sk_` secrets | Remain valid; their stored hashes are preserved |

---

## 💳 Stripe-managed subscriptions

When Stripe is configured, an operator may link an **existing** Stripe subscription to a `subscription` license.

> [!NOTE]
> Keyzori does not create Checkout sessions, expose a customer portal, or give product users access to licensing controls.

Current Stripe state is reconciled after every relevant webhook, so retries and event ordering do not determine access.

| Stripe state | Access |
| :-- | :--: |
| `active` | ✅ Usable |
| `trialing` | ✅ Usable |
| `past_due`, still paid through | ✅ Usable |
| Terminal / no longer paid through | ❌ Billing revocation |

Changing the license to another type unlinks it after operator confirmation, and **never** modifies the Stripe subscription.

---

## ➡️ Related

[Runtime flow](Runtime-Flow) · [Product flow](Product-Flow) · [API reference](API-Reference) · [CLI reference](CLI-Reference)
