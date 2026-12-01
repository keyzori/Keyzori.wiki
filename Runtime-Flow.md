# Runtime flow

## 1. Validate access

Send the key to `POST /validate`. Use `data.valid`, not the HTTP status, to decide whether the key is eligible.

| `expectedGroupId` | Accepts |
| --- | --- |
| Omitted | A key from any group or no group. |
| `null` | Only ungrouped keys. |
| Group ID | Only keys in that group. |

Validation does **not** spend usage or register devices.

## 2. Record usage

Call `POST /licenses/consume` from your backend with an enabled API key granted `usage:consume` and access to the licence's group. Keep that API key out of shipped clients.

```json
{ "licenseId": "<id>", "usage": { "requests": "1" } }
```

- Counts are exact **decimal strings**, not JSON numbers.
- Send an `Idempotency-Key` for the operation. Retry with the **same key and body**, not a fresh key.
- Multiple counters in one request either commit together or fail together.

[Usage receipts and retries](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#usage-counters-and-retries) ? [Reset schedules and timezones](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#reset-boundaries) ? [Validation fields](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#validation-and-key-exposure)
