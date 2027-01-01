# SupplyChainSentinel Implementation Roadmap

## 1. Purpose and Planning Assumptions

This roadmap defines a six-month implementation plan for
SupplyChainSentinel. It translates the architecture and evaluation
methodology into development phases, concrete deliverables, and
completion criteria.

The project is planned as an individual open-source technology
development effort of approximately 780 working hours over six months
(around 30 hours per week). The schedule is indicative: implementation
findings may require changes to task order or scope. Any such changes
should be recorded in the project repository.

The implementation is organized around the core contribution: an
**SBOM-to-Runtime Consistency Verification Engine** that correlates
runtime evidence with package metadata and produces traceable
consistency findings.

### 1.1 Planning Principles

-   Deliver a working end-to-end vertical slice early, then improve
    evidence quality and coverage.
-   Prefer a small number of tested integrations over a broad list of
    partially implemented connectors.
-   Select one runtime sensor for the initial implementation. Tetragon
    or Falco may be used, but simultaneous integration of both is not a
    baseline requirement.
-   Use Syft as the initial SBOM generation integration where suitable,
    while supporting ingestion of existing SPDX or CycloneDX documents.
-   Use immutable image digests as the primary image identity.
-   Preserve source evidence independently of derived results.
-   Treat ambiguous and unresolved attribution as valid outcomes.
-   Publish reproducible deployment instructions, configuration, test
    fixtures, and evaluation scripts.
-   Do not report planned features or illustrative values as completed
    implementation or experimental results.

## 2. Scope and Expected Result

By the end of the planned period, the project aims to deliver an
open-source prototype that can:

1.  obtain or ingest an SBOM for a container image;
2.  associate the SBOM with the image's immutable digest;
3.  collect selected runtime process or execution events from Kubernetes
    workloads;
4.  retain normalized runtime evidence and provenance;
5.  correlate eligible runtime observations with SBOM package records;
6.  classify package-level declared/observed relationships over a
    defined observation window;
7.  expose machine-readable findings with supporting evidence
    references;
8.  run a documented set of controlled evaluation scenarios.

The exact supported event types, package ecosystems, SBOM fields, and
sensor capabilities must be stated according to what is implemented and
validated. The roadmap does not assume complete runtime visibility or
universal package attribution.

## 3. Six-Month Work Plan

### Month 1 --- Requirements, Repository Foundation, and Data Contracts

**Objective:** establish a consistent technical baseline and make the
project structure ready for implementation.

**Tasks**

-   Review and consolidate the architecture, data model, correlation
    rules, consistency classifications, and experimental methodology.
-   Define the initial supported use case and explicitly document
    non-goals.
-   Establish the repository layout, contribution guidance, issue
    labels, and development conventions.
-   Define versioned JSON schemas or equivalent contracts for SBOM
    records, image identity, runtime events, attributions, and
    consistency findings.
-   Select the initial runtime sensor based on compatibility with the
    existing Kubernetes and containerd environment.
-   Select the initial storage approach and document the rationale.
-   Prepare a minimal development and test environment.

**Deliverables**

-   Repository structure and development documentation.
-   Initial data contracts and example payloads.
-   Decision records for the runtime sensor, SBOM ingestion approach,
    and storage.
-   Updated architecture and implementation-status matrix.
-   A minimal reproducible development environment.

**Completion criteria**

-   Core entities and identifiers are defined consistently across
    project documents and schemas.
-   Image digest, package identity, runtime event identity, and
    provenance fields are specified.
-   The selected sensor can be installed or deployed in the development
    environment, or a documented integration feasibility test identifies
    the remaining blockers.
-   Planned and implemented capabilities are clearly distinguished.

### Month 2 --- SBOM Acquisition and Runtime Evidence Collection

**Objective:** implement the two source-data acquisition paths.

**Tasks**

-   Implement SBOM ingestion for the selected initial format(s),
    prioritizing CycloneDX and/or SPDX according to the chosen library
    and test fixtures.
-   Integrate Syft for generating SBOMs from selected container images,
    if supported by the implementation environment.
-   Validate incoming SBOM documents and normalize package records.
-   Extract PURLs and available package/file metadata without assuming
    that all SBOMs contain file ownership or hashes.
-   Resolve and record immutable image digests.
-   Implement the initial runtime sensor integration.
-   Collect relevant process or executable events and associate them
    with available Kubernetes and container metadata.
-   Preserve sensor identity, version, event timestamp, and collection
    provenance.
-   Add basic health and error reporting for acquisition components.

**Deliverables**

