# CTRF Specification

## Common Test Report Format

**Version:** 0.4.0

(This version corresponds directly to the CTRF `specVersion` field.)

**Date:** 2026-12-19

**Status:** Working Draft

**Author:** Matthew Poulton-White (@ma11hewthomas)

**License:** MIT

> ⚠️ **Pre-1.0 Notice**  
> CTRF is currently in pre-1.0 development.  
> While the overall structure is stabilizing, field semantics and constraints
> may still change based on feedback. Consumers SHOULD treat versions below 1.0.0
> as evolving.

---

## Abstract

**Common Test Report Format (CTRF)** is a standardized JSON-based interchange format for representing test execution results across tools, languages, and platforms. CTRF enables consistent reporting, aggregation, and analysis of test outcomes. This specification describes the required document structure, field semantics, conformance requirements, and versioning rules. A normative JSON Schema is provided in Appendix A.

---

## Status of This Document

This document is a Working Draft and reflects pre-1.0 versions of CTRF.
Implementers should expect potential changes between releases until CTRF 1.0.0
is published.

---

## Normative References

**[RFC2119]** Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997.  
<https://www.rfc-editor.org/rfc/rfc2119>

**[RFC9562]** Davis, K., Peabody, B., Leach, P., “Universally Unique IDentifiers (UUIDs)”, RFC 9562, May 2024.  
<https://www.rfc-editor.org/rfc/rfc9562>

**[RFC3986]** Berners-Lee, T., Fielding, R., Masinter, L., “Uniform Resource Identifier (URI): Generic Syntax”, RFC 3986, January 2005.  
<https://www.rfc-editor.org/rfc/rfc3986>

**[SemVer]** Preston-Werner, T., “Semantic Versioning 2.0.0”, June 2013.  
<https://semver.org>

---

## Informative References

**[RFC8259]** Bray, T., Ed., "The JavaScript Object Notation (JSON) Data Interchange Format", STD 90, RFC 8259, December 2017.  
<https://www.rfc-editor.org/rfc/rfc8259>

**[ISO8601]** ISO 8601:2019, "Date and time - Representations for information interchange".  
<https://www.iso.org/standard/70907.html>

## Table of Contents

---

## 1. Introduction (Informative)

Software engineering teams rely on a wide variety of testing tools to assess the quality and correctness of their systems. These tools produce results that describe how tests were executed, what outcomes were observed, and any diagnostic information that may help teams understand failures. Tests may run in different environments, on different devices, in different stages of a pipeline, and with different execution frameworks. Each tool typically emits its own proprietary report format, often incompatible with others.

To form a complete picture of test health, teams must aggregate and analyze results from many sources: unit tests, integration tests, end-to-end tests, component tests, API tests, and other forms of testing. This aggregation becomes increasingly difficult when each tool reports results in a different structure, with different field names, inconsistent metadata, and limited machine-readability.

**CTRF** defines a standardized JSON-based format for representing test execution results across tools, languages, and platforms.

The goals of CTRF are to:

1. Define a common data model for test results across diverse frameworks and execution environments
2. Serve as both a native output format and an interchange format for tool-specific conversions
3. Enable consistent interpretation of results regardless of source tool or platform
4. Support aggregation, analysis, and visualization across CI systems and quality platforms
5. Capture execution metadata, environment details, and diagnostics
6. Enable cross-run analysis including historical trends, flakiness detection, and baseline comparisons
7. Represent results for automated, manual, distributed, and hybrid test workflows

This document defines:

- the normative CTRF data model  
- required and optional fields  
- expected semantics and constraints  
- producer and consumer conformance rules  

The JSON Schema in Appendix A is normative.

---

## 2. Design Principles (Informative)

CTRF is designed to be a stable, interoperable, and machine-friendly representation of test results. The following principles guided the design of the specification and explain key structural decisions.

These principles are informative and do not impose additional conformance requirements beyond those defined elsewhere in this document.

---

### 2.1. Single Logical Run Representation

A CTRF document represents the results of a single **logical** test execution run.

A logical run MAY consist of multiple physical executions (for example, sharded runs, parallel workers, or distributed environments) that together form one coordinated execution context. Results from such executions MAY be merged into a single CTRF document.

While the core `results` object describes a single run, the optional `insights` and `baseline` fields MAY include aggregated metrics computed across multiple historical runs. This enables cross-run analysis and trend detection while maintaining the single-run foundation.

This model enables CTRF to support modern CI/CD workflows while preserving a clear and consistent unit of reporting.

---

### 2.2. Machine-First, Human-Readable

CTRF is designed primarily for machine processing, aggregation, and analysis.

The format emphasizes:

- strict structure
- predictable field semantics
- deterministic data representation

At the same time, CTRF remains human-readable JSON to support debugging, inspection, and tooling integration.

---

### 2.3. Flat Test Result Representation

CTRF represents test case results as a flat collection rather than a nested suite hierarchy.

Logical grouping and hierarchy are expressed through explicit metadata fields such as `suite`, `filePath`, `tags`, and `parameters`, rather than through document structure.

This approach:

- simplifies merging of sharded or parallel executions
- avoids assumptions imposed by specific test frameworks
- enables stable test case identification across runs
- supports efficient aggregation and filtering

Consumers MAY reconstruct hierarchical views for presentation purposes, but such hierarchy is not encoded structurally in the CTRF document.

---

### 2.4. Identity Model

CTRF provides a layered identity model that supports stable identifiers for test cases, correlation of documents belonging to the same logical run, deduplication, aggregation, and document provenance.

Identity fields are OPTIONAL. When provided, they enable:

- cross-run analysis and trend detection
- flakiness detection
- shard and parallel-execution merging
- historical baseline comparisons
- artifact correlation

Producers are encouraged to assign identity fields when the corresponding correlation is meaningful for their workflow. The normative requirements for identity fields are defined in Section 4.9.

---

### 2.5. Strict Core, Explicit Extensibility

CTRF enforces a strict core schema to ensure interoperability across tools and platforms.

Fields not defined by the specification are prohibited except within explicitly designated `extra` objects. This ensures:

- predictable parsing behavior
- forward compatibility
- consistent interpretation of data

The `extra` object provides a controlled extension mechanism that allows producers and consumers to include tool-specific or domain-specific metadata without fragmenting the core format. This includes user-provided information that producers capture and embed within `extra` objects.

---

### 2.6. Tool and Framework Agnosticism

CTRF is intentionally agnostic to:

- programming languages
- test frameworks
- execution environments
- CI/CD systems

The specification avoids framework-specific concepts and terminology wherever possible, focusing instead on universally applicable test execution concepts.

This enables CTRF to function as a true interchange format rather than a framework-specific report.

---

### 2.7. Explicit Semantics Over Implicit Behavior

CTRF favors explicit fields and documented semantics over inferred or implicit behavior.

For example:

- retry histories for test cases are represented explicitly as attempt history entries
- derived metrics are represented as insights rather than inferred
- hierarchy is expressed as metadata rather than structure

This reduces ambiguity and ensures consistent interpretation across consumers.

---

### 2.8. Forward Compatibility and Evolution

CTRF follows Semantic Versioning and is designed to evolve without breaking existing consumers.

Before CTRF `1.0.0`, MINOR versions may introduce additions or breaking contract
changes, while PATCH versions preserve compatibility.

Beginning with CTRF `1.0.0`:

- MAJOR versions contain breaking changes.
- MINOR versions contain backward-compatible additions.
- PATCH versions contain backward-compatible corrections and clarifications.

Backward-compatible additions may be introduced through:

- optional fields
- new insight metrics
- use of `extra` objects

---

### 2.9. Interoperability Over Optimization

CTRF prioritizes clarity, consistency, and interoperability over compactness or minimal payload size.

While documents may be large (for example, when including diagnostics or screenshots), this trade-off enables richer analysis and more powerful tooling across diverse environments.

---

### 2.10. Consumer Flexibility

CTRF defines how data is represented, not how it must be consumed or displayed.

Consumers are free to:

- compute additional metrics
- visualize data hierarchically
- merge documents
- discard unused fields

As long as the document structure and semantics are respected, CTRF does not constrain consumer behavior.

---

### 2.11. Immutable Report Artifacts

CTRF treats an emitted report as an immutable artifact.

A CTRF document represents a snapshot of test results at the time it is produced. Implementations are free to build or transform documents internally before emission, but once a CTRF document has been written, published, or otherwise made available as an artifact, it is treated as a fixed record.

Immutability supports:

- auditability of test results
- reproducibility of analysis
- stable caching and artifact storage
- compatibility with hashing, signing, and deduplication
- clear separation between raw results and derived results

When a tool or system performs additional processing after initial report generation — such as merging shard reports, adding metadata, or computing insights — the design intent is that this produces a new CTRF document and, when `reportId` is used, assigns a different `reportId` value, rather than modifying the original.

This distinction between the act of constructing a report and the resulting artifact as an immutable record is central to how CTRF is designed to be used in pipelines, artifact stores, and analysis systems.

---

## 3. Terminology

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**,  
**SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are to be  
interpreted as described in [RFC2119].

**Report**:  
The complete CTRF document. A report always contains the results of a single test execution run, and MAY additionally include derived insights computed across multiple runs.

**Run**:  
A single **logical** execution of a test suite or collection of test cases.  
A run MAY consist of multiple physical executions (for example, shards or parallel workers) that are part of the same coordinated execution context.

**Producer**:  
A tool, system, or process that generates CTRF reports by capturing and structuring test execution data.

**Consumer**:  
A tool, system, or process that reads and interprets CTRF reports for purposes such as analysis, visualization, alerting, or trend detection.

**Extension**:

A namespaced key and its associated value within an `extra` object. An extension adds metadata or optional behavior without changing the CTRF document structure.

**Extension Definition**:

Published documentation and any accompanying machine-readable schemas that define an extension's owner, key, allowed locations, value semantics, and compatibility policy.

**Test Case**:  
An individual executable test. For parameterized tests, each distinct combination of test logic and case-defining parameters constitutes a separate test case.
For example, `login(username="alice")` and `login(username="bob")` are distinct test cases that use the same test logic.
The Test object records an execution of a test case; its retries are attempts of that same case.

**Status**:  
The final outcome of a test case. The `status` field MUST be one of: `passed`, `failed`, `skipped`, `pending`, or `other`.

**Attempt**:  
A single execution of a test case. The first execution is attempt number 1. Subsequent executions of the same test case, performed because the test case was retried, are also attempts with incrementing attempt numbers.

**Initial Attempt**:  
The first execution of a test case. The initial attempt has attempt number 1 and is not a retry.

**Retry** / **Retry Attempt**:  
Any attempt with an attempt number greater than 1. Retries occur when a test case is re-executed after a failure or based on a retry policy.

**Previous Attempt**:  
Any attempt completed before the final attempt. A previous attempt may be the initial attempt or an earlier retry.

**Final Attempt**:  
The last execution of a test case. Its outcome and execution data are represented by the test object. When a test case is not retried, the initial attempt is also the final attempt.

**Retry History**:  
The ordered previous attempts recorded in `retryAttempts`. Despite the field name, this history includes the initial attempt when a retry occurred and excludes the final attempt represented by the test object.

**Flaky Test Case**:  
A test case is considered flaky only if its final status is `passed` and it experienced one or more failed attempts before passing.

**Environment**:  
The system, platform, or context in which test cases were executed, including build, commit, branch, OS, and other metadata.

**Build**:  
The CI/CD pipeline execution or build context in which the test cases were run. Build metadata appears in the `environment` object.

**Baseline**:  
A previously generated CTRF report used as a reference for comparison with the current report when evaluating trends or regressions.

**Insights**:  
Derived or aggregated metrics calculated across one or more test runs. Insights MAY be applied at the run-level or at the individual test case level.

**Metric**:  
A quantitative value describing some property of a set of test cases or runs (for example, pass rate or average duration). Metrics are often represented as `metricDelta` objects within insights.

**Metric Delta**:  
A structure describing a metric’s `current` value, the corresponding value from a `baseline` run, and the computed `change` between them.

**Attachment**:  
An external file or resource referenced by a test case or attempt history entry, such as a screenshot, log file, or other artifact.

**Derived Report**:
A CTRF document produced by transforming or combining content from one or more existing CTRF documents, including content used to compute derived values.

---

## 4. Overall Document Structure

A valid CTRF document MUST conform to the following structural requirements:

### 4.1. JSON Encoding

- The document MUST be a single JSON object.  
- The document MUST be encoded in UTF-8 without a byte order mark (BOM).  
- The document MUST be syntactically valid JSON as defined in [RFC8259].

### 4.2. Required Top-Level Fields

A CTRF document MUST include:

- `reportFormat` - MUST be the string `"CTRF"`.  
- `specVersion` - MUST follow Semantic Versioning 2.0.0.  
- `results` - MUST contain the results of a single test execution run.

### 4.3. Schema Conformance

The document MUST validate against the normative JSON Schema provided in Appendix A.  
Consumers MUST reject documents that do not conform to the schema, except where explicitly permitted.

### 4.4. Unknown or Unexpected Properties

Properties not defined in this specification MUST NOT appear outside an `extra` object.  
Consumers MUST reject any document containing unknown properties outside of `extra`.

### 4.5. Top-Level Object Semantics

- A CTRF document describes exactly **one** test execution run.  
- Derived or aggregated data MAY appear in `insights` and `baseline`.  
- Consumers MUST NOT infer the presence of multiple raw runs unless explicitly represented in insights.

### 4.6. Extension Mechanism

Objects named `extra` are the only supported extensibility points in CTRF.

Producers MAY include tool-specific or domain-specific metadata within an `extra` object.  
Consumers MUST ignore unrecognized fields within any `extra` object and MUST NOT reject documents solely due to their presence.

The `extra` object defines a mapping of extension keys to values.

#### 4.6.1. Extension Keys

Each property within an `extra` object represents a distinct extension.

Extension keys:

- MUST be strings
- SHOULD be namespaced to avoid collisions
- SHOULD use a stable, recognizable prefix identifying the extension owner (e.g. `myorg.myproject`)
- SHOULD include a delimiter (e.g. `.` or `/`) separating the namespace from the identifier

The `ctrf.` and `ctrf/` namespace prefixes are reserved for CTRF-defined extensions.  
Producers other than CTRF MUST NOT use extension keys beginning with `ctrf.` or `ctrf/`.

Extension keys are opaque identifiers.  
Consumers MUST NOT interpret extension keys as hierarchical paths.

A producer SHOULD use the same namespace prefix consistently across all `extra` objects within a single document.  
If a producer contributes extensions at multiple levels (for example, at the top level, within `results`, `summary`, or individual test objects), the same namespace prefix SHOULD be used for all of that producer's extension keys throughout the document.

#### 4.6.2. Extension Values

Each extension key maps to a value.

- The value MAY be any valid JSON type.
- Extensions containing multiple related fields SHOULD use an object value.
- Extensions with a single value MAY use a scalar.

Producers SHOULD group related extension data under a single extension key.

#### 4.6.3. Extension Semantics

The structure and semantics of each extension value are defined by the extension producer.

- The CTRF document schema does not validate extension value structure.
- Consumers MUST treat values for unrecognized extension keys as opaque.
- Consumers MUST NOT assume the presence or meaning of any extension unless explicitly supported.

Extensions MUST NOT redefine, weaken, or contradict the structure or semantics of fields defined in this specification.

#### 4.6.4. Extension Ownership

CTRF recognizes three extension ownership categories:

