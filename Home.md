# Keyzori

Keyzori is a self-hosted license server. You use its API or command-line tool to create licenses, set access limits, and track usage. Your application checks with Keyzori before allowing licensed features.

The current release uses new API routes, settings, and database tables. Use a fresh PostgreSQL database; an older Keyzori database cannot be upgraded with these migrations. The Node.js TypeScript SDK uses this current API.

## Start here

1. [Deploy Keyzori](Deployment) with Docker or Bun.
2. [Create your first license](Product-Flow).
3. [Connect your application](Runtime-Flow).

## Guides

| Guide | Use it to… |
| --- | --- |
| [Configuration](Configuration) | Choose server settings and understand their defaults. |
| [Licensing model](Licensing-Model) | Pick a license type and set limits. |
| [HTTP API](API-Reference) | Make requests directly to Keyzori. |
| [TypeScript SDK](SDK-Reference) | Integrate Node applications using ESM or CommonJS. |
| [SDK device identity](SDK-Device-Identity) | Retain installation identity across hosts, containers, and VMs. |
| [Admin CLI](CLI-Reference) | Manage customers and licenses from a terminal. |
| [Plugins](Plugins) | Connect Stripe or add your own plugin. |
| [Operations](Operations) | Monitor the server, manage keys, and back up data. |
| [Troubleshooting](Troubleshooting) | Resolve common setup and runtime errors. |
| [Architecture](Architecture) | Understand the code before changing it. |

For exact request and response fields, open `/docs` on your running server. For example, a local server uses `http://localhost:3000/docs`.
