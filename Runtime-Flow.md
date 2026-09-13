# Runtime flow

Your application activates a license, keeps its session alive, and releases the session when finished. The application needs its license key, a stable device ID, and the server URL. It must not hold the admin key.

The examples below show HTTP requests. Replace uppercase placeholders with real values and use HTTPS outside local development.

## 1. Activate

```http
POST /sessions
Content-Type: application/json

{"key":"LIC_KEY","deviceId":"example-installation"}
```

Replace `LIC_KEY` with the complete `lic_...` key. Keyzori checks the license, expiry, blocks, allowlists, and device/IP/session limits. On success, it returns:

```json
{
  "token": "SESSION_TOKEN",
  "licenseId": "00000000-0000-4000-8000-000000000002",
  "type": "lifetime",
  "metadata": {},
  "expiresIn": 60
}
```

The real token starts with `ses_`. Save it privately for this session. `expiresIn` is the session lifetime in seconds, not the license's remaining subscription or trial time.

A trial starts on its first successful activation. Failed activation does not keep new device/IP registrations or start the trial.

## 2. Send heartbeats

Send a heartbeat before the session expires. For the default 60-second lifetime, a 30-second interval leaves room for network delays. Use the returned `expiresIn` if your server has a different setting.

```http
POST /sessions/heartbeat
Authorization: Bearer SESSION_TOKEN
X-Device-Id: example-installation
Content-Type: application/json

{}
```

A successful response contains `licenseId`, `type`, and `expiresIn`. The heartbeat resets the session's lifetime. Usage requests do not replace heartbeats.

The session is tied to the device ID and client IP used during activation. Send the same device ID each time. If the client IP changes, activate again; the new IP must pass the license's access rules.

## 3. Report usage, if metered

Create the meter through the admin API or CLI first. Then send:

```http
POST /usage
Authorization: Bearer SESSION_TOKEN
X-Device-Id: example-installation
Content-Type: application/json

{"meter":"exports","units":1,"eventId":"export-123"}
```

Use a unique event ID for each operation and retain it until the result is known. If the response is lost, retry with exactly the same body. Keyzori returns the saved receipt without consuming units again.

If overloaded runtime work returns `503 UNAVAILABLE`, back off before retrying and keep the same event ID and body. Avoid continuously retrying at full speed: the server bounds pending work per license to preserve capacity for other clients.

Reusing an event ID with different units or another meter returns `EVENT_CONFLICT`. Requesting more units than remain returns `METER_EXHAUSTED`. The receipt includes `units`, `used`, and `remaining`; a retried receipt describes the original operation, not the meter's latest total.

## 4. End the session

```http
POST /sessions/deactivate
Authorization: Bearer SESSION_TOKEN
X-Device-Id: example-installation
Content-Type: application/json

{}
```

A successful response is `{"deactivated":true}`. If the application exits without deactivating, the session slot is released when its lifetime runs out. Device and IP registrations remain.

## Handle failures

| Error | What the application should do |
| --- | --- |
| `SESSION_INVALID` | Activate again. The token expired, was terminated, or was lost from Redis. |
| `SESSION_STALE` | Activate again. The license or access settings changed. |
| `SESSION_BINDING` | Check the device ID and network connection, then activate again if they changed. |
| `LICENSE_EXPIRED` or `LICENSE_BLOCKED` | Stop the licensed action and ask the owner to resolve access. |
| `UNAVAILABLE` | Retry after the service recovers. Keep the same event ID for an uncertain usage request. |

Keyzori checks the session and license on each runtime request. License edits, renewal, rotation, access changes, and terminating all sessions make earlier sessions unusable. Losing Redis session data also requires reactivation.

Do not treat a connection error as a successful license check or usage charge. Keyzori rejects operations it cannot safely verify. If a failed activation temporarily holds a session slot during an outage, that reservation expires within the configured session lifetime.

For other errors, see [Troubleshooting](Troubleshooting).