- **Official CTRF extension:** Published by the CTRF project using a reserved `ctrf.` or `ctrf/` key.
- **Third-party extension:** Published by a tool, vendor or community project using a namespace controlled or clearly identified by that publisher.
- **Private extension:** Used by an organization or user with a namespace they control or that is unambiguously local to them.

Only extensions published by the CTRF project are official CTRF extensions.

An extension does not become part of this specification solely because it is widely used or uses an `extra` object.

Official extension status does not make an extension required for CTRF conformance.

Third-party and private extensions are valid when they follow the extension rules in this section.

#### 4.6.5. Extension Definitions

A published extension definition SHOULD identify:

- the complete extension key and its owner
- the CTRF object locations where the extension is allowed
- the structure and semantics of the value at each allowed location
- its versioning and compatibility policy
- a machine-readable schema when structural validation is intended

Every official CTRF extension publication MUST include:

- a normative Markdown specification published by the CTRF project
- one or more JSON Schemas covering every distinct value structure
- an explicit mapping from each allowed CTRF location to its applicable schema
- at least one valid example for each allowed location
- conformance cases covering valid and invalid extension values

The normative specification MUST identify the extension's complete key, ownership, allowed locations, value semantics, and versioning and compatibility policy.

Each JSON Schema MUST validate the extension value rather than a complete CTRF document.

It MUST declare its JSON Schema dialect.

The same extension key MAY be used at multiple `extra` locations.

Its definition MAY assign a different value structure or schema to each location when the semantics differ.

A consumer that supports an extension MUST apply the definition for the exact location and extension version in which the extension appears.

It MUST NOT assume that a value valid at one location is valid at another location unless the extension definition says so.

This specification does not define a universal property for a third-party or private extension schema URL or version.

Third-party and private extensions MAY define such metadata within their own values. Consumers MUST use the extension definition, rather than the extension key alone, to interpret that metadata.

#### 4.6.6. Official Extension Versioning

Each official CTRF extension is versioned independently from the CTRF specification and every other extension.

Official extensions MUST follow Semantic Versioning 2.0.0:

- MAJOR versions contain incompatible extension changes.
- MINOR versions contain backward-compatible extension additions.
- PATCH versions contain backward-compatible corrections or clarifications.

An official extension release versions its normative specification, JSON Schemas, examples, and conformance cases as one unit.

Publishing an extension release does not require a CTRF specification version change.

Every official extension value MUST be a JSON object containing an `extensionVersion` property.

`extensionVersion` MUST be a non-empty string containing the complete Semantic Version of the official extension definition to which the value conforms.

Each versioned official extension schema MUST require `extensionVersion` and constrain it to the exact version represented by that schema.

When the same official extension key appears at multiple locations in one CTRF document, every instance MUST use the same `extensionVersion`.

Consumers SHOULD support all PATCH-level changes within a supported official extension MAJOR.MINOR version.

Consumers MUST NOT assume compatibility across official extension MAJOR versions.

Support for an official extension MUST be described using both its extension key and supported version or version range.

Support for the CTRF specification does not imply support for any extension.

#### 4.6.7. Layered Validation and Conformance

CTRF conformance and extension conformance are separate validation layers:

1. The complete document is validated against the CTRF document schema and the normative requirements of this specification.
2. A consumer MAY identify extensions it recognizes and validate each value against the definition for its location and version.

An extension validation failure does not, by itself, make a document non-conformant to CTRF because the CTRF document schema intentionally permits arbitrary values inside `extra`.

It means the extension instance does not conform to the recognized extension definition.

A consumer MAY fail an operation that explicitly requires a supported extension to be valid.

When reporting such a failure, the consumer SHOULD distinguish extension conformance from CTRF conformance.

A consumer MUST continue to ignore unrecognized extensions and MUST NOT require extension validation for CTRF conformance.

A claim of extension conformance SHOULD identify the extension key and the version or published definition being implemented.

This specification does not define a universal syntax for expressing that claim inside a report.

#### 4.6.8. Extension Lifecycle (Informative)

An extension can evolve independently of the CTRF specification. A typical path is:

1. private or experimental use
2. a published third-party definition
3. adoption by multiple producers and consumers
4. publication as an official CTRF extension
5. possible inclusion in the CTRF specification through the normal specification process

Promotion is not automatic. Specialized or fast-moving capabilities may remain official extensions permanently so the CTRF specification stays focused on broadly interoperable test-reporting concepts.

### 4.7. Versioning and Forward Compatibility

- The `specVersion` field identifies the CTRF specification version to which the document conforms.  
- Consumers SHOULD support all PATCH-level changes within a given MAJOR.MINOR version.  
- Consumers MUST NOT assume compatibility across MAJOR versions.

These rules ensure that CTRF documents are consistent, strict, and interoperable across tools, languages, and platforms.

### 4.8. Time Units

Unless otherwise specified in this document, all timestamps and duration values in a CTRF document MUST be expressed as integers representing milliseconds.

This applies to all fields representing points in time or elapsed durations,
including (but not limited to) `start`, `stop`, and `duration` fields at all levels.

### 4.9. Identity Model

CTRF defines a layered identity model that enables correlation of test data across documents, runs, test cases, and individual executions.

Each layer addresses a distinct identification concern:

1. **Document**: `reportId` identifies the emitted CTRF document as a serialized artifact. When `reportId` is used, each CTRF document SHOULD have exactly one `reportId`.
2. **Run**: `runId` identifies the logical test run. Multiple CTRF documents MAY share the same `runId` when they represent shards or partitions of a single coordinated execution.
3. **Test case**: `testId` identifies the test case within the producer's chosen scope. It SHOULD be deterministic and stable across runs within that scope, enabling cross-run analysis, trending, and flake detection.
4. **Execution**: `executionId` identifies the complete execution lifecycle of a test case within a run. An execution MAY include previous attempts represented in `retryAttempts` followed by the final attempt represented by the test object.
5. **Attempt**: `attemptId` identifies an individual attempt within an execution, either the final attempt on the test object or an earlier attempt in `retryAttempts`.
6. **Attachment**: `attachmentId` identifies a specific attachment reference instance.
7. **Shard**: `shardId` labels the partition or shard that produced this document within a logical run.

All identity fields are OPTIONAL. Producers SHOULD assign them when the corresponding correlation is meaningful for their workflow.

The identity model provides the identifiers used by the optional document provenance model in Section 20. Identity alone does not establish derivation, transformation history, or trust.

#### 4.9.1. Uniqueness

Each identity field has an intended uniqueness scope:

| Field | Uniqueness Scope |
|---|---|
| `reportId` | Unique per document |
| `runId` | Unique per logical run |
| `testId` | Stable within the producer's chosen scope for the test case |
| `executionId` | Unique for one execution of a test case within a run |
| `attemptId` | Unique for one recorded attempt within an execution |
| `attachmentId` | Unique within the containing parent object |
| `shardId` | Unique within a logical run |

Producers SHOULD NOT knowingly reuse identity values outside their intended scope.
Producers SHOULD NOT emit duplicate identity values within a single CTRF document when those duplicates would make correlation ambiguous.

#### 4.9.2. Stability

Identity fields differ in whether their values persist across runs or are unique to a single emission:

| Field | Stability |
|---|---|
| `reportId` | Stable across retransmissions of the same report; changes for materially changed report content |
| `runId` | Stable across all documents belonging to the same logical run |
| `testId` | Stable across runs for the same test case within the producer's chosen scope |
| `executionId` | Unique per execution; not stable across runs |
| `attemptId` | Unique per recorded attempt; not stable across runs |
| `attachmentId` | Unique per attachment reference instance |
| `shardId` | Stable across retransmissions of the same shard |

Producers that generate `testId` values SHOULD ensure stability by deriving identifiers from deterministic inputs such as the test name, suite path, and file path (see Appendix B).

---

## 5. Top-Level Fields

The root object defines all top-level properties of a CTRF document.  
Each field in this section includes a short description of its purpose along with its normative requirements.

Unknown fields MUST NOT appear outside an `extra` object.

---

### 5.1. `reportFormat`

**Description:**  
Identifies the format of the document.

**Requirements:**  
`reportFormat` MUST be present and MUST be exactly:

```text
"CTRF"
```

Consumers MUST reject documents with any other value.

---

### 5.2. `specVersion`

**Description:**  
Specifies the CTRF specification version that the document conforms to.

**Requirements:**  
`specVersion` MUST follow Semantic Versioning 2.0.0:

```text
MAJOR.MINOR.PATCH
```

Consumers MUST NOT assume compatibility across different MAJOR versions.

---

### 5.3. `reportId`

**Description:**  
A unique identifier for this CTRF document instance.

`reportId` identifies the report artifact or content — the emitted file or payload — rather than the logical test run or any entity within it. See Section 4.9 for the full identity model.

**Requirements:**  
`reportId` is OPTIONAL.  
If present, it MUST be a valid UUID as defined in [RFC9562].  
When `reportId` is used, each emitted document SHOULD receive a distinct `reportId`.

Retransmitting the same report means sending or uploading the same already-emitted CTRF document again without changing its content. A retransmission of the same report SHOULD preserve the same `reportId` when `reportId` is used.

If a materially changed, regenerated, merged, filtered, or transformed CTRF document is produced, it SHOULD use a different `reportId` value than the source document when `reportId` is used.

---

### 5.4. `runId`

**Description:**  
Identifies the logical test run to which this document belongs.

A logical run MAY span multiple CTRF documents (for example, when test cases are distributed across shards or parallel workers). All documents belonging to the same coordinated execution SHOULD share the same `runId`.

Multiple CTRF documents MAY share the same `runId` when they describe results from the same logical run.

**Requirements:**  
`runId` is OPTIONAL.  
If present, it MUST be a non-empty string.  
Producers SHOULD ensure that `runId` is unique across distinct logical runs.  
Consumers MAY use `runId` to merge or correlate documents from the same logical run.

A multi-project test invocation is one logical run when its modules are coordinated by that invocation. Its module processes and their retry processes contribute to the same run and SHOULD share a `runId`. Supplying a shared value from the coordinator enables correlation; omitting the optional field is valid when that context is unavailable.

Raw retry-process reports and a report merging those attempts SHOULD share the same `runId`. They are distinct immutable report artifacts, with distinct `reportId` values when report identity is supplied. A shared `runId` does not by itself identify which artifacts a consumer should select for analysis. See Appendix D.8.

---

### 5.5. `timestamp`

**Description:**  
The time at which the report was generated.

**Requirements:**  
`timestamp` is OPTIONAL.  
If present, it MUST be a valid RFC 3339 / ISO 8601 date-time string.

---

### 5.6. `generatedBy`

**Description:**  
Identifies the tool, framework, or system that produced the CTRF document.

**Requirements:**  
`generatedBy` is OPTIONAL.  
No specific format or structure is required.

---

### 5.7. `results`

**Description:**  
Contains the results of a single test execution run.

**Requirements:**  
`results` MUST be present.  
It MUST follow the structure defined in Section 6 (Results Object).

---

### 5.8. `insights`

**Description:**  
Contains aggregated or derived metrics computed across multiple test runs.

**Requirements:**  
`insights` is OPTIONAL.  
If present, it MUST follow the structure described in Section 16 (Run-Level Insights Object).

---

### 5.9. `baseline`

**Description:**  
Identifies a previous report used as a comparison reference when computing insights.

**Requirements:**  
`baseline` is OPTIONAL.  
If present, it MUST follow the structure described in Section 19 (Baseline Object).

---

### 5.10. `provenance`

**Description:**
Identifies the direct CTRF source documents from which this document was derived.

**Requirements:**
`provenance` is OPTIONAL.
If present, it MUST follow the structure described in Section 20 (Provenance Object).

---

### 5.11. `extra`

**Description:**  
An extensibility object containing arbitrary metadata.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point at the top level of a CTRF document.

---

## 6. Results Object

The `results` object is the core component of a CTRF document.

A `results` object represents the outcomes of a single logical run, which MAY include merged results from multiple shards or workers.

The `results` object MUST be present and MUST follow the structure defined in this section.

Unknown fields MUST NOT appear in the `results` object except within an `extra` object.

Each field within the `results` object is described in the subsections below.

---

### 6.1. `tool`

**Description:**  
Identifies the tool, framework, or system that produced the test results.

**Requirements:**  
`tool` MUST be present.  
It MUST follow the structure defined in Section 7 (Tool Object).

---

### 6.2. `summary`

**Description:**  
Provides aggregated statistics and timing data describing the test run.

**Requirements:**  
`summary` MUST be present.  
It MUST follow the structure defined in Section 8 (Summary Object).

---

### 6.3. `tests`

**Description:**  
Contains the results of test cases executed during the test run.

**Requirements:**  
`tests` MUST be present.  
It MUST be an array.  
Each element MUST follow the structure defined in Section 9 (Test Object).

---

### 6.4. `environment`

**Description:**  
Describes the execution environment, system configuration, and build context for the test run.

**Requirements:**  
`environment` is OPTIONAL.  
If present, it MUST follow the structure defined in Section 10 (Environment Object).

---

### 6.5. `errors`

**Description:**

Errors associated with the test run rather than an individual test result.

**Requirements:**

`errors` is OPTIONAL. If present, it MUST be a non-empty array of Global Error Objects (Section 13).
Global errors MUST NOT be counted as test results.
Consumers MUST account for reported global errors when interpreting the run; passing test results alone do not establish an error-free run.
Omission means no global errors were reported; it does not establish run completeness.

When merging reports, producers SHOULD concatenate `errors` from all input reports without deduplicating entries.

---

### 6.6. `extra`

**Description:**  
An extensibility object containing arbitrary metadata.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point directly under the `results` object.

---

## 7. Tool Object

The `tool` object identifies the tool, framework, or system that produced the test results.
It provides metadata describing the producer responsible for generating the CTRF document.

The `tool` object MUST be present within the `results` object.

Unknown fields MUST NOT appear in the `tool` object except within an `extra` object.

Each field within the `tool` object is described in the subsections below.

### 7.1. `name`

**Description:**  
The name of the testing tool, framework, or system that produced the results.

**Requirements:**  
`name` MUST be present.  
It MUST be a non-empty string.  
It MUST identify the primary tool responsible for generating the CTRF data.

### 7.2. `version`

**Description:**  
The version of the testing tool or framework.

**Requirements:**  
`version` is OPTIONAL.  
If present, it SHOULD follow semantic versioning or a tool-defined versioning scheme.  
No specific format is required.

### 7.3. `extra`

**Description:**  
An extensibility object containing arbitrary metadata.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point directly under the `tool` object.

---

## 8. Summary Object

The `summary` object provides a high-level overview of the test run, including counts of test case outcomes and timing information. It offers an at-a-glance representation of the overall state of the run.

The `summary` object MUST be present within the `results` object.

Unknown fields MUST NOT appear in the `summary` object except within an `extra` object.

Each field within the `summary` object is described in the subsections below.

### 8.1. `tests`

**Description:**  
The total number of test cases executed in the run.

**Requirements:**  
`tests` MUST be present.  
It MUST be a non-negative integer.  
It SHOULD equal the length of the `tests` array in the `results` object.

### 8.2. `passed`

**Description:**  
The count of test cases that completed with a status of `passed`.

**Requirements:**  
`passed` MUST be present.  
It MUST be a non-negative integer.  

### 8.3. `failed`

**Description:**  
The count of test cases that completed with a status of `failed`.

**Requirements:**  
`failed` MUST be present.  
It MUST be a non-negative integer.  

### 8.4. `pending`

**Description:**  
The count of test cases whose status is `pending`.

**Requirements:**  
`pending` MUST be present.  
It MUST be a non-negative integer.  

### 8.5. `skipped`

