<div align="center">

<img width="800" alt="Keyzori" src="https://raw.githubusercontent.com/keyzori/Keyzori/main/.github/assets/banner.png" />

# Keyzori Documentation

**A self-hosted license server for software products.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](https://github.com/keyzori/Keyzori/blob/main/LICENSE)
[![Bun](https://img.shields.io/badge/Bun-1.4.2-000000?style=flat-square&logo=bun&logoColor=white)](https://bun.sh)
[![Image](https://img.shields.io/badge/GHCR-server-2496ED?style=flat-square&logo=github&logoColor=white)](https://github.com/keyzori/Keyzori/pkgs/container/server)
[![Repository](https://img.shields.io/badge/GitHub-Keyzori-181717?style=flat-square&logo=github)](https://github.com/keyzori/Keyzori)

[Quick start](https://github.com/keyzori/Keyzori#quick-start) · [Deployment](Deployment) · [HTTP API](API-Reference) · [CLI](CLI-Reference)

</div>

---

Keyzori has two audiences and keeps them apart.

| | Instance operator | Licensed product user |
| :-- | :-- | :-- |
| **Who** | You, running the server | Your customer, running your app |
| **Uses** | Admin API and the `keyzori admin` CLI | Your application's integration with the runtime HTTP API |
| **Holds** | `X-Admin-Key` and all license data | One license key, which you give them |

> [!IMPORTANT]
> There is no end-user portal and no self-serve key view. You hand out license keys yourself.

---

## 🚀 Start here

<table>
<tr>
<td width="33%" valign="top">

### 🛠️ Deploying it

1. [Deployment](Deployment)
2. [Configuration](Configuration)
3. [Operations](Operations)

</td>
<td width="33%" valign="top">

### 🔌 Integrating an app

1. [Runtime flow](Runtime-Flow)
2. [API reference](API-Reference)

</td>
<td width="33%" valign="top">

### 🧭 Learning the model

1. [Licensing model](Licensing-Model)
2. [Product flow](Product-Flow)
3. [Architecture](Architecture)

</td>
</tr>
</table>

---

## 📚 All guides

| | Guide | Covers |
| :--: | :-- | :-- |
| 💻 | **[Deployment](Deployment)** | Compose, containers, reverse proxy, releases, native binary |
| ⚙️ | **[Configuration](Configuration)** | Every `KEYZORI_` variable, with defaults and ranges |
| 🔑 | **[Licensing model](Licensing-Model)** | The four types, status, limits, allowlists, meters |
| 🔄 | **[Product flow](Product-Flow)** | Setup, runtime, and what an operator can change |
| ⏱️ | **[Runtime flow](Runtime-Flow)** | Activation, sessions, heartbeat, validation order |
| 🏗️ | **[Architecture](Architecture)** | One binary, three entrypoints, layers, storage |
| 🌐 | **[API reference](API-Reference)** | Every route, request and response shape, error codes |
| 💾 | **[CLI reference](CLI-Reference)** | `keyzori admin` commands |
| 📊 | **[Operations](Operations)** | Monitoring, backups, secret rotation, incidents |
| 🩺 | **[Troubleshooting](Troubleshooting)** | Fixes by symptom |

---

## Vocabulary

| Term | Meaning |
| :-- | :-- |
| **`Customer`** | A record you create that owns licenses. |
| **`License`** | Type, limits, access rules, and `metadata` your app can read. |
| **`licenseKey`** | The secret. Shown **once**, at creation or rotation. After that you see only `keyPrefix`. |
| **`deviceId`** | A stable ID for the machine or installation, supplied by your application. |
| **Meter** | A named counter that a `metered` license spends. |
| **Session** | A short-lived token the server issues at activation. |
| **TTL** | Time to live: how many seconds a session can go without being refreshed before it expires. |
| **Heartbeat** | A periodic request your application sends to recheck the license and keep its session alive. |
| **Idempotent usage** | Retrying one usage event with the same ID does not charge it again. The server remembers the original result. |
| **Allowlist** | An operator-maintained list of permitted IP addresses or device IDs. An empty list allows all values in that dimension. |
| **Reverse proxy / TLS** | A server in front of Keyzori that accepts encrypted HTTPS connections and forwards requests to Keyzori's HTTP port. |
| **Migration** | A versioned database change applied when the server starts. Back up the database before upgrading. |
| **Image tag / digest** | A tag names a container image, such as `latest`; a digest identifies its exact content. Record the digest for repeatable deployments. |

---

## 🔒 Two credentials

The license key is a password. You trade it for a session token, and the token does the day-to-day work.

```mermaid
flowchart LR
    K["🔑 licenseKey<br/>the password"] -->|activate| S["🎟️ sessionToken<br/>expires in 45s"]
    S -->|heartbeat<br/>resets the timer| S
    S -->|usage| S
    S -->|deactivate| E["✔️ released"]
    S -.->|"expired, revoked,<br/>or new device"| K

    style K fill:#fff3cd,stroke:#d39e00,color:#000
    style S fill:#d1ecf1,stroke:#0c5460,color:#000
    style E fill:#d4edda,stroke:#155724,color:#000
```

| | `licenseKey` | `sessionToken` |
| :-- | :-- | :-- |
| **Lives** | The secret stays the same until rotation or deletion; expiry, revocation, and policy can prevent activation | 45 seconds since the last server refresh; heartbeat and usage refresh Redis TTL |
| **Sent on** | `POST /v1/activate` only | Heartbeat, usage, deactivate |
| **Tied to** | A license whose type, status, allowlists, and limits control activation | The activation IP and `deviceId` |
| **Stored as** | A hash. You never see the secret again | Redis, with the license `sessionRevision` |
| **If leaked** | Rotate it and deliver the new secret securely | Terminate that license's sessions. Someone sharing the allowed IP and device ID may reuse a stolen token and keep refreshing it. |

> [!IMPORTANT]
> Activating does not use up the key. Send it when establishing each new session, provided the license still allows access. Your application must heartbeat before the 45-second server TTL expires. After a fatal session error, establish a new session only after fixing the cause. A revoked license must first be restored, and rotation requires the new key.

<details>
<summary><b>What if I activate a license that is already active?</b></summary>

<br/>

You get a new session token. The server never hands back an existing one.

| | What happens |
| :-- | :-- |
| Session slots | Each activation takes one. At `maxSessions` you get `CONCURRENT_SESSION_LIMIT`. |
| Device slots | Not taken again. A known `(ip, deviceId)` pair reuses its slot. |
| Trials | Start once. Re-activating never restarts the clock. |

</details>

---

<div align="center">

**Next:** [Deployment](Deployment) → [Configuration](Configuration) → create your first license with the [CLI](CLI-Reference)

</div>
