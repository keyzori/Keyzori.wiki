# 🔧 SDK reference

[![npm](https://img.shields.io/badge/npm-keyzori-CB3837?style=flat-square&logo=npm&logoColor=white)](https://www.npmjs.com/package/keyzori)
[![ESM](https://img.shields.io/badge/module-ESM-f7df1e?style=flat-square&logo=javascript&logoColor=black)](https://nodejs.org/api/esm.html)
[![Types](https://img.shields.io/badge/types-included-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)

`keyzori` integrates trusted **Bun or Node.js desktop/server applications** with a Keyzori instance.

> [!IMPORTANT]
> This is **not a browser SDK**. The license secret must remain private, and device identification uses operating-system APIs. Licensed product users do not need operator API or CLI access.

---

## 📋 Requirements

| Requirement | Detail |
| :-- | :-- |
| Runtime | Bun **1.3.14+**, or Node.js **18+** |
| Server URL | HTTPS. HTTP is accepted **only** for loopback development. |
| Secret | A full `lic_...` license secret. Migrations preserve existing `sk_...` secrets. |

```powershell
bun add keyzori
```

The package is ESM and ships compiled JavaScript plus TypeScript declarations.

---

## ⚡ Recommended integration

```typescript
import { LicenseClient, LicenseRequestError } from "keyzori";

const client = new LicenseClient({
	licenseKey: process.env.KEYZORI_LICENSE_KEY ?? "",
	serverUrl: "https://licenses.example.com",
	deviceId: process.env.KEYZORI_DEVICE_ID,
	heartbeatIntervalMs: 30_000,
	maxRetries: 2,
	requestTimeoutMs: 10_000,
	logLevel: "warn",
});

client.events.on("ready", ({ licenseType, metadata }) => {
	console.info("License ready", licenseType, metadata.tier);
});

client.events.on("license:expired", (reason) => {
	console.error("License expired", reason);
});

client.events.on("license:revoked", (reason) => {
	console.error("License revoked", reason);
});

client.events.on("license:rejected", (reason) => {
	console.error("License policy rejected", reason);
});

client.events.on("network:offline", (reason) => {
	console.error("License server unavailable", reason);
});

try {
	const activation = await client.activate();
	console.info("Activated", activation.licenseType);
} catch (error) {
	if (error instanceof LicenseRequestError) {
		console.error(error.status, error.code, error.message);
	}
	throw error;
}

async function shutdown(): Promise<never> {
	await client.deactivate();
	process.exit(0);
}

process.once("SIGINT", () => void shutdown());
process.once("SIGTERM", () => void shutdown());
```

> [!TIP]
> Attach event listeners **before** `activate()`, so the initial `ready` event cannot be missed.

---

## 📦 Exports

<table>
<tr><th>Runtime</th><th>Types</th></tr>
<tr>
<td valign="top">

- `LicenseClient`
- `LicenseRequestError`

</td>
<td valign="top">

- `LicenseClientConfig`, `ActivationResult`, `ConsumeInput`, `UsageResult`
- `ActivateResponse`, `HeartbeatResponse`, `UsageResponse`, `DeactivateResponse`
- `LicenseErrorResponse`, `LicenseErrorCode`, `LicenseType`
- `LicenseEvents`, `LicenseEventMap`, `LogLevel`
- `JsonObject`, `JsonValue`, `JsonPrimitive`

</td>
</tr>
</table>

> [!NOTE]
> Device identification, networking, response-size enforcement, and event dispatch remain internal implementation details.

---

## 🎫 License types

```typescript
type LicenseType = "lifetime" | "subscription" | "metered" | "trial";
```

| Type | Behavior |
| :-- | :-- |
| ♾️ `lifetime` | No type-level expiry or usage balance. |
| 📅 `subscription` | Valid through its configured expiry; managed manually or through Stripe. |
| 📊 `metered` | One or more named integer balances. Activation and heartbeats are **free**. |
| ⏳ `trial` | Begins on first activation and expires after its configured duration. |

The latest type and client-visible metadata are returned by **each heartbeat**, so operator changes take effect without restarting the product.

---

## ⚙️ `LicenseClientConfig`

| Property | Type | Required | Default | Description |
| :-- | :-- | :--: | :-- | :-- |
| `licenseKey` | `string` | ✅ | — | Full license secret, 1–128 trimmed characters. |
| `serverUrl` | `string` | ✅ | — | HTTPS base URL. HTTP restricted to `localhost`, `127.0.0.1`, `[::1]`. |
| `deviceId` | `string` | ➖ | Derived host ID | Application-specific identifier, 1–1024 trimmed characters. **Only its SHA-256 digest is transmitted.** |
| `heartbeatIntervalMs` | `number` | ➖ | `30000` | Maximum delay after a completed heartbeat, clamped to ⅔ of the server session TTL. |
| `maxRetries` | `number` | ➖ | `2` | Consecutive retryable heartbeat failures before `network:offline`. |
| `requestTimeoutMs` | `number` | ➖ | `10000` | Timeout applied to every licensing request. |
| `logLevel` | `LogLevel` | ➖ | `none` | Internal logging threshold. |

> [!NOTE]
> All numeric configuration values must be positive safe integers no greater than `2147483647`.

`LogLevel` is `"none" | "error" | "warn" | "info" | "debug"`. `none` silences all SDK logging.

---

## 🧩 `LicenseClient`

### Constructor

```typescript
new LicenseClient(config: LicenseClientConfig)
```

Validates configuration, normalizes the server URL, and prepares a stable device digest. **It does not contact the server.**

### `events`

```typescript
readonly events: LicenseEvents
```

Register lifecycle listeners through this typed broker.

### 🔓 `activate()`

```typescript
activate(): Promise<ActivationResult>

interface ActivationResult {
	licenseType: LicenseType;
	metadata: JsonObject;
}
```

Activation validates the license and device policy, creates a server session, emits `ready`, and starts automatic heartbeats. **The opaque session token stays private to the client.**

| Situation | Behavior |
| :-- | :-- |
| Concurrent `activate()` calls | Share one request |
| Called while already active | Returns the latest result; no new session or heartbeat loop |
| After a failed activation | ✅ Retryable |
| After `deactivate()` | ❌ Terminal — later attempts are rejected |

> [!CAUTION]
> `metadata` is the client-visible JSON object configured on the license. Customer metadata is operator-only and never included in runtime responses. Values may be strings, numbers, booleans, `null`, arrays, or nested objects.

### 📊 `consume()`

```typescript
consume(input: ConsumeInput): Promise<UsageResult>

interface ConsumeInput {
	meter: string;
	units: number;
	eventId: string;
}

interface UsageResult extends ConsumeInput {
	remaining: number;
}
```

`consume()` requires an active session. `meter` and `eventId` are trimmed and must contain 1–128 characters. `units` must be a positive safe integer no greater than `2147483647`.

> [!IMPORTANT]
> `eventId` is **idempotent per license**. Use the same ID when retrying the same logical action — an identical retry returns the original result. Reusing an ID with different meter or unit values is rejected.

```typescript
import { randomUUID } from "node:crypto";

const result = await client.consume({
	meter: "exports",
	units: 1,
	eventId: randomUUID(),
});

console.info(`${result.remaining} export units remain`);
```

| Failure | Scope |
| :-- | :-- |
| Meter configuration errors, exhausted balances | Rejects **only the usage request** |
| Revocation, expiry, device/IP denial, session expiry | Begins **terminal client cleanup** |

### 🔒 `deactivate()`

```typescript
deactivate(): Promise<void>
```

Stops future heartbeats, waits for current licensing requests, releases the server session, removes event listeners, and makes the client terminal. Repeated calls return the same promise and never send duplicate requests.

> [!NOTE]
> If session release fails, local cleanup still completes and the promise rejects with the failure. The server session TTL remains the fallback after crashes or unreachable-server shutdowns.

---

## 📡 Events

| Event | Listener arguments | When emitted |
| :-- | :-- | :-- |
| ✅ `ready` | `(activation)` | Exactly **once**, after initial activation succeeds. |
| 💓 `heartbeat:success` | `(activation)` | Session refreshed; receives the latest type and metadata. |
| ⚠️ `heartbeat:failed` | `(error, strikes)` | A retryable heartbeat failed. Also fires on the final strike. |
| 🐢 `heartbeat:throttled` | `(retryAfterMs)` | A `429` delayed the next heartbeat **without** consuming a failure strike. |
| 🟠 `license:expired` | `(reason)` | The license effective status is expired. |
| 🔴 `license:revoked` | `(reason)` | The license effective status is revoked. |
| ⏱️ `session:expired` | `(reason)` | The server session is invalid or expired. |
| 🚫 `license:rejected` | `(reason)` | Another license, access, or meter policy rejected a request. |
| 📴 `network:offline` | `(error)` | Consecutive retryable heartbeat failures reached `maxRetries`. |

> [!WARNING]
> Fatal license/session events **and** `network:offline` trigger automatic deactivation.

- Successful heartbeats reset the failure count.
- A new heartbeat is scheduled only after the prior one finishes.
- Consumer listener exceptions are contained and reported at `warn` level, so they cannot interrupt license enforcement or prevent other listeners from running.

The event broker supports:

```typescript
on<K>(event: K, listener: LicenseEventMap[K]): void
once<K>(event: K, listener: LicenseEventMap[K]): void
removeListener<K>(event: K, listener: LicenseEventMap[K]): void
```

> [!TIP]
> Pass the **same function reference** when removing a listener.

---

## 🌐 HTTP contract

The high-level client uses four JSON endpoints:

| Endpoint | Request | Successful response |
| :-- | :-- | :-- |
| `POST /v1/activate` | `{ licenseKey, deviceId }` | `{ success, licenseType, metadata, sessionToken, sessionTtlSeconds }` |
| `POST /v1/heartbeat` | `{ sessionToken, deviceId }` | `{ success, licenseType, metadata, sessionToken, sessionTtlSeconds }` |
| `POST /v1/usage` | `{ sessionToken, deviceId, meter, units, eventId }` | `{ success, meter, units, eventId, remaining }` |
| `POST /v1/deactivate` | `{ sessionToken, deviceId }` | `{ success }` |

> [!IMPORTANT]
> The full license secret is sent **only** during activation. Every later request uses the opaque session token and device digest.

See the [full API reference](API-Reference) for status codes and admin routes.

---

## 🚨 Errors

Non-success HTTP responses throw `LicenseRequestError`:

```typescript
class LicenseRequestError extends Error {
	readonly status: number;
	readonly code?: LicenseErrorCode | string;
}
```

Stable `LicenseErrorCode` values:

| Group | Codes |
| :-- | :-- |
| General | `INVALID_REQUEST`, `RATE_LIMITED`, `INTERNAL_ERROR` |
| License state | `LICENSE_INVALID`, `LICENSE_REVOKED`, `LICENSE_EXPIRED` |
| Access | `IP_NOT_ALLOWED`, `DEVICE_NOT_ALLOWED`, `IP_REGISTRATION_LIMIT`, `DEVICE_REGISTRATION_LIMIT` |
| Session | `SESSION_INVALID_OR_EXPIRED`, `CONCURRENT_SESSION_LIMIT` |
| Metering | `METER_NOT_FOUND`, `METER_ARCHIVED`, `METER_EXHAUSTED`, `USAGE_EVENT_CONFLICT` |

> [!NOTE]
> Network failures, timeouts, malformed responses, oversized responses, and response/request mismatches throw standard `Error` instances — not `LicenseRequestError`.

---

## 🔒 Runtime and security considerations

| | Consideration |
| :--: | :-- |
| 🔑 | Treat `licenseKey` and `sessionToken` as **credentials**. The SDK never exposes the session token through its high-level methods or events. |
| 🔐 | Use HTTPS outside loopback development; remote cleartext URLs are rejected. |
| ↩️ | Fetch redirect mode is `error`, so redirects cannot forward credentials or request bodies to another origin. |
| 📏 | Each response body is limited to **256 KiB** before parsing. Payloads, TTLs, meter values, and echoed usage identifiers are validated. |
| 🖥️ | An explicit `deviceId` is trimmed and SHA-256 hashed. Without one, the SDK derives a digest from host OS and network-adapter properties — substantial host changes can register a **new device**. |
| ⚠️ | Device-side licensing can be modified by users who control the host. **Use server-side authorization for high-value operations.** |
| 🏷️ | License metadata is visible to the licensed application and **must not contain secrets**. |
| 🛑 | Await `deactivate()` during orderly shutdown, while relying on the server TTL after crashes. |

<details>
<summary><b>Compiled-executable testing</b></summary>

<br/>

Bun standalone executables are release-tested with `bun build --compile`. The compiled fixture imports the built package and exercises activation, automatic heartbeat refresh, named-meter consumption, deactivation, token reuse, key omission after activation, device hashing, and redirect refusal.

</details>

---

## ➡️ Related

[API reference](API-Reference) · [Runtime flow](Runtime-Flow) · [Licensing model](Licensing-Model) · [Troubleshooting](Troubleshooting)
