# SupplyChainSentinel Architecture

## 1. Purpose

SupplyChainSentinel is designed to collect runtime security evidence and
evaluate its consistency with software packaging metadata, including
Software Bills of Materials (SBOMs). Its central function is an
**SBOM-to-Runtime Consistency Verification Engine** that correlates
runtime observations with package records associated with a specific
container image.

The system complements existing tools: SBOM generators provide packaging
metadata; runtime sensors provide process and execution evidence;
SupplyChainSentinel correlates these sources and produces
evidence-backed consistency findings. This document describes the target
architecture. Integrations and components must be described as
implemented only after they have been developed and tested.

## 2. Architectural Goals

1.  Evidence-based attribution of runtime observations to package
    records.
2.  Immutable image-digest identity for selecting the corresponding
    SBOM.
3.  Conservative decisions that preserve ambiguous and unresolved cases.
4.  Separation of source evidence from derived interpretations.
5.  Reproducibility through retained provenance, versions, and rules.
6.  Interoperability with established SBOM formats and runtime
    monitoring tools.
7.  Modular components that can be developed and deployed independently.

## 3. High-Level Architecture

The logical architecture consists of six layers: Packaging Metadata
Acquisition; Runtime Evidence Collection; Evidence and Metadata Storage;
Package-to-Process Correlation; SBOM-to-Runtime Consistency Analysis;
API and Reporting.

```{=html}
<pre>
+---------------------------------------------------------------+
|                    Kubernetes Workloads                       |
|              Container Images / Running Containers             |
+-------------------------------+-------------------------------+
                                |
                 +--------------+--------------+
                 |                             |
                 v                             v
+--------------------------------+  +----------------------------+
| Packaging Metadata Acquisition |  | Runtime Evidence Collection|
| SBOM generator (e.g. Syft)     |  | Runtime sensor              |
| SPDX / CycloneDX ingestion     |  | (e.g. Tetragon or Falco)    |
| PURL and file metadata         |  | Process / execution events  |
+---------------+----------------+  +--------------+-------------+
                |                                  |
                v                                  v
+---------------------------------------------------------------+
|                Evidence and Metadata Storage                  |
| SBOMs | Image identities | Runtime events | Provenance         |
+-------------------------------+-------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|                Package-to-Process Correlation                 |
| Container resolution -> Image digest -> SBOM selection        |
| Candidate discovery -> Evidence matching -> Attribution       |
+-------------------------------+-------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|                 Consistency Analysis                          |
| Declared and observed | Declared, not observed                 |
| Observed, not declared | Modified / mismatched | Unresolved    |
+-------------------------------+-------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|                    API and Reporting                          |
| JSON findings | Evidence references | Reports | Integrations   |
+---------------------------------------------------------------+
</pre>
```
The diagram represents logical data flow, not a mandatory deployment
topology. During early development, several logical components may run
together.

## 4. Component Responsibilities

### 4.1 Packaging Metadata Acquisition

**Purpose:** obtain and normalize package metadata for container images.

Responsibilities include integrating with an SBOM generator such as Syft
or ingesting existing SPDX/CycloneDX documents; validating document
structure and supported specification versions; extracting package
identifiers, versions, suppliers, PURLs, and available file metadata;
associating each SBOM with the immutable digest of the image it
describes; and retaining generator details, timestamps, and source
provenance.

PURLs are the preferred normalized package identifiers when available.
Package names alone are insufficient to distinguish packages across
ecosystems, namespaces, and versions. The acquisition layer must not
assume that every SBOM contains file hashes or package-to-file ownership
information. Missing metadata is recorded as a limitation that can
affect attribution.

**Inputs:** image reference and digest, supplied SBOM or image scan
request.

**Outputs:** validated SBOM document and normalized package records.

### 4.2 Runtime Evidence Collection

**Purpose:** collect runtime observations from containers and Kubernetes
workloads.

A runtime sensor such as Tetragon or Falco can provide process execution
and related security events. The initial implementation should select
and integrate one sensor before adding another. The architecture does
not require both sensors to run simultaneously.

Relevant event fields may include event timestamp; node and Kubernetes
workload identity; namespace, pod, and container identity; container or
image identifier where available; executable path and process identity;
parent-process context; file or executable hash where supported; and
sensor-specific event type and metadata.

The collector should preserve the original event, or a loss-minimized
representation, together with sensor name and version. Normalization
must not discard fields required to interpret or verify the evidence.

**Inputs:** runtime events and Kubernetes/container metadata.

**Outputs:** normalized runtime events with collection provenance.

### 4.3 Evidence and Metadata Storage

**Purpose:** retain source evidence and derived results for traceability
and reprocessing.

The storage layer logically separates SBOM documents and normalized
package records; image artifacts and immutable digests; workload and
container identity records; raw or normalized runtime events;
package-to-process attribution results; consistency-analysis findings;
and processing provenance and version information.

Original SBOM documents and runtime events should remain available
independently of derived results. Attribution and consistency findings
are interpretations that may change when rules or algorithms are
updated.

