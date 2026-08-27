<div align="center">

<img width="800" alt="Keyzori" src="https://raw.githubusercontent.com/lilsnibbi/Keyzori/main/.github/assets/banner.png" />

# Keyzori Documentation

**A self-hosted license server for software products.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](https://github.com/lilsnibbi/Keyzori/blob/main/LICENSE)
[![Bun](https://img.shields.io/badge/Bun-1.3.14%2B-000000?style=flat-square&logo=bun&logoColor=white)](https://bun.sh)
[![Image](https://img.shields.io/badge/ghcr.io-keyzori-2496ED?style=flat-square&logo=docker&logoColor=white)](https://github.com/lilsnibbi/Keyzori/pkgs/container/keyzori)
[![Repository](https://img.shields.io/badge/GitHub-Keyzori-181717?style=flat-square&logo=github)](https://github.com/lilsnibbi/Keyzori)

[Quick start](https://github.com/lilsnibbi/Keyzori#quick-start) · [Deployment](Deployment) · [SDK](SDK-Reference) · [HTTP API](API-Reference) · [CLI](CLI-Reference)

</div>

---

Keyzori separates two audiences and never blurs them.

| | Instance operator | Licensed product user |
| :-- | :-- | :-- |
| **Who** | You, running the server | Your customer, running your app |
| **Interface** | Admin API + `keyzori admin` CLI | Nothing — the SDK works invisibly |
| **Holds** | `X-Admin-Key`, all license data | One license secret, provisioned by you |

> [!IMPORTANT]
> There is no end-user portal, no self-serve key view, and no Checkout flow. Operators provision secrets out of band.

---

## 🚀 Start here

Pick the path that matches what you are doing right now.

<table>
<tr>
<td width="33%" valign="top">

### 🛠️ I'm deploying it

1. [Deployment](Deployment)
2. [Configuration](Configuration)
3. [Operations](Operations)

</td>
<td width="33%" valign="top">

### 🔌 I'm integrating an app

1. [SDK reference](SDK-Reference)
2. [Runtime flow](Runtime-Flow)
3. [API reference](API-Reference)

</td>
<td width="33%" valign="top">

### 🧭 I'm learning the model

1. [Licensing model](Licensing-Model)
2. [Product flow](Product-Flow)
3. [Architecture](Architecture)

</td>
</tr>
</table>

---

## 📚 All guides

| | Guide | What it covers |
| :--: | :-- | :-- |
| 💻 | **[Deployment](Deployment)** | Compose, standalone container, reverse proxy, releases, native binary |
| ⚙️ | **[Configuration](Configuration)** | Every `KEYZORI_` variable, with defaults and accepted ranges |
| 🔑 | **[Licensing model](Licensing-Model)** | The four types, effective status, limits, allowlists, meters |
| 🔄 | **[Product flow](Product-Flow)** | Operator setup, application runtime, operator feedback loop |
| ⏱️ | **[Runtime flow](Runtime-Flow)** | Activation, session binding, heartbeat, validation order |
| 🏗️ | **[Architecture](Architecture)** | One binary, three entrypoints, layer boundaries, storage |
| 🔧 | **[SDK reference](SDK-Reference)** | `keyzori` npm package — config, methods, events, errors |
| 🌐 | **[API reference](API-Reference)** | Every HTTP route, request/response shape, and error code |
| 💾 | **[CLI reference](CLI-Reference)** | `keyzori admin` commands for customers, licenses, access, meters |
| 📊 | **[Operations](Operations)** | Monitoring, backup/restore, secret rotation, incident playbooks |
| 🩺 | **[Troubleshooting](Troubleshooting)** | Symptom-first fixes for startup, licensing, Stripe, migrations |

---

## 🗝️ Core vocabulary

| Term | Meaning |
| :-- | :-- |
| **`Customer`** | An operator-managed record that owns licenses. |
| **`License`** | Type policy, limits, access rules, and client-visible `metadata`. |
| **`licenseKey`** | The full secret. Shown **once**, after creation or rotation. Later views use `keyPrefix`. |
| **`deviceId`** | Stable, hashed application/device identity used for registration and session binding. |
| **Meter** | A named integer balance that records explicit, idempotent usage on a `metered` license. |
| **Session** | An opaque, server-issued token bound to activation IP + `deviceId`, refreshed by heartbeat. |

---

## 🔒 Two credentials, two jobs

```mermaid
flowchart LR
    K["🔑 licenseKey<br/><i>long-lived secret</i>"] -->|"POST /v1/activate<br/>(every launch, every device)"| S["🎟️ sessionToken<br/><i>short-lived, bound to IP + deviceId</i>"]
    S -->|heartbeat| S
    S -->|usage| S
    S -->|deactivate / TTL lapse| X["✔️ released"]
    X -.->|activate again| K

    style K fill:#fff3cd,stroke:#d39e00,color:#000
    style S fill:#d1ecf1,stroke:#0c5460,color:#000
    style X fill:#d4edda,stroke:#155724,color:#000
```

| | `licenseKey` | `sessionToken` |
| :-- | :-- | :-- |
| **Lifetime** | Until revoked or rotated | Minutes — a TTL refreshed by heartbeat |
| **Sent** | Only on `POST /v1/activate` | On heartbeat, usage, deactivate |
| **Bound to** | Nothing — usable from any machine you provision it to | A hash of the activation IP + `deviceId` |
| **Stored** | Hashed. Only `keyPrefix` is ever shown again | Redis, with the license's `sessionRevision` |
| **If leaked** | Rotate it — the old secret stops working | Useless from another IP/device; expires on its own |

> [!IMPORTANT]
> The key is **not** consumed by activating. It is your durable credential and is sent again on every new activation — each app launch, each additional device, and any time a session lapses, is terminated, or the license is revoked and restored. The session token exists so the secret stays off the high-frequency path (a heartbeat every ~30s), and so an operator can kill every live session instantly by bumping `sessionRevision`.

<details>
<summary><b>What happens if I activate a license that is already active?</b></summary>

<br/>

**The server issues a brand-new session token every time.** There is no "return the existing session" path — each successful activation mints a fresh token.

| | Behavior |
| :-- | :-- |
| Session slots | Each activation consumes one, counted against `maxSessions`. At the cap you get `CONCURRENT_SESSION_LIMIT`. |
| Registration slots | **Not** re-consumed. If that exact `(ip, deviceId)` is already registered, no new IP/device slot is taken. |
| Trial start | Set once, by compare-and-set. Re-activating never restarts a trial. |
| The SDK | `client.activate()` short-circuits while the client is already active and returns the cached result **without** calling the server — so a normal integration never stacks sessions by accident. |

</details>

---

<div align="center">

**Next:** [Deployment](Deployment) → [Configuration](Configuration) → create your first customer with the [CLI](CLI-Reference)

</div>
