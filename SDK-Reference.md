# TypeScript SDK

> **Archived: session-based SDK.** This page describes an older wire protocol, not Keyzori v3. Do not use these examples against v3. See [HTTP API](API-Reference) and [Runtime flow](Runtime-Flow).

[Legacy SDK reference](SDK-Reference) | [Device identity](SDK-Device-Identity) | [Verification notes](SDK-Verification)

<details>
<summary>Show the archived guide</summary>

A Node.js client for Keyzori licensing. Published packages contain compiled JavaScript and TypeScript declarations for both ESM and CommonJS. Bun is not required by applications using the SDK.

Supports Node.js 18.18+ and TypeScript 5+. CI checks the current Node LTS lines, 22 and 24, on Linux, Windows, and macOS. This SDK targets the current `/sessions` and `/usage` API; the old `/v1/*` protocol is not supported.

## Install

```sh
npm install @keyzori/sdk
```

ESM:

```js
import { LicenseClient } from "@keyzori/sdk";
```

CommonJS:

```js
const { LicenseClient } = require("@keyzori/sdk");
```

## Activate and consume usage

```js
const client = new LicenseClient({
 serverUrl: "https://licenses.example.com",
 licenseKey: process.env.LICENSE_KEY,
 identityPath: "/var/lib/my-app/keyzori-identity",
});

client.events.on("license:revoked", () => stopLicensedWork());
client.events.on("license:expired", () => stopLicensedWork());
client.events.on("session:expired", () => stopLicensedWork());
client.events.on("network:offline", () => stopLicensedWork());

const license = await client.activate();
console.log(license.licenseType, license.metadata);

// Metered licenses only. Keep the same event ID when retrying the same work.
const usage = await client.consume({
 meter: "exports",
 units: 1,
 eventId: "export-job-123",
});
console.log(usage.remaining);

// During graceful application shutdown:
await client.deactivate();
```

The application must stop licensed work when access is lost. The SDK cannot enforce business rules in an application that ignores its events or is modified by its owner. Deactivation stops heartbeats and releases the session; create a new client for a later activation.

`activate()` returns `licenseId`, `licenseType`, and `metadata`. Heartbeats renew the existing session and emit `heartbeat:success` with the same public shape. The server does not return updated metadata or rotate the token on heartbeat. Usage results include the ledger fields (`id`, `licenseId`, `meterId`, `eventId`, `units`, `used`, `remaining`, `createdAt`) plus the requested `meter`. Dates are strings.

## Device identity across hosting environments

By default, a random installation identity is saved to `~/.keyzori/identity`. It is independent of MAC addresses, CPU count, and hostname. The SDK creates the file atomically, reuses it across restarts, and rejects corrupt files instead of silently registering another device.

The same Node package runs on ordinary machines, VPSs, containers, and VMs. The build environment does not determine identity: it is created when the application first activates at runtime. No Docker daemon, root access, or hypervisor API is required by the SDK.

| Runtime environment | Identity storage |
| --- | --- |
| Regular host or VPS | The service user's persistent home works by default; use `identityPath` for a dedicated application data directory. |
| Docker or Podman | Explicit `identityPath` on a named volume or persistent bind mount. |
| Pterodactyl | Explicit `identityPath`, for example `/home/container/.keyzori/identity`, in server data retained by the host. Preserve it through reinstalls and transfers. |
| Proxmox CT/LXC | A persistent directory inside the guest, on its retained root filesystem or a configured mount. Use an explicit path when the service home is temporary. |
| Proxmox VM or another hypervisor | A persistent directory on the guest disk, just like an ordinary VPS. |
| Other managed hosting | Set an absolute path in the provider's retained application data storage. |

