# SupplyChainSentinel Data Model

> **Status:** Proposed data model for the initial implementation\
> **Related document:** [`architecture.md`](architecture.md)\
> **Scope:** Runtime evidence, container and image identity, SBOM
> documents, package records, package-to-process attribution, and
> SBOM/runtime consistency results.

## 1. Purpose

This document defines the logical data model used by SupplyChainSentinel
to connect packaging metadata with runtime observations from
containerized workloads.

The model separates:

-   **source evidence** --- records received from runtime sensors,
    Kubernetes, container runtimes, and SBOM producers;
-   **normalized entities** --- stable representations of workloads,
    containers, images, SBOM documents, and packages;
-   **derived analysis** --- package attribution and consistency
    classifications produced by SupplyChainSentinel.

This separation is important. A derived association must not overwrite
or replace the source evidence from which it was produced. Each result
should be traceable to its input records, matching method, and rule
version.

The model is technology-neutral. It can be implemented using a
relational database, document storage, or a combination of both. The
initial implementation should prefer a relational representation for
entities and relationships, while retaining raw source payloads as JSON
or immutable object references.

## 2. Design principles

1.  **Immutable source references.** Preserve source event identifiers
    and original SBOM documents or their content-addressed references.
2.  **Digest-first artifact identity.** Use cryptographic image digests
    as primary image identity where available. Image tags are
    descriptive and mutable.
3.  **PURL-based package identity.** Use Package URLs when package
    ecosystem, name, and version can be represented reliably.
4.  **Explicit source and time.** Distinguish event time from ingestion
    time and record the source component.
5.  **No implicit certainty.** Unknown, ambiguous, and partially
    supported associations must be represented explicitly.
6.  **Versioned analysis.** Store the correlation method and rule
    version used to produce every derived result.
7.  **Scoped observations.** Runtime conclusions must be associated with
    a defined cluster, workload, image, and observation interval.
8.  **Data minimization.** Store only runtime fields needed for
    attribution and analysis. Sensitive fields such as process arguments
    should be excluded by default.

## 3. Entity overview

The core entities are:

  -----------------------------------------------------------------------
  Entity                              Purpose
  ----------------------------------- -----------------------------------
  `Workload`                          Kubernetes workload or other
                                      orchestration-level owner of
                                      containers

  `ContainerInstance`                 A particular running or terminated
                                      container instance

  `ImageArtifact`                     Container image identified
                                      primarily by digest

  `SBOMDocument`                      SBOM document associated with an
                                      image or artifact

  `PackageRecord`                     A component declared in an SBOM

  `RuntimeEvent`                      Normalized observation from a
                                      runtime event source

  `Attribution`                       A derived association between
                                      runtime evidence and a package

  `ConsistencyResult`                 A derived classification comparing
                                      SBOM declarations and runtime
                                      observations

  `EvidenceReference`                 Pointer and integrity metadata for
                                      raw source evidence
  -----------------------------------------------------------------------

The relationships are:

-   a workload can contain multiple container instances;
-   a container instance runs an image artifact;
-   an image artifact can be associated with one or more SBOM documents;
-   an SBOM document contains package records;
-   a container instance can emit multiple runtime events;
-   an attribution can link one runtime event to one or more candidate
    package records;
-   consistency results aggregate package declarations and runtime
    attributions over a defined observation window.

## 4. Common field conventions

### 4.1 Identifiers

Internal entities should use stable opaque identifiers, preferably UUIDs
or equivalent collision-resistant identifiers. Identifiers from external
systems must be stored separately from internal identifiers.

Examples:

-   `id` --- internal primary key;
-   `source_event_id` --- identifier supplied by the runtime event
    source;
-   `container_runtime_id` --- container identifier supplied by
    containerd or another runtime;
-   `image_digest` --- immutable image content digest;
-   `purl` --- package identifier in Package URL format.

Do not use a mutable image tag, pod name, or process ID as a globally
stable primary key.

### 4.2 Timestamps

Timestamps should be stored in UTC using an unambiguous representation,
such as RFC 3339 in API payloads and `TIMESTAMPTZ` in PostgreSQL.

The model distinguishes:

-   `event_time` --- time at which the source reports that an event
    occurred;
-   `observed_at` --- time at which the adapter received or observed the
    event;
