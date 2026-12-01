# Device identity research

> **Archived: session-based SDK.** This page describes an older wire protocol, not Keyzori v3. Do not use these examples against v3. See [HTTP API](API-Reference) and [Runtime flow](Runtime-Flow).

[Legacy SDK reference](SDK-Reference) | [Device identity](SDK-Device-Identity) | [Verification notes](SDK-Verification)

<details>
<summary>Show the archived guide</summary>

The previous SDK hashed MAC addresses, CPU count, architecture, or hostname. These values are client-controlled, can change during container replacement, and are not proof of possession of a physical device. Hashing them does not make them authentic.

## Portable installation identity

Generate a random installation identity at runtime and retain it in application data. This applies to ordinary hosts, VPSs, Proxmox CTs/VMs, Pterodactyl, and other hosting platforms. On a durable host or guest disk, the service user's home or a dedicated data directory is sufficient. For replaceable containers, keep the file outside the disposable writable layer. Docker/Podman marker detection only guards against an obvious configuration mistake; it is not a complete hosting-platform detector.

Pterodactyl specifies the [application home and work directory](https://pterodactyl.io/community/config/eggs/creating_a_custom_image.html) as `/home/container`. Configure an explicit identity path in retained server data there. Its [mount documentation](https://pterodactyl.io/guides/mounts.html) notes that mounts are not synchronized between nodes, so a transfer must preserve identity storage deliberately.

Preserve the file when migrating or restoring the same installation. Exclude it from reusable VM/container templates and provisioning images; copying a guest disk or backup can copy the identity too. Separate installations need separate identities. The build machine, host MAC addresses, container IDs, and virtual hardware are not used as identity inputs.

[Docker volumes](https://docs.docker.com/engine/storage/volumes/) persist independently of an individual container. This solves continuity, but a copied volume can duplicate the identity. A machine ID is not a replacement for attestation: [systemd's container interface](https://systemd.io/CONTAINER_INTERFACE/) lets the container manager supply it.

## Proof of possession

A stronger protocol registers a public key and requires fresh signed requests. The server must verify the signature, method, target, token binding, freshness, and replay identifier. Enrollment, replacement, revocation, and concurrent-session policy also need server enforcement.

[RFC 9449](https://www.rfc-editor.org/rfc/rfc9449.html) describes token binding, request proofs, and server nonces. It is an OAuth standard, so adopting its ideas for Keyzori does not by itself make Keyzori an OAuth or DPoP implementation. A software private key remains copyable when the customer controls its storage. Proof of possession alone is not proof of hardware.

## Hardware-backed enforcement

For stronger resistance to copying, use a non-exportable hardware key plus server-verified attestation and fresh challenges. [Microsoft's TPM fundamentals](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/tpm-fundamentals) explains how attestation establishes that a trusted TPM protects a key.

This requires platform-specific integration, a trust policy, enrollment and recovery procedures, and an explicit policy for unsupported machines. Containers need access to a host identity service or a supported attestation facility. A silent software fallback would defeat a hardware requirement. Non-exportability also does not stop an authorized host from acting as a remote signing proxy or a customer from patching local application checks.

[AWS instance identity documents](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/verify-iid.html) provide signed instance claims. Signature verification establishes the origin of those claims; a copied static document is not a fresh proof that the caller is currently executing on that instance.

The SDK now implements a persisted random installation identity with atomic creation and strict file validation. No attestation or anti-cloning guarantee has been added.

</details>
