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
docker compose --file dev.docker-compose.yml up --build -d
docker compose --file dev.docker-compose.yml exec server keyzori admin --help
```

> [!IMPORTANT]
> Set `KEYZORI_POSTGRES_PASSWORD` and `KEYZORI_ADMIN_API_KEY` in `.env` first. Generate them separately — do not reuse one value.

Dev Compose builds locally and binds to `127.0.0.1:3000`. PostgreSQL and Redis stay on the private network.

You get this hardening by default:

- ✅ non-root
- ✅ read-only filesystem
- ✅ all Linux capabilities dropped
- ✅ `no-new-privileges`

### Production

Pull the published image and put a TLS reverse proxy in front of port `3000`:

```powershell
docker compose --file prod.docker-compose.yml pull
docker compose --file prod.docker-compose.yml up -d
```

### CLI inside the container

```powershell
docker compose --file dev.docker-compose.yml exec server keyzori admin customers list
docker compose --file dev.docker-compose.yml exec server keyzori admin licenses list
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
3. `LICENSE` and `NOTICE`

### Tags

| Tag | Published |
| :-- | :-- |
| `ghcr.io/lilsnibbi/keyzori:v<version>` | Every release |
| `ghcr.io/lilsnibbi/keyzori:latest` | Stable releases only |
| `ghcr.io/lilsnibbi/keyzori:canary` | Every green commit on `main` |

---

## 🚀 Publishing a version

Set the same SemVer version in the root, server, and SDK `package.json`, commit it to `main`, then tag it with a `v` prefix:

```powershell
$releaseTag = "v1.1.0"
git tag -a $releaseTag -m $releaseTag
git push origin main
git push origin $releaseTag
```

The tag starts the Release workflow.

> [!NOTE]
> It rejects tags that do not match the package version, or whose commit is not on `main`. It writes a GitHub Release from the commits and PRs since the last one. It never creates commits.

| Tag | Publishes | Moves `:latest` |
| :-- | :-- | :--: |
| `v1.1.0` | `:v1.1.0` | ✅ |
| `v1.1.0-rc.1` | `:v1.1.0-rc.1` | ❌ |

<details>
<summary><b>Re-running a tag</b></summary>

<br/>

Open **Actions → Release → Run workflow** and enter the existing `v`-prefixed tag. It must already exist.

</details>

<details>
<summary><b>Image-size gate</b></summary>

<br/>

CI compares the image against the old dual-binary `v0.2.1-test.2` baseline and fails unless it is at least 35% smaller. Both sizes appear in the workflow summary.

</details>

---

## ⚡ Native binary

`bun run build:server` produces `apps/server/dist/keyzori` (`keyzori.exe` on Windows), the migrations, and the legal notices.

> [!WARNING]
> Ship the whole `dist` directory, and only to the same OS and CPU architecture you built on. Then run `keyzori serve`.

---

## ➡️ Related

[Configuration](Configuration) · [Operations](Operations) · [Troubleshooting](Troubleshooting) · [Architecture](Architecture)