-   `ingested_at` --- time at which the backend persisted the record;
-   `generated_at` --- time at which an SBOM producer generated the
    SBOM, if supplied;
-   `window_start` and `window_end` --- interval used for an aggregated
    consistency analysis.

Missing source timestamps must remain missing or be explicitly marked as
unavailable. They must not be silently replaced with ingestion time.

### 4.3 Digests

A digest should include its algorithm and value, for example:

``` text
sha256:0123456789abcdef...
```

The implementation must validate digest syntax and retain the algorithm.
A digest calculated by SupplyChainSentinel must be distinguished from a
digest supplied by an external source.

### 4.4 Optional and unknown values

A missing value must not be converted into a fabricated default. For
example:

-   unknown image digest is `null` with an associated resolution status;
-   missing package version remains absent;
-   unknown package-to-process mapping is represented by an attribution
    status;
-   unavailable file hash is not represented as a successful hash match.

Where a distinction between "not supplied", "not applicable", and "not
resolved" is important, use an explicit status field.

## 5. Entity specifications

### 5.1 Workload

Represents an orchestration-level workload that owns or creates
container instances.

  ------------------------------------------------------------------------------
  Field             Type                          Required Description
  ----------------- ---------------- --------------------- ---------------------
  `id`              UUID/string                        Yes Internal workload
                                                           identifier

  `cluster_id`      string                             Yes Identifier of the
                                                           Kubernetes cluster

  `namespace`       string                     Conditional Kubernetes namespace;
                                                           absent for
                                                           non-Kubernetes
                                                           sources

  `kind`            string                             Yes Workload kind,
                                                           e.g. Deployment,
                                                           StatefulSet,
                                                           DaemonSet, Job, Pod

  `name`            string                             Yes Workload name

  `external_uid`    string                              No Kubernetes UID or
                                                           equivalent external
                                                           identifier

  `labels`          object/map                          No Selected workload
                                                           labels, subject to
                                                           data-minimization
                                                           policy

  `created_at`      timestamp                           No Workload creation
                                                           time, if available

  `first_seen_at`   timestamp                          Yes First time
                                                           SupplyChainSentinel
                                                           observed the workload

  `last_seen_at`    timestamp                           No Most recent
                                                           observation time
  ------------------------------------------------------------------------------

**Identity rule:** `cluster_id` plus `external_uid` is preferred for
Kubernetes identity. Namespace, kind, and name are useful descriptive
attributes but may change or be reused.

### 5.2 ContainerInstance

Represents one container lifecycle instance. A restarted container
should normally be represented as a new instance even if it belongs to
the same pod and workload.

  ------------------------------------------------------------------------------------
  Field                    Type                          Required Description
  ------------------------ ---------------- --------------------- --------------------
  `id`                     UUID/string                        Yes Internal
                                                                  container-instance
                                                                  identifier

  `workload_id`            UUID/string                         No Link to the owning
                                                                  workload

  `cluster_id`             string                             Yes Cluster identifier

  `namespace`              string                              No Kubernetes namespace

  `pod_name`               string                              No Pod name

  `pod_uid`                string                              No Kubernetes pod UID

  `container_name`         string                              No Container name
                                                                  within the pod

  `container_runtime_id`   string                              No Runtime-provided
                                                                  container ID

  `image_artifact_id`      UUID/string                         No Resolved image
                                                                  artifact

  `image_reference`        string                              No Original image
                                                                  reference, including
                                                                  tag if supplied

  `image_digest`           string                              No Immutable image
                                                                  digest

  `identity_status`        enum                               Yes `resolved`,
                                                                  `partial`,
                                                                  `unresolved`

  `started_at`             timestamp                           No Container start time

  `ended_at`               timestamp                           No Container
                                                                  termination time

  `first_seen_at`          timestamp                          Yes First observation by
                                                                  the system

  `last_seen_at`           timestamp                           No Latest observation
  ------------------------------------------------------------------------------------

**Identity rule:** `container_runtime_id` is scoped to the runtime
environment and lifecycle. It must not be treated as a permanent
identity across container restarts.

### 5.3 ImageArtifact