-   SBOM ingestion and validation component.
-   Initial SBOM generation workflow, if implemented.
-   Runtime event collector for the selected sensor.
-   Normalized SBOM and runtime-event examples.
-   Integration tests using controlled images and workloads.
-   Documentation describing supported fields and known metadata gaps.

**Completion criteria**

-   A test SBOM can be ingested, validated, and associated with an
    immutable image digest.
-   A controlled workload can generate runtime events that are collected
    and retained.
-   Runtime records preserve the identifiers needed for later container
    and image resolution, or explicitly indicate when those identifiers
    are unavailable.
-   Invalid SBOMs and incomplete events produce explicit errors or
    limitations rather than silent data loss.

### Month 3 --- Evidence Storage and Package-to-Process Correlation

**Objective:** implement the first usable attribution pipeline.

**Tasks**

-   Implement persistence for SBOM documents, package records, image
    artifacts, workload/container identity, and runtime events.
-   Keep source evidence separate from derived attribution results.
-   Implement event eligibility and container-resolution logic.
-   Resolve image identity from runtime/container metadata and select
    the SBOM associated with the immutable digest.
-   Implement package candidate discovery using available file paths,
    PURLs, package ownership data, and other supported metadata.
-   Implement the first evidence-matching rules, prioritizing strong and
    directly verifiable evidence.
-   Implement attribution outcomes: `confirmed`, `probable`,
    `ambiguous`, `unattributed`, and `not_applicable`.
-   Retain rule identifiers and evidence references for every
    attribution decision.
-   Add unit and integration tests for successful and unresolved cases.

**Deliverables**

-   Initial evidence persistence layer.
-   Package-to-process Correlation Engine.
-   Versioned attribution output schema.
-   Test fixtures for exact matches, path-based candidates, ambiguous
    candidates, and unresolved identity.
-   Correlation-engine documentation updated to match implementation.

**Completion criteria**

-   A controlled runtime event can be traced through container identity
    and image digest to the corresponding SBOM.
-   The engine can produce an attribution result with supporting
    evidence references.
-   Ambiguous or insufficient evidence does not become a confirmed
    attribution.
-   Reprocessing retained inputs with unchanged rules produces
    equivalent attribution results.

### Month 4 --- Consistency Analyzer and Machine-Readable Reporting

**Objective:** implement package-level SBOM-to-runtime consistency
analysis.

**Tasks**

-   Implement observation-window selection and validation.
-   Derive declared package sets from normalized SBOM records.
-   Derive observed package sets from eligible attribution results, with
    confirmed and lower-strength attributions kept distinct.
-   Implement the five finding classes:
    -   `declared_and_observed`;
    -   `declared_not_observed`;
    -   `observed_not_declared`;
    -   `modified_or_mismatched`;
    -   `unresolved`.
-   Incorporate sensor-coverage status into absence-based conclusions.
-   Require positive evidence for modified/mismatched findings; missing
    hashes alone must not imply modification.
-   Implement versioned consistency reports with provenance and evidence
    references.
-   Add a basic API or command-line interface for retrieving analysis
    results.
-   Add tests for package-level and, where supported, file-level
    findings.

**Deliverables**

-   Consistency Analyzer.
-   Machine-readable consistency report schema and example reports.
-   Initial API or CLI interface.
-   Automated tests for all implemented finding classes.
-   Updated consistency-analysis documentation.

**Completion criteria**

-   The analyzer produces findings for controlled declared-and-observed
    and declared-not-observed cases.
-   It can represent observed-but-not-declared and unresolved cases
    without forcing unsupported conclusions.
-   Absence-based findings account for sensor coverage.
-   Reports identify the SBOM, image digest, observation window,
    analyzer/rule version, and supporting evidence.

### Month 5 --- Integration, Evaluation Dataset, and Experimental Validation

**Objective:** integrate the end-to-end workflow and evaluate its
correctness under controlled conditions.

**Tasks**

-   Integrate SBOM acquisition, runtime collection, storage,
    correlation, and consistency analysis.
-   Prepare a controlled set of container images and workload scenarios.
-   Construct independent ground-truth records from image build
    definitions, package ownership metadata, and known workload actions.
-   Execute the experimental scenarios defined in
    `experimental-methodology.md`.
-   Evaluate attribution correctness using Precision, Recall, F1, and
    False Attribution Rate.
-   Evaluate consistency classifications using confusion matrices and
    per-class metrics where the dataset supports them.
-   Measure CPU, memory, storage, and processing-time overhead with
    documented measurement boundaries.
-   Record incomplete coverage, unsupported metadata, and unresolved
    cases.
-   Fix reproducible defects discovered during evaluation and rerun
    affected tests.

**Deliverables**