**Description:**  
The count of test cases whose status is `skipped`.

**Requirements:**  
`skipped` MUST be present.  
It MUST be a non-negative integer.  

### 8.6. `other`

**Description:**  
The count of test cases whose status is `other`.

**Requirements:**  
`other` MUST be present.  
It MUST be a non-negative integer.  

### 8.7. `flaky`

**Description:**  
The count of test cases that were identified as flaky.

**Requirements:**  
`flaky` is OPTIONAL.  
If present, it MUST be a non-negative integer.  
A test case is considered flaky only if its final status is `passed` and it experienced one or more failed attempts before passing.

### 8.8. `suites`

**Description:**  
The number of test suites included in the run.

**Requirements:**  
`suites` is OPTIONAL.  
If present, it MUST be a non-negative integer.  

### 8.9. `start`

**Description:**  
The timestamp indicating when test execution began.

**Requirements:**  
`start` MUST be present.  
It MUST be an integer representing milliseconds since the Unix epoch.

### 8.10. `stop`

**Description:**  
The timestamp indicating when test execution ended.

**Requirements:**  
`stop` MUST be present.  
It MUST be an integer representing milliseconds since the Unix epoch.  
`stop` SHOULD be greater than or equal to `start`.

### 8.11. `duration`

**Description:**  
The total duration of the test run.

**Requirements:**  
`duration` is OPTIONAL.  
If present, it MUST be an integer representing milliseconds.  
Consumers SHOULD ignore `duration` if they prefer to compute it as `stop - start`.

### 8.12. `extra`

**Description:**  
An extensibility object containing arbitrary metadata.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point directly under the `summary` object.

---

## 9. Test Object

Each entry in the `tests` array represents a single executed test case.
A test object captures the identity, outcome, timing, diagnostics, and optional retry data for an execution of that test case.

Each element of the `tests` array MUST follow the structure defined in this section.

Unknown fields MUST NOT appear in the test object except within an `extra` object (or within `extra` objects nested inside child structures such as `retryAttempts` and `attachments`).

Each field within the test object is described in the subsections below.

### 9.1. `id`

> **Deprecated.** `id` is retained for backward compatibility and is scheduled for removal in CTRF 1.0.0. Producers SHOULD use `testId` (Section 9.2) instead when providing test-case identity; `testId` remains OPTIONAL.

**Description:**  
A unique, stable identifier for the test case.

**Requirements:**  
`id` is OPTIONAL.  
If present, it MUST be a valid UUID as defined in [RFC9562].  
Producers SHOULD prefer `testId` for new implementations.  
When both `id` and `testId` are present, consumers SHOULD use `testId`.
Consumers SHOULD treat `id` as legacy.

Migration follows the document's declared specification version. Reports declaring CTRF 1.0.0 will be required to omit `id`; producers emitting earlier specification versions can continue to follow those versions' contracts. Consumers reading those earlier reports SHOULD use `testId` in preference to `id` when both are present. This deprecation notice does not remove `id` from the current schema or require producers to supply `testId`.

### 9.2. `testId`

**Description:**  
A stable identifier for the test case.

`testId` identifies the test case itself, independent of any particular run or execution. Producers SHOULD keep `testId` stable for the same test case within their own documented scope.

**Requirements:**  
`testId` is OPTIONAL.  
If present, it MUST be a non-empty string.  
`testId` SHOULD be deterministic and stable across runs for the same test case.  
When generated by a producer, `testId` SHOULD be derived from stable test attributes such as file path, suite path, and test name.  
A producer MAY use a canonical string directly, or MAY derive a deterministic identifier from it, such as a UUID generated deterministically in accordance with [RFC9562], or a hash.

For parameterized tests, distinct test cases SHOULD have distinct `testId` values within the producer's documented scope. Retries of the same case SHOULD retain its `testId`.

The producer chooses its identity scheme. Case-defining parameter values, stable framework identifiers, or explicit case keys MAY be used; producers are not required to serialize parameter values to construct an identifier. Contextual parameters need not participate in case identity.

An index-based identifier is suitable only when it reliably identifies the same case within the documented scope. If reordering the data source makes an existing identifier refer to a different case, documenting that ordering limitation does not itself establish stability.

Producers SHOULD preserve `testId` across renames and file moves where their identity mechanism supports it. Name- or path-derived identifiers MAY change after a refactor; producers are not required to detect renames or moves or maintain continuity beyond their documented scope.

Consumers MUST treat the `testId` value as opaque.
Consumers MUST NOT assume that `testId` values generated by different producers are globally comparable unless the producers document a shared generation scheme.

### 9.3. `executionId`

**Description:**  
A unique identifier for the specific reported execution of a test case within a run.

An execution represents a single reported outcome for a test case in this document. An execution MAY include previous attempts represented in `retryAttempts`.

The test object represents the final attempt in that execution. When retries occur, attempts completed before the final attempt are represented in `retryAttempts`.

**Requirements:**  
`executionId` is OPTIONAL.  
If present, it MUST be a non-empty string.  
UUID is RECOMMENDED.  
`executionId` SHOULD be unique across executions and SHOULD NOT be reused across runs.

Known attempts of one coordinated execution SHOULD share an `executionId`, including when attempts run in separate processes or their reports remain separate. A merged result for that execution SHOULD retain the same `executionId`. Each distinct report document has its own document identity as defined in Section 5.3.

An independent execution of the same test case SHOULD have a different `executionId`. Merging reports does not itself establish that their executions are retries; that relationship comes from the coordinated workflow.

`testId` identifies the case across runs, while `executionId` identifies one execution lifecycle, including its retries. See Appendix D.7 for parameterized cases and Appendix D.8 for coordinated retry reports.

### 9.3.1. `attemptId`

**Description:**
A unique identifier for the final attempt represented by this test object, including an initial attempt when no retry occurred.

**Requirements:**
`attemptId` is OPTIONAL.
If present, it MUST be a non-empty string.
UUID is RECOMMENDED.
`attemptId` SHOULD be unique within the enclosing execution.

### 9.4. `name`

**Description:**  
The name or title of the test case.

**Requirements:**  
`name` MUST be present.  
It MUST be a non-empty string.

### 9.4.1. `description`

**Description:**
A human-readable description of the test case, such as its purpose or the behavior it checks.

`name` remains the case's primary display name, and `suite` describes its grouping hierarchy. `description` provides additional context; attempt-specific failure diagnostics belong in `message` and `trace`.

**Requirements:**
`description` is OPTIONAL.
If present, it MUST be a string.

### 9.5. `status`

**Description:**  
The final outcome of the test case.

**Requirements:**  
`status` MUST be present.  
It MUST be one of: `passed`, `failed`, `skipped`, `pending`, or `other`.

### 9.6. `duration`

**Description:**  
The execution time of the final attempt represented by this test object, including when previous attempts ran in separate processes and were combined into a merged result. Earlier attempts retain their own durations in `retryAttempts`; this field does not sum the attempt durations.

**Requirements:**  
`duration` MUST be present.  
It MUST be an integer representing milliseconds.

### 9.7. `start`

**Description:**  
The timestamp when execution of the test case began.

**Requirements:**  
`start` is OPTIONAL.  
If present, it MUST be an integer representing milliseconds since the Unix epoch.

### 9.8. `stop`

**Description:**  
The timestamp when execution of the test case ended.

**Requirements:**  
`stop` is OPTIONAL.  
If present, it MUST be an integer representing milliseconds since the Unix epoch.  
If both `start` and `stop` are present, `stop` SHOULD be greater than or equal to `start`.

### 9.9. `suite`

**Description:**  
An ordered list of suite or grouping names to which this test case belongs, ordered from the top-level suite to the immediate parent of the test case.

**Requirements:**  
`suite` is OPTIONAL.  
If present, it MUST be an array of strings containing at least one entry.  
The array MUST be ordered from the top-level suite to the immediate parent suite of the test case.

### 9.10. `message`

**Description:**  
A user-visible error or failure message associated with the test result.

**Requirements:**  
`message` is OPTIONAL.  
If present, it MUST be a string.

### 9.11. `trace`

**Description:**  
A stack trace or structured trace information describing the failure.

**Requirements:**  
`trace` is OPTIONAL.  
If present, it MUST be a string.

### 9.12. `assertionFailures`

**Description:**

Assertion failures from the final attempt represented by this test object.

**Requirements:**

`assertionFailures` is OPTIONAL. If present, it MUST be a non-empty array of Assertion Failure Objects (Section 12).
Each entry MUST describe a failed assertion from this attempt. Earlier failures belong only in their corresponding `retryAttempts` entries and MUST NOT be carried onto a later passing result.
Producers MAY report only the failures and details available from their source.

### 9.13. `snippet`

**Description:**  
A code snippet or relevant source excerpt associated with the failure.

**Requirements:**  
`snippet` is OPTIONAL.  
If present, it MUST be a string.

### 9.14. `ai`

**Description:**  
AI-generated diagnostic data, commentary, or suggestions related to the test result.

**Requirements:**  
`ai` is OPTIONAL.  
If present, it MUST be a string.

### 9.15. `line`

**Description:**  
The line number associated with the test definition.

**Requirements:**  
`line` is OPTIONAL.  
If present, it MUST be an integer.

### 9.16. `rawStatus`

**Description:**  
The unmodified status reported by the source tool before CTRF normalization.

**Requirements:**  
`rawStatus` is OPTIONAL.  
If present, it MUST be a string.

### 9.17. `tags`

**Description:**  
A list of simple, keyless classifications associated with the test case.

**Requirements:**  
`tags` is OPTIONAL.  
If present, it MUST be an array of strings.  
Producers SHOULD use `tags` for simple, keyless categorization, such as `"smoke"`, `"regression"`, or `"nightly"`. Metadata consisting of named attributes and associated values SHOULD use `labels` instead.

---

### 9.18. `labels`

**Description:**  
Structured key-value metadata associated with the test case, such as ownership, priority, severity, external identifiers, or other named attributes.

**Requirements:**  
`labels` is OPTIONAL.  
If present, it MUST be an object.  
Each value MUST be either a string, number, or boolean, or a non-empty array containing those primitive types.  
Array values MAY contain more than one primitive type, but producers SHOULD use a consistent primitive type for all values associated with a label key.  
Consumers MUST treat label keys as opaque and MUST NOT require any particular keys to be present.  
Producers SHOULD use `labels` whenever the metadata consists of named attributes and associated values.

### 9.19. `type`

**Description:**  
A classification or category for the test case (for example, `"unit"`, `"integration"`, or `"e2e"`).

**Requirements:**  
`type` is OPTIONAL.  
If present, it MUST be a string.

### 9.20. `filePath`

**Description:**  
The path to the file that defines the test case.

**Requirements:**  
`filePath` is OPTIONAL.  
If present, it MUST be a string.

### 9.21. `retries`

**Description:**  
The number of times the test case was re-executed after its initial attempt.

**Requirements:**  
`retries` is OPTIONAL.  
If present, it MUST be a non-negative integer.  
If `retryAttempts` is present, `retries` MUST be present and MUST equal the count of entries in `retryAttempts`.  
If `retries` is greater than 0, `retryAttempts` MUST be present.  
If `retries` is 0, `retryAttempts` MUST NOT be present.  
The final attempt number MUST equal `retries + 1`.

### 9.22. `retryAttempts`

**Description:**  
An ordered history of every attempt completed before the final attempt represented by the test object.

Despite the field name, `retryAttempts` includes the initial attempt when a retry occurred and every earlier retry when more than one retry occurred. It MUST NOT include the final attempt.

**Requirements:**  
`retryAttempts` is OPTIONAL.  
If present, it MUST be a non-empty array.  
It MUST contain exactly `retries` entries.  
Entries MUST be ordered by ascending attempt number.  
Attempt numbers MUST be unique and contiguous, beginning with attempt number 1.  
Each entry MUST follow the structure defined in Section 11 (Attempt History Entry Object).

### 9.23. `flaky`

**Description:**  
Indicates whether the test case is considered flaky.

A test case is considered flaky only if its final status is `passed` and it experienced one or more failed attempts before passing.

**Requirements:**  
`flaky` is OPTIONAL.  
If present, it MUST be a boolean.

### 9.24. `stdout`

**Description:**  
Lines of standard output generated during test execution.

**Requirements:**  
`stdout` is OPTIONAL.
If present, it MUST be an array of strings, with one entry per output line.
If no output was captured, producers MAY omit `stdout` or emit an empty array.

### 9.25. `stderr`

**Description:**  
Lines of standard error output generated during test execution.

**Requirements:**  
`stderr` is OPTIONAL.
If present, it MUST be an array of strings, with one entry per output line.
If no output was captured, producers MAY omit `stderr` or emit an empty array.

### 9.26. `threadId`

**Description:**  
Identifies the thread or worker that executed the final attempt represented by this test object. Earlier attempts can record their own `threadId` in `retryAttempts` (Section 11).

**Requirements:**  
`threadId` is OPTIONAL.  
If present, it MUST be a string.  
When test cases run in more than one process or on more than one host, producers SHOULD qualify the value with the process or host to avoid collisions, for example, `"host-a/worker-1"`.

### 9.27. `browser`

**Description:**  
Identifies the browser used during test execution (for browser-based tests).

**Requirements:**  
`browser` is OPTIONAL.  
If present, it MUST be a string.

### 9.28. `device`

**Description:**  
Identifies the device or device profile used during test execution.

**Requirements:**  
`device` is OPTIONAL.  
If present, it MUST be a string.

### 9.29. `screenshot`

**Description:**  
A single base64-encoded screenshot captured during execution of the test case.

**Requirements:**  
`screenshot` is OPTIONAL.  
If present, it MUST be a base64-encoded string.  
`screenshot` MUST represent exactly one screenshot image.  
`screenshot` MUST NOT contain a URL, file path, or reference to an external resource.  
The schema does not validate base64; producers/consumers MAY validate.  
Producers MUST use the `attachments` array if providing additional screenshots or non-inline images.

**Implementation Note:**  
Screenshots are base64-encoded and may significantly increase document size.  
Producers SHOULD prefer file-based attachments for large images.

### 9.30. `attachments`

**Description:**  
A list of additional artifacts associated with the test case (screenshots, logs, videos, etc.).

**Requirements:**  
`attachments` is OPTIONAL.  
If present, it MUST be an array.  
Each entry MUST follow the structure defined in Section 14 (Attachment Object).

### 9.31. `parameters`

**Description:**  
A set of test parameters, input values, or contextual data relevant to the execution.

**Requirements:**  
`parameters` is OPTIONAL.  
If present, it MUST be an object.  
It MAY contain arbitrary fields.

### 9.32. `steps`

**Description:**  
A list of test steps or sub-operations performed during test execution.

**Requirements:**  
`steps` is OPTIONAL.  
If present, it MUST be an array.  
Each element MUST follow the structure defined in Section 15 (Step Object).

### 9.33. `insights`

**Description:**  
Derived or aggregated insights specific to this test case.

**Requirements:**  
`insights` is OPTIONAL.  
If present, it MUST follow the structure defined in Section 17 (Test-Level Insights Object).

### 9.34. `extra`

**Description:**  
An extensibility object containing arbitrary metadata.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point directly under the test object.

---

## 10. Environment Object

The environment object describes the execution environment, system configuration, and CI/CD context in which the test run was executed. It provides metadata that may influence test behavior or help consumers interpret test results.

The environment object is OPTIONAL within the results object.

Unknown fields MUST NOT appear in the environment object except within an `extra` object.

Each field within the environment object is described in the subsections below.

### 10.1. `reportName`

**Description:**  
A human-readable name for the test report or test run.

