# Issue a first licence

Start a disposable v3 instance using [Deployment](Deployment). These requests assume the default local port. Set BASE to `http://127.0.0.1:6284` and set MASTER to the instance's master credential in a private shell. Use a unique idempotency key for each new issuance; reuse the same key and body only when retrying that issuance.

```sh
curl -fsS "$BASE/licenses" \
  -H "Authorization: Bearer $MASTER" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: first-licence-001" \
  --data '{}'
```

Save `data.id` and `data.credential` privately. Substitute the issued values for the placeholders below.

```sh
curl -fsS "$BASE/licenses/enable" \
  -H "Authorization: Bearer $MASTER" \
  -H "Content-Type: application/json" \
  --data '{"ids":["<id>"]}'

curl -fsS "$BASE/validate" \
  -H "Content-Type: application/json" \
  --data '{"license":"<credential>","expectedGroupId":null}'
```

A newly issued licence starts disabled. After enabling, an eligible licence returns `data.valid: true`. A known but ineligible licence can still return HTTP 200; inspect `data.valid` instead of trusting the status alone. Never put the master or a real licence credential into a public script or its logs.

## Add a group or user

To organise the key, create and enable `/groups`, then supply its `groupId` when creating the licence. Enable any linked user too. A credential is disclosed only during creation/rotation and cannot be retrieved later.

Next: [Runtime flow](Runtime-Flow) explains validation, scoped credentials and usage retries.