-   Integrated end-to-end prototype.
-   Versioned test dataset and ground-truth records, subject to
    licensing and security constraints.
-   Automated evaluation scripts.
-   Experimental logs and machine-readable result files.
-   Initial evaluation report with limitations and deviations from the
    planned methodology.

**Completion criteria**

-   At least one complete workflow from image/SBOM registration to
    consistency report has been executed and documented.
-   Evaluation results are calculated from retained observations and
    independently defined ground truth.
-   Metrics include the number of evaluated cases and explain exclusions
    or undefined values.
-   Performance claims are limited to the tested environment, workload,
    and configuration.
-   No illustrative or placeholder metrics are presented as measured
    results.

### Month 6 --- Hardening, Reproducibility, Documentation, and Release

**Objective:** prepare a usable and independently reproducible
open-source release.

**Tasks**

-   Resolve high-priority defects and improve error handling.
-   Review data retention, access control, and sanitization of runtime
    evidence.
-   Validate installation and deployment instructions on a clean
    environment or a separately prepared cluster state.
-   Document the tested software versions, configuration, supported
    formats, and sensor limitations.
-   Add example workloads, sample SBOMs, sample runtime events, and
    expected outputs where licensing and security permit.
-   Finalize API/CLI documentation and troubleshooting guidance.
-   Review license, dependency notices, security reporting instructions,
    and contribution process.
-   Tag a release candidate and perform a final regression run.
-   Publish the final implementation status and evaluation summary.

**Deliverables**

-   Release candidate or initial stable project release, depending on
    test outcomes.
-   Reproducible deployment and usage documentation.
-   Completed README and technical documentation set.
-   Regression test results.
-   Final experimental report.
-   Known limitations and follow-up development issues.

**Completion criteria**

-   A technically competent user can deploy the documented prototype and
    execute the demonstrated workflow using the published instructions.
-   The release includes versioned schemas, configuration examples, and
    reproducible test commands.
-   Documentation distinguishes supported functionality from planned
    extensions.
-   The final report describes the actual evaluation setup, results,
    limitations, and known defects.

## 4. Workload Allocation

The following allocation is a planning estimate for approximately 780
hours. It is not a timesheet or a claim that the work has already been
performed.

  ------------------------------------------------------------------------
  Work package                       Estimated hours Main output
  --------------------- ---------------------------- ---------------------
  Requirements,                                   90 Decisions, schemas,
  architecture                                       repository foundation
  refinement, and data                               
  contracts                                          

  SBOM acquisition and                           105 SBOM ingestion and
  normalization                                      image identity

  Runtime evidence                               110 Selected sensor
  collection                                         integration and
                                                     collector

  Evidence storage and                           155 Persistence and
  correlation engine                                 package attribution

  Consistency analyzer                           115 Findings, reports,
  and reporting                                      API/CLI
  interface                                          

  Integration and                                125 Ground truth, tests,
  experimental                                       metrics, evaluation
  evaluation                                         report

  Hardening,                                      80 Reproducible release
  documentation, and                                 and documentation
  release                                            

  **Total**                                  **780** 
  ------------------------------------------------------------------------

The allocation may be adjusted as technical risks become clearer.
Changes should preserve the priority of the end-to-end workflow and
experimental validation.

## 5. Milestones

  -----------------------------------------------------------------------
  Milestone               Target period           Evidence of completion
  ----------------------- ----------------------- -----------------------
  M1 --- Architecture and End of Month 1          Reviewed schemas,
  data contracts                                  decisions, repository
  established                                     baseline

  M2 --- SBOM and runtime End of Month 2          Validated SBOM and
  evidence acquisition                            collected runtime-event
                                                  fixtures

  M3 --- Initial package  End of Month 3          Correlation results
  attribution                                     with traceable evidence

  M4 --- Consistency      End of Month 4          Versioned reports for
  analysis                                        defined finding classes

  M5 --- Integrated       End of Month 5          Ground-truth comparison
  evaluation                                      and measured results

  M6 --- Reproducible     End of Month 6          Release candidate,
  release                                         documentation,
                                                  regression evidence
  -----------------------------------------------------------------------

A milestone is complete when its evidence is available in the repository
or linked from the relevant issue/release record. Completion should not
be based solely on code being written.

## 6. Dependencies and Technical Decisions

### 6.1 Runtime Sensor Selection

The initial sensor choice is a critical dependency. Selection should
consider:

-   compatibility with the cluster's kernel and container runtime;
-   availability of executable and process metadata;
-   ability to associate events with container identity;
-   deployment and privilege requirements;
-   event volume and collection overhead;
-   licensing and maintenance status.

