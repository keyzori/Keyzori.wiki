# Local verification

> **Archived: session-based SDK.** This page describes an older wire protocol, not Keyzori v3. Do not use these examples against v3. See [HTTP API](API-Reference) and [Runtime flow](Runtime-Flow).

[Legacy SDK reference](SDK-Reference) | [Device identity](SDK-Device-Identity) | [Verification notes](SDK-Verification)

<details>
<summary>Show the archived guide</summary>

Local checks recorded on 13 September 2026, before the changes were committed and pushed. These results do not assert that npm packages have been published.

| Check | Result |
| --- | --- |
| Node runtime suite | 115 tests per format, ESM and CommonJS; all passed on Linux Node 18.18.2, 20, 22, 24, and 26, and Windows Node 24 |
| Installed release archives | Passed Node ESM/CommonJS flows, mixed-loader constructor identity, and TypeScript 5.0.4/7.0.2 consumers using Node16, NodeNext, and Bundler resolution |
| Minimum Node build and package check | Full `bun run check` passed under Linux Node 18.18.2 |
| Runtime coverage | Windows ESM: 97.70% lines, 89.97% branches, 98.67% functions; CommonJS: 98.41%, 93.46%, 98.55%. Both pass the 95% line, 85% branch, and 95% function gates. |
| Live server integration | 10 tests per format; all 20 passed against isolated PostgreSQL/Redis and the real server |
| Persistent Docker identity | Passed replacement-container reuse, concurrent creation, corrupt-file rejection, and copying-limit checks |
| Hosting portability | Default service-home storage and retained data across application-directory replacement passed. Two Docker checks passed, including a non-root Pterodactyl-style `/home/container` volume with a read-only root filesystem and changed hostname. |
| Shared contracts | Request/response schema assertions passed; all 47 core/Stripe endpoint paths and methods accounted for; nested server CI checkout also verified |
| Server suite | 275 tests passed in Linux with coverage; typecheck, lint, migration checks, and release verification passed separately |
| Server distribution | Docker build and Docker/Compose smoke tests passed, including migrations, restart persistence, and graceful shutdown |
| Dependencies/workflows | Both frozen installs and audits passed; no reported vulnerabilities; all workflow files passed actionlint |

The full Windows server test run crashed inside Bun 1.4.2. The Linux full-suite run passed. macOS and the complete GitHub Actions matrix have not run locally; those checks are configured in CI.

The ordinary-host test simulates absent container markers and a service home, while using real filesystem storage and separate Node processes. The Pterodactyl storage test uses Docker directly; no live Pterodactyl panel or Proxmox CT/VM deployment was exercised. Their guidance relies on portable storage requirements rather than platform-specific identity APIs.

The SDK is a Node runtime package. Bun remains development tooling and runs the server integration harness; consumer tests execute compiled JavaScript under Node.

## Before the first remote release

The public repositories are `keyzori/types` and `keyzori/typescript-sdk`. CI pins the shared types commit so verification can run before the first npm publication. Publish `@keyzori/types@0.1.0` before publishing the SDK. Configure `RELEASE_TOKEN` with the needed repository permissions and an npm publishing credential as `NPM_TOKEN` in both repositories.

Release Please gates on successful CI and CodeQL for the same current main commit. Publication checks out the release commit, verifies and packs it, publishes that archive, and compares its integrity with npm. The local SDK override is removed from the release package, which depends on the exact npm types version.

Keep the pinned types commit, SDK dependency version, and server compatibility commit synchronized. Build and register the sibling types package with `bun link` before a frozen SDK install. No GitHub workflow execution, CodeQL result, npm access, or publication is claimed by this local report.

</details>
