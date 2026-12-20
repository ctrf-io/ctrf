# CTRF Releases

CTRF is currently in pre-1.0 development.

## Versioning

CTRF and CTRF Stream share one release version. The `specVersion` and
`streamVersion` declarations from a given release MUST match. Both use
`MAJOR.MINOR.PATCH` version numbers.

Before `1.0.0`:

- MINOR versions may add capabilities or introduce breaking changes to either contract.
- PATCH versions preserve compatibility for both contracts and contain compatible corrections or
  clarifications.
- Breaking changes are identified in `CHANGELOG.md`, with migration guidance
  when producer or consumer action is required.

Different pre-1.0 MINOR versions may be incompatible. PATCH versions within the
same MINOR version are compatible.

Beginning with `1.0.0`:

- MAJOR versions contain breaking changes.
- MINOR versions contain backward-compatible additions.
- PATCH versions contain backward-compatible corrections and clarifications.

## Releases

Before `1.0.0`, CTRF specification releases are published as annotated Git tags
named `vMAJOR.MINOR.PATCH`.

The tag and its repository contents are the canonical release record. Published
tags are immutable; corrections are published as a new version.

GitHub Releases are not used during the pre-1.0 tags-only period.

Release changes are reviewed through a pull request. Merging the pull request
does not publish the release; publication occurs when the version tag is pushed.

## Release contents

The CTRF and CTRF Stream specifications, JSON Schemas, examples, conformance fixtures,
and changelog are versioned together. A change to either contract creates a new
shared release, even when the other contract has no behavioral changes.

For each release:

- both specification headers identify the shared release version and date;
- inline and standalone examples and valid fixtures declare that release version
  in `specVersion` or `streamVersion`, as applicable;
- the embedded schemas match their standalone JSON Schemas byte-for-byte, and
  embedded Stream examples match their standalone JSON Lines files;
- the changelog describes changes from the preceding release;
- the verification record includes schema formatting and linting, CTRF report example
  validation and reference/normative conformance suites, and Stream event-schema
  tests and per-record example validation.

If the written specification and JSON Schema disagree, the written
specification takes precedence and the inconsistency is corrected in a new
release.

## Current release history

The `v0.0.1` through `v0.0.4` tags were assigned retrospectively to historical
specification snapshots. Files at those commits retain their original version
metadata and may not identify the version shown by the tag.

Version `0.1.0` is the first release in which the specification header, inline
examples, standalone examples, and valid conformance fixtures identify the same
specification version. It introduces no report-shape or validation change from
`v0.0.4`; producers adopting it use `"specVersion": "0.1.0"`.