**Requirements:**  
`reportName` is OPTIONAL.  
If present, it MUST be a string.

### 10.2. `appName`

**Description:**  
The name of the application or service under test.

**Requirements:**  
`appName` is OPTIONAL.  
If present, it MUST be a string.

### 10.3. `appVersion`

**Description:**  
The version of the application or service under test.

**Requirements:**  
`appVersion` is OPTIONAL.  
If present, it MUST be a string.

### 10.4. `buildId`

**Description:**  
An identifier for the CI/CD build or job in which the tests were executed.

**Requirements:**  
`buildId` is OPTIONAL.  
If present, it MUST be a string.

### 10.5. `buildName`

**Description:**  
A human-readable name for the CI/CD build or job.

**Requirements:**  
`buildName` is OPTIONAL.  
If present, it MUST be a string.

### 10.6. `buildNumber`

**Description:**  
A numeric build counter or sequential identifier associated with the CI/CD pipeline execution.

**Requirements:**  
`buildNumber` is OPTIONAL.  
If present, it MUST be an integer.

### 10.7. `buildUrl`

**Description:**  
A URL linking to the CI/CD build, job, or pipeline run.

**Requirements:**  
`buildUrl` is OPTIONAL.  
If present, it MUST be a string.  
Consumers MAY interpret it as a URI, but no validation is required by producers.

### 10.8. `repositoryName`

**Description:**  
The name of the source code repository associated with the test run.

**Requirements:**  
`repositoryName` is OPTIONAL.  
If present, it MUST be a string.

### 10.9. `repositoryUrl`

**Description:**  
A URL referencing the repository associated with the test run.

**Requirements:**  
`repositoryUrl` is OPTIONAL.  
If present, it MUST be a string.  
Consumers MAY attempt to interpret it as a URI, but no validation is required by producers.

### 10.10. `commit`

**Description:**  
The commit hash or revision identifier of the code under test.

**Requirements:**  
`commit` is OPTIONAL.  
If present, it MUST be a string.

### 10.11. `branchName`

**Description:**  
The name of the source control branch from which the test run was executed.

**Requirements:**  
`branchName` is OPTIONAL.  
If present, it MUST be a string.

### 10.12. `osPlatform`

**Description:**  
The operating system platform (e.g., linux, darwin, win32).

**Requirements:**  
`osPlatform` is OPTIONAL.  
If present, it MUST be a string.

### 10.13. `osRelease`

**Description:**  
The operating system release version (e.g., kernel version or OS distribution version).

**Requirements:**  
`osRelease` is OPTIONAL.  
If present, it MUST be a string.

### 10.14. `osVersion`

**Description:**  
The operating system version or build identifier.

**Requirements:**  
`osVersion` is OPTIONAL.  
If present, it MUST be a string.

### 10.15. `testEnvironment`

**Description:**  
A label indicating the environment under which tests were executed (e.g., local, staging, production, qa).

**Requirements:**  
`testEnvironment` is OPTIONAL.  
If present, it MUST be a string.

### 10.16. `shardId`

**Description:**  
A label identifying the shard or partition that produced this document within a logical run.

When a test run is distributed across multiple shards, workers, or machines, `shardId` identifies which partition produced this specific document.

**Requirements:**  
`shardId` is OPTIONAL.  
If present, it MUST be a non-empty string.  
`shardId` values SHOULD be unique within documents sharing the same `runId`.  
The value MAY be human-readable (e.g. `"shard-1"`, `"worker-3"`).

### 10.17. `healthy`

**Description:**  
Indicates whether the overall system or environment was considered healthy during the test run.

**Requirements:**  
`healthy` is OPTIONAL.  
If present, it MUST be a boolean.

### 10.18. `extra`

**Description:**  
An extensibility object containing arbitrary metadata.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point directly under the environment object.

---

## 11. Attempt History Entry Object

When retries occur, the `retryAttempts` array within a test object contains one or more attempt history entry objects.
Each entry represents an attempt completed before the final attempt represented by the test object.

The array includes the initial attempt and every earlier retry. It MUST NOT include the final attempt.

An attempt history entry object provides detailed information about that specific execution, including its outcome, duration, diagnostics, and attachments.

Entries MUST be ordered by ascending attempt number. Attempt numbers MUST be unique and contiguous, beginning with attempt number 1.

Unknown fields MUST NOT appear in an attempt history entry object except within an `extra` object.

Each field within an attempt history entry object is described in the subsections below.

### 11.1. `attempt`

**Description:**  
The original sequence number for this attempt.

**Requirements:**  
`attempt` MUST be present.  
It MUST be an integer greater than or equal to 1.  
Attempt number 1 represents the initial execution; higher numbers represent earlier retries.  
Values within `retryAttempts` MUST form a contiguous sequence beginning with attempt number 1.  
The final attempt is not included in `retryAttempts`; its attempt number is `retries + 1`.

### 11.2. `attemptId`

**Description:**  
A unique identifier for this individual attempt.

**Requirements:**  
`attemptId` is OPTIONAL.  
If present, it MUST be a non-empty string.  
UUID is RECOMMENDED.  
`attemptId` SHOULD be unique within the enclosing execution.

### 11.3. `status`

**Description:**  
The outcome of this attempt.

**Requirements:**  
`status` MUST be present.  
It MUST be one of the following values: `passed`, `failed`, `skipped`, `pending`, or `other`.

### 11.3.1. `rawStatus`