Represents a container image or other deployable artifact.

  ---------------------------------------------------------------------------------
  Field                     Type                          Required Description
  ------------------------- ---------------- --------------------- ----------------
  `id`                      UUID/string                        Yes Internal
                                                                   image-artifact
                                                                   identifier

  `digest`                  string                     Conditional Immutable
                                                                   digest,
                                                                   preferably
                                                                   SHA-256

  `repository`              string                              No Registry and
                                                                   repository
                                                                   reference

  `tag`                     string                              No Mutable tag,
                                                                   retained as
                                                                   descriptive
                                                                   metadata

  `platform_os`             string                              No Image operating
                                                                   system

  `platform_architecture`   string                              No CPU architecture

  `platform_variant`        string                              No Platform
                                                                   variant, if
                                                                   supplied

  `source`                  string                             Yes Origin of the
                                                                   image identity
                                                                   information

  `first_seen_at`           timestamp                          Yes First
                                                                   observation

  `last_seen_at`            timestamp                           No Most recent
                                                                   observation
  ---------------------------------------------------------------------------------

**Uniqueness rule:** where a digest is available, the normalized digest
and platform should identify the image artifact. If only a tag is
available, the record must remain weaker or unresolved and must not be
treated as a verified immutable match.

### 5.4 SBOMDocument

Represents an SBOM document as received or generated.

  -------------------------------------------------------------------------------------
  Field                 Type                          Required Description
  --------------------- ---------------- --------------------- ------------------------
  `id`                  UUID/string                        Yes Internal SBOM identifier

  `image_artifact_id`   UUID/string                         No Associated image
                                                               artifact

  `subject_digest`      string                              No Digest of the artifact
                                                               described by the SBOM

  `format`              enum                               Yes `cyclonedx`, `spdx`, or
                                                               `other`

  `format_version`      string                              No SBOM format version

  `document_serial`     string                              No Document serial number
                                                               or namespace, where
                                                               applicable

  `document_digest`     string                             Yes Digest of the SBOM
                                                               document bytes

  `producer_name`       string                              No Tool or organization
                                                               that produced the
                                                               document

  `producer_version`    string                              No Producer version

  `generated_at`        timestamp                           No SBOM generation time

  `ingested_at`         timestamp                          Yes Time received by
                                                               SupplyChainSentinel

  `validation_status`   enum                               Yes `valid`,
                                                               `valid_with_warnings`,
                                                               `invalid`,
                                                               `not_validated`

  `source_uri`          string                              No Source location or
                                                               reference, if available

  `raw_evidence_id`     UUID/string                         No Link to retained
                                                               original document
  -------------------------------------------------------------------------------------

A new SBOM document must not silently replace an earlier document.
Multiple documents may describe the same image, for example when
generated by different tools or at different times. The system should
preserve their provenance and make the selected document explicit in
each analysis run.

### 5.5 PackageRecord

Represents a component declared in an SBOM. A package record belongs to
exactly one SBOM document.

  ----------------------------------------------------------------------------------
  Field                   Type                          Required Description
  ----------------------- ---------------- --------------------- -------------------
  `id`                    UUID/string                        Yes Internal
                                                                 package-record
                                                                 identifier

  `sbom_document_id`      UUID/string                        Yes Parent SBOM
                                                                 document

  `bom_ref`               string                              No SBOM-local
                                                                 component reference

  `purl`                  string                              No Package URL, if
                                                                 available

  `name`                  string                             Yes Component/package
                                                                 name

  `version`               string                              No Package version

  `type`                  string                              No Component type or
                                                                 package ecosystem

  `supplier`              string                              No Supplier or
                                                                 publisher

  `scope`                 string                              No Declared dependency
                                                                 scope, if present

  `license_expression`    string                              No License expression,
                                                                 if supplied

  `hashes`                array                               No Available
                                                                 package/component
                                                                 hashes

  `external_references`   array                               No Selected source
                                                                 references

  `properties`            object/array                        No Preserved relevant
                                                                 SBOM properties
  ----------------------------------------------------------------------------------

**Identity rule:** PURL is preferred when valid and sufficiently
specific. `bom_ref` is generally document-local and must not be treated
as a globally stable package identifier. Package name and version alone
may be ambiguous across ecosystems.

### 5.6 RuntimeEvent

