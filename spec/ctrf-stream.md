# CTRF Stream Specification

## Common Test Report Format Streaming Companion

**Version:** 0.4.0
(This version corresponds directly to the CTRF Stream `streamVersion` field.)

**Date:** 2026-12-19

**Status:** Working Draft

**Author:** Matthew Poulton-White (@ma11hewthomas)

**License:** MIT

> ⚠️ **Pre-1.0 Notice**\
> CTRF is currently in pre-1.0 development.\
> While the overall structure is stabilizing, field semantics and constraints
> may still change based on feedback. Consumers SHOULD treat versions below 1.0.0
> as evolving.

---

## Abstract

CTRF Stream is the JSON Lines event format for reporting test execution as it happens across tools, languages, and platforms. It shares CTRF’s data model and release version, enabling live observation and construction of CTRF reports when the required data is available. This specification defines event structures, field semantics, lifecycle rules, and conformance requirements. A normative per-record JSON Schema is provided in Appendix A.

---

## Status of This Document

This document is a Working Draft and reflects pre-1.0 versions of CTRF.
Implementers should expect potential changes between releases until CTRF 1.0.0
is published.

---

## Normative References

**[RFC2119]** Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997.\
<https://www.rfc-editor.org/rfc/rfc2119>

**[RFC8174]** Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14, RFC 8174, May 2017.\
<https://www.rfc-editor.org/rfc/rfc8174>

**[RFC3339]** Klyne, G., Newman, C., "Date and Time on the Internet: Timestamps", RFC 3339, July 2002.\
<https://www.rfc-editor.org/rfc/rfc3339>

**[RFC8259]** Bray, T., Ed., "The JavaScript Object Notation (JSON) Data Interchange Format", STD 90, RFC 8259, December 2017.\
<https://www.rfc-editor.org/rfc/rfc8259>

**[SemVer]** Preston-Werner, T., "Semantic Versioning 2.0.0", June 2013.\
<https://semver.org>

**[CTRF]** Common Test Report Format Specification.\
[CTRF Specification](ctrf.md)

---

## Informative References

**[JSON Lines]** JSON Lines text format.\
<https://jsonlines.org>

## Table of Contents

