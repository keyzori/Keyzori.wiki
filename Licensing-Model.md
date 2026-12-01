# Licensing model

A licence may stand alone or belong to a group and/or user. The state of each linked record contributes to eligibility. Usage limits and eligibility are separate.

## Groups, users and key state

Both `groupId` and `userId` are optional and may be null. New licences, groups, users, API keys and webhooks start disabled.

- Disabling a group makes its keys ineligible. Re-enabling it restores only keys otherwise enabled, unexpired and eligible.
- Deleting a group retains its keys, clears their group association and disables them. A pre-existing disabled reason is retained; otherwise the reason says the associated group was deleted. Explicit authorised enabling is required afterwards.
- Disabling a user makes linked keys ineligible. Deleting a user deletes linked keys. Audit, event and accepted-usage evidence remains retained.
- To move an enabled licence away from a disabled parent, explicitly disable the licence first. Reassign it, then use the enable operation if it should become eligible again.
- `POST /licenses/disable` accepts `{"ids":["<id>"],"reason":"Access suspended"}`. Validation returns that custom reason for the disabled key. Enabling clears its disabled reason but does not extend expiry or bypass parent state.

Deletes require `confirm:true` and a reason. Bulk requests accept at most 100 explicit IDs. Parent deletion affecting more than 1000 keys returns a conflict without partial deletion. For a large group, disable it first, then call `POST /groups/detach-licenses` with `{groupId,ids,reason}` and an `Idempotency-Key` in batches of at most 100. This operation requires group-deletion and licence-disable authority, atomically disables and detaches each selected key, preserves existing custom reasons and writes audit/event evidence. Delete the group after the remaining cascade fits the bound. For a large user, disable it first and deliberately delete linked licences in authorised, audited batches before deleting the user. Do not detach enabled keys to bypass the parent policy.

## Validation and key exposure

`POST /validate` requires only the licence credential in its JSON body. It does not consume usage, register devices or register IPs. An eligibility decision returns HTTP 200 with `data:{valid,code,reason,evaluatedAt,license}`. An unknown credential produces `LICENSE_INVALID` and `license:null`. A known key returns its full view even when disabled, expired or rejected for the expected group. Infrastructure failures return an error such as 503, never a successful validity decision.

`expectedGroupId` has three meanings:

| Input        | Accepted association                     |
| ------------ | ---------------------------------------- |
| Omitted      | Any group or no group; no purpose check. |
| `null`       | Ungrouped keys only.                     |
| A group UUID | Only that group.                         |

Use the expected group when a credential should serve one purpose. Optional `userId` checks the linked user; optional `hardwareId` identifies a previously registered device. Expiry is exclusive: a key is expired when database time is greater than or equal to `expiresAt`.

**Possession of the key grants access to all validation data.** The view includes IDs, enabled/disabled state and reason, expiry, associated group/user names and metadata, licence metadata, key format, creator/updater IDs and timestamps, all named counters and limits/reset schedules, device/IP caps, allowed IP rules, raw registered hardware IDs and registered IPs. It excludes administrative notes on the licence and nested group/user records, plaintext credentials, credential hashes, master/API secrets and webhook secrets. Metadata remains bearer-visible; notes belong to authorised administrative views.

An exhausted counter does not change `valid`. Your integration decides how to use returned usage data. Keyzori cannot stop an integration from ignoring a decision, sharing a key or storing it insecurely; protect the credential at the integration boundary.

With a null device/IP cap, validation does not require that kind of registration. A zero cap admits no registrations. Storage is bounded to 1,000 registered devices and 1,000 registered IPs per licence even when eligibility is uncapped. Lowering a positive cap preserves existing registrations and prevents new ones until there is capacity. Register through `POST /licenses/hardware/register` with `licenseId` and `hardwareId`, or `POST /licenses/ips/register` with `licenseId` and `ip`. Each route requires the relevant registration permission. A hardware ID is an identifier, not proof of a physical device.
