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
    API->>DB: Under the license lock, check registration limits
    API->>Redis: Open a session within maxSessions
    API->>DB: Start an unstarted trial and save the registration
    API-->>App: sessionToken, TTL, licenseType, metadata

    loop Before the TTL runs out
        App->>API: POST /v1/heartbeat (sessionToken, deviceId)
        API->>Redis: Check the binding, reset the TTL
        API->>DB: Re-read the license
        API-->>App: TTL, licenseType, metadata
    end

    opt Reporting metered work
        App->>API: POST /v1/usage (sessionToken, deviceId, meter, units, eventId)
        API->>Redis: Check binding and refresh TTL
        API->>DB: Re-check license status, type, and allowlists
        API->>DB: Debit and write the ledger, in one transaction
        API-->>App: remaining balance
    end

    App->>API: POST /v1/deactivate (sessionToken, deviceId)
    API->>Redis: Drop the session
```

---

## 🔂 Activating again

Activation is not one-time. Your app establishes a session when it launches, runs on another device, or recovers from a timeout or operator-terminated session. Re-activation still checks the license: revocation must be cleared and rotation requires the new key.

| | On a repeat activation |
| :-- | :-- |
| **Session token** | A new one, every time. The server never returns an existing session. |
| **`maxSessions`** | Each live session counts. At the cap you get `CONCURRENT_SESSION_LIMIT`. |
| **`maxIps` / `maxDevices`** | Not taken again. A known `(ip, deviceId)` pair reuses its slot. |
| **Trial start** | Set once, on the first activation. Re-activating never restarts it. |

---

## ✅ What gets checked

**On activation**, in order:

1. 🔑 the key
2. 🚦 status
3. 📋 allowlists
4. 🖥️ device and IP registration limits
5. 👥 session count and Redis session allocation
6. ⏳ trial start, if it has not started, and registration persistence

The server holds a per-license PostgreSQL lock around admission so simultaneous activations cannot take the same final slot. If persistence fails after a session was allocated, it tries to remove the unreturned token; otherwise the token expires through its TTL.

**On heartbeat and usage**: the server checks the token and its IP/device binding, then re-reads the license. Type changes, expiry, revocation, and allowlist edits apply straight away.

Both operations refresh the Redis TTL to 45 seconds after finding a valid binding. Usage does not return a TTL value, so clients must continue sending heartbeats. A registration remains in PostgreSQL after its session ends: deactivation frees a concurrent session slot, not a device or IP registration.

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

[Licensing model](Licensing-Model) · [API reference](API-Reference) · [Architecture](Architecture)
