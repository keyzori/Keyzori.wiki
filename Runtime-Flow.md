# ⏱️ Runtime flow

> [!IMPORTANT]
> The license key is sent only to activate. Everything after that uses the session token the server hands back.

---

## 🔁 The sequence

```mermaid
sequenceDiagram
    participant App as 💻 Your app
    participant API as 🔑 Keyzori
    participant DB as 🐘 PostgreSQL
    participant Redis as ⚡ Redis

    App->>API: POST /v1/activate (licenseKey, deviceId)
    API->>DB: Load license, status, allowlists, registrations
    API->>DB: Take a device slot; start the trial if unstarted
    API->>Redis: Open a session within maxSessions
    API-->>App: sessionToken, TTL, licenseType, metadata

    loop Before the TTL runs out
        App->>API: POST /v1/heartbeat (sessionToken, deviceId)
        API->>Redis: Check the binding, reset the TTL
        API->>DB: Re-read the license
        API-->>App: TTL, licenseType, metadata
    end

    opt Reporting metered work
        App->>API: POST /v1/usage (sessionToken, meter, units, eventId)
        API->>DB: Debit and write the ledger, in one transaction
        API-->>App: remaining balance
    end

    App->>API: POST /v1/deactivate (sessionToken, deviceId)
    API->>Redis: Drop the session
```

---

## 🔂 Activating again

Activation is not one-time. Your app activates again whenever it launches, runs on another device, or loses its session to a timeout, an operator, a revoke, or a key rotation.

| | On a repeat activation |
| :-- | :-- |
| **Session token** | A new one, every time. The server never returns an existing session. |
| **`maxSessions`** | Each live session counts. At the cap you get `CONCURRENT_SESSION_LIMIT`. |
| **`maxIps` / `maxDevices`** | Not taken again. A known `(ip, deviceId)` pair reuses its slot. |
| **Trial start** | Set once, on the first activation. Re-activating never restarts it. |

> [!TIP]
> The SDK handles this. `activate()` returns the cached result while the client is already active, so a normal integration never opens extra sessions by accident.

---

## ✅ What gets checked

**On activation**, in order:

1. 🔑 the key
2. 🚦 status
3. 📋 allowlists
4. ⏳ trial start
5. 🖥️ device and IP slots
6. 👥 session count

**On heartbeat and usage**: the server checks the token and its IP/device binding, then re-reads the license. Type changes, expiry, revocation, and allowlist edits apply straight away.

> [!NOTE]
> Heartbeat never spends a meter. Usage works only on a `metered` license, and its idempotency check, balance check, debit, and ledger write all happen in one transaction.

---

## 📡 What gets recorded

| | Behavior |
| :-- | :-- |
| When | Attempts and outcomes are recorded around the licensing decision. |
| On failure | A telemetry write that fails never fails the license request. |
| Activity feeds | No exact IPs or device IDs. |
| Exact values | Only in the protected per-license access view. |

---

## ➡️ Related

[Licensing model](Licensing-Model) · [API reference](API-Reference) · [SDK reference](SDK-Reference) · [Architecture](Architecture)
