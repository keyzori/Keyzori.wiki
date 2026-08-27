# 🔄 Product flow

> *The full lifecycle, from an operator creating a customer to an application releasing its session.*

```mermaid
flowchart LR
    subgraph OP["👤 Operator setup"]
        direction TB
        A1[Create customer] --> A2[Create license]
        A2 --> A3[Reveal secret once]
        A3 --> A4[Provision to app]
    end
    subgraph RT["💻 Application runtime"]
        direction TB
        B1[activate] --> B2[heartbeat]
        B2 --> B3[consume]
        B3 --> B4[deactivate]
    end
    subgraph FB["📊 Operator feedback"]
        direction TB
        C1[Activity + statistics] --> C2[Revoke, rotate, adjust]
    end
    OP --> RT --> FB
    FB -.->|applies on next request| RT
```

---

## 👤 Operator setup

1. The instance operator uses `keyzori admin` or the authenticated `/admin/*` API.
2. They create a **`Customer`**, then create a **`License`** with one of the [four supported types](Licensing-Model#-license-types).
3. Keyzori reveals the new `licenseKey` **once**. Later views show only `keyPrefix`.
4. For a `metered` license, the operator creates one or more named meters. For a Stripe-managed subscription, they link an existing Stripe subscription.
5. The operator securely provisions the secret to the licensed application.

> [!IMPORTANT]
> The product user does not receive a Keyzori login or management interface. Provisioning is entirely the operator's responsibility.

---

## 💻 Application runtime

| Step | Call | Notes |
| :--: | :-- | :-- |
| 1 | Derive or accept a stable `deviceId` | The SDK derives one from host properties if you do not supply it. |
| 2 | `activate()` with the secret | Server applies status, expiry, allowlist, registration, and concurrency policy, then returns a **bound session token**. |
| 3 | Automatic heartbeat | The SDK refreshes the token on its own. **The secret is not resent.** |
| 4 | `consume({ meter, units, eventId })` | Metered work is reported explicitly. Retries are idempotent. |
| 5 | `deactivate()` | Releases the session immediately. |

> [!NOTE]
> Redis expiry remains the fallback after an unclean shutdown — a crashed client's session drains on its own TTL.

---

## 📊 Operator feedback

Every material management or runtime action updates lifetime totals. Detailed audit, rejection, and usage records are retained for the configured window and available through the authenticated [activity and statistics APIs](API-Reference#-activity-and-statistics).

### What an operator can do at any time

| Action | Effect |
| :-- | :-- |
| Revoke / restore | Blocks or restores access |
| Rotate the secret | New one-time `licenseKey`; **all sessions terminated** |
| Terminate sessions | Forces reactivation |
| Release IP/device slots | Frees registration capacity |
| Manage allowlists | Restricts or widens accepted IPs/devices |
| Create, archive, top up, adjust meters | Always with an audited reason |

### When changes take effect

> [!TIP]
> Type, status, expiry, allowlist, metadata, and session-revision changes apply on the **next runtime request** — no restart required.

Registration and concurrency limits gate *future* registrations or activations rather than silently ejecting a valid session. Lowering `maxDevices` does not kick anyone off mid-session.

---

## ➡️ Related

[Licensing model](Licensing-Model) · [Runtime flow](Runtime-Flow) · [SDK reference](SDK-Reference)
