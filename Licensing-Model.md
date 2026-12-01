# Licensing model

## What belongs where?

| Record | Purpose |
| --- | --- |
| Licence | The credential your app checks. |
| Group | Organises licences and scopes API-key access. Not a feature flag. |
| User | Optional record to link to one or more licences. |
| API key | Grants a backend permission to administer resources or record usage. |

## What affects eligibility?

- Licences and linked groups or users must be enabled.
- Expiry, expected group and applicable device or IP rules can make a key ineligible.
- **Running out of usage does not invalidate a key.** Check the counters or record usage separately.

## Before deleting

- **Group:** its licences are retained, detached and disabled.
- **User:** its linked licences are deleted.
- **Licence:** treat its credential as a secret. Anyone holding it can read the [validation view](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#validation-and-key-exposure), including metadata and registered hardware/IP information. Keep private notes out of metadata.

[Key state and deletion rules](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#groups-users-and-key-state) ? [First licence](Product-Flow)