Represents a normalized runtime observation. The original source payload
should be retained or referenced separately.

  ---------------------------------------------------------------------------------
  Field                     Type                          Required Description
  ------------------------- ---------------- --------------------- ----------------
  `id`                      UUID/string                        Yes Internal event
                                                                   identifier

  `source`                  string                             Yes Runtime sensor
                                                                   or adapter
                                                                   source

  `source_event_id`         string                              No Original event
                                                                   identifier

  `source_schema_version`   string                              No Source event
                                                                   schema/version

  `event_type`              string                             Yes Normalized event
                                                                   type

  `event_time`              timestamp                           No Time reported by
                                                                   the source

  `observed_at`             timestamp                          Yes Time adapter
                                                                   observed the
                                                                   event

  `ingested_at`             timestamp                          Yes Backend
                                                                   persistence time

  `container_instance_id`   UUID/string                         No Resolved
                                                                   container
                                                                   instance

  `process_pid`             integer                             No Process ID,
                                                                   scoped to the
                                                                   relevant
                                                                   host/container
                                                                   context

  `process_parent_pid`      integer                             No Parent process
                                                                   ID, if available

  `process_name`            string                              No Process name

  `executable_path`         string                              No Executable path,
                                                                   if available

  `executable_digest`       string                              No Executable file
                                                                   digest, if
                                                                   available

  `file_path`               string                              No File path
                                                                   associated with
                                                                   the event

  `file_digest`             string                              No File digest, if
                                                                   available

  `raw_evidence_id`         UUID/string                         No Link to original
                                                                   source payload

  `normalization_status`    enum                               Yes `normalized`,
                                                                   `partial`,
                                                                   `rejected`

  `normalization_errors`    array                               No Validation or
                                                                   normalization
                                                                   issues
  ---------------------------------------------------------------------------------

The initial event model should avoid storing process arguments by
default. If a later use case requires them, collection must be explicit,
documented, and configurable.

**Event identity:** use `(source, source_event_id)` as a deduplication
key when the source guarantees uniqueness. Otherwise, use a documented
source-specific composite key and time-bounded deduplication. Do not
deduplicate solely by process name and timestamp.

### 5.7 EvidenceReference

Represents a reference to original evidence or a retained source
document.

  -----------------------------------------------------------------------------------
  Field                Type                          Required Description
  -------------------- ---------------- --------------------- -----------------------
  `id`                 UUID/string                        Yes Internal evidence
                                                              identifier

  `evidence_type`      enum                               Yes `runtime_event`,
                                                              `sbom_document`,
                                                              `metadata_snapshot`,
                                                              `file_metadata`,
                                                              `other`

  `source`             string                             Yes Originating system or
                                                              tool

  `source_reference`   string                              No Source-specific
                                                              identifier or object
                                                              reference

  `content_digest`     string                              No Digest of retained
                                                              evidence content

  `media_type`         string                              No Content type

  `storage_uri`        string                              No Storage location or
                                                              object reference

  `captured_at`        timestamp                           No Source capture time

  `stored_at`          timestamp                          Yes Time retained by the
                                                              system

  `retention_status`   enum                               Yes `retained`,
                                                              `external_reference`,
                                                              `expired`,
                                                              `unavailable`
  -----------------------------------------------------------------------------------

The reference should not expose secrets or credentials embedded in
source payloads. Evidence retention and access policies should be
configurable.

### 5.8 Attribution

Represents an analytical association between a runtime event and a
package record. An attribution is a derived record and must not modify
either source entity.

  -----------------------------------------------------------------------------
  Field                 Type                          Required Description
  --------------------- ---------------- --------------------- ----------------
  `id`                  UUID/string                        Yes Attribution
                                                               identifier

  `runtime_event_id`    UUID/string                        Yes Runtime event
                                                               being evaluated

  `package_record_id`   UUID/string                         No Candidate or
                                                               matched package
                                                               record

  `sbom_document_id`    UUID/string                         No SBOM used in the
                                                               evaluation

  `image_artifact_id`   UUID/string                         No Image context
                                                               used

  `status`              enum                               Yes Attribution
                                                               status

  `method`              string                             Yes Matching method
                                                               or rule
                                                               identifier

  `rule_version`        string                             Yes Version of the
                                                               matching rules

  `confidence_score`    decimal                             No Optional score
                                                               in the range
                                                               \[0, 1\]

  `confidence_basis`    string                              No Explanation of
                                                               score semantics

  `evidence_refs`       array                              Yes References
                                                               supporting or
                                                               contradicting
                                                               the association

  `created_at`          timestamp                          Yes Attribution
                                                               creation time
  -----------------------------------------------------------------------------