The physical storage technology is an implementation choice. A
relational database can store normalized entities and relationships,
while larger event payloads or archived evidence may be retained in an
object or file store. The initial implementation should avoid
unnecessary infrastructure dependencies.

### 4.4 Package-to-Process Correlation Engine

**Purpose:** map runtime process or executable observations to package
records in the SBOM associated with the relevant container image.

The engine follows this pipeline:

1.  **Event eligibility:** determine whether the event is relevant to
    package attribution.
2.  **Container resolution:** resolve the event to a container instance
    and Kubernetes workload where possible.
3.  **Image identity resolution:** identify the immutable image digest.
4.  **SBOM selection:** select the SBOM associated with that digest.
5.  **Candidate discovery:** identify candidate package records using
    paths, file metadata, PURLs, and package ownership information.
6.  **Evidence matching:** compare runtime evidence with package and
    file metadata.
7.  **Attribution decision:** produce a conservative status and retain
    supporting evidence references.

Evidence may include exact file-hash matches, immutable image identity,
package file ownership, executable paths, and contextual metadata. A
process name or mutable image tag alone should not normally be
sufficient for a confirmed package attribution.

Attribution outcomes:

-   `confirmed` --- strong evidence supports a unique package
    attribution;
-   `probable` --- evidence supports a candidate but does not meet the
    confirmation threshold;
-   `ambiguous` --- multiple candidates remain plausible;
-   `unattributed` --- no suitable package candidate was found;
-   `not_applicable` --- the event is outside the defined attribution
    scope.

A numerical confidence score must not be presented as a calibrated
probability unless calibrated against an independent ground-truth
dataset. Detailed matching rules are specified in
`correlation-engine.md`.

### 4.5 Consistency Analyzer

**Purpose:** compare SBOM declarations with package-level runtime
attributions over a defined observation window.

The analyzer consumes an SBOM, its image identity, package records,
attribution results, observation-window boundaries, and sensor-coverage
information.

Primary finding classes:

-   `declared_and_observed`;
-   `declared_not_observed`;
-   `observed_not_declared`;
-   `modified_or_mismatched`;
-   `unresolved`.

The analyzer must account for attribution quality and sensor coverage.
Absence of an observed event is not sufficient to claim that a package
was not used when coverage is partial, insufficient, or unknown. A
`modified_or_mismatched` finding requires positive evidence of a
difference, such as a verified file-digest mismatch. Missing hashes
alone do not establish modification. Detailed semantics are specified in
`consistency-analysis.md`.

### 4.6 API and Reporting

**Purpose:** expose analysis results and evidence references to users
and other tools.

The initial interface may provide SBOM submission or registration;
retrieval of image and SBOM metadata; retrieval of runtime evidence
summaries; execution or retrieval of correlation results; execution or
retrieval of consistency reports; and filtering by image digest,
workload, observation window, and finding class.

JSON is the primary machine-readable representation. Any extensions to
SPDX or CycloneDX must be explicitly identified as custom properties or
extensions, not presented as standard fields.

The API should expose finding status, evidence references, provenance,
and analysis version. A finding should identify the SBOM, image, and
observation window to which it applies. A user interface is optional and
is not required for the core engine.

## 5. Core Data Flow

### 5.1 Image and SBOM Registration

1.  Select an image and resolve its immutable digest.
2.  Generate or supply an SBOM.
3.  Validate and normalize the SBOM.
4.  Store the document and package records with the image digest and
    provenance.

The digest is the binding identity between the image and its SBOM. A
mutable tag may be retained as descriptive metadata but must not replace
digest-based association.

### 5.2 Runtime Event Collection

1.  Deploy a workload using the image.
2.  Collect relevant events using the selected runtime sensor.
3.  Associate events with available container and Kubernetes metadata.
4.  Normalize and persist events with source provenance.
5.  Record sensor health and collection interruptions where detectable.

### 5.3 Correlation

1.  Read eligible runtime events.
2.  Resolve the container and image identity.
3.  Select the SBOM associated with the image digest.
4.  Discover candidate package records.
5.  Evaluate the available evidence.
6.  Store the attribution outcome and supporting evidence references.

If the image digest or required container identity cannot be resolved,
the engine must preserve an unresolved outcome rather than silently
selecting an SBOM by tag or package name.

### 5.4 Consistency Analysis

1.  Select an SBOM and observation window.
2.  Retrieve package records and relevant attribution results.
3.  Determine which packages have qualifying runtime observations.
4.  Evaluate declared/observed relationships and verified mismatches.
5.  Consider sensor coverage and attribution status.
6.  Store a versioned report with provenance.

### 5.5 Reporting

Each finding should include, where applicable, image digest and SBOM
identity; observation-window boundaries; package identity, preferably
PURL; finding classification; attribution status and rule identifier;
supporting evidence references; sensor-coverage status; and analyzer and
rule-set versions.

## 6. Identity and Evidence Principles

### 6.1 Image Identity

An immutable image digest is the primary identifier for an image
artifact. Tags are mutable and may point to different image contents
over time. An SBOM must therefore be associated with the digest of the
image from which it was generated.

### 6.2 Workload and Container Identity

