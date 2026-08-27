# Keyzori documentation

Keyzori is a self-hosted license server for software products. Instance operators manage it through the authenticated admin API or local CLI; licensed product users receive no operator access.

## Guides

| Topic | Guide |
| --- | --- |
| Install or deploy | [Deployment](Deployment) |
| Configure server and Stripe | [Configuration](Configuration) |
| Understand the four types and limits | [Licensing model](Licensing-Model) |
| Integrate an application | [SDK reference](SDK-Reference) |
| Call HTTP directly | [API reference](API-Reference) |
| Administer from the container | [CLI reference](CLI-Reference) |
| Follow activation and session behavior | [Runtime flow](Runtime-Flow) |
| Understand operator and product lifecycle | [Product flow](Product-Flow) |
| Understand components and storage | [Architecture](Architecture) |
| Operate and monitor production | [Operations](Operations) |
| Diagnose common failures | [Troubleshooting](Troubleshooting) |

## Core vocabulary

- A `Customer` is an operator-managed record that owns licenses.
- A `License` contains type policy, limits, access rules, and client-visible `metadata`.
- The full `licenseKey` is a secret shown only after creation or rotation; later views use `keyPrefix`.
- A `deviceId` is the stable, hashed application/device identity used for registration and session binding.
- A named meter records explicit, idempotent usage for a `metered` license.

Start with the repository [quick start](https://github.com/lilsnibbi/Keyzori#quick-start), then use `keyzori admin` or the authenticated `/admin/*` API to create the first customer and license.