Allowed `status` values:

-   `confirmed`
-   `probable`
-   `ambiguous`
-   `unattributed`
-   `not_applicable`

A record with `ambiguous` status may reference multiple candidate
packages. The schema may implement this as one attribution record with a
candidate list or as a parent attribution plus candidate rows. The
implementation should choose one representation and document it
consistently.

`confidence_score` is optional. If present, it represents a score
produced by the documented matching method; it must not be described as
a calibrated probability unless calibration has been experimentally
demonstrated.

### 5.9 ConsistencyResult

Represents a package-level or artifact-level result of comparing an SBOM
with runtime evidence over a defined observation window.

  --------------------------------------------------------------------------------------
  Field                          Type                          Required Description
  ------------------------------ ---------------- --------------------- ----------------
  `id`                           UUID/string                        Yes Result
                                                                        identifier

  `image_artifact_id`            UUID/string                         No Image artifact
                                                                        under analysis

  `sbom_document_id`             UUID/string                        Yes SBOM document
                                                                        selected for
                                                                        analysis

  `package_record_id`            UUID/string                         No Package record,
                                                                        for
                                                                        package-level
                                                                        results

  `classification`               enum                               Yes Consistency
                                                                        classification

  `window_start`                 timestamp                          Yes Start of
                                                                        observation
                                                                        window

  `window_end`                   timestamp                          Yes End of
                                                                        observation
                                                                        window

  `analysis_run_id`              UUID/string                        Yes Identifier of
                                                                        the analysis run

  `rule_version`                 string                             Yes Version of
                                                                        consistency
                                                                        rules

  `supporting_attribution_ids`   array                               No Attribution
                                                                        records
                                                                        supporting the
                                                                        result

  `evidence_refs`                array                              Yes Evidence
                                                                        references used

  `limitations`                  array                               No Known evidence
                                                                        gaps or
                                                                        interpretation
                                                                        limits

  `created_at`                   timestamp                          Yes Result creation
                                                                        time
  --------------------------------------------------------------------------------------

Allowed `classification` values:

-   `declared_and_observed`
-   `declared_not_observed`
-   `observed_not_declared`
-   `modified_or_mismatched`
-   `unresolved`

**Interpretation:** `declared_not_observed` means that no attributable
observation was collected during the specified window under the
configured workload and sensor conditions. It does not prove that the
package is unused or unnecessary.

`observed_not_declared` means that runtime evidence was attributed to a
package not present in the selected SBOM. Possible explanations include
incomplete SBOM coverage, an incorrect SBOM-to-image association,
dynamically introduced files, or an attribution error. It is not, by
itself, proof of compromise.

`modified_or_mismatched` must only be used when the implementation has
evidence sufficient to support a comparison. A path difference or
missing hash alone must not be reported as a verified file modification.

## 6. Enumerations and controlled values

The following values are proposed for the initial version. They should
be represented as database constraints or application-level validation
rules.

### 6.1 Identity status

  -----------------------------------------------------------------------
  Value                               Meaning
  ----------------------------------- -----------------------------------
  `resolved`                          Identity linked using the required
                                      evidence

  `partial`                           Some identity fields are known, but
                                      the link is incomplete

  `unresolved`                        No reliable identity association
                                      could be established
  -----------------------------------------------------------------------

### 6.2 SBOM validation status

  Value                   Meaning
  ----------------------- ------------------------------------------------
  `valid`                 Document passed the selected validation checks
  `valid_with_warnings`   Document passed but has reported warnings
  `invalid`               Document failed validation
  `not_validated`         Validation has not been performed

### 6.3 Event normalization status

  -----------------------------------------------------------------------
  Value                               Meaning
  ----------------------------------- -----------------------------------
  `normalized`                        Required fields were parsed and
                                      normalized

  `partial`                           Event was retained but one or more
                                      fields could not be normalized

  `rejected`                          Event could not be accepted into
                                      the normalized event store
  -----------------------------------------------------------------------

Rejected events should still be represented in ingestion diagnostics
where practical, including a reason and a reference to the source
payload if retention is permitted.

## 7. Key relationships and integrity constraints

The implementation should enforce the following constraints:

1.  Every `PackageRecord` belongs to one `SBOMDocument`.
2.  Every `ConsistencyResult` references the SBOM document used for that
    analysis.
