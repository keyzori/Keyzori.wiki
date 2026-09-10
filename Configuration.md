# Configuration

Old environment variable names are obsolete. No legacy aliases are supported.

| Variable | Default / requirement |
| --- | --- |
| KEYZORI_ADMIN_KEY | Required, at least 32 characters; compared securely against X-Admin-Key |
| KEYZORI_DATABASE_URL | Required PostgreSQL URL; fresh database |
| KEYZORI_REDIS_URL | Required redis:// or rediss:// URL |
| KEYZORI_HOST | 0.0.0.0 |
| KEYZORI_PORT | 3000; integer 0–65535 |
| KEYZORI_SESSION_TTL | 60 seconds; range 5–3600 |
| KEYZORI_ACTIVITY_RETENTION_DAYS | 30; range 1–3650 |
| KEYZORI_RATE_LIMIT | 120 requests per IP/scope per 60-second window |
| KEYZORI_TRUSTED_PROXIES | Empty; comma-separated IPs or CIDRs |
| KEYZORI_PLUGINS | Empty; comma-separated installed names, loaded alphabetically |
| KEYZORI_URL | CLI/healthcheck HTTP origin; CLI default http://127.0.0.1:3000 |

Forwarded IPs are accepted only from configured proxy addresses. X-Forwarded-For is walked from right to left while the current hop is trusted. Other IP headers are ignored. Missing connection IPs fail closed.

The CLI requires only HTTP configuration, not database/Redis access. Plugin configuration is owned by its plugin. Stripe requires KEYZORI_STRIPE_SECRET_KEY and KEYZORI_STRIPE_WEBHOOK_SECRET only when enabled.

Use KEYZORI_TEST_DATABASE_URL and KEYZORI_TEST_REDIS_URL solely for isolated local integration tests. They never fall back to production URLs.
