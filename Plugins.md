# Route modules and extensions

V3 ships its routes with the server. The old runtime plugin loader and Stripe plugin instructions do not apply.

- **Integrating another service?** Use the [HTTP API](API-Reference) and [events or webhooks](Events-and-Webhooks).
- **Changing Keyzori itself?** Find the route under [`src/plugins/`](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/src/plugins/) and follow the [contributor guide](https://github.com/keyzori/Keyzori/blob/059b55f8e1f05d3f3521dec94381177d1e09bd58/CONTRIBUTING.md).