The initial scope should integrate one sensor. A second sensor can be
considered only after the first integration and evaluation are stable.

### 6.2 SBOM Metadata Availability

Attribution quality depends on the metadata contained in the SBOM. File
hashes and package file ownership are not guaranteed across formats,
generators, and ecosystems. The implementation must expose metadata
coverage and preserve unresolved outcomes when required evidence is
absent.

### 6.3 Image and Container Identity

The correlation workflow depends on reliably connecting runtime events
to the image digest used by the running container. If the runtime sensor
does not provide sufficient identity fields, an additional
Kubernetes/container metadata lookup may be required. This must be
tested rather than assumed.

### 6.4 Storage and Processing Architecture

The first implementation should favor a simple, maintainable persistence
and processing design. Distributed queues, multiple databases, and
independent microservices should be introduced only if required by
measured throughput, reliability, or deployment constraints.

## 7. Risks and Mitigation

  -----------------------------------------------------------------------
  Risk                    Potential impact        Mitigation
  ----------------------- ----------------------- -----------------------
  Runtime events lack     Incorrect or unresolved Test identity fields
  reliable                SBOM selection          early; add a
  container/image                                 metadata-resolution
  identity                                        step; fail
                                                  conservatively

  SBOM lacks file hashes  Reduced package         Record metadata
  or ownership data       attribution coverage    completeness; support
                                                  multiple evidence
                                                  levels; report
                                                  unresolved cases

  Sensor event volume is  Storage and processing  Filter eligible events,
  higher than expected    overhead                measure event rates,
                                                  and define retention
                                                  policy

  False package           Misleading consistency  Use conservative rules,
  attribution             findings                independent ground
                                                  truth, and explicit
                                                  ambiguous status

  Sensor gaps or          Incorrect absence-based Track sensor health and
  collection              findings                coverage; qualify or
  interruptions                                   suppress absence
                                                  conclusions

  Integration complexity  Reduced evaluation time Deliver an end-to-end
  exceeds schedule                                vertical slice early;
                                                  prioritize one sensor
                                                  and limited formats

  Evaluation dataset is   Limited                 Include varied images
  too narrow              generalizability        and controlled
                                                  positive, negative, and
                                                  ambiguous cases; state
                                                  limitations

  Scope expansion         Incomplete core         Defer optional UI,
                          deliverable             multiple sensors, broad
                                                  ecosystem coverage, and
                                                  advanced integrations
  -----------------------------------------------------------------------

## 8. Scope Prioritization

If implementation constraints require reducing scope, prioritize work in
this order:

**Priority 1 --- Core verification path**

-   image digest and SBOM association;
-   one SBOM ingestion/generation path;
-   one runtime sensor integration;
-   runtime event persistence;
-   package-to-process correlation;
-   consistency classification;
-   evidence-backed JSON output.

**Priority 2 --- Evaluation and reproducibility**

-   independent ground truth;
-   controlled test scenarios;
-   attribution and consistency metrics;
-   overhead measurements;
-   reproducible deployment and test instructions.

**Priority 3 --- Extensions**

-   additional runtime sensors;
-   broader SBOM format and package-ecosystem coverage;
-   GUAC or other downstream integrations;
-   graphical user interface;
-   advanced analytics and calibrated confidence scoring.

Priority 3 items must not displace the core verification path or the
evaluation needed to substantiate the project's contribution.

## 9. Definition of Done

A feature is considered complete only when:

1.  its behavior and supported inputs are documented;
2.  its output schema and error conditions are defined;
3.  automated tests cover normal and relevant failure cases;
4.  source evidence and provenance are retained where applicable;
5.  the implementation does not silently convert missing or ambiguous
    evidence into a confirmed result;
6.  the feature is integrated into the documented workflow;
7.  the repository records its implementation status and any known
    limitations.

The project as a whole is ready for release when the end-to-end workflow
is reproducible, the evaluation has been executed against independent
ground truth, and the documentation accurately describes what the
software does and does not support.

## 10. Relationship to Other Project Documents

This roadmap defines implementation sequence and delivery criteria. It
should be maintained consistently with:

-   `architecture.md` --- component boundaries and data flow;
-   `data-model.md` --- entities, relationships, identifiers, and
    provenance;
-   `correlation-engine.md` --- evidence matching and attribution
    semantics;
-   `consistency-analysis.md` --- consistency finding classes and
    coverage handling;
-   `experimental-methodology.md` --- test scenarios, ground truth,
    metrics, and reproducibility.

When implementation decisions change, update the relevant design
document and record the decision in the repository. The roadmap should
be revised if a change affects milestones, scope, or acceptance
criteria.
