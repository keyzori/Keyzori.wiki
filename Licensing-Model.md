# Licensing model

A **customer** is the person or organization that owns a license. A **license** defines when and how their application may run. One customer can have several licenses.

The license ID is used for admin requests. The secret `lic_...` key is used to activate the application. Keyzori stores a hash of that key, not the original value, so it cannot retrieve a lost key. Create or rotate a key to receive its full value once.

## Choose a type

Use one of these objects as the `config` field when creating a license:

| Type | Example configuration | Behavior |
| --- | --- | --- |
| Lifetime | `{"type":"lifetime"}` | No expiry date. Access limits and blocks still apply. |
| Subscription | `{"type":"subscription","expiresAt":"2030-01-01T00:00:00Z"}` | Expires at the specified time. Choose a future date. |
| Metered | `{"type":"metered"}` | Uses named counters with limits, such as an `exports` meter. |
| Trial | `{"type":"trial","durationSeconds":604800}` | Starts a seven-day trial on the first successful activation. |

Trial duration is a whole number from `1` to `31536000` seconds. A failed activation does not start the trial. Subscriptions can be renewed to a future date later than their current expiry, manually or through the Stripe plugin.

## Devices, IPs, and sessions

A **session** is a temporary connection between an application and Keyzori. A **registration** records a device or IP that has successfully activated a license.

| Setting | Default | Allowed values |
| --- | --- | --- |
| `maxDevices` | `1` | `1–10000` registered devices |
| `maxIps` | `1` | `1–10000` registered IP addresses |
| `maxSessions` | `1` | `1–10000` active sessions |

Registrations remain after sessions end. Deactivating a session frees a session slot, but does not remove a device or IP registration. Remove an old registration through the admin API or CLI to free its slot.

A blocked registration still counts toward its limit. Removing it frees the slot but also removes its block; that device or IP can register again if the other rules allow it.

Use a stable device ID, such as an installation identifier saved by your application. A new random ID on every launch will quickly use up the device limit. A client's changing public IP can also use up the IP limit.

## Allowlists

An allowlist is a list of devices or networks permitted to activate. Device and IP allowlists are disabled by default and can be enabled separately.

Replace both lists using an object like this:

```json
{
  "devices": ["example-installation"],
  "networks": ["203.0.113.0/24"]
}
```

Then enable `deviceAllowlistEnabled`, `ipAllowlistEnabled`, or both in the access policy. Each list accepts up to 100 entries. Device IDs are stored and returned as hashes; network entries accept IPs or CIDR ranges.

**An enabled, empty allowlist rejects every activation for that check.** Allowlists do not increase device, IP, or session limits.

## Metered usage

Create meters for a metered license with `licenseId`, `name`, and `limit`. For example, a meter named `exports` with a limit of `1000` allows 1,000 units in total.

Names start with a lowercase letter and contain up to 64 lowercase letters, digits, underscores, or hyphens. Limits are whole numbers from `0` to `9007199254740991`. Usage must be a positive whole number within the same maximum.

The available amount is `limit - used`. A limit of zero permits no new usage. Limits do not reset each month automatically. To add 100 units, increase the total limit by 100. You cannot lower it below the amount already used.

Each usage request needs an `eventId` unique to that operation within the license. Retry with the same ID, meter, and units to receive the original receipt without spending twice. Use a new ID for a new operation. See [Runtime flow](Runtime-Flow).

## Blocks and changes

Manual revocation and plugin restrictions are tracked separately. Restoring a manually revoked license removes only its manual block. Stripe payment recovery removes only Stripe's block. Access remains blocked while any source still blocks it.

Changing the license type replaces its previous type settings. It keeps the key and shared access settings, but does not save old subscription or trial settings for later.

Switching from another type into `metered` resets existing meters' limits and usage counters to zero. Set their limits again before allowing new usage. Old usage receipts remain, so continue using new event IDs for new operations.

License edits, key rotation, renewal, access changes, and revocation/restoration require applications to activate a new session. See [Runtime flow](Runtime-Flow).

## Metadata

Customers and licenses can carry a JSON object named `metadata`, for example `{"product":"Example App"}`. The serialized input may contain at most 8,192 characters. Keyzori redacts sensitive field names and recognized secret formats. Do not use metadata to store credentials.