Pterodactyl documents `/home/container` as the application home/work directory and supports [managed mounts](https://pterodactyl.io/guides/mounts.html). Verify the hosting provider's retention and transfer rules; a writable directory alone does not guarantee persistence.

Migration or restoration of the same installation must retain its identity. A clone used as a separate installation needs its own identity; exclude identity files from reusable VM/container templates. Changing the guest hostname or virtual hardware does not create a new identity.

Set `identityPath` or `KEYZORI_IDENTITY_PATH` to an absolute path on persistent storage for containers. Recognized Docker/Podman containers require an explicit path or `deviceId`. Container detection is a convenience check, not proof that storage persists. Do not put the identity in the image or generate a new file on every startup.

```sh
docker run --mount type=volume,source=my-app-identity,target=/var/lib/my-app \
  --env KEYZORI_IDENTITY_PATH=/var/lib/my-app/keyzori-identity my-app
```

Give the application user write access to that directory. Each separately licensed installation needs its own identity file. A replacement container for the same installation must use the original file.

Atomic creation requires a filesystem that supports hard links. Unsupported storage fails instead of falling back to an unstable identity.

An explicit `deviceId` is also supported; the trimmed value is hashed before transmission. Choose either `deviceId` or `identityPath`. Preserve existing configured identifiers when migrating if you need to retain existing device registrations.

Upgrading from automatic hardware fingerprinting creates a new identity. Stop the old client and have an administrator remove its old device registration before enrolling the new installation if the device limit is already full.

**A copied identity file can be used to copy an identity.** This solves container replacement, not hardware attestation. The server still enforces registered-device, IP, session, and allowlist policies. Hardware-backed protection needs a separate enrollment and server-verified attestation protocol. See [device identity research](SDK-Device-Identity).

## Options and errors

| Option | Default | Purpose |
| --- | --- | --- |
| `heartbeatIntervalMs` | `30000` | Maximum heartbeat interval; shortened to fit the server TTL. |
| `requestTimeoutMs` | `10000` | Timeout including response-body reading. |
| `maxRetries` | `2` | Consecutive transient heartbeat failure limit. |
| `logLevel` | `none` | `none`, `error`, `warn`, `info`, or `debug`. |

HTTPS is required except for loopback development. Redirects are refused so credentials cannot be forwarded. HTTP failures throw `LicenseRequestError` with `status` and the server's `code`. Network errors, timeouts, and malformed successful responses throw ordinary errors. Requests that change state are not automatically replayed; a failed activation may have reached the server and occupied a session until its TTL expires.

Events: `ready`, `heartbeat:success`, `heartbeat:failed`, `heartbeat:throttled`, `license:revoked` (server `LICENSE_BLOCKED`), `license:expired`, `session:expired`, `license:rejected`, and `network:offline`. Listeners support `on`, `once`, and `removeListener`.

All public HTTP types are re-exported from `@keyzori/types`. The SDK manages runtime licensing; shared types also describe administrative and Stripe APIs.

## Development and verification

Keep `types`, `server`, and `ts-sdk` as sibling repositories. Bun manages development dependencies; builds and SDK runtime tests use Node.

```sh
cd ../types
bun install --frozen-lockfile
bun pm pack --destination .artifacts
bun link
cd ../ts-sdk
bun install --frozen-lockfile
bun run check
bun run test:contract
bun run test:live
```

Contract/live checks require installed server dependencies. Live checks require `KEYZORI_TEST_DATABASE_URL` and `KEYZORI_TEST_REDIS_URL` pointing to isolated local services; missing settings fail the command. They create temporary databases, exercise Node ESM and CommonJS clients against the real server, and clean up afterward.

`bun run check` builds both formats, runs Node runtime tests in both formats, installs release tarballs into a separate consumer project, verifies TypeScript 5.0 and current compiler resolution, and checks release metadata and formatting. `bun run test:coverage` requires Node 24+ and enforces 95% line/function and 85% branch coverage for the compiled SDK.

For coordinated unpublished development, a local override links the sibling types repository. The dependency itself pins the npm version. `bun run pack` verifies that version against the checked-out types, removes development overrides, and creates the release archive in `.artifacts`. Direct packing/publishing of the development manifest is blocked.

When updating shared types, rebuild them, update the SDK dependency version and lockfile, and update the pinned types ref in CI and release workflows. Server compatibility is pinned to an explicit commit in CI; advance it together with contract changes.

## Releases

Release Please runs after successful CI and CodeQL for the same main commit. Merge its release PR to create the tag and npm publication. Configure `RELEASE_TOKEN` and `NPM_TOKEN`. Publish `@keyzori/types@0.1.0` before the SDK's first release. Release workflows publish the verified `.artifacts` archive, never the development manifest.

</details>