- [1. Introduction (Informative)](#1-introduction-informative)
- [2. Design Principles (Informative)](#2-design-principles-informative)
- [3. Terminology](#3-terminology)
- [4. Relationship to CTRF](#4-relationship-to-ctrf)
- [5. Overall Stream Structure](#5-overall-stream-structure)
- [6. Common Event Envelope (Informative)](#6-common-event-envelope-informative)
- [7. Event Types](#7-event-types)
- [8. Report Construction](#8-report-construction)
- [9. Final CTRF Reports](#9-final-ctrf-reports)
- [10. Versioning](#10-versioning)
- [11. Conformance Requirements](#11-conformance-requirements)
- [12. Security Considerations](#12-security-considerations)
- [13. IANA Considerations](#13-iana-considerations)
- [Appendix A - CTRF Stream Event JSON Schema (Normative)](#appendix-a---ctrf-stream-event-json-schema-normative)
- [Appendix B - Example Streams (Informative)](#appendix-b---example-streams-informative)

---

## 1. Introduction (Informative)

Test frameworks commonly produce a final report after execution completes. CTRF Stream provides a standard way to observe test execution while it is in progress, complementing the final CTRF report.

This document defines:

- a UTF-8 JSON Lines serialization
- event structures, required and optional fields
- test execution and attempt lifecycles, including retries
- output, attachments, and run-level errors
- record ordering and producer and consumer conformance rules

The JSON Schema in Appendix A is normative for individual event records. This specification additionally defines serialization and cross-record requirements.

---

## 2. Design Principles (Informative)

CTRF Stream is an interoperable companion to the final CTRF report. The following principles explain its structure and event model.

These principles are informative and do not impose additional conformance requirements beyond those defined elsewhere in this document.

### 2.1. Final Report Authority

The final CTRF report remains the authoritative artifact for completed test results. Stream events support live observation and report construction when the required data is available.

### 2.2. Parallel Execution

Test execution may be sequential or parallel. Stream supports observing overlapping test activity.

### 2.3. Record Order

Emission order and execution order are distinct, particularly when tests run in parallel.

### 2.4. Independently Useful Attempt Outcomes

Attempt outcomes are independently useful observations. Consumers can interpret an outcome without having observed when the attempt started.

---

## 3. Terminology

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are to be interpreted as described in [RFC2119] and [RFC8174] only when they appear in uppercase.

Shared terms retain the meanings defined by CTRF [CTRF], including its [terminology](ctrf.md#3-terminology) and [identity model](ctrf.md#49-identity-model). The following definitions describe their use in Stream and introduce Stream-specific terms.

**Stream:**
An ordered sequence of JSON Lines event records from one producer session.

**Event:**
An observation reported as a JSON object.

**Record:**
One event serialized as a complete JSON object on one physical line.

**Producer:**
A tool, system, or process that emits Stream records. It may receive events from multiple runners, workers, or shards.

**Consumer:**
A tool, system, or process that reads and interprets Stream records.

**Logical Run:**
A run as defined by CTRF. It may span multiple streams and reports.

**Execution:**
The execution lifecycle of one test case within a run, including its initial attempt and any retries, as defined by the CTRF Identity Model.

**Attempt:**
An individual try of a test case within an execution, whether the initial attempt or a retry.

**Complete Stream:**
A producer session that has been explicitly opened and closed. Completion does not establish validity, successful test outcomes, or completeness of the coordinated run.

**Incomplete Stream:**
A producer session whose closure has not been observed.

**Invalid Stream:**
A stream that violates a mandatory requirement of this specification.

---

## 4. Relationship to CTRF

CTRF Stream complements the final CTRF report, which remains the authoritative artifact for completed test results.

CTRF and CTRF Stream share one release version, with separate specifications and schemas. `streamVersion` identifies the event contract; `specVersion` identifies the report contract from that release.

Properties borrowed from CTRF retain their meanings, types and constraints. Section 7 links to their CTRF definitions and specifies event-specific requiredness, placement and behavior. Extensions follow the [CTRF extension model](ctrf.md#46-extension-mechanism).

A stream can support construction of a CTRF report when the required data is available. Stream completion alone does not guarantee that a complete report can be reconstructed.

---

## 5. Overall Stream Structure

A conforming CTRF Stream MUST satisfy both the record-level and stream-level requirements defined in this section.

### 5.1. JSON Lines Encoding

A CTRF Stream uses the UTF-8 JSON Lines serialization defined below. Producers
may deliver it through a file, standard output, or another mechanism. A CTRF
Stream MUST contain only CTRF Stream event records. [JSON Lines] provides
background on the format.

- Each record MUST be one complete, syntactically valid JSON object as defined in [RFC8259], on one physical line.
- Records MUST be separated by a line feed (`LF`, U+000A).
- A producer MUST NOT pretty-print records or emit blank lines.
- Newline characters inside string values MUST be JSON-escaped.
- A producer SHOULD terminate every record, including the final record, with a line feed so live consumers can process events promptly.
- A producer SHOULD flush each event as soon as practical.

A trailing line feed allows a live consumer to process the final record without waiting for the stream to close. Its absence does not make an otherwise complete final JSON object malformed.

### 5.2. Event Record Structure

Each decoded record MUST contain exactly one event object defined in Section 7 (Event Types).

Every event MUST satisfy the property requirements in its Section 7 event definition. When the logical run identifier is known, producers SHOULD include the same `runId` on every event.

Fields not defined for the event type MUST NOT appear outside `extra`. Consumers MUST reject event records containing unknown fields outside `extra`.

### 5.3. Record Emission Order

Records appear in the order they are emitted to the stream. A producer session MUST begin with exactly one `stream.started` record. A normally completed session MUST end with exactly one `stream.finished` record. A producer MUST NOT emit another opening record, more than one closing record, or any record after closure. Concatenating complete sessions does not form one conforming stream.

A stream MAY contain overlapping test executions. Multiple `attempt.started` events MAY be emitted before related `attempt.finished` events, and attempt events MAY be interleaved when tests execute in parallel.

Events from parallel workers MAY be written to the same stream, but writes MUST be serialized so that records do not overlap at the byte level.

Record order represents emission order only. It does not imply test declaration order, execution nesting, or chronological ordering across workers. Consumers MUST NOT reorder events using `timestamp`.

### 5.4. Execution and Attempt Identity

CTRF Stream uses the [CTRF identity model](ctrf.md#49-identity-model):

- `testId` identifies a test case across runs within the producer's documented scope.
- `executionId` identifies one execution of that case, including its initial attempt and any retries.
- `attemptId` identifies an individual attempt within the execution.
- `attempt` records its original sequence number: 1 for the initial attempt, followed by retries.

Retries retain the same `executionId` and have distinct attempt identities when supplied. Independent executions use different `executionId` values, even when they share a `testId`.

Attempt numbers describe execution order, not event emission order. A stream may contain only part of the attempt history, so observed numbers may start above 1 or contain gaps.

Section 7 defines identity constraints and which fields each event requires. Section 5.5 defines validation.

### 5.5. Validation

A conforming stream MUST satisfy the record schema in Appendix A and the serialization, identity and lifecycle requirements of this specification. Validating individual records alone does not establish stream conformance. Consumers MUST report boundary, ordering, identity and lifecycle violations as invalid.

Consumers MUST NOT infer missing identities or retry relationships from test names, `testId`, timestamps or emission order alone.

A stream without `stream.finished` is incomplete. Valid records from an incomplete stream remain usable, but consumers MUST NOT infer successful completion. Consumers MUST NOT claim complete-stream conformance for an invalid or incomplete stream.

At end-of-input, consumers MUST accept an otherwise valid final record with or without a trailing line feed.

### 5.6. Execution Timing

Execution boundaries describe the scope observed by the producer, such as a shard or an unsharded invocation. Streams sharing a `runId` may describe different execution scopes.

Observation timestamps indicate when events were observed; execution boundaries indicate when execution occurred. Attempt durations may differ from wall-clock elapsed time. Timing fields retain their CTRF meanings.

---

## 6. Common Event Envelope (Informative)

Every event includes an `event` discriminator and an observation `timestamp`. The opening `stream.started` declares `streamVersion` once for the stream. Events may also include `runId` for logical-run correlation and `extra` for extensions. Observation timestamps are distinct from execution start and stop times.

Section 7 lists every permitted property and its requiredness for each event. This overview introduces no additional conformance requirements.

---

## 7. Event Types

Each event and its properties are defined below. Borrowed properties retain their meanings, types and constraints from the linked CTRF definition in the same release. Requiredness and Stream-specific behavior are stated per event.

Unknown fields MUST NOT appear outside the defined extension points. Extensions follow [CTRF's extension model](ctrf.md#46-extension-mechanism).

Known `testId` and `name` values MUST agree within an execution; retries MUST preserve its `executionId`. Matching attempt events MUST agree on supplied `attemptId` and `attempt`, with known identifiers and numbers mapping one-to-one within the execution. Consumers MUST report conflicting mappings as invalid.

Consumers MUST apply exact attempt-pairing and duplicate checks only where available identity makes them unambiguous. They MUST NOT infer a pair, duplicate or unfinished attempt from `executionId` alone. Missing optional identifiers do not invalidate an event. Reusing identifiers across streams or reports establishes correlation, not a duplicate within this stream.

Producers SHOULD include known original attempt numbers. They MUST NOT invent numbers from observation order or restart numbering when a process or stream changes. Consumers MUST NOT reject or renumber partial history solely because numbers start above 1 or contain gaps.

### 7.1. `stream.started`

**Description:**
Opens one producer reporting session and declares its Stream contract.

**Requirements:**
`stream.started` MUST occur exactly once per stream, as its first record. It opens this producer's reporting session; it does not announce the start of the wider logical run.

#### 7.1.1. `event`

**Description:**
The event name.

**Requirements:**
`event` MUST be present and MUST equal `"stream.started"`.

#### 7.1.2. `streamVersion`

**Description:**
Specifies the CTRF Stream specification version that the stream conforms to.

**Requirements:**
`streamVersion` MUST be present and MUST follow [SemVer] in `MAJOR.MINOR.PATCH` format. It MUST appear only on `stream.started`. Consumers MUST use it for subsequent records; isolated records require explicit version context before claiming version-specific conformance.

#### 7.1.3. `timestamp`

**Description:**
The time this event was observed.

**Requirements:**
`timestamp` MUST be present and MUST be a valid RFC 3339 date-time string as defined in [RFC3339].

#### 7.1.4. `runId`

**Description:**
As defined by [CTRF §5.4, `runId`](ctrf.md#54-runid).

**Requirements:**
`runId` is OPTIONAL.

#### 7.1.5. `tool`

**Description:**
As defined by [CTRF §6.1, `tool`](ctrf.md#61-tool).

**Requirements:**
`tool` is OPTIONAL. It identifies the original testing tool; consumers constructing a report SHOULD preserve it in `results.tool`.

#### 7.1.6. `environment`

**Description:**
As defined by [CTRF §6.4, `environment`](ctrf.md#64-environment).

**Requirements:**
`environment` is OPTIONAL.

#### 7.1.7. `start`

**Description:**
As defined by [CTRF §8.9, `start`](ctrf.md#89-start).

**Requirements:**
`start` is OPTIONAL.

#### 7.1.8. `extra`

**Description:**
As defined by [CTRF §5.11, `extra`](ctrf.md#511-extra).

**Requirements:**
`extra` is OPTIONAL.

### 7.2. `execution.started`

**Description:**
Announces the start of a test execution and its case metadata.

**Requirements:**
A producer MAY emit this event when it observes a test execution beginning. Within a stream, it MUST occur at most once per `executionId` and MUST precede attempt, output, attachment and finalization events for that execution. Consumers MUST reject duplicate or late starts. Retries MUST NOT repeat this event.

The timestamp MAY equal the initial attempt's timestamp; the records remain separately ordered. Other executions MAY already be active. Attempt events and finalization MAY be reported without an observed execution start.

#### 7.2.1. `event`

**Description:**
The event name.

**Requirements:**
`event` MUST be present and MUST equal `"execution.started"`.

#### 7.2.2. `timestamp`

**Description:**
The time this event was observed.

**Requirements:**
`timestamp` MUST be present and MUST be a valid RFC 3339 date-time string as defined in [RFC3339].

#### 7.2.3. `runId`

**Description:**
As defined by [CTRF §5.4, `runId`](ctrf.md#54-runid).

**Requirements:**
`runId` is OPTIONAL.

#### 7.2.4. `executionId`

**Description:**
As defined by [CTRF §9.3, `executionId`](ctrf.md#93-executionid).

**Requirements:**
`executionId` MUST be present.

#### 7.2.5. `testId`

**Description:**
As defined by [CTRF §9.2, `testId`](ctrf.md#92-testid).

**Requirements:**
`testId` is OPTIONAL.

#### 7.2.6. `name`

**Description:**
As defined by [CTRF §9.4, `name`](ctrf.md#94-name).

**Requirements:**
`name` MUST be present.

#### 7.2.7. `description`

**Description:**
As defined by [CTRF §9.4.1, `description`](ctrf.md#941-description).

**Requirements:**
`description` is OPTIONAL.

#### 7.2.8. `suite`

**Description:**
As defined by [CTRF §9.9, `suite`](ctrf.md#99-suite).

**Requirements:**
`suite` is OPTIONAL.

#### 7.2.9. `tags`

**Description:**
As defined by [CTRF §9.17, `tags`](ctrf.md#917-tags).

**Requirements:**
`tags` is OPTIONAL.

#### 7.2.10. `labels`

**Description:**
As defined by [CTRF §9.18, `labels`](ctrf.md#918-labels).

**Requirements:**
`labels` is OPTIONAL.

#### 7.2.11. `type`

**Description:**
As defined by [CTRF §9.19, `type`](ctrf.md#919-type).

**Requirements:**
`type` is OPTIONAL.

#### 7.2.12. `parameters`

**Description:**
As defined by [CTRF §9.31, `parameters`](ctrf.md#931-parameters).

**Requirements:**
`parameters` is OPTIONAL.

#### 7.2.13. `filePath`

**Description:**
As defined by [CTRF §9.20, `filePath`](ctrf.md#920-filepath).

**Requirements:**
`filePath` is OPTIONAL.

#### 7.2.14. `line`

**Description:**
As defined by [CTRF §9.15, `line`](ctrf.md#915-line).

**Requirements:**
`line` is OPTIONAL.

#### 7.2.15. `browser`

**Description:**
As defined by [CTRF §9.27, `browser`](ctrf.md#927-browser).

**Requirements:**
`browser` is OPTIONAL.

#### 7.2.16. `device`

**Description:**
As defined by [CTRF §9.28, `device`](ctrf.md#928-device).

**Requirements:**
`device` is OPTIONAL.

#### 7.2.17. `extra`

**Description:**
As defined by [CTRF §5.11, `extra`](ctrf.md#511-extra).

**Requirements:**
`extra` is OPTIONAL.

### 7.3. `attempt.started`

**Description:**
Reports the start of a test attempt.

**Requirements:**
Within a stream, producers MUST NOT emit duplicate starts for an identified attempt or emit its start after its finish.

#### 7.3.1. `event`

**Description:**
The event name.

**Requirements:**
`event` MUST be present and MUST equal `"attempt.started"`.

#### 7.3.2. `timestamp`

**Description:**
The time this event was observed.

**Requirements:**
`timestamp` MUST be present and MUST be a valid RFC 3339 date-time string as defined in [RFC3339].

#### 7.3.3. `runId`

**Description:**
As defined by [CTRF §5.4, `runId`](ctrf.md#54-runid).

**Requirements:**
`runId` is OPTIONAL.

#### 7.3.4. `executionId`

**Description:**
As defined by [CTRF §9.3, `executionId`](ctrf.md#93-executionid).

**Requirements:**
`executionId` MUST be present.

#### 7.3.5. `testId`

**Description:**
As defined by [CTRF §9.2, `testId`](ctrf.md#92-testid).

**Requirements:**
`testId` is OPTIONAL.

#### 7.3.6. `attemptId`

**Description:**
As defined by [CTRF §9.3.1, `attemptId`](ctrf.md#931-attemptid).

**Requirements:**
`attemptId` is OPTIONAL.

#### 7.3.7. `attempt`

**Description:**
As defined by [CTRF §11.1, `attempt`](ctrf.md#111-attempt).

**Requirements:**
`attempt` is OPTIONAL.

#### 7.3.8. `name`

**Description:**
As defined by [CTRF §9.4, `name`](ctrf.md#94-name).

**Requirements:**
`name` MUST be present.

#### 7.3.9. `threadId`

**Description:**
As defined by [CTRF §9.26, `threadId`](ctrf.md#926-threadid). Here it identifies the worker for this observed attempt.

**Requirements:**
`threadId` is OPTIONAL.

#### 7.3.10. `start`

**Description:**
As defined by [CTRF §11.12, `start`](ctrf.md#1112-start).

**Requirements:**
`start` is OPTIONAL.

#### 7.3.11. `extra`

**Description:**
As defined by [CTRF §5.11, `extra`](ctrf.md#511-extra).

**Requirements:**
`extra` is OPTIONAL.

### 7.4. `attempt.output`

**Description:**
Reports a batch of producer-selected output lines for one attempt.

**Requirements:**
Producers MAY emit output without an observed attempt start, before or after its outcome. Output MUST precede execution finalization and stream closure; consumers MUST reject later output. Output events MUST NOT start or finish attempts or change summary counts.

Consumers MUST append batches in physical record order. Each string represents one output line and MUST exclude line terminators. Producers MAY select, filter, limit and batch output, but MUST finish reporting their chosen output before execution finalization. Consumers MUST NOT interpret omission or normal closure as exhaustive capture. No truncation indicator is required.

#### 7.4.1. `event`

**Description:**
The event name.

**Requirements:**
`event` MUST be present and MUST equal `"attempt.output"`.

#### 7.4.2. `timestamp`

**Description:**
The time this event was observed.

**Requirements:**
`timestamp` MUST be present and MUST be a valid RFC 3339 date-time string as defined in [RFC3339].

#### 7.4.3. `runId`

**Description:**
As defined by [CTRF §5.4, `runId`](ctrf.md#54-runid).

**Requirements:**
`runId` is OPTIONAL.

#### 7.4.4. `executionId`

**Description:**
As defined by [CTRF §9.3, `executionId`](ctrf.md#93-executionid).

**Requirements:**
`executionId` MUST be present.

#### 7.4.5. `testId`

**Description:**
As defined by [CTRF §9.2, `testId`](ctrf.md#92-testid).

**Requirements:**
`testId` is OPTIONAL.

#### 7.4.6. `attemptId`

**Description:**
As defined by [CTRF §9.3.1, `attemptId`](ctrf.md#931-attemptid).

**Requirements:**
`attemptId` MUST be present.

#### 7.4.7. `attempt`

**Description:**
As defined by [CTRF §11.1, `attempt`](ctrf.md#111-attempt).

**Requirements:**
`attempt` is OPTIONAL.

#### 7.4.8. `stdout`

**Description:**
As defined by [CTRF §11.10, `stdout`](ctrf.md#1110-stdout).

**Requirements:**
`stdout` is OPTIONAL. Exactly one of `stdout` or `stderr` MUST be supplied, and its array MUST contain at least one line.

#### 7.4.9. `stderr`

**Description:**
As defined by [CTRF §11.11, `stderr`](ctrf.md#1111-stderr).

**Requirements:**
`stderr` is OPTIONAL. Exactly one of `stdout` or `stderr` MUST be supplied, and its array MUST contain at least one line.

#### 7.4.10. `extra`

**Description:**
As defined by [CTRF §5.11, `extra`](ctrf.md#511-extra).

**Requirements:**
`extra` is OPTIONAL.

### 7.5. `attempt.attachment`

**Description:**
Reports a batch of attachment references for one attempt.

**Requirements:**
Producers MAY report attachments without an observed attempt start, before or after its outcome, including for an earlier retry. Attachment records MUST precede execution finalization and stream closure; consumers MUST reject later records. These events MUST NOT change attempt pairing or summary counts.

Consumers MUST append references in event and array order without implicit deduplication. Producers MUST document the resolution context for relative references. Consumers MUST preserve references rather than resolve them against their own working directory. References do not transfer artifacts or guarantee availability.

#### 7.5.1. `event`

**Description:**
The event name.

**Requirements:**
`event` MUST be present and MUST equal `"attempt.attachment"`.

#### 7.5.2. `timestamp`

**Description:**
The time this event was observed.

**Requirements:**
`timestamp` MUST be present and MUST be a valid RFC 3339 date-time string as defined in [RFC3339].

#### 7.5.3. `runId`

**Description:**
As defined by [CTRF §5.4, `runId`](ctrf.md#54-runid).

**Requirements:**
`runId` is OPTIONAL.

#### 7.5.4. `executionId`

**Description:**
As defined by [CTRF §9.3, `executionId`](ctrf.md#93-executionid).

**Requirements:**
`executionId` MUST be present.

#### 7.5.5. `testId`

**Description:**
As defined by [CTRF §9.2, `testId`](ctrf.md#92-testid).

**Requirements:**
`testId` is OPTIONAL.

#### 7.5.6. `attemptId`

**Description:**
As defined by [CTRF §9.3.1, `attemptId`](ctrf.md#931-attemptid).

**Requirements:**
`attemptId` MUST be present.

#### 7.5.7. `attempt`

**Description:**
As defined by [CTRF §11.1, `attempt`](ctrf.md#111-attempt).

**Requirements:**
`attempt` is OPTIONAL.

#### 7.5.8. `attachments`

**Description:**
As defined by [CTRF §11.15, `attachments`](ctrf.md#1115-attachments).

**Requirements:**
`attachments` MUST be present. The array MUST contain at least one entry.

#### 7.5.9. `extra`

**Description:**
As defined by [CTRF §5.11, `extra`](ctrf.md#511-extra).

**Requirements:**
`extra` is OPTIONAL.

### 7.6. `attempt.finished`

**Description:**
Reports one observed attempt outcome; further retries may follow.

**Requirements:**
Producers MAY report an attempt outcome without an observed `attempt.started`. Within a stream, they MUST NOT emit duplicate finishes for an identified attempt. The record supplies this attempt's identity and outcome; it does not establish execution finality.

#### 7.6.1. `event`

**Description:**
The event name.

**Requirements:**
`event` MUST be present and MUST equal `"attempt.finished"`.

#### 7.6.2. `timestamp`

**Description:**
The time this event was observed.

**Requirements:**
`timestamp` MUST be present and MUST be a valid RFC 3339 date-time string as defined in [RFC3339].

#### 7.6.3. `runId`

**Description:**
As defined by [CTRF §5.4, `runId`](ctrf.md#54-runid).

**Requirements:**
`runId` is OPTIONAL.

#### 7.6.4. `executionId`

**Description:**
As defined by [CTRF §9.3, `executionId`](ctrf.md#93-executionid).

**Requirements:**
`executionId` MUST be present.

#### 7.6.5. `testId`

**Description:**
As defined by [CTRF §9.2, `testId`](ctrf.md#92-testid).

**Requirements:**
`testId` is OPTIONAL.

#### 7.6.6. `attemptId`

**Description:**
As defined by [CTRF §9.3.1, `attemptId`](ctrf.md#931-attemptid).

**Requirements:**
`attemptId` is OPTIONAL.

#### 7.6.7. `attempt`

**Description:**
As defined by [CTRF §11.1, `attempt`](ctrf.md#111-attempt).

**Requirements:**
`attempt` is OPTIONAL.

#### 7.6.8. `name`

**Description:**
As defined by [CTRF §9.4, `name`](ctrf.md#94-name).

**Requirements:**
`name` MUST be present.

#### 7.6.9. `threadId`

**Description:**
As defined by [CTRF §9.26, `threadId`](ctrf.md#926-threadid). Here it identifies the worker for this observed attempt.

**Requirements:**
`threadId` is OPTIONAL. For a reliably paired attempt, consumers MUST replace the opening value when supplied here and retain it when omitted. They MUST NOT infer missing context or copy it across retries.

#### 7.6.10. `start`

**Description:**
As defined by [CTRF §11.12, `start`](ctrf.md#1112-start).

**Requirements:**
`start` is OPTIONAL.

#### 7.6.11. `stop`

**Description:**
As defined by [CTRF §11.13, `stop`](ctrf.md#1113-stop).

**Requirements:**
`stop` is OPTIONAL.

#### 7.6.12. `status`

**Description:**
As defined by [CTRF §11.3, `status`](ctrf.md#113-status).

**Requirements:**
`status` MUST be present.

#### 7.6.13. `duration`

**Description:**
As defined by [CTRF §11.4, `duration`](ctrf.md#114-duration).

**Requirements:**
`duration` MUST be present.

#### 7.6.14. `message`

**Description:**
As defined by [CTRF §11.5, `message`](ctrf.md#115-message).

**Requirements:**
`message` is OPTIONAL. A failed attempt SHOULD include a useful message when available.

#### 7.6.15. `trace`

**Description:**
As defined by [CTRF §11.6, `trace`](ctrf.md#116-trace).

**Requirements:**
`trace` is OPTIONAL. A failed attempt MAY include a trace when available.

#### 7.6.16. `assertionFailures`

**Description:**
As defined by [CTRF §11.7, `assertionFailures`](ctrf.md#117-assertionfailures).

**Requirements:**
`assertionFailures` is OPTIONAL.

#### 7.6.17. `rawStatus`

**Description:**
As defined by [CTRF §11.3.1, `rawStatus`](ctrf.md#1131-rawstatus).

**Requirements:**
`rawStatus` is OPTIONAL.

#### 7.6.18. `snippet`

**Description:**
As defined by [CTRF §11.9, `snippet`](ctrf.md#119-snippet).

**Requirements:**
`snippet` is OPTIONAL.

#### 7.6.19. `extra`

**Description:**
As defined by [CTRF §5.11, `extra`](ctrf.md#511-extra).

**Requirements:**
`extra` is OPTIONAL.

### 7.7. `execution.finished`

**Description:**
Finalizes an execution by referencing its completed final attempt.

**Requirements:**
Producers MUST finalize every observed execution before normal stream closure, once its execution and reporting are final. Otherwise, the stream MUST remain incomplete. Finalization ends output and attachment reporting for all its attempts. Producers MUST NOT finalize an execution twice or emit further attempt lifecycle, output or attachment events for it. This event does not close the stream or waive attempt-closure requirements; an observed attempt start is not required.

The referenced `attempt.finished` MUST occur earlier in this stream with matching `executionId`, `attemptId`, `attempt` and `name`. The referenced outcome therefore MUST include `attemptId` and `attempt`. `testId` and `runId` MUST also match when present on both records. Consumers MUST report missing or mismatched references, duplicate finalization and later attempt events as invalid. Outcome fields MUST remain on the referenced attempt and MUST NOT be duplicated here; `attempt.finished` alone does not establish execution finality.

The final attempt number MUST NOT be lower than any attempt number observed for that execution in this stream, including on output or attachment events. Consumers MUST report a violation as invalid. This rule uses original attempt numbers, not emission order; missing earlier history remains permitted.

Consumers MUST replace supplied case metadata fields in full and retain omitted opening fields, without recursively merging arrays or objects. Producers MAY supply closing-only metadata. No deletion marker is defined; identity and name consistency still apply.

#### 7.7.1. `event`

**Description:**
The event name.

**Requirements:**
`event` MUST be present and MUST equal `"execution.finished"`.

#### 7.7.2. `timestamp`

**Description:**
The time this event was observed.

**Requirements:**
`timestamp` MUST be present and MUST be a valid RFC 3339 date-time string as defined in [RFC3339].

#### 7.7.3. `runId`

**Description:**
As defined by [CTRF §5.4, `runId`](ctrf.md#54-runid).

**Requirements:**
`runId` is OPTIONAL.

#### 7.7.4. `executionId`

**Description:**
As defined by [CTRF §9.3, `executionId`](ctrf.md#93-executionid).

**Requirements:**
`executionId` MUST be present.

#### 7.7.5. `testId`

**Description:**
As defined by [CTRF §9.2, `testId`](ctrf.md#92-testid).

**Requirements:**
`testId` is OPTIONAL.

#### 7.7.6. `attemptId`

**Description:**
As defined by [CTRF §9.3.1, `attemptId`](ctrf.md#931-attemptid).

**Requirements:**
`attemptId` MUST be present.

#### 7.7.7. `attempt`

**Description:**
As defined by [CTRF §11.1, `attempt`](ctrf.md#111-attempt). Here it identifies the final attempt number.

**Requirements:**
`attempt` MUST be present.

#### 7.7.8. `name`

**Description:**
As defined by [CTRF §9.4, `name`](ctrf.md#94-name).

**Requirements:**
`name` MUST be present.

#### 7.7.9. `description`

**Description:**
As defined by [CTRF §9.4.1, `description`](ctrf.md#941-description).

**Requirements:**
`description` is OPTIONAL.

#### 7.7.10. `suite`

**Description:**
As defined by [CTRF §9.9, `suite`](ctrf.md#99-suite).

**Requirements:**
`suite` is OPTIONAL.

#### 7.7.11. `tags`

**Description:**
As defined by [CTRF §9.17, `tags`](ctrf.md#917-tags).

**Requirements:**
`tags` is OPTIONAL.

#### 7.7.12. `labels`

**Description:**
As defined by [CTRF §9.18, `labels`](ctrf.md#918-labels).

**Requirements:**
`labels` is OPTIONAL.

#### 7.7.13. `type`

**Description:**
As defined by [CTRF §9.19, `type`](ctrf.md#919-type).

**Requirements:**
`type` is OPTIONAL.

#### 7.7.14. `parameters`

**Description:**
As defined by [CTRF §9.31, `parameters`](ctrf.md#931-parameters).

**Requirements:**
`parameters` is OPTIONAL.

#### 7.7.15. `filePath`

**Description:**
As defined by [CTRF §9.20, `filePath`](ctrf.md#920-filepath).

**Requirements:**
`filePath` is OPTIONAL.

#### 7.7.16. `line`

**Description:**
As defined by [CTRF §9.15, `line`](ctrf.md#915-line).

**Requirements:**
`line` is OPTIONAL.

#### 7.7.17. `browser`

**Description:**
As defined by [CTRF §9.27, `browser`](ctrf.md#927-browser).

**Requirements:**
`browser` is OPTIONAL.

#### 7.7.18. `device`

**Description:**
As defined by [CTRF §9.28, `device`](ctrf.md#928-device).

**Requirements:**
`device` is OPTIONAL.

#### 7.7.19. `extra`

**Description:**
As defined by [CTRF §5.11, `extra`](ctrf.md#511-extra).

**Requirements:**
`extra` is OPTIONAL.

### 7.8. `run.error`

**Description:**
Reports run-level errors observed within this producer contribution.

**Requirements:**
Producers MAY emit run-level errors between stream boundaries, before any execution or after all finalizations. Parsing and transport diagnostics are excluded. Test, execution and attempt identifiers MUST NOT appear on this event. An error does not imply that every test or other stream was affected.

Consumers MUST append entries to `results.errors` in event and array order without implicit deduplication, and MUST NOT implicitly copy event-level `extra` into them. Errors MUST NOT create executions, change test or status counts, alter individual outcomes, or affect flakiness. Passing tests MUST NOT imply an error-free run when global errors were reported.

Reported errors do not invalidate a conforming stream or prevent normal closure once reporting and finalization are complete, including errors-only sessions with zero executions. Earlier errors remain usable after interruption; records after closure are invalid. Omission establishes neither completeness nor error-free execution, and multiple entries need not represent distinct incidents.

#### 7.8.1. `event`

**Description:**
The event name.

**Requirements:**
`event` MUST be present and MUST equal `"run.error"`.

#### 7.8.2. `timestamp`

**Description:**
The time this event was observed.

**Requirements:**
`timestamp` MUST be present and MUST be a valid RFC 3339 date-time string as defined in [RFC3339].

#### 7.8.3. `runId`

**Description:**
As defined by [CTRF §5.4, `runId`](ctrf.md#54-runid).

**Requirements:**
`runId` is OPTIONAL.

#### 7.8.4. `errors`

**Description:**
As defined by [CTRF §6.5, `errors`](ctrf.md#65-errors).

**Requirements:**
`errors` MUST be present. Entries append to `results.errors` in event and array order; they MUST NOT change test counts or individual outcomes.

#### 7.8.5. `extra`

**Description:**
As defined by [CTRF §5.11, `extra`](ctrf.md#511-extra).

**Requirements:**
`extra` is OPTIONAL.

### 7.9. `stream.finished`

**Description:**
Closes the session and declares best-knowledge completeness within its producer scope.

**Requirements:**
`stream.finished` MUST occur exactly once per normally completed stream, as its last record, and MUST satisfy Section 5.3. It declares that the producer has reported its intended results and associated data within its documented scope, to the best of its knowledge. Producers MUST NOT close with known outstanding outcomes, finalizations or reporting.

Producers SHOULD finish each observed attempt start before normal closure and MUST NOT close with known unfinished attempts; otherwise the stream MUST remain incomplete. Every observed execution, including one observed only through `execution.started`, MUST have a valid same-stream `execution.finished` before closure. Consumers MUST reject closure with an unfinalized execution. A stream with no observed executions MAY close without finalizations.

Closure does not prove that no results were omitted, all tests passed, every planned test ran, other shards completed, output was exhaustive, or a final report exists. Without this event the stream is incomplete; earlier records remain usable, but consumers MUST NOT infer successful completion.

#### 7.9.1. `event`

**Description:**
The event name.

**Requirements:**
`event` MUST be present and MUST equal `"stream.finished"`.

#### 7.9.2. `timestamp`

**Description:**
The time this event was observed.

**Requirements:**
`timestamp` MUST be present and MUST be a valid RFC 3339 date-time string as defined in [RFC3339].

#### 7.9.3. `runId`

**Description:**
As defined by [CTRF §5.4, `runId`](ctrf.md#54-runid).

**Requirements:**
`runId` is OPTIONAL.

#### 7.9.4. `environment`

**Description:**
As defined by [CTRF §6.4, `environment`](ctrf.md#64-environment).

**Requirements:**
`environment` is OPTIONAL. Consumers MUST replace opening fields with supplied closing values and retain fields omitted at closure. They MUST merge `extra` by extension key, replacing whole values without recursive merging. Empty objects clear nothing; `null` is not a deletion marker. Producers MAY supply closing-only metadata.

#### 7.9.5. `start`

**Description:**
As defined by [CTRF §8.9, `start`](ctrf.md#89-start).

**Requirements:**
`start` is OPTIONAL. Consumers MUST use the closing value when supplied, otherwise retaining the opening value if present. Producers MAY supply a start known only at closure. Observation timestamps MUST NOT substitute for a missing execution start.

#### 7.9.6. `stop`

**Description:**
As defined by [CTRF §8.10, `stop`](ctrf.md#810-stop).

**Requirements:**
`stop` is OPTIONAL.

#### 7.9.7. `extra`

**Description:**
As defined by [CTRF §5.11, `extra`](ctrf.md#511-extra).

**Requirements:**
`extra` is OPTIONAL.

---

## 8. Report Construction

A converter uses the final attempt referenced by `execution.finished` for the CTRF Test object and maps earlier attempts to `retryAttempts`. The final attempt rawStatus maps to Test.rawStatus; each earlier attempt rawStatus maps to its own retryAttempts entry. Execution metadata belongs on the Test object; output, attachments, diagnostics and worker context belong to their identified attempt.

Stream timing, environment, tool metadata and global errors map to their corresponding CTRF report fields, following the event definitions.

The resulting report MUST conform to its declared CTRF version. Converters MUST NOT invent missing required data or treat partial retry history as complete.

Event-level `extra` has no automatic report mapping.

---

## 9. Final CTRF Reports

A producer MAY create a final CTRF report after emitting a stream. Artifacts describing the same logical run MAY share a `runId`; no one-to-one stream-to-report relationship is defined. Producers SHOULD preserve known `testId`, `executionId` and `attemptId` values for the same case, execution and attempt across streams and reports. The final attempt's `attemptId` belongs on the Test object; earlier identifiers belong in `retryAttempts`. A passing retry retains its execution identity.

A failed attempt MUST NOT be treated as the authoritative final execution outcome while retries may occur; `execution.finished` identifies the final attempt. Stream does not define retry scheduling or guarantee complete retry history. Known run boundaries map to summary timing, final-attempt boundaries to the Test object, and earlier boundaries to retry entries. Missing required report timing must come from an authoritative source; converters MUST NOT invent it from observation timestamps.

### 9.1. Deriving Observed Summary Counts

Consumers deriving counts from a conforming stream MUST count each validly finalized execution once, using its referenced outcome: 1 in `tests` and 1 in exactly one of `passed`, `failed`, `skipped`, `pending` or `other`. Attempts, including retries, MUST NOT count as additional tests. Independent executions remain separate even when they share `testId`.

Unfinalized executions MUST NOT contribute to finalized counts; consumers MAY display provisional outcomes separately. Duplicate finalizations or invalid final references MUST NOT increase counts and MUST be reported as invalid rather than conforming. Counts from malformed or incomplete streams MAY remain useful observations, but MUST NOT be presented as complete report totals.

[CTRF flakiness](ctrf.md#923-flaky) requires a final pass after a failed attempt with a known lower original number in the same execution. Establishing non-flakiness for a passing retry requires every earlier outcome with unambiguous numbering and no failure. Consumers MUST NOT infer non-flakiness from missing history. They MAY display positively identified flaky counts, but MUST identify unknown classifications and MUST NOT claim exhaustive counts while any remain unknown.

Counts cover the producer's documented scope. Conforming closure declares best-knowledge completeness under Section 7.9; it does not establish coordinated-run totals or supply missing report data. Cross-stream aggregation requires known compatible scope and execution identity to avoid double counting.

---

## 10. Versioning

CTRF Stream follows the [CTRF versioning policy](ctrf.md#21-versioning). CTRF and CTRF Stream share one release version; compatibility assessment MUST consider both contracts.

Producers MUST declare `streamVersion` in `stream.started` and use that contract throughout the stream. Consumers MUST NOT claim conformance to unsupported versions.

Converters SHOULD target the CTRF report contract from the stream’s declared release. They MAY target another supported version through an explicit mapping, provided the report conforms to that version.

---

## 11. Conformance Requirements

Record-level conformance does not establish complete-stream conformance. Valid records remain usable in an incomplete stream.

### 11.1. Producer Conformance

Producers:

- MUST follow the encoding, ordering, lifecycle, identity and timing requirements in Section 5
- MUST emit records that satisfy Appendix A and their event definitions in Section 7
- MUST declare `streamVersion` only in `stream.started` and use that contract throughout the stream
- SHOULD terminate every record with a line feed and flush events as soon as practical

### 11.2. Consumer Conformance

Consumers:

- MUST establish the version from `stream.started`, or explicit version context for an isolated record, before claiming version-specific conformance
- MUST validate records against that version’s schema and event requirements before claiming record-level conformance
- MUST validate the serialization, identity and lifecycle requirements in Sections 5 and 7, including rejection of unknown fields outside `extra`
- MUST distinguish invalid streams from incomplete streams and MUST NOT claim complete-stream conformance for either
- MUST treat unrecognized extensions as opaque and MUST NOT reject an event solely because one is present
- MUST NOT infer successful completion without `stream.finished` or claim validation against an unsupported version

---

## 12. Security Considerations

Stream records may contain sensitive information, as described in [CTRF Security Considerations](ctrf.md#23-security-considerations). Producers SHOULD avoid reporting secrets, credentials, personal data or unnecessary environment details.

Consumers MUST treat records as untrusted input and SHOULD limit record size, stream length, nesting depth and retained event count as appropriate to their implementation.

Consumers SHOULD escape or sanitize text before rendering it in terminals, logs, HTML or other interfaces. They MUST NOT execute event content as code or commands unless independently required by a trusted protocol.

Consumers SHOULD handle malformed records and control characters without corrupting logs or subsequent record framing. Newlines within JSON strings MUST be escaped as specified in Section 5.1.

---

## 13. IANA Considerations

This document registers **no** IANA resources.

---

## Appendix A - CTRF Stream Event JSON Schema (Normative)

This appendix contains the normative JSON Schema that defines the record-level structure and validation rules for one decoded CTRF Stream event record.

An event record that does not validate against this schema does not conform to this specification. Complete stream conformance additionally requires the serialization and cross-record rules defined in Section 5 (Overall Stream Structure).

```json title="CTRF Stream Event JSON Schema"
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CTRF Stream Event JSON Schema",
  "description": "JSON Schema for one CTRF Stream JSON Lines event record",
  "oneOf": [
    {
      "$ref": "#/definitions/streamStarted"
    },
    {
      "$ref": "#/definitions/attemptStarted"
    },
    {
      "$ref": "#/definitions/attemptFinished"
    },
    {
      "$ref": "#/definitions/executionFinished"
    },
    {
      "$ref": "#/definitions/streamFinished"
    },
    {
      "$ref": "#/definitions/attemptOutput"
    },
    {
      "$ref": "#/definitions/attemptAttachment"
    },
    {
      "$ref": "#/definitions/executionStarted"
    },
    {
      "$ref": "#/definitions/runError"
    }
  ],
  "definitions": {
    "streamStarted": {
      "description": "Event record that opens a CTRF Stream",
      "type": "object",
      "required": [ "streamVersion", "event", "timestamp" ],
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
        "streamVersion": {
          "description": "CTRF Stream specification version in SemVer format (MAJOR.MINOR.PATCH)",
          "type": "string",
          "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$"
        },
        "event": {
          "description": "Event type",
          "const": "stream.started"
        },
        "timestamp": {
          "$ref": "#/definitions/timestamp"
        },
        "start": {
          "description": "Run start time (milliseconds since Unix epoch)",
          "type": "integer"
        },
        "environment": {
          "$ref": "#/definitions/environment"
        },
        "runId": {
          "$ref": "#/definitions/runIdentifier"
        },
        "extra": {
          "$ref": "#/definitions/extra"
        }
      },
      "additionalProperties": false
    },
    "attemptStarted": {
      "description": "Event record indicating that an attempt of a test execution was observed to begin",
      "type": "object",
      "required": [ "event", "timestamp", "executionId", "name" ],
      "properties": {
        "event": {
          "description": "Event type",
          "const": "attempt.started"
        },
        "timestamp": {
          "$ref": "#/definitions/timestamp"
        },
        "start": {
          "description": "Attempt start time (milliseconds since Unix epoch)",
          "type": "integer"
        },
        "runId": {
          "$ref": "#/definitions/runIdentifier"
        },
        "testId": {
          "$ref": "#/definitions/identifier"
        },
        "executionId": {
          "$ref": "#/definitions/executionIdentifier"
        },
        "attempt": {
          "description": "Original sequence number for this attempt (1 = initial execution)",
          "type": "integer",
          "minimum": 1
        },
        "attemptId": {
          "$ref": "#/definitions/attemptIdentifier"
        },
        "name": {
          "$ref": "#/definitions/name"
        },
        "extra": {
          "$ref": "#/definitions/extra"
        },
        "threadId": {
          "description": "Thread or worker that executed the test case",
          "type": "string"
        }
      },
      "additionalProperties": false
    },
    "attemptFinished": {
      "description": "Event record containing an observed attempt outcome",
      "type": "object",
      "required": [
        "event",
        "timestamp",
        "executionId",
        "name",
        "status",
        "duration"
      ],
      "properties": {
        "event": {
          "description": "Event type",
          "const": "attempt.finished"
        },
        "timestamp": {
          "$ref": "#/definitions/timestamp"
        },
        "start": {
          "description": "Attempt start time (milliseconds since Unix epoch)",
          "type": "integer"
        },
        "stop": {
          "description": "Attempt end time (milliseconds since Unix epoch)",
          "type": "integer"
        },
        "runId": {
          "$ref": "#/definitions/runIdentifier"
        },
        "testId": {
          "$ref": "#/definitions/identifier"
        },
        "executionId": {
          "$ref": "#/definitions/executionIdentifier"
        },
        "attempt": {
          "description": "Original sequence number for this attempt (1 = initial execution)",
          "type": "integer",
          "minimum": 1
        },
        "attemptId": {
          "$ref": "#/definitions/attemptIdentifier"
        },
        "name": {
          "$ref": "#/definitions/name"
        },
        "status": {
          "description": "Outcome of this attempt",
          "enum": [ "passed", "failed", "skipped", "pending", "other" ]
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
        "extra": {
          "$ref": "#/definitions/extra"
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
        "rawStatus": {
          "description": "Original status from source tool before normalization",
          "type": "string"
        },
        "snippet": {
          "description": "Code snippet for this attempt",
          "type": "string"
        },
        "threadId": {
          "description": "Thread or worker that executed the test case",
          "type": "string"
        }
      },
      "additionalProperties": false
    },
    "executionFinished": {
      "description": "Finalizes an execution by referencing its completed final attempt",
      "type": "object",
      "required": [
        "event",
        "timestamp",
        "executionId",
        "attemptId",
        "attempt",
        "name"
      ],
      "properties": {
        "event": {
          "const": "execution.finished"
        },
        "timestamp": {
          "$ref": "#/definitions/timestamp"
        },
        "executionId": {
          "$ref": "#/definitions/executionIdentifier"
        },
        "attemptId": {
          "$ref": "#/definitions/attemptIdentifier"
        },
        "attempt": {
          "description": "Original sequence number for this attempt (1 = initial execution)",
          "type": "integer",
          "minimum": 1
        },
        "name": {
          "$ref": "#/definitions/name"
        },
        "testId": {
          "$ref": "#/definitions/identifier"
        },
        "runId": {
          "$ref": "#/definitions/runIdentifier"
        },
        "extra": {
          "$ref": "#/definitions/extra"
        },
        "description": {
          "description": "Human-readable description of the test case",
          "type": "string"
        },
        "suite": {
          "description": "Suite hierarchy for the test case, from top-level to immediate parent",
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "string"
          }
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
        "parameters": {
          "description": "Test parameters, input values, or contextual data relevant to the execution",
          "type": "object"
        },
        "filePath": {
          "description": "Path to the file defining this test case",
          "type": "string"
        },
        "line": {
          "description": "Line number of the test definition",
          "type": "integer"
        },
        "browser": {
          "description": "Browser used for browser-based tests",
          "type": "string"
        },
        "device": {
          "description": "Device or device profile used",
          "type": "string"
        }
      },
      "additionalProperties": false
    },
    "streamFinished": {
      "description": "Event record that closes a CTRF Stream",
      "type": "object",
      "required": [ "event", "timestamp" ],
      "properties": {
        "event": {
          "description": "Event type",
          "const": "stream.finished"
        },
        "timestamp": {
          "$ref": "#/definitions/timestamp"
        },
        "start": {
          "description": "Run start time (milliseconds since Unix epoch)",
          "type": "integer"
        },
        "stop": {
          "description": "Run end time (milliseconds since Unix epoch)",
          "type": "integer"
        },
        "environment": {
          "$ref": "#/definitions/environment"
        },
        "runId": {
          "$ref": "#/definitions/runIdentifier"
        },
        "extra": {
          "$ref": "#/definitions/extra"
        }
      },
      "additionalProperties": false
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
    "timestamp": {
      "description": "Event observation time (RFC 3339)",
      "type": "string",
      "format": "date-time"
    },
    "runIdentifier": {
      "description": "Identifier for the logical test run. Shared across coordinated module, shard and retry-process reports, including their merged report when produced",
      "type": "string",
      "minLength": 1
    },
    "extra": {
      "description": "Extension point for arbitrary metadata",
      "type": "object"
    },
    "identifier": {
      "description": "Stable identifier for the test case across runs within the producer's documented scope",
      "type": "string",
      "minLength": 1
    },
    "executionIdentifier": {
      "description": "Identifier for one execution lifecycle of a test case within a run, including coordinated retries. UUID recommended",
      "type": "string",
      "minLength": 1
    },
    "attemptIdentifier": {
      "description": "Unique identifier for this individual attempt. UUID recommended",
      "type": "string",
      "minLength": 1
    },
    "name": {
      "description": "Name or title of the test case",
      "type": "string",
      "minLength": 1
    },
    "attemptOutput": {
      "description": "Additional attempt output lines",
      "type": "object",
      "oneOf": [
        {
          "required": [ "stdout" ]
        },
        {
          "required": [ "stderr" ]
        }
      ],
      "required": [ "event", "timestamp", "executionId", "attemptId" ],
      "properties": {
        "event": {
          "const": "attempt.output"
        },
        "timestamp": {
          "$ref": "#/definitions/timestamp"
        },
        "executionId": {
          "$ref": "#/definitions/executionIdentifier"
        },
        "attemptId": {
          "$ref": "#/definitions/attemptIdentifier"
        },
        "attempt": {
          "description": "Original sequence number for this attempt (1 = initial execution)",
          "type": "integer",
          "minimum": 1
        },
        "testId": {
          "$ref": "#/definitions/identifier"
        },
        "runId": {
          "$ref": "#/definitions/runIdentifier"
        },
        "extra": {
          "$ref": "#/definitions/extra"
        },
        "stdout": {
          "description": "Standard output from this attempt, one string per output line",
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "string"
          }
        },
        "stderr": {
          "description": "Standard error from this attempt, one string per output line",
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "string"
          }
        }
      },
      "additionalProperties": false
    },
    "attemptAttachment": {
      "description": "Additional attempt attachment references",
      "type": "object",
      "required": [
        "event",
        "timestamp",
        "executionId",
        "attemptId",
        "attachments"
      ],
      "properties": {
        "event": {
          "const": "attempt.attachment"
        },
        "timestamp": {
          "$ref": "#/definitions/timestamp"
        },
        "executionId": {
          "$ref": "#/definitions/executionIdentifier"
        },
        "attemptId": {
          "$ref": "#/definitions/attemptIdentifier"
        },
        "attempt": {
          "description": "Original sequence number for this attempt (1 = initial execution)",
          "type": "integer",
          "minimum": 1
        },
        "testId": {
          "$ref": "#/definitions/identifier"
        },
        "runId": {
          "$ref": "#/definitions/runIdentifier"
        },
        "extra": {
          "$ref": "#/definitions/extra"
        },
        "attachments": {
          "description": "Artifacts from this attempt",
          "type": "array",
          "minItems": 1,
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
        }
      },
      "additionalProperties": false
    },
    "executionStarted": {
      "description": "Opens an execution lifecycle and supplies shared test case metadata",
      "type": "object",
      "required": [ "event", "timestamp", "executionId", "name" ],
      "properties": {
        "event": {
          "const": "execution.started"
        },
        "timestamp": {
          "$ref": "#/definitions/timestamp"
        },
        "executionId": {
          "$ref": "#/definitions/executionIdentifier"
        },
        "name": {
          "$ref": "#/definitions/name"
        },
        "testId": {
          "$ref": "#/definitions/identifier"
        },
        "runId": {
          "$ref": "#/definitions/runIdentifier"
        },
        "extra": {
          "$ref": "#/definitions/extra"
        },
        "description": {
          "description": "Human-readable description of the test case",
          "type": "string"
        },
        "suite": {
          "description": "Suite hierarchy for the test case, from top-level to immediate parent",
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "string"
          }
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
        "parameters": {
          "description": "Test parameters, input values, or contextual data relevant to the execution",
          "type": "object"
        },
        "filePath": {
          "description": "Path to the file defining this test case",
          "type": "string"
        },
        "line": {
          "description": "Line number of the test definition",
          "type": "integer"
        },
        "browser": {
          "description": "Browser used for browser-based tests",
          "type": "string"
        },
        "device": {
          "description": "Device or device profile used",
          "type": "string"
        }
      },
      "additionalProperties": false
    },
    "runError": {
      "description": "Run-level errors observed within this producer contribution",
      "type": "object",
      "required": [ "event", "timestamp", "errors" ],
      "properties": {
        "event": {
          "const": "run.error"
        },
        "timestamp": {
          "$ref": "#/definitions/timestamp"
        },
        "runId": {
          "$ref": "#/definitions/runIdentifier"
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
          "$ref": "#/definitions/extra"
        }
      },
      "additionalProperties": false
    }
  }
}
```

---

## Appendix B - Example Streams (Informative)

The examples in this appendix are illustrative and may omit optional fields.

All event records validate against the JSON Schema in Appendix A. Each complete stream satisfies the serialization and lifecycle requirements in Section 5. The interrupted example intentionally omits closure.

### B.1. Minimal Stream

Adapted from [CTRF Minimal CTRF document](ctrf.md#d1-minimal-ctrf-document). The minimal report scenario, with one passing test.

[Standalone stream](../examples/stream/basic.jsonl).

```jsonl title="Minimal Stream"
{"event":"stream.started","timestamp":"2026-12-19T22:13:20.000Z","streamVersion":"0.4.0","tool":{"name":"example-runner"},"start":1797718400000}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:20.000Z","executionId":"example-execution-1","name":"example test","attemptId":"example-execution-1-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T22:13:21.000Z","executionId":"example-execution-1","name":"example test","attemptId":"example-execution-1-attempt-1","attempt":1,"status":"passed","duration":1000}
{"event":"execution.finished","timestamp":"2026-12-19T22:13:21.000Z","executionId":"example-execution-1","name":"example test","attemptId":"example-execution-1-attempt-1","attempt":1}
{"event":"stream.finished","timestamp":"2026-12-19T22:13:21.000Z","stop":1797718401000}
```

### B.2. Retries and Run Errors

Adapted from [CTRF CTRF document with retries](ctrf.md#d2-ctrf-document-with-retries). A failed initial attempt passes on retry. Another execution passes on both attempts, illustrating that an earlier attempt need not have failed and repetition alone does not establish flakiness. A separate teardown error does not change the passing test outcomes.

[Standalone stream](../examples/stream/retry.jsonl).

```jsonl title="Retries and Run Errors"
{"event":"stream.started","timestamp":"2026-12-19T22:13:20.000Z","streamVersion":"0.4.0","tool":{"name":"example-runner","version":"2.1.0"},"start":1797718400000}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:20.000Z","executionId":"example-execution-1","name":"retries then passes","attemptId":"example-execution-1-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T22:13:20.900Z","executionId":"example-execution-1","name":"retries then passes","attemptId":"example-execution-1-attempt-1","attempt":1,"status":"failed","duration":900,"message":"Service should be ready","assertionFailures":[{"expected":"ready","actual":"starting"}],"rawStatus":"FAIL"}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:20.900Z","executionId":"example-execution-1","name":"retries then passes","attemptId":"example-execution-1-attempt-2","attempt":2}
{"event":"attempt.finished","timestamp":"2026-12-19T22:13:21.800Z","executionId":"example-execution-1","name":"retries then passes","attemptId":"example-execution-1-attempt-2","attempt":2,"status":"passed","duration":900,"rawStatus":"PASS"}
{"event":"execution.finished","timestamp":"2026-12-19T22:13:21.800Z","executionId":"example-execution-1","name":"retries then passes","attemptId":"example-execution-1-attempt-2","attempt":2}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:21.800Z","executionId":"example-execution-2","name":"passes again when repeated","attemptId":"example-execution-2-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T22:13:22.300Z","executionId":"example-execution-2","name":"passes again when repeated","attemptId":"example-execution-2-attempt-1","attempt":1,"status":"passed","duration":500,"rawStatus":"PASS"}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:22.300Z","executionId":"example-execution-2","name":"passes again when repeated","attemptId":"example-execution-2-attempt-2","attempt":2}
{"event":"attempt.finished","timestamp":"2026-12-19T22:13:22.800Z","executionId":"example-execution-2","name":"passes again when repeated","attemptId":"example-execution-2-attempt-2","attempt":2,"status":"passed","duration":500,"rawStatus":"PASS"}
{"event":"execution.finished","timestamp":"2026-12-19T22:13:22.800Z","executionId":"example-execution-2","name":"passes again when repeated","attemptId":"example-execution-2-attempt-2","attempt":2}
{"event":"run.error","timestamp":"2026-12-19T22:13:22.800Z","errors":[{"message":"Shared teardown failed","trace":"Error: Database cleanup failed\n    at cleanup.js:24:5"}]}
{"event":"stream.finished","timestamp":"2026-12-19T22:13:23.000Z","stop":1797718403000}
```

### B.3. Diagnostics

Adapted from [CTRF CTRF document with diagnostics](ctrf.md#d3-ctrf-document-with-diagnostics). Output is batched separately from the failed outcome, and attachments arrive before finalization. The deferred base64 screenshot is omitted.

[Standalone stream](../examples/stream/diagnostics.jsonl).

```jsonl title="Diagnostics"
{"event":"stream.started","timestamp":"2026-12-19T22:15:00.000Z","streamVersion":"0.4.0","tool":{"name":"example-runner","version":"3.0.0"},"start":1797718500000}
{"event":"attempt.started","timestamp":"2026-12-19T22:15:00.000Z","executionId":"example-execution-1","name":"fails with diagnostics","attemptId":"example-execution-1-attempt-1","attempt":1}
{"event":"attempt.output","timestamp":"2026-12-19T22:15:00.000Z","executionId":"example-execution-1","attemptId":"example-execution-1-attempt-1","attempt":1,"stdout":["Starting API test","Sending request to /health"]}
{"event":"attempt.output","timestamp":"2026-12-19T22:15:00.000Z","executionId":"example-execution-1","attemptId":"example-execution-1-attempt-1","attempt":1,"stderr":["Received unexpected response"]}
{"event":"attempt.finished","timestamp":"2026-12-19T22:15:02.500Z","executionId":"example-execution-1","name":"fails with diagnostics","attemptId":"example-execution-1-attempt-1","attempt":1,"status":"failed","duration":2500,"message":"Expected status code 200 but received 500","trace":"AssertionError: Expected 200\n    at api.test.js:42:13","assertionFailures":[{"expected":"200","actual":"500"}]}
{"event":"attempt.attachment","timestamp":"2026-12-19T22:15:02.500Z","executionId":"example-execution-1","attemptId":"example-execution-1-attempt-1","attempt":1,"attachments":[{"name":"response-body.json","contentType":"application/json","path":"artifacts/response-body.json"},{"name":"server-log.txt","contentType":"text/plain","path":"artifacts/server-log.txt"}]}
{"event":"execution.finished","timestamp":"2026-12-19T22:15:02.500Z","executionId":"example-execution-1","name":"fails with diagnostics","attemptId":"example-execution-1-attempt-1","attempt":1}
{"event":"stream.finished","timestamp":"2026-12-19T22:15:02.500Z","stop":1797718502500}
```

### B.4. Parameterized Test Cases

Adapted from [CTRF Parameterized test cases](ctrf.md#d7-parameterized-test-cases). The cases share a name but retain distinct `testId`, `executionId` and case-defining parameters.

[Standalone stream](../examples/stream/parameterized.jsonl).

```jsonl title="Parameterized Test Cases"
{"event":"stream.started","timestamp":"2026-12-19T22:13:20.000Z","streamVersion":"0.4.0","tool":{"name":"example-runner"},"start":1797718400000,"runId":"example-parameterized-run"}
{"event":"execution.started","timestamp":"2026-12-19T22:13:20.000Z","executionId":"login-execution-alice","runId":"example-parameterized-run","testId":"login-case-alice","name":"login","parameters":{"username":"alice"}}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:20.000Z","executionId":"login-execution-alice","runId":"example-parameterized-run","testId":"login-case-alice","name":"login","attemptId":"login-execution-alice-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T22:13:20.010Z","executionId":"login-execution-alice","runId":"example-parameterized-run","testId":"login-case-alice","name":"login","attemptId":"login-execution-alice-attempt-1","attempt":1,"status":"passed","duration":10}
{"event":"execution.finished","timestamp":"2026-12-19T22:13:20.010Z","executionId":"login-execution-alice","runId":"example-parameterized-run","testId":"login-case-alice","name":"login","attemptId":"login-execution-alice-attempt-1","attempt":1}
{"event":"execution.started","timestamp":"2026-12-19T22:13:20.010Z","executionId":"login-execution-bob","runId":"example-parameterized-run","testId":"login-case-bob","name":"login","parameters":{"username":"bob"}}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:20.010Z","executionId":"login-execution-bob","runId":"example-parameterized-run","testId":"login-case-bob","name":"login","attemptId":"login-execution-bob-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T22:13:20.020Z","executionId":"login-execution-bob","runId":"example-parameterized-run","testId":"login-case-bob","name":"login","attemptId":"login-execution-bob-attempt-1","attempt":1,"status":"passed","duration":10}
{"event":"execution.finished","timestamp":"2026-12-19T22:13:20.020Z","executionId":"login-execution-bob","runId":"example-parameterized-run","testId":"login-case-bob","name":"login","attemptId":"login-execution-bob-attempt-1","attempt":1}
{"event":"stream.finished","timestamp":"2026-12-19T22:13:20.020Z","runId":"example-parameterized-run","stop":1797718400020}
```

### B.5. Repeated Test Executions

Two independent executions of the same test case use distinct `executionId` values. They are not retries of one execution.

[Standalone stream](../examples/stream/repeated.jsonl).

```jsonl title="Repeated Test Executions"
{"streamVersion":"0.4.0","event":"stream.started","timestamp":"2026-12-19T19:00:00.000Z","runId":"build-5678"}
{"event":"attempt.started","timestamp":"2026-12-19T19:00:00.010Z","runId":"build-5678","testId":"test-checkout","executionId":"execution-checkout-1","name":"completes checkout","attemptId":"execution-checkout-1-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T19:00:00.060Z","runId":"build-5678","testId":"test-checkout","executionId":"execution-checkout-1","name":"completes checkout","status":"failed","duration":50,"message":"Expected 200 but received 503","trace":"checkout.test.ts:42:17","attemptId":"execution-checkout-1-attempt-1","attempt":1}
{"event":"attempt.started","timestamp":"2026-12-19T19:00:00.070Z","runId":"build-5678","testId":"test-checkout","executionId":"execution-checkout-2","name":"completes checkout","attemptId":"execution-checkout-2-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T19:00:00.110Z","runId":"build-5678","testId":"test-checkout","executionId":"execution-checkout-2","name":"completes checkout","status":"passed","duration":40,"attemptId":"execution-checkout-2-attempt-1","attempt":1}
{"event":"execution.finished","timestamp":"2026-12-19T19:00:00.060Z","executionId":"execution-checkout-1","attemptId":"execution-checkout-1-attempt-1","attempt":1,"name":"completes checkout","testId":"test-checkout","runId":"build-5678"}
{"event":"execution.finished","timestamp":"2026-12-19T19:00:00.110Z","executionId":"execution-checkout-2","attemptId":"execution-checkout-2-attempt-1","attempt":1,"name":"completes checkout","testId":"test-checkout","runId":"build-5678"}
{"event":"stream.finished","timestamp":"2026-12-19T19:00:00.120Z","runId":"build-5678"}
```

### B.6. Parallel Execution

Two attempts overlap, and the second finishes first. One producer serializes their interleaved records.

[Standalone stream](../examples/stream/parallel.jsonl).

```jsonl title="Parallel Execution"
{"streamVersion":"0.4.0","event":"stream.started","timestamp":"2026-12-19T20:00:00.000Z","runId":"build-parallel-1"}
{"event":"attempt.started","timestamp":"2026-12-19T20:00:00.010Z","runId":"build-parallel-1","testId":"test-search","executionId":"execution-search-1","name":"returns matching products","extra":{"acme.worker":{"id":"worker-1"}},"attemptId":"execution-search-1-attempt-1","attempt":1}
{"event":"attempt.started","timestamp":"2026-12-19T20:00:00.012Z","runId":"build-parallel-1","testId":"test-basket","executionId":"execution-basket-1","name":"adds a product to the basket","extra":{"acme.worker":{"id":"worker-2"}},"attemptId":"execution-basket-1-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T20:00:00.032Z","runId":"build-parallel-1","testId":"test-basket","executionId":"execution-basket-1","name":"adds a product to the basket","status":"passed","duration":20,"attemptId":"execution-basket-1-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T20:00:00.055Z","runId":"build-parallel-1","testId":"test-search","executionId":"execution-search-1","name":"returns matching products","status":"passed","duration":45,"attemptId":"execution-search-1-attempt-1","attempt":1}
{"event":"execution.finished","timestamp":"2026-12-19T20:00:00.032Z","executionId":"execution-basket-1","attemptId":"execution-basket-1-attempt-1","attempt":1,"name":"adds a product to the basket","testId":"test-basket","runId":"build-parallel-1"}
{"event":"execution.finished","timestamp":"2026-12-19T20:00:00.055Z","executionId":"execution-search-1","attemptId":"execution-search-1-attempt-1","attempt":1,"name":"returns matching products","testId":"test-search","runId":"build-parallel-1"}
{"event":"stream.finished","timestamp":"2026-12-19T20:00:00.060Z","runId":"build-parallel-1"}
```

### B.7. Outcome Without an Observed Start

An attempt outcome is reported without an observed start, then finalized. A separate teardown error does not change the test outcome.

[Standalone stream](../examples/stream/outcome-only.jsonl).

```jsonl title="Outcome Without an Observed Start"
{"streamVersion":"0.4.0","event":"stream.started","timestamp":"2026-12-19T21:00:00.000Z","runId":"build-outcome-1"}
{"event":"attempt.finished","timestamp":"2026-12-19T21:00:00.025Z","runId":"build-outcome-1","testId":"test-database-setup","executionId":"execution-database-setup-1","name":"initializes the test database","status":"failed","duration":25,"message":"Database service was unavailable","stop":1797714000023,"start":1797713999998,"attemptId":"execution-database-setup-1-attempt-1","attempt":1,"assertionFailures":[{"message":"Expected response was unavailable","expected":"ready","actual":"unavailable","extra":{"acme.assertion":{"operator":"equals"}}}],"rawStatus":"FAIL","snippet":"expect(response.state).toBe(\"ready\")"}
{"event":"execution.finished","timestamp":"2026-12-19T21:00:00.025Z","executionId":"execution-database-setup-1","attemptId":"execution-database-setup-1-attempt-1","attempt":1,"name":"initializes the test database","testId":"test-database-setup","runId":"build-outcome-1","line":12,"filePath":"tests/database.spec.ts"}
{"event":"run.error","timestamp":"2026-12-19T21:00:00.030Z","runId":"build-outcome-1","errors":[{"message":"Shared teardown could not close the database connection","trace":"Error: connection remained open","extra":{"acme.phase":"teardown"}}]}
{"event":"stream.finished","timestamp":"2026-12-19T21:00:00.030Z","runId":"build-outcome-1","stop":1797714000029,"start":1797713999990}
```

### B.8. Sharded Run

Two build agents produce separate streams for one logical run. They share a `runId`, with a distinct `environment.shardId` and timing scope for each shard. Neither stream alone describes the coordinated run's completion.

#### B.8.1. First Build Agent

[Standalone stream](../examples/stream/shard-a.jsonl).

```jsonl title="Sharded Run - First Build Agent"
{"event":"stream.started","timestamp":"2026-12-19T22:13:20.000Z","runId":"example-sharded-run","streamVersion":"0.4.0","tool":{"name":"example-runner"},"environment":{"shardId":"shard-a"},"start":1797718400000}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:20.000Z","runId":"example-sharded-run","executionId":"shard-a-execution","testId":"catalog-case","name":"checks catalog","attemptId":"shard-a-execution-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T22:13:20.500Z","runId":"example-sharded-run","executionId":"shard-a-execution","testId":"catalog-case","name":"checks catalog","attemptId":"shard-a-execution-attempt-1","attempt":1,"status":"passed","duration":500}
{"event":"execution.finished","timestamp":"2026-12-19T22:13:20.500Z","runId":"example-sharded-run","executionId":"shard-a-execution","testId":"catalog-case","name":"checks catalog","attemptId":"shard-a-execution-attempt-1","attempt":1}
{"event":"stream.finished","timestamp":"2026-12-19T22:13:20.500Z","runId":"example-sharded-run","stop":1797718400500}
```

#### B.8.2. Second Build Agent

[Standalone stream](../examples/stream/shard-b.jsonl).

```jsonl title="Sharded Run - Second Build Agent"
{"event":"stream.started","timestamp":"2026-12-19T22:13:20.100Z","runId":"example-sharded-run","streamVersion":"0.4.0","tool":{"name":"example-runner"},"environment":{"shardId":"shard-b"},"start":1797718400100}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:20.100Z","runId":"example-sharded-run","executionId":"shard-b-execution","testId":"checkout-case","name":"checks checkout","attemptId":"shard-b-execution-attempt-1","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T22:13:20.800Z","runId":"example-sharded-run","executionId":"shard-b-execution","testId":"checkout-case","name":"checks checkout","attemptId":"shard-b-execution-attempt-1","attempt":1,"status":"passed","duration":700}
{"event":"execution.finished","timestamp":"2026-12-19T22:13:20.800Z","runId":"example-sharded-run","executionId":"shard-b-execution","testId":"checkout-case","name":"checks checkout","attemptId":"shard-b-execution-attempt-1","attempt":1}
{"event":"stream.finished","timestamp":"2026-12-19T22:13:20.800Z","runId":"example-sharded-run","stop":1797718400800}
```

### B.9. Interrupted Stream

One execution finishes before a second attempt is interrupted. There is no closing record or outcome for the unfinished attempt. The earlier finalized result remains usable, but does not establish complete run totals or the unfinished attempt's outcome.

[Standalone stream](../examples/stream/interrupted.jsonl).

```jsonl title="Interrupted Stream"
{"event":"stream.started","timestamp":"2026-12-19T22:13:20.000Z","streamVersion":"0.4.0","tool":{"name":"example-runner"},"start":1797718400000}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:20.000Z","executionId":"completed-execution","name":"finishes before interruption","attemptId":"completed-attempt","attempt":1}
{"event":"attempt.finished","timestamp":"2026-12-19T22:13:20.500Z","executionId":"completed-execution","name":"finishes before interruption","attemptId":"completed-attempt","attempt":1,"status":"passed","duration":500}
{"event":"execution.finished","timestamp":"2026-12-19T22:13:20.500Z","executionId":"completed-execution","name":"finishes before interruption","attemptId":"completed-attempt","attempt":1}
{"event":"attempt.started","timestamp":"2026-12-19T22:13:20.500Z","executionId":"unfinished-execution","name":"running at interruption","attemptId":"unfinished-attempt","attempt":1}
```
