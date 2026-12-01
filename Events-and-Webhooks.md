# Events and webhooks

| If you need to? | Use |
| --- | --- |
| Read changes at your own pace | `GET /events` |
| Read changes over a persistent connection | `/events/stream` |
| Receive signed HTTP deliveries | `/webhooks` |

## Event feed

1. Get a watermark from `GET /events/watermark` before taking a snapshot.
2. Read the resources, then replay from that watermark.
3. Save the cursor **after** processing the entire batch. Deduplicate by event ID.

If a cursor expires, discard the staged snapshot and start again. Keep credentials on the backend. See the [stream protocol and permissions](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#activity-and-websocket-integrations).

## Webhooks

- Create a disabled endpoint, save its one-time signing secret, then enable it.
- Verify the signature against the **raw request body**. Deduplicate before side effects and return 2xx after saving the delivery.
- Use HTTPS. Keep the webhook encryption key with database backups.

### Recover or replay?

| Action | What changes |
| --- | --- |
| Recover | Resumes eligible unfinished work with the same delivery ID and remaining attempts. |
| Replay | Starts a new delivery for completed or failed work. May repeat a side effect. |

[Signatures, retries, limits and key rotation](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/README.md#webhooks)
