# 🔑 Licensing model

How Keyzori decides whether an app, on a given machine, is allowed to run right now.

You manage customers and licenses through the admin API or the CLI. Your customers get none of that — their app uses the key and the session behind the scenes.

---

## 🎫 License types

Four types share one record. Pick one at creation and switch later without rebuilding anything.

| | Type | Needs | Behavior |
| :--: | :-- | :-- | :-- |
| ♾️ | **`lifetime`** | No type-specific fields | No time-based expiry. Revocation, allowlists, and registration/session limits still apply. |
| 📅 | **`subscription`** | A future `expiresAt` | Expires then. Renew by hand or from Stripe. |
| 📊 | **`metered`** | At least one active meter | Activation and heartbeat are free. Only usage calls spend. |
| ⏳ | **`trial`** | A positive `trialDurationMinutes` | A newly created trial starts on its first successful activation. Converting another type to trial starts a fresh trial immediately at conversion. |

> [!TIP]
> Changing only the type preserves the key, customer, metadata, limits, allowlists, and registrations. Former type settings are saved in `typeDrafts`, but switching back must still meet the destination type's rules. For example, an expired subscription draft needs a new future expiry. Existing meter data is retained; conversion does not reset its balance.

---

## 🚦 Status

Every license has one status.

Status checks manual revocation first, then billing revocation, then subscription/trial expiry. `active` describes those checks only: an active license can still be rejected by an allowlist or a full registration/session limit, and an empty meter can still reject usage.

```mermaid
flowchart TD
    L[License] --> C{Policy met?}
    C -->|yes| A["🟢 active"]
    C -->|past expiry or<br/>trial deadline| E["🟠 expired"]
    C -->|revoked by you<br/>or by billing| R["🔴 revoked"]

    style A fill:#d4edda,stroke:#155724,color:#000
    style E fill:#fff3cd,stroke:#856404,color:#000
    style R fill:#f8d7da,stroke:#721c24,color:#000
```

| Status | Meaning |
| :-- | :-- |
| 🟢 `active` | The type's policy allows access. |
| 🟠 `expired` | A subscription expiry or trial deadline has passed. |
| 🔴 `revoked` | You revoked it, or Stripe billing did. |

> [!WARNING]
> Manual and Stripe revocations are separate fields. A recovered payment clears only the Stripe one.

---

## 🖥️ Devices, IPs, and sessions

`maxIps`, `maxDevices`, and `maxSessions` are whole numbers.

> [!NOTE]
> **`0` means unlimited**, not zero.

### Registrations and allowlists are different things

| | **Registrations** | **Allowlists** |
| :-- | :-- | :-- |
| Made by | The server, on a successful activation | You, by hand |
| Job | Use up a slot against `maxIps` / `maxDevices` | Say which IPs and devices are acceptable at all |
| When empty | No slots used | **Anything is allowed** |
| Removing one | Frees a slot | Changes what is accepted |

Allowlists flip once you add an entry:

- Empty IP allowlist → any IP, up to `maxIps`.
- One IP entry → **only** listed IPs.
- Empty device allowlist → any device, up to `maxDevices`.
- One device entry → **only** listed device IDs.

> [!CAUTION]
> Adding the first allowlist entry locks out everything else. Registration is serialized per license, so two activations at once cannot overrun a limit.

### Sessions

Sessions are opaque tokens in Redis, tied to the activation IP and `deviceId`, and extended by heartbeat. Rotating or revoking a license drops them all.

`maxIps` counts distinct registered IP addresses; `maxDevices` counts distinct registered device IDs. A stored registration pairs the two. The same device on a new network may need another IP slot without using another device slot. Registrations persist after deactivation and do not expire with a session. Remove stale registrations explicitly through the CLI or admin API.

Device allowlists must contain the exact device ID sent by the application. Read the actual value from the protected access view after an attempt.

---

## 📊 Meters

Meter names cannot be changed. You can create, archive, top up, or adjust a meter. Every change needs a reason and writes a ledger entry.

Apps spend with `POST /v1/usage`, passing whole `units` and an `eventId` that is unique per license.

| Call | Result |
| :-- | :-- |
| First call with an `eventId` | ✅ Debit and ledger write, in one transaction |
| Same meter, units, and `eventId` again | ✅ The original result, no second debit |
| Same `eventId`, different meter or units | ❌ `USAGE_EVENT_CONFLICT` |
| Archived, missing, or empty meter | ❌ Rejected, balance untouched |

> [!IMPORTANT]
> The response echoes your `eventId`, but the ledger stores only its SHA-256 hash.

---

## 🏷️ Metadata and keys

`metadata` is JSON returned after activation and heartbeat.

> [!CAUTION]
> Never put secrets in `metadata`. Every app holding the license can read it.

| | |
| :-- | :-- |
| New key prefix | `lic_` |
| Full key shown | At creation and rotation only |
| Everywhere else | `keyPrefix` |
| Stored as | A hash — the secret is never saved |
| Old `sk_` keys | Still work; their hashes were kept |

---

## 💳 Stripe subscriptions

If Stripe is configured, you can link an existing subscription to a `subscription` license.

> [!NOTE]
> Keyzori does not create Checkout sessions or a customer portal, and gives your customers no billing controls.

Keyzori re-reads Stripe after every relevant webhook, so retries and out-of-order delivery do not matter.

| Stripe state | Access |
| :-- | :--: |
| `active` with a future paid-through time | ✅ |
| `trialing` with a future paid-through time | ✅ |
| `past_due`, still paid through | ✅ |
| Anything terminal or unpaid | ❌ Billing revocation |

A missing or elapsed paid-through time also blocks access. For subscriptions with multiple items, Keyzori uses the earliest item period end. Normal license policy and manual revocation still apply.

Switching the license to another type unlinks it after you confirm. The Stripe subscription is never touched.

---

## ➡️ Related

[Runtime flow](Runtime-Flow) · [Product flow](Product-Flow) · [API reference](API-Reference) · [CLI reference](CLI-Reference)
