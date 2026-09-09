# 🔄 Product flow

From creating a customer to the app releasing its session.

```mermaid
flowchart LR
    subgraph OP["👤 You set it up"]
        direction TB
        A1[Create customer] --> A2[Create license]
        A2 --> A3[Copy the key]
        A3 --> A4[Give it to the app]
    end
    subgraph RT["💻 The app runs"]
        direction TB
        B1[activate] --> B2[heartbeat]
        B2 --> B3[usage]
        B3 --> B4[deactivate]
    end
    subgraph FB["📊 You watch and adjust"]
        direction TB
        C1[Activity and stats] --> C2[Revoke, rotate, adjust]
    end
    OP --> RT --> FB
    FB -.->|applies on the next call| RT
```

---

## 👤 Setup

1. Use `keyzori admin` or the `/admin/*` API.
2. Create a **`Customer`**, then a **`License`** of one of the [four types](Licensing-Model#-license-types).
3. Copy the `licenseKey`. It is shown **once** — after that you see only `keyPrefix`.
4. For `metered`, include at least one meter when creating the license; add others later if needed. For Stripe, create a `subscription` license and link the existing Stripe subscription through the admin API.
5. Get the key to the app securely.

> [!IMPORTANT]
> Your customer gets no Keyzori login. Delivering the key is your job.

---

## 💻 Runtime

| Step | Call | Notes |
| :--: | :-- | :-- |
| 1 | Set a stable `deviceId` | Keep it stable for the machine or installation. |
| 2 | `POST /v1/activate` | The server checks status, expiry, allowlists, slots, and session count, then returns a token. |
| 3 | `POST /v1/heartbeat` | Send it before the session TTL expires. **The key is not sent again.** |
| 4 | `POST /v1/usage` | Only for `metered` licenses. Retry the same action with the same event ID to avoid a second charge. |
| 5 | `POST /v1/deactivate` | Frees the session now. |

> [!NOTE]
> If the app crashes, the session expires within 45 seconds of its last server refresh. On fatal licensing/session errors, stop licensed work. Recovery requires a new session and a license that still permits activation.

---

## 📊 Watching and adjusting

Recorded events update lifetime totals. Heartbeats are counted in totals and minute buckets rather than stored individually. Detailed records and buckets are kept for the retention window and available through the [activity and statistics APIs](API-Reference#-activity-and-statistics). Activity recording is best effort, so use the transactional usage ledger for billing disputes rather than assuming telemetry is a complete financial record.

### What you can change at any time

| Action | Effect |
| :-- | :-- |
| Revoke / restore | Blocks or restores access |
| Rotate the key | New key shown once; **all sessions dropped** |
| Terminate sessions | Forces the app to activate again |
| Free IP or device slots | Makes room for new machines |
| Edit allowlists | Narrows or widens what is accepted |
| Create, archive, top up, adjust meters | Each needs a reason |

### When changes land

> [!TIP]
> Type, status, expiry, allowlist, and metadata changes apply on the **next call**. Nothing needs restarting.

Slot and session limits gate *new* registrations and activations. Lowering `maxDevices` does not kick anyone off mid-session.

---

## ➡️ Related

[Licensing model](Licensing-Model) · [Runtime flow](Runtime-Flow) · [API reference](API-Reference)
