# 💻 Deployment

> *Compose for most people, a standalone container for the rest, a native binary if you insist.*

| Path | Best for | Jump to |
| :--: | :-- | :-- |
| 🐳 | Getting running in a minute | [Docker Compose](#-docker-compose) |
| 📦 | Existing orchestration | [Standalone container](#-standalone-container) |
| ☁️ | Managed PostgreSQL/Redis | [External services](#-external-postgresql-and-redis) |
| ⚡ | No container runtime at all | [Native binary](#-native-binary) |

---

## 🐳 Docker Compose

Copy the example environment, generate independent random secrets, then start the stack:

```powershell
Copy-Item .env.example .env
docker compose --file dev.docker-compose.yml up --build -d
docker compose --file dev.docker-compose.yml exec server keyzori admin --help
```

> [!IMPORTANT]
> Set `KEYZORI_POSTGRES_PASSWORD` and `KEYZORI_ADMIN_API_KEY` in `.env` **before** starting. Generate them independently — do not reuse one value for both.

Development Compose builds locally and binds Keyzori to `127.0.0.1:3000`. PostgreSQL and Redis stay on the private network.

**Hardening applied out of the box:**

- ✅ runs as non-root
- ✅ read-only filesystem
- ✅ all Linux capabilities dropped
- ✅ `no-new-privileges` enabled

### Production

Use the published stable image and put a TLS reverse proxy in front of port `3000`:

```powershell
docker compose --file prod.docker-compose.yml pull
docker compose --file prod.docker-compose.yml up -d
```

### Running the CLI in-container

The in-container CLI uses the same PostgreSQL and Redis configuration:

```powershell
docker compose --file dev.docker-compose.yml exec server keyzori admin customers list
docker compose --file dev.docker-compose.yml exec server keyzori admin licenses list
```

---

## 📦 Standalone container

Build and run the hardened server image without Compose:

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

Invoke `keyzori admin ...` through `docker exec`. The image entrypoint also accepts `serve` and `healthcheck` directly.

> [!WARNING]
> `KEYZORI_DATABASE_URL` and `KEYZORI_REDIS_URL` must refer to services reachable **from inside the container**. Container-local `localhost` is the container itself, not your host.

---

## ☁️ External PostgreSQL and Redis

The server image needs only these reachable dependencies:

```ini
KEYZORI_DATABASE_URL=postgresql://...
KEYZORI_REDIS_URL=rediss://...
```

| Service | What it holds | If you lose it |
| :-- | :-- | :-- |
| 🐘 **PostgreSQL** | Customers, license hashes, policy, registrations, meters, ledger, activity, Stripe state | ❗ Data loss — **back it up** |
| ⚡ **Redis** | Runtime sessions and rate-limit state | Recoverable; clients simply activate again |

Use encrypted connections where the providers support them, and restrict network access to the Keyzori workload. Production Redis should still use authentication, persistence appropriate to your recovery target, and eviction monitoring.

---

## 🔀 Reverse proxy

Preserve the original host and scheme. Route the chosen hostname to port `3000`.

The listener serves:

| Path | Audience |
| :-- | :-- |
| `/v1/*` | Licensed products |
| `/admin/*` | 🔐 Operators — restrict at the network layer too |
| `/webhooks/stripe` | Stripe |
| `/health`, `/ready` | Your orchestrator |
| `/docs` | Humans, when OpenAPI is enabled |

> [!CAUTION]
> Trust forwarded client IPs **only** when direct server access is blocked and `KEYZORI_TRUSTED_PROXY_CIDRS` lists the immediate proxy networks. See [Configuration → Trusted proxies](Configuration#-trusted-proxies).

---

## 💳 Stripe

Set both Stripe variables or neither. After deployment, create a Stripe webhook endpoint for:

```text
https://licenses.example.com/webhooks/stripe
```

Subscribe to customer subscription and invoice lifecycle events. Keyzori:

- ✅ verifies the untouched request body
- ✅ stores event IDs for deduplication
- ✅ processes asynchronously
- ✅ retrieves **current** subscription state before changing access
- ❌ never cancels or modifies the Stripe subscription

---

## 🩺 Health and startup

| Endpoint | Proves |
| :-- | :-- |
| `GET /health` | The HTTP process is alive. |
| `GET /ready` | PostgreSQL **and** Redis respond. |

- Container health runs `keyzori healthcheck` against `/ready`.
- `keyzori serve` applies committed migrations **before** listening.

> [!TIP]
> Use rolling deployment rules that do not send traffic until readiness succeeds. A type change, revoke, or rotation takes effect on the next runtime request; revoked or rotated licenses also have active sessions terminated.

---

## 🧊 Image contents

The multi-stage build uses version-tagged Bun and distroless base images, a frozen lockfile, and a BuildKit dependency cache. The final image contains **only**:

1. the single compiled `keyzori` executable
2. committed SQL migrations
3. `LICENSE` and `NOTICE`

### Published tags

| Tag | Published when |
| :-- | :-- |
| `ghcr.io/lilsnibbi/keyzori:v<version>` | Every release |
| `ghcr.io/lilsnibbi/keyzori:latest` | Stable releases only — **not** prereleases |
| `ghcr.io/lilsnibbi/keyzori:canary` | Every successful commit on `main` |

---

## 🚀 Publish a version

Set the same numeric SemVer version in the root, server, and SDK `package.json` files, then commit it to `main`. The Git tag adds the required `v` prefix:

```powershell
$releaseTag = "v1.1.0"
git tag -a $releaseTag -m $releaseTag
git push origin main
git push origin $releaseTag
```

Pushing the tag starts the Release workflow.

> [!NOTE]
> The workflow **rejects** tags that do not exactly match the package version, or whose commit is not on `main`. It creates a GitHub Release with generated notes from commits and merged pull requests since the previous release; it does not create new commits.

| Tag example | Publishes | Moves `:latest` |
| :-- | :-- | :--: |
| `v1.1.0` | `:v1.1.0` | ✅ |
| `v1.1.0-rc.1` | `:v1.1.0-rc.1` only | ❌ |

<details>
<summary><b>Republish or repair an existing tag</b></summary>

<br/>

Open **Actions → Release → Run workflow** and enter the existing `v`-prefixed tag. The tag must already exist in the repository.

</details>

<details>
<summary><b>Image-size gate</b></summary>

<br/>

CI and release builds compare the image against the published dual-binary `v0.2.1-test.2` baseline and **fail unless the unified image is at least 35% smaller**. Every run reports both sizes and the reduction in the workflow summary.

</details>

---

## ⚡ Native binary

`bun run build:server` creates:

- `apps/server/dist/keyzori` (or `keyzori.exe` on Windows)
- committed migrations
- legal notices

> [!WARNING]
> Deploy the **entire `dist` directory** on the same operating system and CPU architecture used for the build, then run `keyzori serve`.

---

## ➡️ Related

[Configuration](Configuration) · [Operations](Operations) · [Troubleshooting](Troubleshooting) · [Architecture](Architecture)
