# Antenota electronic seal specimen

This repository is intended as an official publication location for the public
specimen used to verify Antenota electronic seals. Compare its fingerprint with
other known official Antenota sources; ownership is not established by a
cryptographic signature or by a timestamp alone.

Current specimen: [`d55637b8c1f8979273fceebe3597c8471034b672d4e769981635057e0b7a2363`](keys/d55637b8c1f8979273fceebe3597c8471034b672d4e769981635057e0b7a2363/).

- [`antenota-key.pub`](keys/d55637b8c1f8979273fceebe3597c8471034b672d4e769981635057e0b7a2363/antenota-key.pub) — exactly 32 raw Ed25519 public bytes.
- [`antenota-key.pub.ots`](keys/d55637b8c1f8979273fceebe3597c8471034b672d4e769981635057e0b7a2363/antenota-key.pub.ots) — the existing OpenTimestamps receipt, unchanged.
- [`ANTENOTA-KEY.txt`](keys/d55637b8c1f8979273fceebe3597c8471034b672d4e769981635057e0b7a2363/ANTENOTA-KEY.txt) — the application-generated English manifest.
- [`SHA256SUMS`](keys/d55637b8c1f8979273fceebe3597c8471034b672d4e769981635057e0b7a2363/SHA256SUMS) — checksums of those three files.

The SHA-256 fingerprint of the raw public key is:

```
d55637b8c1f8979273fceebe3597c8471034b672d4e769981635057e0b7a2363
```

The receipt contains a Bitcoin attestation at height **977709**. It provides
evidence of the age of this specific specimen, not proof of ownership or a
precise key creation time. The manifest's calendar submission date is operator
metadata, not a separately proven date. The domain and this repository may
have the same owner: the hosting infrastructure is separate, the owner is not.
Git commit dates are not a replacement for an independent timestamp.

Download the three files and SHA256SUMS into one directory. Locally:

```sh
sha256sum -c SHA256SUMS
ots verify antenota-key.pub.ots
```

The OpenTimestamps command requires the client and an appropriately configured
Bitcoin Core node, as described in the [official client documentation](https://github.com/opentimestamps/opentimestamps-client/blob/master/README.md).
A checksum comparison alone does not validate blockchain inclusion. Do not run
`stamp` or `upgrade` merely to verify or republish this preserved receipt.

Canonical website addresses printed by the manifest describe the service's
intended addresses. Their presence is not proof of current public availability;
check them separately. A publication commit identifies this particular set of
files; keep that commit reference for reproducible comparison.

Only public material belongs here. Private signing keys, encrypted recovery
bundles, service configuration and database contents are excluded. Existing
specimens and receipt files must remain available when a future key is added;
rotation is a separate operation.