3.  Every `Attribution` references one `RuntimeEvent`.
4.  A `package_record_id`, when present, must refer to a package in the
    SBOM selected for that attribution.
5.  A container's `image_artifact_id` should agree with its recorded
    image digest where both are available.
6.  `window_start` must be earlier than or equal to `window_end`.
7.  A confidence score, when present, must be within the inclusive range
    0 to 1.
8.  An SBOM document digest must identify the exact document bytes
    retained or referenced.
9.  Derived results must identify the rule version and analysis run that
    produced them.
10. Deleting or expiring raw evidence must not silently make derived
    results appear fully reproducible. Evidence availability must be
    updated explicitly.

Where source data is incomplete, the system should preserve the
incomplete record and its resolution status rather than violate
integrity by inventing relationships.

## 8. Suggested relational schema

The following SQL is an illustrative PostgreSQL starting point. It is
not a migration-ready schema: field lengths, indexes, JSON validation,
foreign-key actions, and partitioning should be adjusted after the
ingestion and query patterns are tested.

``` sql
CREATE TABLE image_artifact (
    id UUID PRIMARY KEY,
    digest TEXT,
    repository TEXT,
    tag TEXT,
    platform_os TEXT,
    platform_architecture TEXT,
    platform_variant TEXT,
    source TEXT NOT NULL,
    first_seen_at TIMESTAMPTZ NOT NULL,
    last_seen_at TIMESTAMPTZ,
    CHECK (digest IS NULL OR digest ~ '^[a-z0-9_+.-]+:[A-Fa-f0-9]+$')
);

CREATE TABLE sbom_document (
    id UUID PRIMARY KEY,
    image_artifact_id UUID REFERENCES image_artifact(id),
    subject_digest TEXT,
    format TEXT NOT NULL CHECK (format IN ('cyclonedx', 'spdx', 'other')),
    format_version TEXT,
    document_serial TEXT,
    document_digest TEXT NOT NULL,
    producer_name TEXT,
    producer_version TEXT,
    generated_at TIMESTAMPTZ,
    ingested_at TIMESTAMPTZ NOT NULL,
    validation_status TEXT NOT NULL CHECK (
        validation_status IN ('valid', 'valid_with_warnings', 'invalid', 'not_validated')
    ),
    source_uri TEXT,
    raw_evidence_id UUID
);

CREATE TABLE package_record (
    id UUID PRIMARY KEY,
    sbom_document_id UUID NOT NULL REFERENCES sbom_document(id),
    bom_ref TEXT,
    purl TEXT,
    name TEXT NOT NULL,
    version TEXT,
    package_type TEXT,
    supplier TEXT,
    scope TEXT,
    license_expression TEXT,
    hashes JSONB,
    external_references JSONB,
    properties JSONB
);

CREATE TABLE container_instance (
    id UUID PRIMARY KEY,
    workload_id UUID,
    cluster_id TEXT NOT NULL,
    namespace TEXT,
    pod_name TEXT,
    pod_uid TEXT,
    container_name TEXT,
    container_runtime_id TEXT,
    image_artifact_id UUID REFERENCES image_artifact(id),
    image_reference TEXT,
    image_digest TEXT,
    identity_status TEXT NOT NULL CHECK (
        identity_status IN ('resolved', 'partial', 'unresolved')
    ),
    started_at TIMESTAMPTZ,
    ended_at TIMESTAMPTZ,
    first_seen_at TIMESTAMPTZ NOT NULL,
    last_seen_at TIMESTAMPTZ
);

CREATE TABLE runtime_event (
    id UUID PRIMARY KEY,
    source TEXT NOT NULL,
    source_event_id TEXT,
    source_schema_version TEXT,
    event_type TEXT NOT NULL,
    event_time TIMESTAMPTZ,
    observed_at TIMESTAMPTZ NOT NULL,
    ingested_at TIMESTAMPTZ NOT NULL,
    container_instance_id UUID REFERENCES container_instance(id),
    process_pid BIGINT,
    process_parent_pid BIGINT,
    process_name TEXT,
    executable_path TEXT,
    executable_digest TEXT,
    file_path TEXT,
    file_digest TEXT,
    raw_evidence_id UUID,
    normalization_status TEXT NOT NULL CHECK (
        normalization_status IN ('normalized', 'partial', 'rejected')
    ),
    normalization_errors JSONB
);

CREATE TABLE attribution (
    id UUID PRIMARY KEY,
    runtime_event_id UUID NOT NULL REFERENCES runtime_event(id),
    package_record_id UUID REFERENCES package_record(id),
    sbom_document_id UUID REFERENCES sbom_document(id),
    image_artifact_id UUID REFERENCES image_artifact(id),
    status TEXT NOT NULL CHECK (
        status IN ('confirmed', 'probable', 'ambiguous', 'unattributed', 'not_applicable')
    ),
    method TEXT NOT NULL,
    rule_version TEXT NOT NULL,
    confidence_score NUMERIC(5,4),
    confidence_basis TEXT,
    evidence_refs JSONB NOT NULL DEFAULT '[]'::jsonb,
    created_at TIMESTAMPTZ NOT NULL,
    CHECK (confidence_score IS NULL OR confidence_score BETWEEN 0 AND 1)
);

CREATE TABLE consistency_result (
    id UUID PRIMARY KEY,
    image_artifact_id UUID REFERENCES image_artifact(id),
    sbom_document_id UUID NOT NULL REFERENCES sbom_document(id),
    package_record_id UUID REFERENCES package_record(id),
    classification TEXT NOT NULL CHECK (
        classification IN (
            'declared_and_observed',
            'declared_not_observed',
            'observed_not_declared',
            'modified_or_mismatched',
            'unresolved'
        )
    ),
    window_start TIMESTAMPTZ NOT NULL,
    window_end TIMESTAMPTZ NOT NULL,
    analysis_run_id UUID NOT NULL,
    rule_version TEXT NOT NULL,
    supporting_attribution_ids JSONB,
    evidence_refs JSONB NOT NULL DEFAULT '[]'::jsonb,
    limitations JSONB,
    created_at TIMESTAMPTZ NOT NULL,
    CHECK (window_start <= window_end)
);
```

