# SupplyChainSentinel

**An Open-Source Runtime Security Metadata Collector for Containerized Software Supply Chains**

![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)
![Python](https://img.shields.io/badge/Python-3.11-blue.svg)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420.svg?logo=ubuntu&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Containerized-326CE5.svg?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED.svg?logo=docker&logoColor=white)
![SBOM](https://img.shields.io/badge/SBOM-SPDX%20%7C%20CycloneDX-orange.svg)
![GitHub](https://img.shields.io/badge/Source-GitHub-181717.svg?logo=github&logoColor=white)
![Status](https://img.shields.io/badge/Project-Under%20Development-yellow.svg)

SupplyChainSentinel is an open-source project focused on connecting software packaging metadata with evidence collected from running containerized workloads. Its central research and engineering objective is to determine whether runtime observations can be reliably attributed to packages declared in a Software Bill of Materials (SBOM), and to identify evidence-backed inconsistencies between declared software composition and observed execution.

The project is designed for cloud-native environments, with an initial focus on Kubernetes and container images.

> **Project status:** The repository documentation describes the target architecture, data model, correlation logic, consistency semantics, experimental methodology, and implementation roadmap. Integrations and capabilities described as planned or potential are not necessarily implemented. This README does not claim that the complete system is already operational or experimentally validated.

---

## Table of contents

- [Motivation](#motivation)
- [What SupplyChainSentinel does](#what-supplychainsentinel-does)
- [Core concept: SBOM-to-runtime consistency](#core-concept-sbom-to-runtime-consistency)
- [Design principles](#design-principles)
- [High-level architecture](#high-level-architecture)
- [Processing workflow](#processing-workflow)
- [Attribution and consistency outcomes](#attribution-and-consistency-outcomes)
- [Technology and integration direction](#technology-and-integration-direction)
- [Documentation](#documentation)
- [Development environment](#development-environment)
- [Implementation roadmap](#implementation-roadmap)
- [Experimental evaluation](#experimental-evaluation)
- [Security, privacy, and responsible use](#security-privacy-and-responsible-use)
- [Contributing](#contributing)
- [Project scope and non-goals](#project-scope-and-non-goals)
- [License](#license)

## Motivation

Container images are commonly described through packaging metadata and SBOMs. Runtime security tools, in turn, report process execution and other events observed while workloads are running. These sources provide complementary but different views:

- An SBOM describes packages and components associated with a software artifact.
- A runtime sensor reports selected events from an executing container or host.
- Neither source, in isolation, establishes a reliable package-level relationship between declared components and observed execution.

A runtime process path or process name does not necessarily identify a unique package. An image tag can change over time and is not a reliable immutable artifact identifier. SBOMs may also lack file-level hashes or package-to-file ownership information. In addition, the absence of a runtime event does not prove that a package is unused: the result depends on the observation window, sensor capabilities, and collection coverage.

SupplyChainSentinel addresses this gap by retaining source evidence, resolving container and image identity, correlating runtime observations with package records, and reporting consistency findings together with their supporting evidence and limitations.

## What SupplyChainSentinel does

The target system is intended to provide the following capabilities:

1. **Acquire packaging metadata** by ingesting existing SPDX or CycloneDX SBOM documents and, where integrated, generating SBOMs for container images.
2. **Resolve immutable image identity** and associate an SBOM with the image digest it describes.
3. **Collect runtime evidence** from selected containerized workloads through a supported runtime sensor.
4. **Preserve evidence and provenance**, including source identifiers, timestamps, sensor details, and processing versions.
5. **Correlate processes with packages** using available file metadata, hashes, paths, package ownership information, and contextual identity.
6. **Analyze SBOM/runtime consistency** over an explicitly defined observation window.
7. **Produce machine-readable findings** that retain evidence references and distinguish confirmed, uncertain, and unresolved cases.

The exact event types, supported SBOM fields, package ecosystems, sensor capabilities, and output interfaces will be documented against the implementation as they are developed and validated.

## Core concept: SBOM-to-runtime consistency

The central component is the **SBOM-to-Runtime Consistency Verification Engine**.

It combines two kinds of information:

- **Declared composition:** package records and related metadata from an SBOM associated with a specific container image digest.
- **Observed execution:** runtime events attributed, with an explicit evidence level, to processes or executable files in containers created from that image.

The engine does not treat every runtime event as proof that a particular package was executed. Instead, it evaluates the available evidence and preserves uncertainty where a unique attribution cannot be established.

The resulting analysis compares declared package records with package-level runtime observations during a defined observation window. It can identify packages that are both declared and observed, declared but not observed under the available coverage, observed but absent from the selected SBOM, or associated with positive evidence of a mismatch. Cases that cannot be resolved reliably remain unresolved.

This approach is intended to complement existing SBOM generators, runtime sensors, and software supply-chain analysis platforms rather than replace them.

## Design principles

- **Evidence before inference.** Every attribution and consistency finding should be traceable to source evidence and an explicit rule.
- **Immutable artifact identity.** An image digest is the primary key for associating an image with its SBOM; mutable tags are not sufficient as the authoritative identity.
- **Conservative attribution.** A process name or path alone should not be treated as strong proof of package ownership.
- **Uncertainty is a valid result.** Ambiguous, unattributed, and unresolved cases must remain visible instead of being forced into a positive or negative conclusion.
- **Source/derived data separation.** Original SBOM documents and runtime events should remain independently available so that derived results can be recomputed when rules change.
- **Coverage-aware analysis.** A lack of observed events must be interpreted in the context of sensor coverage and the observation window.
- **Reproducibility.** Reports should identify relevant input artifacts, timestamps, tool versions, and rule/analyzer versions.
- **Interoperability.** Prefer established identifiers and formats, including PURL, SPDX, and CycloneDX, wherever supported.

## High-level architecture

The logical architecture is divided into six layers:

1. **Packaging Metadata Acquisition** — obtains, validates, and normalizes SBOM data.
2. **Runtime Evidence Collection** — collects selected process and execution events from containerized workloads.
3. **Evidence and Metadata Storage** — retains SBOMs, image identities, runtime events, provenance, and derived results.
4. **Package-to-Process Correlation** — resolves runtime events to containers and image digests, discovers package candidates, and evaluates matching evidence.
5. **SBOM-to-Runtime Consistency Analysis** — compares declared package records with runtime attributions over an observation window.
6. **API and Reporting** — exposes machine-readable results and evidence references.

```text
                 Kubernetes workloads and container images
                                  |
                    +-------------+-------------+
                    |                           |
                    v                           v
          Packaging metadata             Runtime evidence
          acquisition                    collection
          - SBOM ingestion               - Runtime sensor
          - SPDX / CycloneDX             - Process events
          - PURL / file metadata         - Container context
                    |                           |
                    +-------------+-------------+
                                  |
                                  v
                    Evidence and metadata storage
                    - SBOM documents
                    - Image digests
                    - Runtime events
                    - Provenance
                                  |
                                  v
                    Package-to-process correlation
                    - Container resolution
                    - Image digest resolution
                    - SBOM selection
                    - Candidate discovery
                    - Evidence matching
                                  |
                                  v
                    Consistency analysis
                    - Declared and observed
                    - Declared, not observed
                    - Observed, not declared
                    - Modified or mismatched
                    - Unresolved
                                  |
                                  v
                         API and reporting
                    - Machine-readable findings
                    - Evidence references
                    - Analysis provenance
```

The diagram describes logical data flow, not a mandatory deployment topology. During early development, multiple logical components may run within the same process or deployment.

## Processing workflow

The intended end-to-end workflow is:

1. Obtain or ingest an SBOM for a container image.
2. Resolve and record the image's immutable digest.
3. Validate the SBOM and normalize package records, retaining PURLs and available file-level metadata.
4. Collect selected runtime events from workloads running the image.
5. Resolve each eligible event to its container and, where possible, to the corresponding image digest.
6. Select the SBOM associated with that digest.
7. Discover candidate package records using available paths, hashes, package file ownership, and contextual metadata.
8. Evaluate evidence and assign an attribution outcome.
9. Compare package declarations with runtime attributions over a defined observation window.
10. Produce a consistency report with provenance, evidence references, coverage information, and analyzer/rule versions.

Detailed matching rules and data contracts are documented separately; see [Correlation Engine](docs/correlation-engine.md), [Data Model](docs/data-model.md), and [Consistency Analysis](docs/consistency-analysis.md).

## Attribution and consistency outcomes

### Package-to-process attribution

The correlation engine is designed to return one of the following statuses:

| Status | Meaning |
|---|---|
| `confirmed` | Strong evidence supports a unique package attribution. |
| `probable` | Evidence supports a candidate, but does not meet the confirmation threshold. |
| `ambiguous` | Multiple package candidates remain plausible. |
| `unattributed` | No suitable package candidate was identified. |
| `not_applicable` | The event is outside the defined attribution scope. |

Exact file-hash matches and verified package file ownership can provide stronger evidence than path or process-name similarity. A path-only match should not automatically be considered confirmed. A numerical confidence score must not be described as a calibrated probability unless it has been calibrated against an independent ground-truth dataset.

### SBOM/runtime consistency findings

The consistency analyzer uses the following finding classes:

| Finding | Meaning |
|---|---|
| `declared_and_observed` | A package is declared in the selected SBOM and has qualifying runtime evidence. |
| `declared_not_observed` | A package is declared, but no qualifying observation was found in the defined window. |
| `observed_not_declared` | Runtime evidence was attributed to a package not found in the selected SBOM. |
| `modified_or_mismatched` | Positive evidence indicates a verified mismatch, such as a file-digest difference. |
| `unresolved` | Available evidence is insufficient or conflicting, so the relationship cannot be determined. |

**Important interpretation limits:**

- `declared_not_observed` does not mean that a package is unused, unnecessary, or safe to remove.
- Absence-based findings must account for sensor coverage. The planned coverage states are `adequate`, `partial`, `insufficient`, and `unknown`.
- Missing hashes alone do not prove that a file or package has been modified.
- `modified_or_mismatched` requires positive evidence of a difference.
- Lower-strength attributions must remain distinguishable from confirmed observations.

## Technology and integration direction

The architecture is intended for cloud-native environments and is being designed around Kubernetes and container images.

| Area | Candidate technology or format | Intended role |
|---|---|---|
| Container orchestration | Kubernetes | Workload and container context |
| Container runtime | containerd | Container and image metadata |
| SBOM generation | Syft | Optional image SBOM generation integration |
| SBOM formats | SPDX, CycloneDX | SBOM ingestion and interchange |
| Package identity | Package URL (PURL) | Normalized package identification |
| Runtime monitoring | Tetragon or Falco | Initial runtime event source; select one for the first integration |
| Output | JSON and documented schemas | Machine-readable findings |

These are integration directions, not a claim that every listed integration is already implemented. The initial implementation should prioritize a small number of tested integrations. In particular, the first runtime-sensor integration should select either Tetragon or Falco rather than assume both are required.

## Documentation

The `docs/` directory contains the technical design and project planning documents. Read them in the following order:

| Document | Purpose |
|---|---|
| [Architecture](docs/architecture.md) | System layers, component responsibilities, data flow, deployment considerations, and trust boundaries. |
| [Data Model](docs/data-model.md) | Core entities, identifiers, provenance, relationships, and persistence model. |
| [Correlation Engine](docs/correlation-engine.md) | Package-to-process attribution pipeline, evidence classes, matching rules, statuses, and reprocessing. |
| [Consistency Analysis](docs/consistency-analysis.md) | Package-level consistency classifications, coverage semantics, report structure, and analysis rules. |
| [Experimental Methodology](docs/experimental-methodology.md) | Research questions, test scenarios, ground truth, metrics, evaluation procedure, and validity considerations. |
| [Implementation Roadmap](docs/implementation-roadmap.md) | Six-month development plan, milestones, deliverables, dependencies, and acceptance criteria. |

The documents are intended to be read as a consistent set. The architecture defines the system boundaries; the data model defines the information being retained; the correlation engine defines attribution; the consistency analysis defines how attributions are interpreted; the experimental methodology defines how the approach is evaluated; and the roadmap organizes implementation work.

## Development environment

The project targets Kubernetes-based containerized environments. The development and evaluation plan uses an existing dedicated five-node physical Kubernetes cluster:

- 1 control-plane node and 4 worker nodes;
- Intel Core i9-12900 processors (16 cores / 24 threads per node);
- 10 Gbps Ethernet networking;
- aggregate capacity documented for the project environment: 80 physical cores, 120 threads, 384 GB DDR4 RAM, and 10 TB NVMe storage.

The cluster is an available development and experimental resource; it is not a mandatory commercial cloud dependency. Its exact configuration and deployment procedures are intended to be documented to support reproducibility.

A complete developer setup guide, including exact dependency versions, installation commands, configuration, and validation steps, should be maintained separately once the initial implementation stack has been selected. Do not infer that a production-ready installation procedure exists from this architecture-level description.

## Implementation roadmap

The planned work is organized into six stages:

| Stage | Focus | Expected outcome |
|---|---|---|
| Month 1 | Requirements, repository foundation, and data contracts | Consistent architecture and versioned data contracts |
| Month 2 | SBOM acquisition and runtime evidence collection | Initial source-data acquisition paths |
| Month 3 | Evidence storage and package-to-process correlation | First evidence-backed attribution pipeline |
| Month 4 | Consistency analyzer and reporting | Package-level findings and machine-readable reports |
| Month 5 | Integration and experimental validation | End-to-end workflow and controlled evaluation |
| Month 6 | Hardening, reproducibility, documentation, and release | Documented and reproducible open-source prototype |

The detailed tasks, deliverables, hour allocation, dependencies, risks, and completion criteria are maintained in [Implementation Roadmap](docs/implementation-roadmap.md).

## Experimental evaluation

The project is intended to be evaluated through controlled container images and workloads with independently established ground truth. The evaluation plan includes scenarios such as:

- exact package/file attribution;
- path-based candidate attribution;
- declared packages without qualifying observations;
- observed packages absent from the SBOM;
- ambiguous package mappings;
- verified file or metadata mismatches;
- image identity changes;
- incomplete runtime-sensor coverage;
- reprocessing retained evidence.

Planned metrics include attribution Precision, Recall, F1, and False Attribution Rate; consistency-classification metrics where the dataset supports them; evidence-type breakdowns; and operational overhead such as CPU, memory, storage, and processing time.

No dataset size, performance figure, accuracy result, or experimental conclusion should be treated as established until it has been measured and documented. The full protocol and threats to validity are described in [Experimental Methodology](docs/experimental-methodology.md).

## Security, privacy, and responsible use

Runtime events and workload metadata may contain sensitive operational information. Implementations should:

- collect only the event fields needed for the documented use case;
- restrict access to raw evidence and reports;
- avoid storing secrets or unrelated payload content;
- protect API endpoints and storage according to the deployment threat model;
- retain provenance so findings can be audited;
- document sensor coverage and data-loss limitations;
- avoid presenting uncertain attribution or absence of evidence as proof of compromise or safety.

SupplyChainSentinel is intended to support software supply-chain visibility and security analysis. Its findings should be interpreted alongside the quality of the source metadata, runtime coverage, and evidence available for each workload.

## Contributing

Contributions are welcome once the implementation interfaces and contribution workflow are established. Before opening a pull request:

1. Check the existing documentation and open issues for related work.
2. Keep changes aligned with the data model, attribution semantics, and consistency classifications.
3. Add or update tests for behavior changes.
4. Document new evidence fields, rule identifiers, assumptions, and limitations.
5. Do not describe planned integrations as completed.
6. Do not include credentials, secrets, private workload data, or sensitive runtime logs.

See [CONTRIBUTING.md](CONTRIBUTING.md) for repository-specific contribution instructions when available. For security-sensitive reports, follow [SECURITY.md](SECURITY.md) when available.

## Project scope and non-goals

SupplyChainSentinel is not intended to:

- replace SBOM generators such as Syft;
- replace runtime detection and observability sensors such as Falco or Tetragon;
- guarantee complete visibility into every process or package in a running container;
- infer that a package is unused solely because it was not observed;
- claim package attribution from a process name or mutable image tag alone;
- function as a general vulnerability database or vulnerability aggregation service;
- provide a universal proof that an image is secure.

Its intended contribution is the evidence-backed correlation and consistency-analysis layer between packaging metadata and selected runtime observations.

## License

The project license should be specified in the repository's `LICENSE` file. Until that file contains the selected license text, do not assume or advertise a particular license.

---

**SupplyChainSentinel** aims to make the relationship between declared software composition and observed container runtime activity more transparent, traceable, and experimentally testable.