Runtime events should be associated with a container instance and, where
available, Kubernetes workload context. Namespace, pod, container, and
node identifiers help distinguish instances but do not replace
image-digest verification.

### 6.3 Package Identity

PURL is the preferred package identity when available. Ecosystem, name,
version, and supplier metadata may be retained for normalization and
diagnostics. A name-only match is not definitive when multiple package
records may share that name.

### 6.4 Evidence Preservation

Every attribution should retain references to the evidence that produced
it. The system should distinguish direct evidence, such as an exact
file-hash match; contextual evidence, such as container and image
identity; inferred evidence, such as a candidate selected from path or
package metadata; and missing evidence, which must not be interpreted as
a positive match.

## 7. Deployment View

### 7.1 Initial Integrated Deployment

For an initial prototype, acquisition, correlation, analysis, and API
components may run as a small set of services in the existing Kubernetes
cluster. The runtime sensor is deployed according to its operational
requirements, potentially including node-level privileges or DaemonSet
deployment.

This arrangement limits deployment complexity while the data model and
core algorithms are validated.

### 7.2 Separated Deployment

As the system evolves, components may be separated into a node-level
runtime sensor and collector; central ingestion and storage services;
SBOM acquisition and normalization service; correlation workers;
consistency-analysis workers; and API and reporting service.

Separation can support independent scaling and fault isolation. It
should be introduced where measurements or operational requirements
justify the additional complexity.

### 7.3 External Integrations

Potential integrations include Syft for SBOM generation; SPDX and
CycloneDX for SBOM interchange; Tetragon or Falco for runtime telemetry;
Kubernetes and containerd for workload and container context; and GUAC
or other supply-chain systems for downstream consumption of normalized
metadata.

These are integration points, not claims that all integrations are
already implemented. Implementation status must be documented
separately.

## 8. Security, Privacy, and Trust Boundaries

Runtime events can contain sensitive operational information. The system
should apply access controls and data-minimization principles.

-   Restrict access to raw runtime events and detailed process metadata.
-   Authenticate API clients and authorize access to workloads and
    reports.
-   Protect stored evidence and configuration in transit and at rest.
-   Avoid collecting command-line arguments or environment values unless
    required and explicitly permitted.
-   Define retention periods for raw events and derived findings.
-   Sanitize evidence before publishing public evaluation datasets.
-   Record sensor identity and provenance to distinguish observed
    evidence from user-supplied metadata.

Runtime telemetry must not be assumed to be complete or inherently
trustworthy. Sensor health, collection gaps, and evidence origin should
be represented where possible.

## 9. Failure Handling

The architecture should preserve partial results and explicitly
represent failures.

-   **SBOM unavailable:** retain runtime events, but do not perform
    package attribution for the affected image.
-   **Image digest unresolved:** do not select an SBOM solely by mutable
    tag; return an unresolved identity outcome.
-   **Sensor unavailable:** mark the observation period as
    coverage-limited.
-   **Incomplete package metadata:** retain candidate matches and
    unresolved outcomes without fabricating package ownership.
-   **Storage interruption:** do not report successful persistence when
    evidence was not durably stored.
-   **Analysis failure:** preserve source evidence and record the failed
    processing attempt so analysis can be retried.
-   **Rule update:** retain the previous result and create a new
    versioned result rather than overwriting historical interpretation.

A failure in one stage should not cause the loss of source evidence
collected by another stage.

## 10. Observability and Operations

Operational telemetry should show whether evidence is being collected
and processed as expected. Useful indicators include runtime events
received and rejected; sensor health and collection gaps; events
awaiting correlation; confirmed, probable, ambiguous, and unresolved
attribution counts; SBOM validation failures; consistency-analysis
duration and finding counts; storage errors and queue depth where
applicable; and component CPU and memory utilization.

Operational metrics must be distinguished from security findings. A high
unresolved-attribution count may indicate incomplete metadata or a
configuration problem; it is not by itself evidence of malicious
behavior.

## 11. Constraints and Non-Goals

The initial system is not intended to replace SBOM generators or package
managers; replace runtime detection and response platforms; claim that
every installed package must be observed during a finite runtime window;
infer malicious intent solely from an `observed_not_declared` finding;
make vulnerability prioritization its primary function; treat a package
name or mutable image tag as sufficient identity evidence; guarantee
complete runtime visibility independently of sensor coverage; or require
a proprietary cloud platform.

The core contribution is the evidence-preserving correlation and
consistency-analysis layer between packaging metadata and runtime
observations.

## 12. Relationship to Other Project Documents

This document defines component boundaries and data flow. It should be
read together with:

-   `data-model.md` --- entities, relationships, identifiers, and
    evidence representation;
-   `correlation-engine.md` --- package-to-process matching, evidence
    rules, and attribution statuses;
-   `consistency-analysis.md` --- consistency classifications and
    observation-window semantics;
-   `experimental-methodology.md` --- test scenarios, ground truth,
    metrics, and reproducibility requirements.

Changes to identifiers, attribution statuses, or consistency
classifications should be reflected consistently across these documents
and the implementation.