The SQL uses JSONB for evidence-reference lists and selected SBOM
properties to keep the example compact. A production implementation may
normalize these into separate tables to support referential integrity
and efficient querying.

## 9. API representation examples

The following examples illustrate the intended logical payloads. They
are not yet a versioned API contract.

### 9.1 Normalized runtime event

``` json
{
  "id": "a1a0a0a0-1111-4222-8333-123456789abc",
  "source": "tetragon",
  "source_event_id": "source-event-001",
  "event_type": "process_exec",
  "event_time": "2026-12-30T10:15:30Z",
  "observed_at": "2026-12-30T10:15:30.120Z",
  "container_instance_id": "b2b0b0b0-2222-4333-8444-123456789abc",
  "process_pid": 481,
  "process_name": "worker",
  "executable_path": "/usr/local/bin/worker",
  "executable_digest": null,
  "normalization_status": "partial",
  "raw_evidence_id": "c3c0c0c0-3333-4444-8555-123456789abc"
}
```

The identifiers and values above are illustrative. A missing executable
digest is represented as `null`; the event must not be treated as a
hash-confirmed package match.

### 9.2 Package attribution

``` json
{
  "id": "d4d0d0d0-4444-4555-8666-123456789abc",
  "runtime_event_id": "a1a0a0a0-1111-4222-8333-123456789abc",
  "package_record_id": "e5e0e0e0-5555-4666-8777-123456789abc",
  "sbom_document_id": "f6f0f0f0-6666-4777-8888-123456789abc",
  "status": "probable",
  "method": "executable_path_package_file_index",
  "rule_version": "0.1.0",
  "confidence_score": null,
  "confidence_basis": "Candidate matched by executable path; no file digest was available.",
  "evidence_refs": [
    "a1a0a0a0-1111-4222-8333-123456789abc"
  ],
  "created_at": "2026-12-30T10:15:31Z"
}
```

This example deliberately uses `probable`, not `confirmed`, because path
matching without a file digest or equivalent strong evidence may be
insufficient for exact attribution.

### 9.3 Consistency result

