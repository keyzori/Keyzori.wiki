# 💻 Deployment

| Path | Best for | Go to |
| :--: | :-- | :-- |
| 🐳 | Getting running fast | [Docker Compose](#-docker-compose) |
| 📦 | Existing orchestration | [Standalone container](#-standalone-container) |
| ☁️ | Managed PostgreSQL and Redis | [External services](#external-postgresql-and-redis) |
| ⚡ | No containers at all | [Native binary](#-native-binary) |

---

## 🐳 Docker Compose

Install Git and Docker with the Compose plugin. On Windows, Docker must be running Linux containers. The following commands start Keyzori with PostgreSQL 18 and Redis 8:

```powershell
git clone https://github.com/keyzori/Keyzori.git
Set-Location Keyzori
Copy-Item .env.example .env
# Replace KEYZORI_ADMIN_PASS and KEYZORI_POSTGRES_PASS in .env.
docker compose up -d
docker compose ps
Invoke-RestMethod http://127.0.0.1:3000/ready
docker compose exec server keyzori admin --help
```

Readiness returns `{ "status": "ready" }` when both dependencies respond. Open `http://127.0.0.1:3000/docs` for the HTTP API. There is no dashboard at `/`; that route returns 404.

Set independent values for `KEYZORI_ADMIN_PASS` and the URL-safe `KEYZORI_POSTGRES_PASS`. Compose passes them directly to the services; it does not generate or store secrets. Run `docker compose up --build -d` to build the checked-out source instead of using the published image.

Compose binds Keyzori to `127.0.0.1:3000`. PostgreSQL and Redis stay on the private network.

You get this hardening by default:

- ✅ non-root
- ✅ read-only filesystem
- ✅ all Linux capabilities dropped
- ✅ `no-new-privileges`

### Production

Put a TLS reverse proxy in front of port `3000`. The Compose file selects `ghcr.io/keyzori/server:latest`; for repeatable deployments, change `services.server.image` to an existing version tag before starting it.

```powershell
docker compose pull
docker compose up -d
docker compose ps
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

## External PostgreSQL and Redis

```ini
KEYZORI_DATABASE_URL=postgresql://...
KEYZORI_REDIS_URL=rediss://...
```

| Service | Holds | If you lose it |
| :-- | :-- | :-- |
| 🐘 **PostgreSQL** | Customers, key hashes, policy, registrations, meters, ledger, activity, Stripe state | ❗ Data loss. **Back it up.** |
| ⚡ **Redis** | Sessions and rate-limit counters | Existing sessions become invalid and rate-limit history is lost. Applications must establish new sessions. |

Use encrypted connections where your provider supports them, and let only Keyzori reach them. Production Redis should still have auth, persistence matched to your recovery target, and eviction monitoring.

The supplied Compose Redis service has no password or persistent volume. It is reachable on the Compose network but is not published on the host. Only attach trusted services to that network. For managed dependencies, use the standalone container example with real connection URLs, or edit the server environment and remove the local dependency requirements in a separate Compose configuration.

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

In Stripe, select the `customer.subscription.*` and `invoice.*` event families. The receiver extracts the subscription ID from subscription objects or subscription invoices; unrelated objects do not change license access. The gateway uses Stripe API version `2026-08-26.dahlia`.

Create a `subscription` license with a future expiry, then call `POST /admin/licenses/LICENSE_ID/actions/link-stripe` with `{ "subscriptionId": "sub_YOUR_SUBSCRIPTION_ID" }` and your `X-Admin-Key`. A subscription can be linked to only one license. A successful webhook response means the event was stored, not that processing has finished. Check the link's `lastSyncedAt` and `lastError` through `GET /admin/licenses/LICENSE_ID/stripe`.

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

A multi-stage build uses version-tagged Bun and distroless bases, a frozen lockfile, and a BuildKit dependency cache. Keyzori adds these files to the runtime base:

1. the compiled `keyzori` binary
2. the SQL migrations
3. `LICENSE`

The base still supplies operating-system libraries and certificates. There is no separate Bun executable, shell, package manager, or `node_modules` directory.

### Tags

| Tag | Published |
| :-- | :-- |
| `ghcr.io/keyzori/server:canary` | Every successful `main` release workflow |
| `ghcr.io/keyzori/server:latest` | Stable releases only |
| `ghcr.io/keyzori/server:<version>` | Stable releases only |
| `ghcr.io/keyzori/server:v<version>` | Stable releases only |

Check the [releases](https://github.com/keyzori/Keyzori/releases) and [GHCR package](https://github.com/keyzori/Keyzori/pkgs/container/server) before choosing an image. The workflow builds for the Linux runner's architecture; it does not publish a multi-platform manifest.

---

## 🚀 Publishing a version

This section is for maintainers. Release Please maintains a release pull request from conventional commits on `main`. Review its generated version and changelog, then merge it through the normal protected-branch checks.

> [!NOTE]
> The release-PR merge creates the immutable `vX.Y.Z` tag and GitHub Release first. The same workflow validates, builds, smoke-tests, and publishes the stable GHCR image. Other successful `main` runs publish `canary`.

| Tag | Publishes | Moves `:latest` |
| :-- | :-- | :--: |
| `v0.5.0` | `:v0.5.0` | ✅ |
| Other `main` commits | `:canary` | ❌ |

<details>
<summary><b>Re-running a tag</b></summary>

<br/>

Open **Actions → Release → Run workflow**. The workflow detects whether the selected `main` commit already has its matching GitHub Release and tag; otherwise it republishes `canary`. Use a rerun to repair missing image tags, not to move an immutable release tag.

</details>

<details>
<summary><b>CI cost and image size</b></summary>

<br/>

Routine PR CI runs quality, type, test, migration, build, package, and Compose checks. Main release runs also build and smoke-test the image before publishing it.

</details>

---

## ⚡ Native binary

`bun run build` produces `dist/keyzori` (`dist/keyzori.exe` on Windows), the migrations, and `LICENSE`.

> [!WARNING]
> Ship the whole `dist` directory, and only to the same OS and CPU architecture you built on. Then run `keyzori serve`.

For a Windows source checkout with PostgreSQL and Redis already running:

```powershell
bun install --frozen-lockfile
bun run build
# Supply the variables from Configuration in the process environment.
.\dist\keyzori.exe serve
```

On Linux or macOS use `./dist/keyzori serve`. `serve` applies migrations before listening. The CLI does not start the server or apply migrations; use it after the database has been initialized. The native healthcheck connects to `127.0.0.1` on `KEYZORI_SERVER_PORT`, so the bind address must allow that loopback connection.

---

## ➡️ Related

[Configuration](Configuration) · [Operations](Operations) · [Troubleshooting](Troubleshooting) · [Architecture](Architecture)
