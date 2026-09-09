# 💻 Deployment

| Path | Best for | Go to |
| :--: | :-- | :-- |
| 🐳 | Getting running fast | [Docker Compose](#-docker-compose) |
| 📦 | Existing orchestration | [Standalone container](#-standalone-container) |
| ☁️ | Managed PostgreSQL and Redis | [External services](#-external-postgresql-and-redis) |
| ⚡ | No containers at all | [Native binary](#-native-binary) |

---

## 🐳 Docker Compose

```powershell
Copy-Item .env.example .env
docker compose up -d
docker compose exec server keyzori admin --help
```

> [!IMPORTANT]
> Set `KEYZORI_POSTGRES_PASS` and `KEYZORI_ADMIN_PASS` in `.env` first. Generate them separately — do not reuse one value.

Compose uses the published image and binds it to `127.0.0.1:3000`. PostgreSQL and Redis stay on the private network. Add `--build` to build the checked-out source locally.

You get this hardening by default:

- ✅ non-root
- ✅ read-only filesystem
- ✅ all Linux capabilities dropped
- ✅ `no-new-privileges`

### Production

Pull the published image and put a TLS reverse proxy in front of port `3000`:

```powershell
docker compose pull
docker compose up -d
```

### CLI inside the container

```powershell
docker compose exec server keyzori admin customers list
docker compose exec server keyzori admin licenses list
```

---

## 📦 Standalone container

```powershell
bun run docker:build
docker run --name keyzori `
  --env-file .env `
  --publish 127.0.0.1:3000:3000 `
  --read-only `
  --tmpfs /tmp:rw,noexec,nosuid,size=16m `
  --cap-drop ALL `
  --security-opt no-new-privileges:true `
  keyzori-license-server
```

Run `keyzori admin ...` through `docker exec`. The entrypoint also takes `serve` and `healthcheck`.

> [!WARNING]
> `KEYZORI_DATABASE_URL` and `KEYZORI_REDIS_URL` must be reachable **from inside the container**. In there, `localhost` is the container, not your host.

---

## ☁️ External PostgreSQL and Redis

```ini
KEYZORI_DATABASE_URL=postgresql://...
KEYZORI_REDIS_URL=rediss://...
```

| Service | Holds | If you lose it |
| :-- | :-- | :-- |
| 🐘 **PostgreSQL** | Customers, key hashes, policy, registrations, meters, ledger, activity, Stripe state | ❗ Data loss. **Back it up.** |
| ⚡ **Redis** | Sessions and rate-limit counters | Apps just activate again. |

Use encrypted connections where your provider supports them, and let only Keyzori reach them. Production Redis should still have auth, persistence matched to your recovery target, and eviction monitoring.

---

## 🔀 Reverse proxy

Keep the original host and scheme. Send your hostname to port `3000`.

| Path | For |
| :-- | :-- |
| `/v1/*` | Your apps |
| `/admin/*` | 🔐 You — lock this down at the network layer too |
| `/webhooks/stripe` | Stripe |
| `/health`, `/ready` | Your orchestrator |
| `/docs` | People, when OpenAPI is on |

> [!CAUTION]
> Trust forwarded IPs only when direct access is blocked and `KEYZORI_TRUSTED_PROXY_CIDRS` lists your proxy networks. See [Configuration](Configuration#-proxies).

---

## 💳 Stripe

Set both Stripe variables or neither, then add a webhook endpoint:

```text
https://licenses.example.com/webhooks/stripe
```

Subscribe to subscription and invoice events. Keyzori:

- ✅ verifies the raw body
- ✅ deduplicates by event ID
- ✅ processes in the background
- ✅ re-reads the subscription before changing access
- ❌ never cancels or edits the Stripe subscription

---

## 🩺 Health

| Endpoint | Means |
| :-- | :-- |
| `GET /health` | The process is up. |
| `GET /ready` | PostgreSQL and Redis both answer. |

Container health runs `keyzori healthcheck` against `/ready`. `keyzori serve` migrates before it listens.

> [!TIP]
> Do not send traffic until `/ready` passes. Type changes, revokes, and rotations land on the next call; revokes and rotations also drop sessions.

---

## 🧊 What is in the image

A multi-stage build using pinned Bun and distroless bases, a frozen lockfile, and a BuildKit cache. The final image holds only:

1. the compiled `keyzori` binary
2. the SQL migrations
3. `LICENSE`

### Tags

| Tag | Published |
| :-- | :-- |
| `ghcr.io/keyzori/server:canary` | Every successful `main` release workflow |
| `ghcr.io/keyzori/server:latest` | Stable releases only |
| `ghcr.io/keyzori/server:<version>` | Stable releases only |
| `ghcr.io/keyzori/server:v<version>` | Stable releases only |

---

## 🚀 Publishing a version

Release Please maintains a release pull request from conventional commits. Review its generated version and changelog, then merge it into `main`.

> [!NOTE]
> The merge creates the immutable `vX.Y.Z` tag and GitHub Release before the image is built and published. The TypeScript SDK is versioned and released independently from [`keyzori/typescript-sdk`](https://github.com/keyzori/typescript-sdk).

| Tag | Publishes | Moves `:latest` |
| :-- | :-- | :--: |
| `v1.1.0` | `:v1.1.0` | ✅ |
| Other `main` commits | `:canary` | ❌ |

<details>
<summary><b>Re-running a tag</b></summary>

<br/>

Open **Actions → Release → Run workflow**. The workflow detects whether the selected `main` commit already has its matching release tag; otherwise it republishes `canary`.

</details>

## ⚡ Native binary

`bun run build` produces `dist/keyzori` (`dist/keyzori.exe` on Windows), the migrations, and the license.

> [!WARNING]
> Ship the whole `dist` directory, and only to the same OS and CPU architecture you built on. Then run `keyzori serve`.

---

## ➡️ Related

[Configuration](Configuration) · [Operations](Operations) · [Troubleshooting](Troubleshooting) · [Architecture](Architecture)