``` json
{
  "id": "07070707-7777-4888-8999-123456789abc",
  "sbom_document_id": "f6f0f0f0-6666-4777-8888-123456789abc",
  "package_record_id": "e5e0e0e0-5555-4666-8777-123456789abc",
  "classification": "declared_and_observed",
  "window_start": "2026-12-30T10:00:00Z",
  "window_end": "2026-12-30T11:00:00Z",
  "analysis_run_id": "08080808-8888-4999-9000-123456789abc",
  "rule_version": "0.1.0",
  "supporting_attribution_ids": [
    "d4d0d0d0-4444-4555-8666-123456789abc"
  ],
  "limitations": [
    "The classification reflects events collected during the stated observation window."
  ],
  "created_at": "2026-12-30T11:00:05Z"
}
```

## 10. Indexing and query considerations

The following indexes are likely to be useful. Final index selection
should be based on measured query patterns and data volume.

  ------------------------------------------------------------------------------------------------
  Entity                  Candidate index                                  Purpose
  ----------------------- ------------------------------------------------ -----------------------
  `ImageArtifact`         unique or partial index on normalized digest and Resolve image identity
                          platform                                         

  `SBOMDocument`          `image_artifact_id`, `document_digest`           Find SBOMs for an image
                                                                           and detect duplicate
                                                                           documents

  `PackageRecord`         `sbom_document_id`, `purl`                       Package lookup within
                                                                           an SBOM

  `ContainerInstance`     `container_runtime_id`, `image_digest`,          Resolve runtime context
                          `(cluster_id, namespace, pod_uid)`               

  `RuntimeEvent`          `(container_instance_id, event_time)`            Retrieve events for a
                                                                           container and time
                                                                           interval

  `RuntimeEvent`          `(source, source_event_id)` where source IDs are Idempotent ingestion
                          stable                                           

  `Attribution`           `runtime_event_id`, `package_record_id`,         Inspect package
                          `status`                                         attribution

  `ConsistencyResult`     `(sbom_document_id, window_start, window_end)`   Query analysis results
                                                                           by SBOM and interval
  ------------------------------------------------------------------------------------------------

For high-volume runtime events, time-based partitioning may be
appropriate. Partitioning should be introduced only after realistic
ingestion tests demonstrate a need. Retention and archival policies must
be explicit.

## 11. Data lifecycle

A typical lifecycle is:

1.  **Acquire:** receive an SBOM, runtime event, or orchestration
    metadata record.
2.  **Validate:** check schema, identifiers, timestamps, and required
    fields.
3.  **Normalize:** map source fields into the internal model while
    preserving source references.
4.  **Resolve identity:** associate containers with image artifacts and
    SBOM documents where evidence permits.
5.  **Correlate:** produce package attribution records with method and
    provenance.
6.  **Analyze:** generate consistency results for a defined observation
    window.
7.  **Expose:** provide query and export access to source evidence and
    derived records.
8.  **Retain or expire:** apply configured retention rules and record
    evidence availability.

Reprocessing should be possible when correlation rules change. Each
reprocessing run should produce a new analysis-run identifier and rule
version rather than silently rewriting the historical result.

## 12. Data quality and interpretation rules

The following rules are mandatory for interpreting results:

-   An SBOM package declaration is not proof that the package was loaded
    or executed.
-   A runtime process event is not proof that every dependency used by
    the process has been identified.
-   A package with no observed event is not necessarily unused.
-   A path-based match is weaker than a verified content-hash match.
-   A container tag is weaker identity evidence than an immutable image
    digest.
-   An `observed_not_declared` result is a discrepancy, not proof of
    malicious activity.
-   A `modified_or_mismatched` result requires evidence of an actual
    mismatch; absence of evidence is not evidence of modification.
-   A confidence score is not a probability unless its calibration has
    been demonstrated.
-   Results are valid only for the sensor configuration, workload, and
    observation window recorded with them.

## 13. Initial implementation priorities

The first implementation should focus on the smallest coherent model
that supports the research question:

1.  `ImageArtifact`, `SBOMDocument`, and `PackageRecord` for packaging
    metadata.
2.  `ContainerInstance` and `RuntimeEvent` for runtime evidence.
3.  `Attribution` for package-to-process correlation.
4.  `ConsistencyResult` for SBOM/runtime comparison.
5.  `EvidenceReference` and rule-version metadata for traceability.

Workload metadata, evidence retention, and query indexes should be
implemented to the extent required by the selected runtime source and
experimental deployment.

The model should evolve through versioned migrations. Changes to
identifiers, attribution semantics, or consistency classifications must
be documented because they can affect the interpretation and
comparability of experimental results.
