# Issue your first licence

Start Keyzori using [Deployment](Deployment). In a private shell, set `BASE` to your server URL (default: `http://127.0.0.1:6284`) and `MASTER` to its master credential.

## 1. Issue the key

```sh
curl -fsS "$BASE/licenses" \
  -H "Authorization: Bearer $MASTER" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: first-licence-001" \
  --data '{}'
```

Save `data.id` and `data.credential` privately. New licences start **disabled**. Use a different idempotency key for each new issuance.

## 2. Enable it

```sh
curl -fsS "$BASE/licenses/enable" \
  -H "Authorization: Bearer $MASTER" \
  -H "Content-Type: application/json" \
  --data '{"ids":["<id>"]}'
```

## 3. Check it

```sh
curl -fsS "$BASE/validate" \
  -H "Content-Type: application/json" \
  --data '{"license":"<credential>","expectedGroupId":null}'
```

Look for `data.valid: true`. Validation needs the licence credential, not the master key.

[Connect your app](Runtime-Flow) ? [Groups and users](Licensing-Model)
