# Versioning policy

Every RociaDB SDK — Rust, TypeScript, Python, Go and any added later — follows one
version scheme, `MAJOR.MINOR.PATCH`, with one rule per number. The rule is not
optional and it is the same in every SDK.

| Number | Same in every SDK? | What it means |
| --- | --- | --- |
| `MAJOR` | **Yes, always.** | One API generation. Breaking changes happen here and only here. |
| `MAJOR.MINOR` | **Yes, always.** | One exact set of features. `3.2` in Rust and `3.2` in TypeScript offer exactly the same capabilities, behaviour and server contract. |
| `PATCH` | No — each SDK numbers its own. | Bug fixes **only**. |

## `MAJOR.MINOR`: one feature set, everywhere

- A `MAJOR.MINOR` version is **a feature set defined in this repository**, in
  the *API versions* table of the [README](README.md#api-versions): the RPCs
  covered, the methods, their arguments and options, the error causes, the
  shared behaviour, and the server contract it speaks.
- An SDK may publish `X.Y.0` **only when it implements every feature of `X.Y`,
  and nothing beyond it**. A feature missing in one SDK, or present in only one,
  means that SDK is not `X.Y`.
- A new feature is therefore never released in a single SDK. It is defined here
  first, as a new `X.Y` (or `X+1.0` if it breaks something), and every SDK
  releases that version once it has implemented it. Until then the SDKs that
  have it keep it unreleased.
- Shipping at different dates is fine: TypeScript may publish `3.2.0` a week
  after Rust. Shipping different content under the same `MAJOR.MINOR` is not.
- What may legitimately differ between SDKs at the same `MAJOR.MINOR` is how
  each language spells the same capability — the idioms listed in
  [Where the languages differ](README.md#where-the-languages-differ). A
  capability one language genuinely cannot offer must be listed there, with the
  reason, before the version is released.

## `PATCH`: fixes only

A `PATCH` release (`3.2.6`) is independent in each SDK — Rust may be at `3.2.6`
while TypeScript is at `3.2.1` — but it may contain only:

- fixes that make an SDK do what the `MAJOR.MINOR` feature set already says it
  does;
- security and dependency updates;
- documentation, tests, CI and build changes.

It may **not** contain:

- a new method, option, error cause, setting or any other addition;
- a change in behaviour beyond fixing a defect against the defined feature set;
- anything that breaks or regresses existing code.

If a fix cannot be made without one of those, it is a new `MAJOR.MINOR`.

## Checklist before releasing an SDK

1. Pick the version:
   - only fixes since the last release → bump `PATCH`;
   - anything else → the next `MAJOR.MINOR` defined in this repository (define it
     first if it does not exist yet).
2. For an `X.Y.0`, check the SDK against the `X.Y` row of the API versions table
   and every capability table in the README, method by method. Every feature
   present, nothing extra.
3. For a `PATCH`, check that the change list contains fixes only.
4. Update the SDK's row in [The SDKs](README.md#the-sdks).