**Description:**
The original status reported by the source tool before normalization, as defined
for [Test.rawStatus](#916-rawstatus), for this earlier attempt.

**Requirements:**
`rawStatus` is OPTIONAL.
If present, it MUST be a string. It does not replace the normalized `status`.

### 11.4. `duration`

**Description:**  
The execution time of this attempt, in milliseconds.

**Requirements:**  
`duration` is OPTIONAL.  
If present, it MUST be a non-negative integer.

### 11.5. `message`

**Description:**  
A human-readable message associated with the attempt outcome, commonly used for error or failure messages.

**Requirements:**  
`message` is OPTIONAL.  
If present, it MUST be a string.

### 11.6. `trace`

**Description:**  
A stack trace or diagnostic trace captured during the attempt.

**Requirements:**  
`trace` is OPTIONAL.  
If present, it MUST be a string.

### 11.7. `assertionFailures`

**Description:**

Assertion failures from this earlier attempt.

**Requirements:**

`assertionFailures` is OPTIONAL. If present, it MUST be a non-empty array of Assertion Failure Objects (Section 12).
Each entry MUST describe a failed assertion from this attempt. Producers MAY report only the failures and details available from their source.

### 11.8. `line`

**Description:**  
The line number in the source file where the failure occurred, if applicable.

**Requirements:**  
`line` is OPTIONAL.  
If present, it MUST be an integer.

### 11.9. `snippet`

**Description:**  
A source code snippet or excerpt relevant to the attempt.

**Requirements:**  
`snippet` is OPTIONAL.  
If present, it MUST be a string.

### 11.10. `stdout`

**Description:**  
A list of standard output lines captured during the attempt.

**Requirements:**  
`stdout` is OPTIONAL.
If present, it MUST be an array of strings, with one entry per output line.
If no output was captured, producers MAY omit `stdout` or emit an empty array.

### 11.11. `stderr`

**Description:**  
A list of standard error lines captured during the attempt.

**Requirements:**  
`stderr` is OPTIONAL.
If present, it MUST be an array of strings, with one entry per output line.
If no output was captured, producers MAY omit `stderr` or emit an empty array.

### 11.12. `start`

**Description:**  
The timestamp indicating when the attempt began, in milliseconds since the Unix epoch.

**Requirements:**  
`start` is OPTIONAL.  
If present, it MUST be an integer.

### 11.13. `stop`

**Description:**  
The timestamp indicating when the attempt ended, in milliseconds since the Unix epoch.

**Requirements:**  
`stop` is OPTIONAL.  
If present, it MUST be an integer.  
If both `start` and `stop` are present, `stop` SHOULD be greater than or equal to `start`.

### 11.14. `threadId`

**Description:**  
Identifies the thread or worker that executed this attempt.

**Requirements:**  
`threadId` is OPTIONAL.  
If present, it MUST be a string.  
When test cases run in more than one process or on more than one host, producers SHOULD qualify the value with the process or host to avoid collisions, for example, `"host-a/worker-1"`.

### 11.15. `attachments`

**Description:**  
An array of attachment objects associated with this attempt.

**Requirements:**  
`attachments` is OPTIONAL.  
If present, it MUST be an array.  
Each element MUST follow the structure defined in Section 14 (Attachment Object).

### 11.16. `extra`

**Description:**  
An extensibility object containing arbitrary metadata.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point directly under an attempt history entry object.

---

## 12. Assertion Failure Object

Each object describes one failed assertion within a test attempt. It MUST be non-empty.
Unknown fields MUST NOT appear except within `extra`. All fields are OPTIONAL.

Entry-level diagnostics describe the individual assertion; they do not inherit the enclosing attempt's `message` or `trace`.
Producers MUST NOT infer unavailable comparison values from diagnostic text.

### 12.1. `message`

**Description:**

Message associated with this assertion failure.

**Requirements:**

`message` is OPTIONAL. If present, it MUST be a string.

### 12.2. `trace`

**Description:**

Stack trace associated with this assertion failure.

**Requirements:**

`trace` is OPTIONAL. If present, it MUST be a string.

### 12.3. `expected`

**Description:**

String representation of the expected value.

**Requirements:**

`expected` is OPTIONAL. If present, it MUST be a string.
Unavailable values MUST be omitted. Empty strings are valid formatted values.

### 12.4. `actual`

**Description:**

String representation of the actual value.

**Requirements:**

`actual` is OPTIONAL. If present, it MUST be a string.
Unavailable values MUST be omitted. Empty strings are valid formatted values.

### 12.5. `extra`

**Description:**

An extensibility object containing arbitrary metadata.

**Requirements:**

`extra` is OPTIONAL. If present, it MUST be an object.
It MAY contain arbitrary fields and is the ONLY permitted extension point directly under an assertion failure object (Section 4.6.1).

---

## 13. Global Error Object

Each object describes an error associated with the run rather than an individual test result, such as a shared setup, teardown or infrastructure error.
Global reporting does not imply that every test was affected.

Each object MUST be non-empty. All fields are OPTIONAL.
Unknown fields MUST NOT appear except within `extra`.

### 13.1. `message`

**Description:**

Message associated with this global error.

**Requirements:**

`message` is OPTIONAL. If present, it MUST be a string.

### 13.2. `trace`

**Description:**

Stack trace associated with this global error.

**Requirements:**

`trace` is OPTIONAL. If present, it MUST be a string.

### 13.3. `extra`

**Description:**

An extensibility object containing arbitrary metadata.

**Requirements:**

`extra` is OPTIONAL. If present, it MUST be an object.
It MAY contain arbitrary fields and is the ONLY permitted extension point directly under a global error object (Section 4.6.1).

---

## 14. Attachment Object

The `attachments` array provides references to external artifacts associated with a test case or attempt history entry. Attachments may include screenshots, logs, videos, performance traces, or any other files needed for diagnostic or reporting purposes.

Each attachment object describes a single artifact.

Unknown fields MUST NOT appear in an attachment object except within an `extra` object.

Each field within an attachment object is described in the subsections below.

### 14.1. `name`

**Description:**  
A human-readable name for the attachment.

**Requirements:**  
`name` MUST be present.  
It MUST be a string.

### 14.2. `contentType`

**Description:**  
The MIME type of the attached resource (e.g., `image/png`, `application/json`, `text/plain`).

**Requirements:**  
`contentType` MUST be present.  
It MUST be a string.  
It SHOULD follow standard MIME type conventions.

### 14.3. `path`

**Description:**
A reference to the location of the attachment resource.
This MAY be a URL or a file path, depending on the producer’s environment.

**Requirements:**
`path` MUST be present.  
It MUST be a string.  
The specification does not impose any particular URI or path semantics.  
Consumers MUST treat attachment paths as opaque references and MUST NOT assume
local filesystem access unless explicitly documented by the producer.

When both a durable artifact reference and a producer-local path are available, producers SHOULD prefer the durable reference in `path`. The original local path MAY be retained in producer-namespaced attachment `extra` when useful. A local file path remains valid when no durable reference is available; producers are not required to upload attachments.

### 14.4. `attachmentId`

**Description:**  
A unique identifier for this attachment reference instance. It is not a content digest and MUST NOT be interpreted as one.

**Requirements:**  
`attachmentId` is OPTIONAL.  
If present, it MUST be a non-empty string.  
UUID is RECOMMENDED.  
`attachmentId` SHOULD be unique within the containing parent object.

### 14.5. `extra`

**Description:**  
An extensibility object containing arbitrary metadata.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point directly under an attachment object.

Producer-specific original local paths and content-digest metadata MAY be carried in producer-namespaced objects here. CTRF does not standardize their keys or value structure. Producers carrying digest metadata SHOULD document its algorithm and encoding.

---

## 15. Step Object

The `steps` array within a test object provides a structured representation of the actions performed during the execution of a test case.
Steps may be used to document sub-actions, checkpoints, validations, or diagnostic events that occurred during test execution.

Each step object describes a single action.

Unknown fields MUST NOT appear in a step object except within an `extra` object.

Each field within a step object is described in the subsections below.

### 15.1. `name`

**Description:**  
A human-readable name or description of the step.

**Requirements:**  
`name` MUST be present.  
It MUST be a string.

### 15.2. `status`

**Description:**  
The outcome of this step.

**Requirements:**  
`status` MUST be present.  
It MUST be one of the following values: `passed`, `failed`, `skipped`, `pending`, or `other`.

A step's `status` does not determine the test case's final status, but may provide diagnostic detail.

### 15.3. `extra`

**Description:**  
An extensibility object containing arbitrary metadata related to the step.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point directly under a step object.

---

## 16. Run-Level Insights Object

The run-level insights object appears at the root of a CTRF document.
It provides aggregated metrics computed across multiple test runs.

The run-level insights object is OPTIONAL.
Unknown fields MUST NOT appear in this object except within an `extra` object.

Insights are most commonly generated by consumers as part of post-processing or historical analysis.  

Producers MAY include insights directly, but consumers MUST NOT require their presence.

Each field within the run-level insights object is described in the subsections below.

### 16.1. `passRate`

**Description:**  
A `metricDelta` object representing the overall pass rate across all analyzed runs.

**Requirements:**  
`passRate` is OPTIONAL.  
If present, it MUST follow the metric delta structure.

### 16.2. `failRate`

**Description:**  
A `metricDelta` object representing the overall failure rate.

**Requirements:**  
`failRate` is OPTIONAL.  
If present, it MUST be a valid metric delta object.

### 16.3. `flakyRate`

**Description:**  
A `metricDelta` object representing the rate of flaky test cases across all analyzed runs.

**Requirements:**  
`flakyRate` is OPTIONAL.  
If present, it MUST follow the metric delta structure.

### 16.4. `averageRunDuration`

**Description:**  
A `metricDelta` object representing the average total duration of test runs.

**Requirements:**  
`averageRunDuration` is OPTIONAL.  
If present, it MUST be a valid metric delta object.

### 16.5. `p95RunDuration`

**Description:**  
A `metricDelta` object representing the 95th percentile of run durations.

**Requirements:**  
`p95RunDuration` is OPTIONAL.  
If present, it MUST follow the metric delta structure.

### 16.6. `averageTestDuration`

**Description:**  
A `metricDelta` object representing the average duration of test case executions across all runs.

**Requirements:**  
`averageTestDuration` is OPTIONAL.  
If present, it MUST be a valid metric delta object.

### 16.7. `runsAnalyzed`

**Description:**  
The number of test runs included when calculating these insights.

**Requirements:**  
`runsAnalyzed` is OPTIONAL.  
If present, it MUST be a non-negative integer.

### 16.8. `extra`

**Description:**  
An extensibility object containing arbitrary metadata.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point in the run-level insights object.

---

## 17. Test-Level Insights Object

The test-level insights object appears inside an individual test object.
It provides aggregated metrics for that specific test case across multiple runs.

The test-level insights object is OPTIONAL.
Unknown fields MUST NOT appear in this object except within an `extra` object.

Insights are most commonly generated by consumers as part of post-processing or historical analysis.

Producers MAY include insights directly, but consumers MUST NOT require their presence.

Each field within the test-level insights object is described in the subsections below.

### 17.1. `passRate`

**Description:**  
A `metricDelta` object representing the pass rate for this test case across analyzed runs.

**Requirements:**  
`passRate` is OPTIONAL.  
If present, it MUST follow the structure defined in Section 18 (Metric Delta Object).

### 17.2. `failRate`

**Description:**  
A `metricDelta` object representing the failure rate for this test case.

**Requirements:**  
`failRate` is OPTIONAL.  
If present, it MUST be a valid metric delta object.

### 17.3. `flakyRate`

**Description:**  
A `metricDelta` object representing the flakiness rate of this test case.

**Requirements:**  
`flakyRate` is OPTIONAL.  
If present, it MUST follow the metric delta structure.

### 17.4. `averageTestDuration`

**Description:**  
A `metricDelta` object representing the average duration of this specific test case across runs.

**Requirements:**  
`averageTestDuration` is OPTIONAL.  
If present, it MUST be a valid metric delta object.

### 17.5. `p95TestDuration`

**Description:**  
A `metricDelta` object representing the 95th percentile execution duration for this test case.

**Requirements:**  
`p95TestDuration` is OPTIONAL.  
If present, it MUST be a metric delta object.

### 17.6. `executedInRuns`

**Description:**  
The number of runs in which this test case was executed.

**Requirements:**  
`executedInRuns` is OPTIONAL.  
If present, it MUST be a non-negative integer.

### 17.7. `extra`

**Description:**  
An extensibility object containing arbitrary metadata.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point within a test-level insights object.

---

## 18. Metric Delta Object

The `metricDelta` object represents a numeric metric and its change relative to a baseline.

A `metricDelta` object MAY contain any subset of these fields depending on the availability of baseline data and the metric computation performed.

Consumers MUST NOT assume the presence of any specific field within a `metricDelta` object.

Unknown fields MUST NOT appear in a `metricDelta` object.

Unlike other objects in this specification, the `metricDelta` object does not include an `extra` field.
This is intentional: metric deltas are simple, self-contained numeric structures that represent computed values.
Extensibility at the metric level is not required; producers requiring additional context SHOULD use the `extra` object on the parent insights object instead.

### 18.1. `current`

**Description:**  
The current value of the metric.

**Requirements:**  
`current` is OPTIONAL.  
If present, it MUST be a number.

### 18.2. `baseline`

**Description:**  
The metric value from the selected baseline run.

**Requirements:**  
`baseline` is OPTIONAL.  
If present, it MUST be a number.

### 18.3. `change`

**Description:**  
The computed difference between `current` and `baseline`.

**Requirements:**  
`change` is OPTIONAL.  
If present, it MUST be a number.

---

## 19. Baseline Object

The `baseline` object identifies a previously generated CTRF report that is used as a reference point when computing insights and metric deltas.

The `baseline` object is OPTIONAL and appears at the top level of a CTRF document.

If present, the `baseline` object MUST follow the structure defined in this section.
Unknown fields MUST NOT appear in the `baseline` object except within an `extra` object.

Each field within the `baseline` object is described in the subsections below.

### 19.1. `reportId`

**Description:**  
The unique identifier of the baseline report.

**Requirements:**  
`reportId` MUST be present.  
It MUST be a valid UUID as defined in [RFC9562].  
The referenced report SHOULD correspond to a valid CTRF document.

### 19.2. `timestamp`

**Description:**  
The timestamp indicating when the baseline report was generated.

**Requirements:**  
`timestamp` is OPTIONAL.  
If present, it MUST be a valid RFC 3339 / ISO 8601 date-time string.

### 19.3. `source`

**Description:**  
A human-readable identifier describing the origin of the baseline report.

This value MAY be a descriptive label (for example, a branch name or environment) or a URL pointing to the baseline report location or source system.

**Requirements:**  
`source` is OPTIONAL.  
No specific format is required.

### 19.4. `buildNumber`

**Description:**  
The build number associated with the baseline report.

**Requirements:**  
`buildNumber` is OPTIONAL.  
If present, it MUST be an integer.

### 19.5. `buildName`

**Description:**  
The name or label of the build associated with the baseline report.

**Requirements:**  
`buildName` is OPTIONAL.  
No specific format is required.

### 19.6. `buildUrl`

**Description:**  
A URL pointing to the build or pipeline execution associated with the baseline report.

**Requirements:**  
`buildUrl` is OPTIONAL.  
If present, it MUST be a valid URI as defined in [RFC3986].

### 19.7. `commit`

**Description:**  
The source control commit identifier associated with the baseline report.

**Requirements:**  
`commit` is OPTIONAL.  
No specific format is required.

### 19.8. `extra`

**Description:**  
An extensibility object containing arbitrary metadata related to the baseline.

**Requirements:**  
`extra` is OPTIONAL.  
It MAY contain arbitrary fields.  
It is the ONLY permitted extension point within the baseline object.

## 20. Provenance Object

The optional top-level `provenance` object records direct document lineage for a derived CTRF report. Its `inputs` identify the existing CTRF source documents whose content contributed to the output, including content used to compute derived values. A report merely consulted without contributing content is not a provenance input.

Unknown fields MUST NOT appear in `provenance` except within its `extra` object.

### 20.1. `inputs`

**Description:**
All distinct direct CTRF source documents from which the current document was derived.

**Requirements:**
`inputs` MUST be present when `provenance` is present. It MUST be a non-empty array of objects. Each input object MUST contain a required `reportId`, which MUST be a non-empty string and a valid UUID. An input MAY also contain an `extra` object for metadata about that source relationship. Unknown fields MUST NOT appear in an input object except within its `extra` object.

Input order has no semantic meaning. Each distinct source document MUST appear exactly once, regardless of how many times its content was used. UUID comparison MUST ignore letter case. An input MUST NOT identify the current document itself when the current document has a `reportId`.

Producers MUST list all contributing direct CTRF source documents. If any such source lacks a `reportId`, producers MUST omit `provenance`; they MUST NOT invent an identity for an already-emitted source or list only the identified subset. Omission does not establish that a report is an original source.

Producers MUST reference the immediate source documents rather than copying their `provenance.inputs` or flattening their ancestry. If reports A and B produce C, and C produces D, C lists A and B; D lists C. If A also contributes directly to D, D lists both C and A.

A derived report SHOULD receive a new `reportId`, distinct from its inputs, consistent with Section 5.3. Reports without provenance or document identity remain valid. Retransmission of the same unchanged artifact SHOULD preserve its `reportId` and provenance. Logical-run correlation remains separate; provenance does not change the single-logical-run scope of `results`.

Input references do not embed source reports. Consumers need access to those reports to follow multi-hop lineage. Input identity is determined by `reportId`, regardless of `extra` metadata.

### 20.2. `extra`

**Description:**
An optional object for provenance-related extension metadata, following Section 4's extension rules.

**Requirements:**
`extra` MAY contain arbitrary fields. It is the ONLY permitted extension point directly within `provenance`. Each input object also permits its own optional `extra` object. Both locations follow the extension rules in Section 4.

Completeness and report supersession are outside this provenance model.

See Appendix D.8 for a merged report whose provenance references both retained source reports.

---

## 21. Versioning

CTRF follows **Semantic Versioning**.

Core and the [Stream companion](ctrf-stream.md) share one release version. Their
documents and schemas remain separate; within a release, Core `specVersion` and
Stream `streamVersion` MUST match. Changes to either contract produce a shared
release, and compatibility assessment MUST consider both contracts. Stream first ships in the shared
0.4.0 release.

This document defines CTRF version `0.4.0`.

Before CTRF `1.0.0`:

- MINOR versions MAY add capabilities or introduce breaking contract changes.
- PATCH versions MUST preserve compatibility and are reserved for compatible
  corrections and clarifications.
- Breaking changes MUST be identified in the changelog and include migration
  guidance where action is required from producers or consumers.

Consumers MUST treat different pre-1.0 MINOR versions as potentially
incompatible. Consumers SHOULD support PATCH releases within a supported
pre-1.0 MINOR version.

Beginning with CTRF `1.0.0`:

- MAJOR versions contain breaking changes.
- MINOR versions contain backward-compatible additions.
- PATCH versions contain backward-compatible corrections and clarifications.

Consumers MUST reject incompatible MAJOR versions.

Producers MUST set `specVersion` to the highest CTRF version they fully support.

The `specVersion` field in a CTRF document MUST follow these versioning rules.

---

## 22. Conformance Requirements

### 22.1. Producer Conformance

Producers:

- MUST output UTF-8 JSON  
- MUST set `reportFormat = "CTRF"`  
- MUST include all required fields  
- MUST follow the provenance requirements in Section 20 when emitting provenance
- MUST follow rules for retry histories  
- MUST NOT introduce fields outside `extra` objects  
- MUST NOT use extensions to redefine, weaken, or contradict fields defined in this specification
- MUST NOT emit invalid enum values (status, etc.)
- MAY include `insights` if historical or aggregate data is available

Producers SHOULD:

- provide timestamps  
- provide environment/build metadata  
- provide diagnostics when available  
- treat emitted CTRF documents as immutable artifacts
- emit a new CTRF document when performing post-processing after initial report generation and, when `reportId` is used, assign a different `reportId` value rather than modifying an emitted CTRF document
- assign identity fields (`testId`, `executionId`, `attemptId`, `attachmentId`) when traceability is meaningful for their workflow
- avoid duplicate identity values when duplicates would make correlation ambiguous
- prefer `testId` over the legacy `id` field for new implementations
- document the ownership, allowed locations, semantics, and compatibility policy of published extensions
- identify the extension definition and version when claiming conformance to an extension
- include the required specification, schemas, examples, conformance cases, and `extensionVersion` when publishing an official CTRF extension

---

## 22.2. Consumer Conformance

Consumers:

- MUST validate required fields  
- MUST reject unknown fields not in `extra`  
- MUST validate CTRF conformance independently of extension conformance
- MUST ignore unrecognized extensions and treat their keys and values as opaque
- MUST apply a recognized extension definition to the exact `extra` location and extension version being validated
- SHOULD handle missing optional fields gracefully  
- SHOULD compute missing `duration` when possible  
- MUST NOT require optional fields to be present
- MUST NOT assume the presence of `insights`
- SHOULD compute insights when sufficient historical data is available
- SHOULD assume that CTRF documents are immutable once emitted
- MUST NOT rely on in-place modification of existing reports
- SHOULD use `testId` in preference to `id` when both are present
- MAY use `runId` to merge or correlate documents from the same logical run
- MUST NOT assume that identity fields are present; all identity fields are OPTIONAL
- SHOULD distinguish extension validation failures from CTRF validation failures

---

Consumers MAY follow `provenance.inputs` to inspect document lineage when source reports are available.

## 23. Security Considerations

CTRF documents may contain sensitive information such as:

- file paths  
- logs  
- stack traces  
- environment metadata  

Consumers MUST treat documents as untrusted input and SHOULD sanitize fields appropriately.

Consumers SHOULD treat base64-encoded screenshots and attachments as potentially large and untrusted payloads.

Consumers SHOULD consider size limits when processing attachments or screenshots.

---

## 24. IANA Considerations

This document registers **no** IANA resources.

---

## Appendix A - CTRF JSON Schema (Normative)

This appendix contains the normative JSON Schema that defines the complete
structure and validation rules for CTRF documents.

A document that does not validate against this schema does not conform
to this specification.

```json title="CTRF JSON Schema"
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CTRF JSON Schema",
  "description": "Common Test Report Format - an open standard JSON format for test results reports",
  "type": "object",
  "required": [ "results", "reportFormat", "specVersion" ],
  "properties": {
    "reportFormat": {
      "description": "Document format identifier. Must be 'CTRF'",
      "const": "CTRF"
    },
    "specVersion": {
      "description": "CTRF specification version in SemVer format (MAJOR.MINOR.PATCH)",
      "type": "string",
      "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$"
    },
    "reportId": {
      "description": "Unique identifier for this CTRF document instance (UUID). Identifies the serialized artifact",
      "type": "string",
      "format": "uuid",
      "minLength": 1
    },
    "runId": {
      "description": "Identifier for the logical test run. Shared across coordinated module, shard and retry-process reports, including their merged report when produced",
      "type": "string",
      "minLength": 1
    },
    "timestamp": {
      "description": "Report generation time (RFC 3339 / ISO 8601)",
      "type": "string",
      "format": "date-time"
    },
    "generatedBy": {
      "description": "Tool or system that produced this CTRF document",
      "type": "string"
    },
    "provenance": {
      "description": "Direct CTRF document sources from which this report was derived",
      "type": "object",
      "required": [ "inputs" ],
      "properties": {
        "inputs": {
          "description": "All distinct direct contributing CTRF source documents",
          "type": "array",
          "minItems": 1,
          "uniqueItems": true,
          "items": {
            "type": "object",
            "required": [ "reportId" ],
            "propertyNames": {
              "enum": [ "reportId", "extra" ]
            },
            "properties": {
              "reportId": {
                "description": "The reportId of the contributing document",
                "type": "string",
                "format": "uuid",
                "minLength": 1
              },
              "extra": {
                "description": "Extension point for arbitrary metadata",
                "type": "object"
              }
            },
            "additionalProperties": false
          }
        },
        "extra": {
          "description": "Extension point for arbitrary metadata",
          "type": "object"
        }
      },
      "additionalProperties": false
    },
    "extra": {
      "description": "Extension point for arbitrary metadata",
      "type": "object"
    },
    "results": {
      "description": "Results of a single test execution run",
      "type": "object",
      "required": [ "tool", "summary", "tests" ],
      "properties": {
        "tool": {
          "description": "Tool or framework that produced the test results",
          "type": "object",
          "required": [ "name" ],
          "properties": {
            "name": {
              "description": "Name of the testing tool or framework",
              "type": "string",
              "minLength": 1
            },
            "version": {
              "description": "Version of the testing tool",
              "type": "string"
            },
            "extra": {
              "description": "Extension point for arbitrary metadata",
              "type": "object"
            }
          },
          "additionalProperties": false
        },
        "summary": {
          "description": "Aggregated statistics and timing for the test run",
          "type": "object",
          "required": [
            "tests",
            "passed",
            "failed",
            "skipped",
            "pending",
            "other",
            "start",
            "stop"
          ],
          "properties": {
            "tests": {
              "description": "Total number of test cases executed",
              "type": "integer"
            },
            "passed": {
              "description": "Count of test cases with status 'passed'",
              "type": "integer"
            },
            "failed": {
              "description": "Count of test cases with status 'failed'",
              "type": "integer"
            },
            "skipped": {
              "description": "Count of test cases with status 'skipped'",
              "type": "integer"
            },
            "pending": {
              "description": "Count of test cases with status 'pending'",
              "type": "integer"
            },
            "other": {
              "description": "Count of test cases with status 'other'",
              "type": "integer"
            },
            "flaky": {
              "description": "Count of flaky test cases (passed after failed attempts)",
              "type": "integer"
            },
            "suites": {
              "description": "Number of test suites in the run",
              "type": "integer"
            },
            "start": {
              "description": "Run start time (milliseconds since Unix epoch)",
              "type": "integer"
            },
            "stop": {
              "description": "Run end time (milliseconds since Unix epoch)",
              "type": "integer"
            },
            "duration": {
              "description": "Total run duration (milliseconds)",
              "type": "integer"
            },
            "extra": {
              "description": "Extension point for arbitrary metadata",
              "type": "object"
            }
          },
          "additionalProperties": false
        },
        "tests": {
          "description": "List of test case results for the run",
          "type": "array",
          "items": {
            "description": "Individual test case result",
            "type": "object",
            "required": [ "name", "status", "duration" ],
            "properties": {
              "id": {
                "description": "Deprecated test-case identifier (UUID), scheduled for removal in CTRF 1.0.0. Still accepted in this version; prefer optional testId when providing case identity",
                "type": "string",
                "format": "uuid",
                "minLength": 1
              },
              "testId": {
                "description": "Stable identifier for the test case across runs within the producer's documented scope",
                "type": "string",
                "minLength": 1
              },
              "executionId": {
                "description": "Identifier for one execution lifecycle of a test case within a run, including coordinated retries. UUID recommended",
                "type": "string",
                "minLength": 1
              },
              "attemptId": {
                "description": "Unique identifier for this individual attempt. UUID recommended",
                "type": "string",
                "minLength": 1
              },
              "name": {
                "description": "Name or title of the test case",
                "type": "string",
                "minLength": 1
              },
              "description": {
                "description": "Human-readable description of the test case",
                "type": "string"
              },
              "status": {
                "description": "Final outcome of the test case",
                "enum": [ "passed", "failed", "skipped", "pending", "other" ]
              },
              "duration": {
                "description": "Execution time of the final attempt represented by the test object (milliseconds), not the sum of earlier attempts",
                "type": "integer"
              },
              "start": {
                "description": "Test case execution start time (milliseconds since Unix epoch)",
                "type": "integer"
              },
              "stop": {
                "description": "Test case execution end time (milliseconds since Unix epoch)",
                "type": "integer"
              },
              "suite": {
                "description": "Suite hierarchy for the test case, from top-level to immediate parent",
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "string"
                }
              },
              "message": {
                "description": "Error or failure message",
                "type": "string"
              },
              "trace": {
                "description": "Stack trace or failure trace information",
                "type": "string"
              },
              "assertionFailures": {
                "description": "Assertion failures attributable to this attempt",
                "type": "array",
                "minItems": 1,
                "items": {
                  "description": "Details of an individual assertion failure",
                  "type": "object",
                  "minProperties": 1,
                  "properties": {
                    "message": {
                      "description": "Message associated with this assertion failure",
                      "type": "string"
                    },
                    "trace": {
                      "description": "Stack trace associated with this assertion failure",
                      "type": "string"
                    },
                    "expected": {
                      "description": "String representation of the expected value",
                      "type": "string"
                    },
                    "actual": {
                      "description": "String representation of the actual value",
                      "type": "string"
                    },
                    "extra": {
                      "description": "Extension point for arbitrary metadata",
                      "type": "object"
                    }
                  },
                  "additionalProperties": false
                }
              },
              "snippet": {
                "description": "Code snippet associated with the failure",
                "type": "string"
              },
              "ai": {
                "description": "AI-generated diagnostic data or suggestions related to the test result",
                "type": "string"
              },
              "line": {
                "description": "Line number of the test definition",
                "type": "integer"
              },
              "rawStatus": {
                "description": "Original status from source tool before normalization",
                "type": "string"
              },
              "tags": {
                "description": "Simple, keyless classifications used to categorize the test case",
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "labels": {
                "description": "Structured key-value metadata describing the test case. Values may be scalar primitives or non-empty arrays of primitive values",
                "type": "object",
                "additionalProperties": {
                  "anyOf": [
                    {
                      "type": "string"
                    },
                    {
                      "type": "number"
                    },
                    {
                      "type": "boolean"
                    },
                    {
                      "type": "array",
                      "minItems": 1,
                      "items": {
                        "anyOf": [
                          {
                            "type": "string"
                          },
                          {
                            "type": "number"
                          },
                          {
                            "type": "boolean"
                          }
                        ]
                      }
                    }
                  ]
                }
              },
              "type": {
                "description": "Test case classification (e.g., 'unit', 'integration', 'e2e')",
                "type": "string"
              },
              "filePath": {
                "description": "Path to the file defining this test case",
                "type": "string"
              },
              "retries": {
                "description": "Number of times the test case was re-executed after its initial attempt",
                "type": "integer",
                "minimum": 0
              },
              "retryAttempts": {
                "description": "Ordered history of attempts completed before the final attempt represented by the test object",
                "type": "array",
                "minItems": 1,
                "items": {
                  "description": "Attempt completed before the final attempt",
                  "type": "object",
                  "required": [ "attempt", "status" ],
                  "properties": {
                    "attempt": {
                      "description": "Original sequence number for this attempt (1 = initial execution)",
                      "type": "integer",
                      "minimum": 1
                    },
                    "attemptId": {
                      "description": "Unique identifier for this individual attempt. UUID recommended",
                      "type": "string",
                      "minLength": 1
                    },
                    "status": {
                      "description": "Outcome of this attempt",
                      "enum": [
                        "passed",
                        "failed",
                        "skipped",
                        "pending",
                        "other"
                      ]
                    },
                    "rawStatus": {
                      "description": "Original status from source tool before normalization",
                      "type": "string"
                    },
                    "duration": {
                      "description": "Attempt execution time (milliseconds)",
                      "type": "integer",
                      "minimum": 0
                    },
                    "message": {
                      "description": "Error or failure message for this attempt",
                      "type": "string"
                    },
                    "trace": {
                      "description": "Stack trace for this attempt",
                      "type": "string"
                    },
                    "assertionFailures": {
                      "description": "Assertion failures attributable to this attempt",
                      "type": "array",
                      "minItems": 1,
                      "items": {
                        "description": "Details of an individual assertion failure",
                        "type": "object",
                        "minProperties": 1,
                        "properties": {
                          "message": {
                            "description": "Message associated with this assertion failure",
                            "type": "string"
                          },
                          "trace": {
                            "description": "Stack trace associated with this assertion failure",
                            "type": "string"
                          },
                          "expected": {
                            "description": "String representation of the expected value",
                            "type": "string"
                          },
                          "actual": {
                            "description": "String representation of the actual value",
                            "type": "string"
                          },
                          "extra": {
                            "description": "Extension point for arbitrary metadata",
                            "type": "object"
                          }
                        },
                        "additionalProperties": false
                      }
                    },
                    "line": {
                      "description": "Line number associated with failure",
                      "type": "integer"
                    },
                    "snippet": {
                      "description": "Code snippet for this attempt",
                      "type": "string"
                    },
                    "stdout": {
                      "description": "Standard output from this attempt, one string per output line",
                      "type": "array",
                      "items": {
                        "type": "string"
                      }
                    },
                    "stderr": {
                      "description": "Standard error from this attempt, one string per output line",
                      "type": "array",
                      "items": {
                        "type": "string"
                      }
                    },
                    "start": {
                      "description": "Attempt start time (milliseconds since Unix epoch)",
                      "type": "integer"
                    },
                    "stop": {
                      "description": "Attempt end time (milliseconds since Unix epoch)",
                      "type": "integer"
                    },
                    "threadId": {
                      "description": "Thread or worker that executed this attempt",
                      "type": "string"
                    },
                    "attachments": {
                      "description": "Artifacts from this attempt",
                      "type": "array",
                      "items": {
                        "description": "External file or resource reference",
                        "type": "object",
                        "required": [ "name", "contentType", "path" ],
                        "properties": {
                          "attachmentId": {
                            "description": "Unique identifier for this attachment reference instance. UUID recommended",
                            "type": "string",
                            "minLength": 1
                          },
                          "name": {
                            "description": "Display name of the attachment",
                            "type": "string"
                          },
                          "contentType": {
                            "description": "MIME type of the attachment",
                            "type": "string"
                          },
                          "path": {
                            "description": "Opaque reference to the attachment (URL or file path)",
                            "type": "string"
                          },
                          "extra": {
                            "description": "Extension point for arbitrary metadata",
                            "type": "object"
                          }
                        },
                        "additionalProperties": false
                      }
                    },
                    "extra": {
                      "description": "Extension point for arbitrary metadata",
                      "type": "object"
                    }
                  },
                  "additionalProperties": false
                }
              },
              "flaky": {
                "description": "True if the test case passed after one or more failed attempts",
                "type": "boolean"
              },
              "stdout": {
                "description": "Standard output, one string per output line",
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "stderr": {
                "description": "Standard error, one string per output line",
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "threadId": {
                "description": "Thread or worker that executed the final attempt represented by the test object",
                "type": "string"
              },
              "browser": {
                "description": "Browser used for browser-based tests",
                "type": "string"
              },
              "device": {
                "description": "Device or device profile used",
                "type": "string"
              },
              "screenshot": {
                "description": "Single base64-encoded screenshot image",
                "type": "string"
              },
              "attachments": {
                "description": "Additional artifacts (screenshots, logs, videos, etc.)",
                "type": "array",
                "items": {
                  "description": "External file or resource reference",
                  "type": "object",
                  "required": [ "name", "contentType", "path" ],
                  "properties": {
                    "attachmentId": {
                      "description": "Unique identifier for this attachment reference instance. UUID recommended",
                      "type": "string",
                      "minLength": 1
                    },
                    "name": {
                      "description": "Display name of the attachment",
                      "type": "string"
                    },
                    "contentType": {
                      "description": "MIME type of the attachment",
                      "type": "string"
                    },
                    "path": {
                      "description": "Opaque reference to the attachment (URL or file path)",
                      "type": "string"
                    },
                    "extra": {
                      "description": "Extension point for arbitrary metadata",
                      "type": "object"
                    }
                  },
                  "additionalProperties": false
                }
              },
              "parameters": {
                "description": "Test parameters, input values, or contextual data relevant to the execution",
                "type": "object"
              },
              "steps": {
                "description": "Steps or sub-operations performed during test execution",
                "type": "array",
                "items": {
                  "description": "Individual test step",
                  "type": "object",
                  "required": [ "name", "status" ],
                  "properties": {
                    "name": {
                      "description": "Name of the step",
                      "type": "string"
                    },
                    "status": {
                      "description": "Outcome of the step",
                      "enum": [
                        "passed",
                        "failed",
                        "skipped",
                        "pending",
                        "other"
                      ]
                    },
                    "extra": {
                      "description": "Extension point for arbitrary metadata",
                      "type": "object"
                    }
                  },
                  "additionalProperties": false
                }
              },
              "insights": {
                "description": "Derived metrics for this test case across runs",
                "type": "object",
                "properties": {
                  "passRate": {
                    "description": "Pass rate metric with baseline comparison",
                    "$ref": "#/definitions/metricDelta"
                  },
                  "failRate": {
                    "description": "Fail rate metric with baseline comparison",
                    "$ref": "#/definitions/metricDelta"
                  },
                  "flakyRate": {
                    "description": "Flaky rate metric with baseline comparison",
                    "$ref": "#/definitions/metricDelta"
                  },
                  "averageTestDuration": {
                    "description": "Average duration metric with baseline comparison",
                    "$ref": "#/definitions/metricDelta"
                  },
                  "p95TestDuration": {
                    "description": "95th percentile duration with baseline comparison",
                    "$ref": "#/definitions/metricDelta"
                  },
                  "executedInRuns": {
                    "description": "Number of runs this test case was executed in",
                    "type": "integer"
                  },
                  "extra": {
                    "description": "Extension point for arbitrary metadata",
                    "type": "object"
                  }
                },
                "additionalProperties": false
              },
              "extra": {
                "description": "Extension point for arbitrary metadata",
                "type": "object"
              }
            },
            "additionalProperties": false
          }
        },
        "environment": {
          "description": "Execution environment, system configuration, and build context",
          "type": "object",
          "properties": {
            "reportName": {
              "description": "Human-readable name for this report",
              "type": "string"
            },
            "appName": {
              "description": "Name of the application under test",
              "type": "string"
            },
            "appVersion": {
              "description": "Version of the application under test",
              "type": "string"
            },
            "buildId": {
              "description": "Unique identifier for the CI/CD build",
              "type": "string"
            },
            "buildName": {
              "description": "Name of the CI/CD build or pipeline",
              "type": "string"
            },
            "buildNumber": {
              "description": "Sequential build number",
              "type": "integer"
            },
            "buildUrl": {
              "description": "URL to the CI/CD build",
              "type": "string"
            },
            "repositoryName": {
              "description": "Name of the source code repository",
              "type": "string"
            },
            "repositoryUrl": {
              "description": "URL of the source code repository",
              "type": "string"
            },
            "commit": {
              "description": "Git commit SHA or VCS revision identifier",
              "type": "string"
            },
            "branchName": {
              "description": "Git branch or VCS branch name",
              "type": "string"
            },
            "osPlatform": {
              "description": "Operating system platform (e.g., 'linux', 'darwin', 'win32')",
              "type": "string"
            },
            "osRelease": {
              "description": "Operating system release version",
              "type": "string"
            },
            "osVersion": {
              "description": "Operating system version string",
              "type": "string"
            },
            "testEnvironment": {
              "description": "Logical test environment (e.g., 'staging', 'production')",
              "type": "string"
            },
            "shardId": {
              "description": "Shard or partition label identifying which part of a distributed run produced this document",
              "type": "string",
              "minLength": 1
            },
            "healthy": {
              "description": "Indicates if the run is considered healthy",
              "type": "boolean"
            },
            "extra": {
              "description": "Extension point for arbitrary metadata",
              "type": "object"
            }
          },
          "additionalProperties": false
        },
        "errors": {
          "description": "Errors associated with the test run rather than an individual test result",
          "type": "array",
          "minItems": 1,
          "items": {
            "description": "Details of a global error",
            "type": "object",
            "minProperties": 1,
            "properties": {
              "message": {
                "description": "Message associated with this global error",
                "type": "string"
              },
              "trace": {
                "description": "Stack trace associated with this global error",
                "type": "string"
              },
              "extra": {
                "description": "Extension point for arbitrary metadata",
                "type": "object"
              }
            },
            "additionalProperties": false
          }
        },
        "extra": {
          "description": "Extension point for arbitrary metadata",
          "type": "object"
        }
      },
      "additionalProperties": false
    },
    "insights": {
      "description": "Aggregated metrics computed across multiple test runs",
      "type": "object",
      "properties": {
        "passRate": {
          "description": "Overall pass rate with baseline comparison",
          "$ref": "#/definitions/metricDelta"
        },
        "failRate": {
          "description": "Overall fail rate with baseline comparison",
          "$ref": "#/definitions/metricDelta"
        },
        "flakyRate": {
          "description": "Overall flaky rate with baseline comparison",
          "$ref": "#/definitions/metricDelta"
        },
        "averageRunDuration": {
          "description": "Average run duration with baseline comparison",
          "$ref": "#/definitions/metricDelta"
        },
        "p95RunDuration": {
          "description": "95th percentile run duration with baseline comparison",
          "$ref": "#/definitions/metricDelta"
        },
        "averageTestDuration": {
          "description": "Average duration of test case executions with baseline comparison",
          "$ref": "#/definitions/metricDelta"
        },
        "runsAnalyzed": {
          "description": "Number of historical runs analyzed for insights",
          "type": "integer"
        },
        "extra": {
          "description": "Extension point for arbitrary metadata",
          "type": "object"
        }
      },
      "additionalProperties": false
    },
    "baseline": {
      "description": "Reference to a previous report used for comparison",
      "type": "object",
      "required": [ "reportId" ],
      "properties": {
        "reportId": {
          "description": "UUID of the baseline report",
          "type": "string",
          "format": "uuid",
          "minLength": 1
        },
        "timestamp": {
          "description": "Generation time of the baseline report",
          "type": "string",
          "format": "date-time"
        },
        "source": {
          "description": "Origin or location of the baseline report",
          "type": "string"
        },
        "buildNumber": {
          "description": "Build number of the baseline run",
          "type": "integer"
        },
        "buildName": {
          "description": "Build name of the baseline run",
          "type": "string"
        },
        "buildUrl": {
          "description": "URL to the baseline build",
          "type": "string",
          "format": "uri"
        },
        "commit": {
          "description": "Git commit SHA of the baseline run",
          "type": "string"
        },
        "extra": {
          "description": "Extension point for arbitrary metadata",
          "type": "object"
        }
      },
      "additionalProperties": false
    }
  },
  "additionalProperties": false,
  "definitions": {
    "metricDelta": {
      "description": "Metric value with baseline comparison",
      "type": "object",
      "properties": {
        "current": {
          "description": "Current metric value",
          "type": "number"
        },
        "baseline": {
          "description": "Baseline metric value for comparison",
          "type": "number"
        },
        "change": {
          "description": "Computed difference between current and baseline",
          "type": "number"
        }
      },
      "additionalProperties": false
    }
  }
}
```

---

## Appendix B - Test Identifier Generation (Informative)

Although `testId` (and the legacy `id` field) of a test object is OPTIONAL, producers that assign test identifiers SHOULD ensure that they are stable and deterministic across runs.

Producers SHOULD normalize input values (e.g., trimming whitespace and using consistent path separators) before generating deterministic identifiers.

CTRF RECOMMENDS deriving producer-generated `testId` values from stable test attributes such as:

- file path
- suite path
- test name

Producers MAY use the resulting canonical string directly. For example:

```text
tests/auth/login.test.ts::auth > login::user can log in
```

Producers MAY also derive a deterministic identifier from the canonical string, such as a UUID generated deterministically in accordance with [RFC9562], or a hash.

Stable input selection lets the same test case retain its `testId` across runs within the producer's documented scope. For parameterized tests, the scheme SHOULD distinguish case-defining parameter combinations as described in Section 9.2. Stable framework identifiers or explicit case keys MAY be used instead of name- and path-based generation; no particular algorithm or serialization of parameter values is required.

When generating deterministic test identifiers, producers SHOULD:

- Use a consistent ordering of input components.
- Use a fixed delimiter between components.
- Normalize string inputs (e.g., case, path separators) consistently.

When UUID version 5 is used, the namespace UUID is intentionally not fixed by this specification.

Note: `testId` accepts any string format. Producers MAY use other deterministic schemes provided the output is stable for a given test case.

---

## Appendix C - Metrics Reference (Informative)

This appendix defines the standard metrics used by CTRF when computing insights at both the run-level and test-level.
These definitions are informative, not normative.
Consumers MAY compute additional metrics or use different historical windows, but SHOULD follow these definitions when computing standard CTRF metrics to ensure consistency across tools.

A metric is a quantitative measurement derived from one or more test runs.
Metrics may represent proportions (percentage metrics) or raw numerical values (absolute metrics).

The selection of runs, time windows, and statistical methods used to compute metrics is implementation-defined.

### C.1. Run-Level Metrics

Run-level metrics are computed using all test case results from all runs in consideration.
These metrics are typically generated by consumers that analyze multiple CTRF documents.

#### C.1.1. `passRate`

**Description:**
The proportion of test cases that completed with status `passed` out of all test cases executed across the analyzed runs.

**Type:** Percentage metric (0-1).

#### C.1.2. `failRate`

**Description:**
The proportion of test cases that completed with status `failed` out of all test cases executed across the analyzed runs.

**Type:** Percentage metric (0-1).

#### C.1.3. `flakyRate`

**Description:**
The proportion of test cases that were flaky across the analyzed runs.

A test case is considered flaky only if:

- Its final recorded status is `passed`, and
- It encountered one or more failed attempts before passing.

Retries that never pass (test cases whose final status is `failed`) do not count toward flakiness.

**Type:** Percentage metric (0-1).

#### C.1.4. `averageRunDuration`

**Description:**
The average total duration of all considered test runs.

**Type:** Absolute metric (milliseconds).

#### C.1.5. `p95RunDuration`

**Description:**
The 95th percentile of run durations across all analyzed runs.

**Type:** Absolute metric (milliseconds).

#### C.1.6. `averageTestDuration`

**Description:**
The average duration of all test executions across the analyzed runs.

**Type:** Absolute metric (milliseconds).

### C.2. Test-Level Metrics

Test-level metrics are computed using all executions of a single test case across analyzed runs.
These metrics characterize long-term stability and performance of individual test cases.

#### C.2.1. `passRate`

**Description:**
The proportion of runs in which this test case ended with status `passed`.

**Type:** Percentage metric (0-1).

#### C.2.2. `failRate`

**Description:**
The proportion of runs in which this test case ended with status `failed`.

**Type:** Percentage metric (0-1).

#### C.2.3. `flakyRate`

**Description:**
The proportion of runs in which this test case was flaky.

A test case is flaky if its final status was `passed` but it experienced one or more failed attempts.

**Type:** Percentage metric (0-1).

#### C.2.4. `averageTestDuration`

**Description:**
The average duration of all attempts of this specific test case across analyzed runs.

**Type:** Absolute metric (milliseconds).

#### C.2.5. `p95TestDuration`

**Description:**
The 95th percentile duration of all executions of this specific test case.

**Type:** Absolute metric (milliseconds).

#### C.2.6. `executedInRuns`

**Description:**
The total number of runs in which this test case appeared.

**Type:** Absolute metric (integer).

### C.3. Percentage Metrics

Percentage metrics represent proportions using fractional values between 0 and 1, not percentages from 0 to 100.

**Examples:**

- `0.25` → 25%
- `1.0` → 100%
- `0` → 0%

### C.4. Absolute Metrics

Absolute metrics represent raw counts or durations.
CTRF uses milliseconds for all duration metrics.

Examples include:

- durations (e.g., `averageTestDuration`)
- counts (e.g., `executedInRuns`)
- percentiles represented as numeric values in milliseconds

---

## Appendix D - Example Documents (Informative)

The examples in this appendix are illustrative and MAY omit fields that are OPTIONAL in the specification.

All examples in this appendix are valid against the CTRF JSON Schema in Appendix A.

Examples are illustrative and omit fields not relevant to the scenario being demonstrated.

Metrics shown are illustrative and may not reflect exact counts implied by the example data.

See Sections 5-18 for normative definitions of the objects shown below.

### D.1. Minimal CTRF Document

This example shows the smallest valid CTRF document.

It includes:

- required top-level fields
- required `results` object
- minimal `tool`, `summary`, and `tests` data

```json title="Minimal CTRF document"
{
  "reportFormat": "CTRF",
  "specVersion": "0.4.0",
  "results": {
    "tool": {
      "name": "example-runner"
    },
    "summary": {
      "tests": 1,
      "passed": 1,
      "failed": 0,
      "skipped": 0,
      "pending": 0,
      "other": 0,
      "start": 1700000000000,
      "stop": 1700000001000
    },
    "tests": [
      {
        "name": "example test",
        "status": "passed",
        "duration": 1000
      }
    ]
  }
}
```

### D.2. CTRF Document with Retries

This example demonstrates how CTRF represents previous attempts and flaky test cases.

It includes:

- multiple test cases
- previous attempts recorded in `retryAttempts`
- a test case that fails initially and passes on retry
- a flaky test case indicated by `flaky: true`
- a final test case status of `passed` after retries
- a global teardown error reported separately from passing test results

```json title="CTRF document with retries"
{
  "reportFormat": "CTRF",
  "specVersion": "0.4.0",
  "results": {
    "tool": {
      "name": "example-runner",
      "version": "1.0.0"
    },
    "summary": {
      "tests": 2,
      "passed": 2,
      "failed": 0,
      "pending": 0,
      "skipped": 0,
      "other": 0,
      "flaky": 1,
      "start": 1609459200000,
      "stop": 1609459210000
    },
    "tests": [
      {
        "name": "stable test",
        "status": "passed",
        "duration": 150
      },
      {
        "name": "flaky test",
        "status": "passed",
        "duration": 140,
        "flaky": true,
        "retries": 2,
        "retryAttempts": [
          {
            "attempt": 1,
            "status": "failed",
            "duration": 120,
            "message": "Service should be ready",
            "assertionFailures": [
              {
                "expected": "ready",
                "actual": "starting"
              }
            ],
            "rawStatus": "FAIL"
          },
          {
            "attempt": 2,
            "status": "failed",
            "duration": 130,
            "message": "Connection timeout",
            "rawStatus": "TIMED_OUT"
          }
        ]
      }
    ],
    "errors": [
      {
        "message": "Shared teardown failed",
        "trace": "Error: Database cleanup failed\n    at cleanup.js:24:5"
      }
    ]
  }
}
```

### D.3. CTRF Document with Diagnostics

This example demonstrates how CTRF represents diagnostic information when a test case fails.

It includes:

- failure message, stack trace and a structured assertion comparison
- stdout and stderr output
- a base64-encoded screenshot string
- file-based attachments

```json title="CTRF document with diagnostics"
{
  "reportFormat": "CTRF",
  "specVersion": "0.4.0",
  "results": {
    "tool": {
      "name": "example-runner",
      "version": "3.0.0"
    },
    "summary": {
      "tests": 1,
      "passed": 0,
      "failed": 1,
      "skipped": 0,
      "pending": 0,
      "other": 0,
      "start": 1700000100000,
      "stop": 1700000102500
    },
    "tests": [
      {
        "name": "fails with diagnostics",
        "status": "failed",
        "duration": 2500,
        "message": "Expected status code 200 but received 500",
        "trace": "AssertionError: Expected 200\n    at api.test.js:42:13",
        "stdout": [
          "Starting API test",
          "Sending request to /health"
        ],
        "stderr": [
          "Received unexpected response"
        ],
        "assertionFailures": [
          {
            "expected": "200",
            "actual": "500"
          }
        ],
        "screenshot": "iVBORw0KGgoAAAANSUhEUgAAAAUA",
        "attachments": [
          {
            "name": "response-body.json",
            "contentType": "application/json",
            "path": "artifacts/response-body.json"
          },
          {
            "name": "server-log.txt",
            "contentType": "text/plain",
            "path": "artifacts/server-log.txt"
          }
        ]
      }
    ]
  }
}
```

### D.4. CTRF Document with Insights and Baseline

This example demonstrates how CTRF represents derived insights computed across multiple runs and how a baseline is referenced for comparison.

It includes:

- run-level insights
- test-level insights
- metrics expressed using `metricDelta`
- a baseline report reference used for comparison
- insights computed across multiple historical runs

```json title="CTRF document with insights and baseline"
{
  "reportFormat": "CTRF",
  "specVersion": "0.4.0",
  "reportId": "7c4e1c20-7c89-4f30-9b52-1f6f9d6b8f21",
  "results": {
    "tool": {
      "name": "example-runner",
      "version": "4.0.0"
    },
    "summary": {
      "tests": 2,
      "passed": 1,
      "failed": 1,
      "skipped": 0,
      "pending": 0,
      "other": 0,
      "start": 1700000200000,
      "stop": 1700000204000
    },
    "tests": [
      {
        "id": "c6c9f8c0-8b5e-5f7a-9e2d-3c91f8a7d7c1",
        "name": "login succeeds",
        "status": "passed",
        "duration": 1200,
        "insights": {
          "passRate": {
            "current": 0.9,
            "baseline": 0.85,
            "change": 0.05
          },
          "averageTestDuration": {
            "current": 1100,
            "baseline": 1000,
            "change": 100
          },
          "executedInRuns": 10
        }
      },
      {
        "id": "1e2d4a40-92a4-5d3f-9e3d-3a77fbc2c123",
        "name": "login fails with invalid credentials",
        "status": "failed",
        "duration": 1800,
        "insights": {
          "failRate": {
            "current": 0.4,
            "baseline": 0.2,
            "change": 0.2
          },
          "flakyRate": {
            "current": 0.1
          },
          "executedInRuns": 10
        }
      }
    ]
  },
  "insights": {
    "passRate": {
      "current": 0.5,
      "baseline": 0.7,
      "change": -0.2
    },
    "failRate": {
      "current": 0.5,
      "baseline": 0.3,
      "change": 0.2
    },
    "averageRunDuration": {
      "current": 4000,
      "baseline": 3500,
      "change": 500
    },
    "runsAnalyzed": 10
  },
  "baseline": {
    "reportId": "2f8c9a90-3e1a-4c3d-9b3a-8f0a9c123456",
    "source": "main branch - previous stable build",
    "buildNumber": 142
  }
}
```

### D.5. Comprehensive CTRF Document

This example demonstrates a comprehensive CTRF document that exercises most features of the specification.

It includes:

- tool metadata and versioning
- summary statistics and timing data
- multiple test cases
- retries and flaky test case behavior
- diagnostic information (messages, traces, stdout, stderr)
- multiple assertion failures with individual comparisons and diagnostics
- a global error reported independently of test results
- base64-encoded screenshots
- file-based attachments
- execution environment metadata
- run-level and test-level insights
- baseline reference data
- use of `extra` extension objects at multiple levels

```json title="Comprehensive CTRF document"
{
  "reportFormat": "CTRF",
  "specVersion": "0.4.0",
  "reportId": "9d2c6a10-3f7a-4e22-9a8f-1a2b3c4d5e6f",
  "runId": "run-2025-11-24-pr-123",
  "timestamp": "2025-11-24T12:00:00Z",
  "generatedBy": "example-ci",
  "extra": {
    "myorg.ci": {
      "pipelineStage": "e2e",
      "trigger": "pull_request"
    }
  },
  "results": {
    "tool": {
      "name": "example-runner",
      "version": "3.5.0",
      "extra": {
        "myorg.ci": {
          "plugins": [
            "retry",
            "screenshots",
            "video"
          ]
        }
      }
    },
    "summary": {
      "tests": 3,
      "passed": 2,
      "failed": 1,
      "pending": 0,
      "skipped": 0,
      "other": 0,
      "flaky": 1,
      "suites": 2,
      "start": 1609459200000,
      "stop": 1609459220000,
      "duration": 20000
    },
    "tests": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "testId": "auth-login-user-can-login",
        "executionId": "2cf7e0b4-ea0c-4ef4-a18a-b9d6f6f0e100",
        "name": "user can login",
        "status": "passed",
        "duration": 3500,
        "start": 1609459200000,
        "stop": 1609459203500,
        "suite": [
          "Authentication",
          "Login"
        ],
        "type": "e2e",
        "tags": [
          "smoke",
          "critical"
        ],
        "labels": {
          "priority": "P1",
          "severity": 2,
          "automated": true,
          "externalId": 45678,
          "owners": [
            "qa",
            "platform"
          ],
          "category": [
            "smoke",
            "staging"
          ]
        },
        "filePath": "tests/auth/login.test.js",
        "browser": "chromium",
        "threadId": "worker-1",
        "insights": {
          "passRate": {
            "current": 1.0,
            "baseline": 0.95,
            "change": 0.05
          },
          "averageTestDuration": {
            "current": 3500,
            "baseline": 3200,
            "change": 300
          },
          "executedInRuns": 15
        }
      },
      {
        "id": "550e8400-e29b-41d4-a716-446655440001",
        "testId": "checkout-user-can-checkout",
        "executionId": "2cf7e0b4-ea0c-4ef4-a18a-b9d6f6f0e101",
        "attemptId": "48c3f90b-95a9-4c13-a42f-0888bb0b1002",
        "name": "user can checkout",
        "status": "passed",
        "duration": 5200,
        "start": 1609459208700,
        "stop": 1609459213900,
        "suite": [
          "Checkout"
        ],
        "type": "e2e",
        "tags": [
          "smoke"
        ],
        "labels": {
          "priority": "P2",
          "severity": 3,
          "automated": true,
          "externalId": 45679
        },
        "filePath": "tests/checkout/checkout.test.js",
        "browser": "chromium",
        "threadId": "worker-2",
        "flaky": true,
        "retries": 1,
        "retryAttempts": [
          {
            "attempt": 1,
            "attemptId": "48c3f90b-95a9-4c13-a42f-0888bb0b1001",
            "status": "failed",
            "duration": 5100,
            "start": 1609459203500,
            "stop": 1609459208600,
            "threadId": "worker-1",
            "message": "Payment gateway timeout",
            "trace": "Error: Payment gateway timeout\n    at processPayment (payment.js:23:10)",
            "attachments": [
              {
                "attachmentId": "72d531af-9d77-4f3b-bf67-0d8ec26c2001",
                "name": "attempt-1-screenshot.png",
                "contentType": "image/png",
                "path": "/artifacts/retry-1.png"
              }
            ],
            "rawStatus": "TIMED_OUT"
          }
        ],
        "insights": {
          "passRate": {
            "current": 1.0,
            "baseline": 0.9,
            "change": 0.1
          },
          "flakyRate": {
            "current": 0.2,
            "baseline": 0.3,
            "change": -0.1
          },
          "executedInRuns": 15
        }
      },
      {
        "id": "550e8400-e29b-41d4-a716-446655440002",
        "testId": "admin-dashboard-loads",
        "executionId": "2cf7e0b4-ea0c-4ef4-a18a-b9d6f6f0e102",
        "name": "admin dashboard loads",
        "status": "failed",
        "duration": 8000,
        "start": 1609459213900,
        "stop": 1609459221900,
        "suite": [
          "Admin",
          "Dashboard"
        ],
        "type": "e2e",
        "tags": [
          "regression"
        ],
        "labels": {
          "priority": "P3",
          "severity": 2,
          "automated": true,
          "externalId": 45677
        },
        "filePath": "tests/admin/dashboard.test.js",
        "line": 42,
        "browser": "chromium",
        "threadId": "worker-1",
        "message": "Two dashboard assertions failed",
        "trace": "Error: Two dashboard assertions failed\n    at Object.<anonymous> (dashboard.test.js:42:5)",
        "assertionFailures": [
          {
            "message": "Metrics should be visible",
            "trace": "Error: Metrics should be visible\n    at dashboard.test.js:42:5",
            "expected": "visible",
            "actual": "hidden"
          },
          {
            "message": "Dashboard title should match",
            "trace": "Error: Dashboard title should match\n    at dashboard.test.js:43:5",
            "expected": "Dashboard",
            "actual": "Loading"
          }
        ],
        "snippet": "await expect.soft(page.locator('.dashboard-metrics')).toBeVisible();\nawait expect.soft(page.locator('.dashboard-title')).toHaveText('Dashboard');",
        "screenshot": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==",
        "stdout": [
          "Loading admin dashboard",
          "Checking authentication"
        ],
        "stderr": [
          "Warning: Slow network detected",
          "Error: Timeout waiting for .dashboard-metrics"
        ],
        "attachments": [
          {
            "attachmentId": "72d531af-9d77-4f3b-bf67-0d8ec26c2002",
            "name": "failure-screenshot.png",
            "contentType": "image/png",
            "path": "/artifacts/screenshots/admin-dashboard-fail.png"
          },
          {
            "attachmentId": "72d531af-9d77-4f3b-bf67-0d8ec26c2003",
            "name": "trace.zip",
            "contentType": "application/zip",
            "path": "/artifacts/traces/admin-dashboard.trace.zip"
          },
          {
            "attachmentId": "72d531af-9d77-4f3b-bf67-0d8ec26c2004",
            "name": "video.webm",
            "contentType": "video/webm",
            "path": "/artifacts/videos/admin-dashboard.webm"
          }
        ],
        "parameters": {
          "userRole": "admin",
          "environment": "staging"
        },
        "steps": [
          {
            "name": "Navigate to dashboard",
            "status": "passed"
          },
          {
            "name": "Wait for metrics",
            "status": "failed"
          }
        ],
        "insights": {
          "passRate": {
            "current": 0.0,
            "baseline": 0.8,
            "change": -0.8
          },
          "executedInRuns": 15
        }
      }
    ],
    "errors": [
      {
        "message": "Worker cleanup failed",
        "trace": "Error: Worker cleanup failed\n    at worker.js:18:5"
      }
    ],
    "environment": {
      "reportName": "PR #123 E2E Tests",
      "appName": "example-app",
      "appVersion": "2.5.0",
      "buildId": "build-456",
      "buildName": "PR #123",
      "buildNumber": 456,
      "buildUrl": "https://ci.example.com/builds/456",
      "repositoryName": "example-app",
      "repositoryUrl": "https://github.com/example/example-app",
      "commit": "a1b2c3d4e5f6",
      "branchName": "feature/new-dashboard",
      "shardId": "shard-1",
      "osPlatform": "linux",
      "osRelease": "5.10.0",
      "osVersion": "Ubuntu 20.04",
      "testEnvironment": "staging",
      "healthy": false,
      "extra": {
        "myorg.ci": {
          "nodeVersion": "18.0.0",
          "region": "us-west-2"
        }
      }
    },
    "extra": {
      "myorg.ci": {
        "shardIndex": 1,
        "totalShards": 4
      }
    }
  },
  "insights": {
    "passRate": {
      "current": 0.67,
      "baseline": 0.85,
      "change": -0.18
    },
    "failRate": {
      "current": 0.33,
      "baseline": 0.15,
      "change": 0.18
    },
    "flakyRate": {
      "current": 0.33,
      "baseline": 0.2,
      "change": 0.13
    },
    "averageRunDuration": {
      "current": 20000,
      "baseline": 18000,
      "change": 2000
    },
    "p95RunDuration": {
      "current": 22000,
      "baseline": 20000,
      "change": 2000
    },
    "averageTestDuration": {
      "current": 5567,
      "baseline": 5100,
      "change": 467
    },
    "runsAnalyzed": 10
  },
  "baseline": {
    "reportId": "2f8c9a90-3e1a-4c3d-9b3a-8f0a9c123456",
    "timestamp": "2025-11-23T12:00:00Z",
    "source": "main",
    "buildNumber": 442,
    "buildName": "Nightly Build",
    "buildUrl": "https://ci.example.com/builds/442",
    "commit": "f6e5d4c3b2a1",
    "extra": {
      "myorg.ci": {
        "branch": "main"
      }
    }
  }
}
```

### D.6. CTRF Document with Namespaced Extra Objects

This example demonstrates how producers SHOULD use namespaced extension keys within `extra` objects, grouping related fields under a single key as an object value, and using the same namespace prefix consistently across all `extra` objects in the document.

Two producers contribute extensions in this example:

- `myorg.ci` (the CI system) contributes extensions at the top level and within `results`, `summary`, and individual test objects — using the `myorg.ci` namespace key consistently throughout.
- `acme.test-management` (a test management integration) contributes extensions within individual test objects only — using the `acme.test-management` namespace key consistently.

The `ctrf.` and `ctrf/` namespace prefixes are reserved for CTRF-defined extensions and MUST NOT be used by other producers.

```json title="CTRF document with namespaced extra objects"
{
  "reportFormat": "CTRF",
  "specVersion": "0.4.0",
  "extra": {
    "myorg.ci": {
      "pipeline": {
        "stage": "e2e",
        "triggerEvent": "pull_request",
        "region": "us-east-1"
      }
    }
  },
  "results": {
    "tool": {
      "name": "example-runner",
      "version": "2.0.0"
    },
    "summary": {
      "tests": 2,
      "passed": 1,
      "failed": 1,
      "skipped": 0,
      "pending": 0,
      "other": 0,
      "start": 1700000000000,
      "stop": 1700000005000,
      "extra": {
        "myorg.ci": {
          "retryBudgetUsed": 2,
          "retryBudgetTotal": 10
        }
      }
    },
    "tests": [
      {
        "name": "checkout flow completes",
        "status": "passed",
        "duration": 2000,
        "extra": {
          "myorg.ci": {
            "featureFlag": "new-checkout-ui"
          },
          "acme.test-management": {
            "issueKey": "SHOP-1234",
            "testCycleName": "Sprint 42 Regression"
          }
        }
      },
      {
        "name": "payment fails gracefully",
        "status": "failed",
        "duration": 3000,
        "message": "Expected error banner to be visible",
        "extra": {
          "myorg.ci": {
            "featureFlag": "new-payment-ui"
          },
          "acme.test-management": {
            "issueKey": "SHOP-1235",
            "testCycleName": "Sprint 42 Regression"
          }
        }
      }
    ],
    "extra": {
      "myorg.ci": {
        "deploymentId": "deploy-abc123",
        "environment": "staging"
      }
    }
  }
}
```


### D.7. Parameterized Test Cases

These cases share the same test logic and display name but have different case-defining inputs. The producer supplies distinct stable case keys; CTRF does not require deriving identifiers from the displayed parameter values. A retry of either case would retain its `testId` and coordinated `executionId`.

This example matches `examples/parameterized-cases.json`.

```json title="Parameterized test cases"
{
  "reportFormat": "CTRF",
  "specVersion": "0.4.0",
  "runId": "example-parameterized-run",
  "results": {
    "tool": {
      "name": "example-runner"
    },
    "summary": {
      "tests": 2,
      "passed": 2,
      "failed": 0,
      "skipped": 0,
      "pending": 0,
      "other": 0,
      "start": 1700000000000,
      "stop": 1700000000020
    },
    "tests": [
      {
        "name": "login",
        "testId": "login-case-alice",
        "executionId": "login-execution-alice",
        "status": "passed",
        "duration": 10,
        "parameters": {
          "username": "alice"
        }
      },
      {
        "name": "login",
        "testId": "login-case-bob",
        "executionId": "login-execution-bob",
        "status": "passed",
        "duration": 10,
        "parameters": {
          "username": "bob"
        }
      }
    ]
  }
}
```


### D.8. Coordinated Retry Reports

A coordinator executes cases A and B. A passes; B fails. It then starts another process to retry only B, which passes. The two raw process reports are retained unchanged, and the coordinator produces a third, merged report.

All three documents share one `runId` and have distinct `reportId` values. Case B retains one `testId` and `executionId` across processes; each attempt has its own `attemptId`. The merged result preserves those attempt identities.

The merged report’s provenance lists the two raw reports as its direct inputs. It records their contribution without claiming completeness or supersession. A subsequent report derived only from this merged document would reference the merged document, rather than copying its input list.

The raw reports contain the attempts observed by each process. The retry process need not repeat history it did not observe; its optional `retries`, `retryAttempts` and `flaky` fields are omitted here. The coordinator knows the relationship between the attempts and records that history in the merged report.

The merged report contains two test results, rather than the three entries obtained by concatenating the raw reports. Case B's final duration is 150 ms, with the earlier 200 ms attempt in history, rather than a summed duration of 350 ms. It is flaky because it passed after a failed attempt.

These are alternative views of the same coordinated execution, not three independent runs. Ingesting both raw reports and their merged result as independent results would double-count the attempts. Core CTRF does not yet standardize artifact-selection or merge-completeness metadata; schema validity alone does not establish that all expected inputs were supplied.

Each block below matches its named standalone example.

`examples/coordinated-retry-initial.json`:

```json title="Initial process report"
{
  "reportFormat": "CTRF",
  "specVersion": "0.4.0",
  "reportId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "runId": "coordinated-example-run",
  "results": {
    "tool": {
      "name": "example-orchestrator"
    },
    "summary": {
      "tests": 2,
      "passed": 1,
      "failed": 1,
      "skipped": 0,
      "pending": 0,
      "other": 0,
      "start": 1700000000000,
      "stop": 1700000000300
    },
    "tests": [
      {
        "name": "case A",
        "testId": "case-a",
        "executionId": "execution-a",
        "attemptId": "11111111-1111-4111-8111-111111111111",
        "status": "passed",
        "duration": 100,
        "start": 1700000000000,
        "stop": 1700000000100
      },
      {
        "name": "case B",
        "testId": "case-b",
        "executionId": "execution-b",
        "attemptId": "22222222-2222-4222-8222-222222222222",
        "status": "failed",
        "duration": 200,
        "start": 1700000000100,
        "stop": 1700000000300,
        "message": "Expected response was unavailable"
      }
    ]
  }
}
```

`examples/coordinated-retry-rerun.json`:

```json title="Retry process report"
{
  "reportFormat": "CTRF",
  "specVersion": "0.4.0",
  "reportId": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
  "runId": "coordinated-example-run",
  "results": {
    "tool": {
      "name": "example-orchestrator"
    },
    "summary": {
      "tests": 1,
      "passed": 1,
      "failed": 0,
      "skipped": 0,
      "pending": 0,
      "other": 0,
      "start": 1700000000400,
      "stop": 1700000000550
    },
    "tests": [
      {
        "name": "case B",
        "testId": "case-b",
        "executionId": "execution-b",
        "attemptId": "33333333-3333-4333-8333-333333333333",
        "status": "passed",
        "duration": 150,
        "start": 1700000000400,
        "stop": 1700000000550
      }
    ]
  }
}
```

`examples/coordinated-retry-merged.json`:

```json title="Merged coordinated retry report"
{
  "reportFormat": "CTRF",
  "specVersion": "0.4.0",
  "reportId": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
  "runId": "coordinated-example-run",
  "results": {
    "tool": {
      "name": "example-orchestrator"
    },
    "summary": {
      "tests": 2,
      "passed": 2,
      "failed": 0,
      "skipped": 0,
      "pending": 0,
      "other": 0,
      "start": 1700000000000,
      "stop": 1700000000550,
      "flaky": 1
    },
    "tests": [
      {
        "name": "case A",
        "testId": "case-a",
        "executionId": "execution-a",
        "attemptId": "11111111-1111-4111-8111-111111111111",
        "status": "passed",
        "duration": 100,
        "start": 1700000000000,
        "stop": 1700000000100
      },
      {
        "name": "case B",
        "testId": "case-b",
        "executionId": "execution-b",
        "attemptId": "33333333-3333-4333-8333-333333333333",
        "status": "passed",
        "duration": 150,
        "start": 1700000000400,
        "stop": 1700000000550,
        "retries": 1,
        "flaky": true,
        "retryAttempts": [
          {
            "attempt": 1,
            "attemptId": "22222222-2222-4222-8222-222222222222",
            "status": "failed",
            "duration": 200,
            "start": 1700000000100,
            "stop": 1700000000300,
            "message": "Expected response was unavailable"
          }
        ]
      }
    ]
  },
  "provenance": {
    "inputs": [
      {
        "reportId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
      },
      {
        "reportId": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb"
      }
    ]
  }
}
```
