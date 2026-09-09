# 🔧 SDK reference

[![npm](https://img.shields.io/badge/npm-keyzori-CB3837?style=flat-square&logo=npm&logoColor=white)](https://www.npmjs.com/package/keyzori)
[![Repository](https://img.shields.io/badge/GitHub-typescript--sdk-181717?style=flat-square&logo=github)](https://github.com/keyzori/typescript-sdk)
[![ESM](https://img.shields.io/badge/module-ESM-f7df1e?style=flat-square&logo=javascript&logoColor=black)](https://nodejs.org/api/esm.html)
[![Types](https://img.shields.io/badge/types-included-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)

`keyzori` connects a Bun or Node.js desktop or server app to your Keyzori instance.

> [!IMPORTANT]
> This is not a browser SDK. The license key has to stay private, and device identification uses OS APIs.

---

## 📋 Requirements

| | |
| :-- | :-- |
| Runtime | Bun **1.3.14+** or Node.js **18+** |
| Server URL | HTTPS. Plain `http://` works only on loopback. |
| Key | A full `lic_...` key. Old `sk_...` keys still work. |

```powershell
bun add keyzori
```

ESM, with compiled JavaScript and TypeScript declarations.

---

## ⚡ Getting started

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
> Add your listeners **before** `activate()`, or you will miss `ready`.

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

Device identification, networking, response-size limits, and event dispatch stay internal.

---

## 🎫 License types

```typescript
type LicenseType = "lifetime" | "subscription" | "metered" | "trial";
```

| Type | Behavior |
| :-- | :-- |
| ♾️ `lifetime` | No expiry, no balance. |
| 📅 `subscription` | Valid until its expiry. Managed by hand or by Stripe. |
| 📊 `metered` | Named balances. Activation and heartbeat are free. |
| ⏳ `trial` | Starts on first activation, then runs out. |

Every heartbeat returns the current type and metadata, so operator changes reach a running app without a restart.

---

## ⚙️ `LicenseClientConfig`

| Property | Type | Required | Default | Means |
| :-- | :-- | :--: | :-- | :-- |
| `licenseKey` | `string` | ✅ | — | The full key. 1–128 characters. |
| `serverUrl` | `string` | ✅ | — | HTTPS. Plain HTTP only for `localhost`, `127.0.0.1`, `[::1]`. |
| `deviceId` | `string` | ➖ | Derived from the host | 1–1024 characters. **Only its SHA-256 hash is sent.** |
| `heartbeatIntervalMs` | `number` | ➖ | `30000` | Gap after a finished heartbeat, capped at ⅔ of the server TTL. |
| `maxRetries` | `number` | ➖ | `2` | Failed heartbeats in a row before `network:offline`. |
| `requestTimeoutMs` | `number` | ➖ | `10000` | Timeout on every request. |
| `logLevel` | `LogLevel` | ➖ | `none` | Logging threshold. |

Numbers must be positive integers up to `2147483647`. `LogLevel` is `"none" | "error" | "warn" | "info" | "debug"`.

---

## 🧩 `LicenseClient`

### Constructor

```typescript
new LicenseClient(config: LicenseClientConfig)
```

Validates the config, normalizes the URL, and prepares the device hash. It does not call the server.

### `events`

```typescript
readonly events: LicenseEvents
```

### 🔓 `activate()`

```typescript
activate(): Promise<ActivationResult>

interface ActivationResult {
	licenseType: LicenseType;
	metadata: JsonObject;
}
```

Checks the license and device, opens a session, emits `ready`, and starts heartbeats. The session token stays inside the client.

| Situation | What happens |
| :-- | :-- |
| Two `activate()` calls at once | They share one request. |
| Called while already active | Returns the cached result. No new session. |
| After a failure | ✅ You can retry. |
| After `deactivate()` | ❌ Rejected. The client is done. |

> [!CAUTION]
> `metadata` is whatever you put on the license. Customer metadata never reaches an app. Values can be strings, numbers, booleans, `null`, arrays, or objects.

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

Needs an active session. `meter` and `eventId` are 1–128 characters. `units` is a positive integer up to `2147483647`.

> [!IMPORTANT]
> `eventId` is your idempotency key. Reuse it when retrying the same action and you get the original result back. Reuse it with different values and the call is rejected.

```typescript
import { randomUUID } from "node:crypto";

const result = await client.consume({
	meter: "exports",
	units: 1,
	eventId: randomUUID(),
});

console.info(`${result.remaining} export units remain`);
```

| Failure | Affects |
| :-- | :-- |
| Bad meter, empty balance | Just that call. |
| Revoked, expired, denied device or IP, dead session | The whole client shuts down. |

### 🔒 `deactivate()`

```typescript
deactivate(): Promise<void>
```

Stops heartbeats, waits for in-flight requests, releases the session, removes listeners, and ends the client. Calling it twice returns the same promise.

> [!NOTE]
> If releasing the session fails, local cleanup still finishes and the promise rejects. After a crash, the server TTL cleans up instead.

---

## 📡 Events

| Event | Arguments | Fires when |
| :-- | :-- | :-- |
| ✅ `ready` | `(activation)` | The first activation succeeds. Once only. |
| 💓 `heartbeat:success` | `(activation)` | A heartbeat lands, with the current type and metadata. |
| ⚠️ `heartbeat:failed` | `(error, strikes)` | A heartbeat failed but may recover. Also fires on the last strike. |
| 🐢 `heartbeat:throttled` | `(retryAfterMs)` | A `429` pushed the next heartbeat back. Costs no strike. |
| 🟠 `license:expired` | `(reason)` | The license expired. |
| 🔴 `license:revoked` | `(reason)` | The license was revoked. |
| ⏱️ `session:expired` | `(reason)` | The session is gone. |
| 🚫 `license:rejected` | `(reason)` | Some other policy rejected the call. |
| 📴 `network:offline` | `(error)` | Failed heartbeats hit `maxRetries`. |

> [!WARNING]
> Fatal license and session events, and `network:offline`, shut the client down.

- A good heartbeat resets the strike count.
- The next heartbeat is scheduled only after the last one finishes.
- If your listener throws, it is caught and logged at `warn`. It cannot break enforcement or block other listeners.

```typescript
on<K>(event: K, listener: LicenseEventMap[K]): void
once<K>(event: K, listener: LicenseEventMap[K]): void
removeListener<K>(event: K, listener: LicenseEventMap[K]): void
```

> [!TIP]
> Pass the same function reference to remove a listener.

---

## 🌐 What it sends

| Endpoint | Sends | Gets back |
| :-- | :-- | :-- |
| `POST /v1/activate` | `{ licenseKey, deviceId }` | `{ success, licenseType, metadata, sessionToken, sessionTtlSeconds }` |
| `POST /v1/heartbeat` | `{ sessionToken, deviceId }` | Same shape |
| `POST /v1/usage` | `{ sessionToken, deviceId, meter, units, eventId }` | `{ success, meter, units, eventId, remaining }` |
| `POST /v1/deactivate` | `{ sessionToken, deviceId }` | `{ success }` |

> [!IMPORTANT]
> The key goes out only on activation. Everything else uses the session token and the device hash.

Full details in the [API reference](API-Reference).

---

## 🚨 Errors

Failed HTTP responses throw `LicenseRequestError`:

```typescript
class LicenseRequestError extends Error {
	readonly status: number;
	readonly code?: LicenseErrorCode | string;
}
```

| Group | Codes |
| :-- | :-- |
| General | `INVALID_REQUEST`, `RATE_LIMITED`, `INTERNAL_ERROR` |
| License | `LICENSE_INVALID`, `LICENSE_REVOKED`, `LICENSE_EXPIRED` |
| Access | `IP_NOT_ALLOWED`, `DEVICE_NOT_ALLOWED`, `IP_REGISTRATION_LIMIT`, `DEVICE_REGISTRATION_LIMIT` |
| Session | `SESSION_INVALID_OR_EXPIRED`, `CONCURRENT_SESSION_LIMIT` |
| Meters | `METER_NOT_FOUND`, `METER_ARCHIVED`, `METER_EXHAUSTED`, `USAGE_EVENT_CONFLICT` |

> [!NOTE]
> Network failures, timeouts, bad or oversized responses, and mismatched replies throw a plain `Error` instead.

---

## 🔒 Things to know

| | |
| :--: | :-- |
| 🔑 | Treat the key and the token as credentials. The SDK never hands you the token. |
| 🔐 | Use HTTPS outside loopback. Remote plaintext URLs are refused. |
| ↩️ | Redirects are refused, so credentials cannot be forwarded to another origin. |
| 📏 | Response bodies are capped at 256 KiB and validated before use. |
| 🖥️ | Your `deviceId` is hashed. Without one, the SDK builds a hash from host and network-adapter details — big hardware changes can look like a new device. |
| ⚠️ | Anyone who controls the machine can tamper with client-side licensing. **Authorize high-value work server-side.** |
| 🏷️ | License metadata is readable by the app. No secrets. |
| 🛑 | Await `deactivate()` on a clean shutdown. After a crash the server TTL handles it. |

<details>
<summary><b>Compiled executables</b></summary>

<br/>

Bun standalone binaries are tested each release with `bun build --compile`. The fixture imports the built package and exercises activation, heartbeat refresh, meter spending, deactivation, token reuse, key omission after activation, device hashing, and redirect refusal.

</details>

---

## ➡️ Related

[API reference](API-Reference) · [Runtime flow](Runtime-Flow) · [Licensing model](Licensing-Model) · [Troubleshooting](Troubleshooting)
