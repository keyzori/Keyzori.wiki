# 🔑 Licensing model

How Keyzori decides whether an app, on a given machine, is allowed to run right now.

You manage customers and licenses through the admin API or the CLI. Your customers get none of that — their app uses the key and the session behind the scenes.

---

## 🎫 License types

Four types share one record. Pick one at creation and switch later without rebuilding anything.

| | Type | Needs | Behavior |
| :--: | :-- | :-- | :-- |
| ♾️ | **`lifetime`** | Nothing | Valid until you revoke it. |
| 📅 | **`subscription`** | A future `expiresAt` | Expires then. Renew by hand or from Stripe. |
| 📊 | **`metered`** | At least one active meter | Activation and heartbeat are free. Only usage calls spend. |
| ⏳ | **`trial`** | A positive `trialDurationMinutes` | Starts on first activation. Switching a license to `trial` starts a fresh one. |

> [!TIP]
> Changing type keeps the key, customer, metadata, limits, allowlists, and registered devices. The old type's settings are parked as a draft, so switching back costs nothing.

---

## 🚦 Status

Every license has one status.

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
| `active` | ✅ |
| `trialing` | ✅ |
| `past_due`, still paid through | ✅ |
| Anything terminal or unpaid | ❌ Billing revocation |

Switching the license to another type unlinks it after you confirm. The Stripe subscription is never touched.

---

## ➡️ Related

[Runtime flow](Runtime-Flow) · [Product flow](Product-Flow) · [API reference](API-Reference) · [CLI reference](CLI-Reference)
