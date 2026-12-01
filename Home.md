# Keyzori

Keyzori is a self-hosted licence-key API for developers. Issue credentials, check whether they are valid, and track exact usage. Your application decides what a valid key unlocks. Groups organise keys; they are not feature entitlements.

**These docs cover v3.0.0-beta.2.** V3 is beta and its routes and database format are incompatible with earlier releases. If releases does not list this beta, follow the source build in [Deployment](Deployment). Use a fresh PostgreSQL database for a new v3 installation. See [releases](https://github.com/keyzori/Keyzori/releases) for published versions and the [matching source guide](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/src/README.md) for the contract behind this wiki.

## Start here

1. [Deploy the server](Deployment).
2. [Issue and validate a first licence](Product-Flow).
3. [Use a scoped API key and record usage](Runtime-Flow).

Keep administrative credentials on a trusted backend, never in a shipped client. Existing references to the old session-based SDK are [archived](SDK-Reference).
