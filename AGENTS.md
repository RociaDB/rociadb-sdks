# Repository Guidelines

This repository holds no code. It is the index of RociaDB's client SDKs and the
public home of the server's gRPC contract.

- `README.md` — the SDK list with versions, the server contracts, the capability
  tables, the shared behaviour and the deliberate language differences. It is
  the **only** place that compares SDKs: the SDK repositories must not mention
  each other.
- `VERSIONING.md` — the version policy every SDK follows: `MAJOR.MINOR` means
  the same feature set in every SDK, `PATCH` is per SDK and fixes only.
- `proto/vX.Y.Z/rocia.proto` — a byte-for-byte copy of the server's
  `proto/rocia/v1/rocia.proto` at release tag `vX.Y.Z`. The server repository is
  private; this is where SDKs and their CI read the contract from.

## Rules

- **Never modify or delete a published `proto/vX.Y.Z/rocia.proto`.** SDKs check
  their copy against it byte for byte. A new server release gets a new
  directory. CI enforces this.
- Copy the server's file exactly, comments included: do not translate, reformat
  or fix it here.
- Every contract directory gets a row in the README's *Server contracts* table.
- When an SDK releases, adopts a new contract or gains a capability, update its
  row and the capability tables in the same pull request, and check every
  method name against that SDK's code before committing.
- A new feature is defined here as a new row of the README's *API versions*
  table (with the capability tables updated) before any SDK releases it; see
  `VERSIONING.md`. Never record an SDK at an `X.Y` it does not fully implement.
- Write in English.

Use concise, imperative commit subjects (for example, `Publish the rocia-db
1.1.0 contract`).
