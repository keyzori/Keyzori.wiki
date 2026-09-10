# Create your first license

Start Keyzori using [Deployment](Deployment). These examples use PowerShell from the repository root and the admin CLI. Set `KEYZORI_ADMIN_KEY` in `.env`; set `KEYZORI_URL` too if the server is not at `http://127.0.0.1:3000`.

For Docker, replace `bun run cli --` with `docker compose exec server bun src/main.ts admin`.

## 1. Create a customer

```powershell
bun run cli -- customers create '{"email":"owner@example.com","name":"Example Owner"}'
```

Copy the returned `id`. It identifies the customer; it is not a license key.

## 2. Create a license

Create a file named `license.json`. Replace the example `customerId` with the ID from step 1:

```json
{
  "customerId": "00000000-0000-4000-8000-000000000001",
  "config": { "type": "lifetime" },
  "metadata": { "product": "Example App" }
}
```

Run:

```powershell
bun run cli -- licenses create '@license.json'
```

Save the returned `id` and `key`. The ID is used for administration. The `lic_...` key is used by the licensed application. **The full key is shown only now; if you lose it, rotate it to issue a replacement.**

## 3. Choose access limits

A new license allows one registered device, one registered IP, and one active session. To allow two of each, replace the example ID below with the license ID:

```powershell
$licenseId = "00000000-0000-4000-8000-000000000002"
bun run cli -- access policy $licenseId '{"maxDevices":2,"maxIps":2,"maxSessions":2}'
```

See [Licensing model](Licensing-Model) before enabling allowlists or choosing another license type. A metered license also needs at least one meter before it can record usage.

## 4. Connect your application

Give the license key to the application owner through a private channel. Keep your admin key private.

The application sends its license key and a stable device ID to `POST /sessions`. It then uses the returned session token for heartbeats, usage, and deactivation. Follow [Runtime flow](Runtime-Flow) for the exact requests.

## 5. Check activity

```powershell
bun run cli -- licenses get $licenseId
bun run cli -- sessions list $licenseId
bun run cli -- activity list --licenseId $licenseId
```

Use the [Admin CLI](CLI-Reference) to change access, renew subscriptions, or rotate keys. For billing updates from an existing Stripe subscription, see [Plugins](Plugins).
