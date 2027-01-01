# SupplyChainSentinel Correlation Engine

> **Status:** Proposed design for the initial implementation\
> **Related documents:** [`architecture.md`](architecture.md),
> [`data-model.md`](data-model.md)\
> **Scope:** Correlation of runtime process and file observations with
> package records declared in an SBOM associated with a container image.

## 1. Purpose

The Correlation Engine is the core analytical component of
SupplyChainSentinel. It evaluates whether a runtime observation can be
associated with a software package declared in the SBOM of the container
image in which the observation occurred.

The engine does not infer package identity from a process name alone. It
combines available runtime context, image identity, SBOM metadata,
executable or file attributes, and package file ownership information.
It records both the result and the evidence used to reach it.

The output is an **attribution record**, not an automatic security
verdict. The engine must be able to return an unresolved or ambiguous
result when the available evidence is insufficient.

The initial implementation focuses on process execution and
executable-file observations. Correlation of dynamically loaded
libraries, interpreted modules, scripts, and runtime-loaded components
may be added as separate capabilities after their evidence requirements
are defined.

## 2. Objectives and non-objectives

### 2.1 Objectives

The engine must:

1.  associate runtime events with the correct container instance;
2.  resolve the container instance to an image artifact using the
    strongest available identity;
3.  select an SBOM that describes that image artifact;
4.  identify candidate package records for an observed executable or
    file;
5.  evaluate the strength and consistency of the available evidence;
6.  produce a traceable attribution result with a method and rule
    version;
7.  preserve ambiguity and missing evidence instead of forcing a match;
8.  support repeatable analysis when the rules or input metadata change.

### 2.2 Non-objectives

The initial engine is not intended to:

-   determine whether a package is vulnerable or exploitable;
-   replace runtime threat detection or enforcement;
-   infer all dependencies used by a process from a process execution
    event;
-   prove that a package is unused because no event was observed;
-   establish package identity solely from a process name or executable
    path;
-   reconstruct a complete runtime SBOM from incomplete sensor events;
-   treat an attribution discrepancy as proof of compromise.

## 3. Inputs and outputs

### 3.1 Input records

The engine consumes normalized records defined in `data-model.md`.

  -----------------------------------------------------------------------
  Input                   Required information    Role
  ----------------------- ----------------------- -----------------------
  Runtime event           Event type, event time, Observation to be
                          source, available       attributed
                          process/file attributes 

  Container instance      Runtime container ID    Establishes execution
                          and available workload  context
                          context                 

  Image artifact          Image digest and        Identifies the deployed
                          descriptive image       artifact
                          reference               

  SBOM document           Format, document        Defines declared
                          digest, subject/image   package inventory
                          identity, validation    
                          status                  

  Package records         Name, version, PURL,    Candidate package
                          hashes, properties and  inventory
                          file metadata when      
                          available               

  Evidence references     Original source         Supports audit and
                          event/document          reprocessing
                          references              
  -----------------------------------------------------------------------

The initial implementation should accept CycloneDX and SPDX documents.
Package file ownership information may not be present in every SBOM. If
it is unavailable, the engine must not assume that a package owns a file
based only on a similar name.

### 3.2 Output record

For each eligible runtime event, the engine produces one attribution
decision. The decision may contain one or more package candidates.

A logical output is:

``` json
{
  "runtime_event_id": "runtime-event-id",
  "container_instance_id": "container-instance-id",
  "image_artifact_id": "image-artifact-id",
  "sbom_document_id": "sbom-document-id",
  "status": "probable",
  "candidates": [
    {
      "package_record_id": "package-record-id",
      "purl": "pkg:deb/debian/example@1.2.3",
      "evidence": [
        "executable_path_matches_package_file_index"
      ]
    }
  ],
  "method": "package_file_index_v1",
  "rule_version": "0.1.0",
  "confidence_score": null,
  "limitations": [
    "No executable content digest was available."
  ]
}
```

This is an illustrative logical payload, not a finalized API contract.
The actual persistence model may store candidate associations in child
records rather than an embedded array.

## 4. Processing pipeline

The engine uses a staged pipeline. A stage may stop processing and
return an unresolved or not-applicable result when a prerequisite cannot
be established.

``` mermaid
flowchart TD
    A["Normalized runtime event"] --> B{"Eligible event type?"}
    B -- "No" --> NA["not_applicable"]
    B -- "Yes" --> C["Resolve container instance"]
    C --> D{"Container context resolved?"}
    D -- "No" --> U1["unattributed: missing context"]
    D -- "Yes" --> E["Resolve image artifact"]
    E --> F{"Image identity sufficient?"}
    F -- "No" --> U2["unattributed: image unresolved"]
    F -- "Yes" --> G["Select matching SBOM"]
    G --> H{"Suitable SBOM available?"}
    H -- "No" --> U3["unattributed: SBOM unavailable"]
    H -- "Yes" --> I["Build package/file candidate index"]
    I --> J["Match event evidence to candidate packages"]
    J --> K{"Candidate evidence strength"}
    K -- "One strong candidate" --> C1["confirmed"]
    K -- "One incomplete candidate" --> P1["probable"]
    K -- "Multiple candidates" --> AM["ambiguous"]
    K -- "No candidate" --> U4["unattributed"]
    C1 --> L["Persist attribution and provenance"]
    P1 --> L
    AM --> L
    U1 --> L
    U2 --> L
    U3 --> L
    U4 --> L
    NA --> L
```

### Stage 1 --- Event eligibility

The engine first checks whether the event is relevant to package
attribution.

Initial eligible event types:

-   process execution (`process_exec`);
-   executable or file observation with sufficient process/container
    context;
-   file modification or replacement, where the source provides the
    necessary file identity and event semantics.

Events such as network connection, policy decision, or process
termination may be retained as runtime evidence but are not directly
attributable to a package in the initial implementation unless a defined
correlation rule is added.

If an event is outside the supported scope, return `not_applicable`. Do
not label it `unattributed`, because the engine did not attempt package
attribution.

### Stage 2 --- Container resolution

Resolve the runtime event to a `ContainerInstance`.

Preferred identifiers include:

1.  source-provided container runtime ID;
2.  sensor-provided Kubernetes pod/container identity;
3.  a validated mapping from runtime metadata to the internal container
    record.

Process IDs are not sufficient as standalone identifiers. PIDs may be
reused and are scoped to a host or PID namespace. If a process
identifier is used to join events, it must be combined with the relevant
container or host context and lifecycle interval.

If container context cannot be resolved, the engine records an
`unattributed` result with a reason such as `container_context_missing`.

### Stage 3 --- Image identity resolution

Resolve the container to an `ImageArtifact`.

Identity evidence is ordered by strength:

1.  immutable image digest supplied by the runtime or trusted
    orchestration metadata;
2.  verified artifact digest obtained through a trusted inspection
    process;
3.  repository and version information;
4.  mutable image tag.

A tag-only match is insufficient for a `confirmed` package attribution.
If a digest is absent, the engine may continue with a weaker identity
only if the configured policy permits it. The output must record the
weaker identity basis and corresponding limitation.

### Stage 4 --- SBOM selection

Select an SBOM that describes the resolved image artifact.

Preferred selection rules:

1.  exact match between SBOM subject digest and the container image
    digest;
2.  exact match through a validated image-artifact association;
3.  weaker association based on repository and tag, only when explicitly
    enabled.

The engine must not silently select the most recent SBOM if multiple
documents describe the same image. The selected document ID, digest,
format, validation status, and selection rule must be recorded.

If several SBOMs match the same image but contain conflicting package
inventories, the engine should either: - evaluate each document
independently and preserve the document identity in each result; or -
apply a documented selection policy configured by the operator.

The initial implementation should prefer independent evaluation over
merging package inventories from different SBOM documents without an
explicit reconciliation procedure.

An invalid SBOM should not be used for a confirmed attribution.
Depending on policy, it may be rejected or processed with a warning and
a reduced result status.

### Stage 5 --- Candidate package discovery

The engine builds or retrieves a package-to-file index for the selected
SBOM and image.

Potential sources of package/file relationships include:

-   file ownership metadata supplied by an SBOM producer;
-   package database information extracted from the image filesystem;
-   file lists associated with package records;
-   content hashes associated with package files;
-   explicit component-to-file relationships in metadata, where
    available.

The index should retain the provenance of each file relationship. For
example, a file path obtained from a package database is different
evidence from a path inferred from a package name.

A candidate record may contain:

``` text
PackageFileCandidate
  sbom_document_id
  package_record_id
  normalized_path
  file_digest
  file_metadata_source
  file_metadata_version
  evidence_reference
```

Paths must be normalized consistently for the target operating system
and filesystem semantics. The implementation must avoid unsafe
assumptions about symbolic links, hard links, mount points, path
aliases, and filesystem overlays.

### Stage 6 --- Evidence matching

The engine compares the runtime event with the package/file candidate
index.

The initial matching order is:

1.  **Exact content match:** observed executable/file digest matches a
    digest associated with a package file.
2.  **Exact path and image context match:** executable path matches a
    package-owned path in the SBOM-associated image, and the image
    identity is exact.
3.  **Path plus package metadata match:** path is consistent with
    package file metadata and package identity, but one or more strong
    identifiers are missing.
4.  **Contextual candidate:** process name, package name, or other
    descriptive attributes suggest a possible match but do not establish
    package ownership.

The fourth level must not produce a `confirmed` result. In the absence
of stronger evidence, it should normally remain `ambiguous` or
`unattributed`.

The engine must distinguish the path observed at runtime from the path
recorded in package metadata. Any path normalization or alias resolution
must be documented and retained as part of the method.

## 5. Evidence model and matching rules

### 5.1 Evidence classes

  ------------------------------------------------------------------------
  Evidence class    Example            Relative strength Notes
  ----------------- ------------------ ----------------- -----------------
  Content identity  Runtime file       Very high         Requires
                    SHA-256 equals                       trustworthy
                    package-file                         hashes for the
                    SHA-256                              same file content

  Immutable         Container image    High              Establishes
  artifact identity digest matches                       image/SBOM
                    SBOM subject                         context, not
                    digest                               package ownership
                                                         by itself

  Package file      Package database   High to medium    Depends on source
  ownership         or SBOM metadata                     completeness and
                    associates path                      integrity
                    with package                         

  Exact executable  Runtime path       Medium            Paths can be
  path              equals package                       copied, replaced,
                    file path                            or shared

  Package metadata  PURL, package      Contextual        Identifies a
                    name, version                        package record
                                                         but not
                                                         necessarily the
                                                         observed file

  Process name      `worker`,          Low               Not sufficient
                    `python`, `nginx`                    for package
                                                         attribution

  Mutable image tag `service:latest`   Low               Tag may point to
                                                         different image
                                                         contents over
                                                         time
  ------------------------------------------------------------------------

Evidence strength is contextual. For example, an exact file hash is
strong only if the hash source and the package-file hash are trustworthy
and refer to the same file representation.

### 5.2 Rule identifiers

Every attribution must store a stable rule or method identifier.
Proposed initial identifiers:

  -----------------------------------------------------------------------
  Rule ID                             Description
  ----------------------------------- -----------------------------------
  `hash_exact_v1`                     Exact file content digest match
                                      with package-file metadata

  `path_exact_v1`                     Exact executable path match within
                                      an exact image/SBOM context

  `path_metadata_v1`                  Path match supported by package
                                      metadata but missing strong content
                                      identity

  `context_candidate_v1`              Contextual candidate only; not
                                      sufficient for confirmation

  `no_candidate_v1`                   No package candidate identified

  `identity_unresolved_v1`            Container, image, or SBOM identity
                                      could not be resolved
  -----------------------------------------------------------------------

Rule identifiers must be versioned when matching semantics change. A
rule version change should trigger a new analysis run rather than
silently rewriting earlier attribution records.

### 5.3 Proposed decision policy

The initial decision policy should be conservative:

  -----------------------------------------------------------------------
  Evidence outcome        Attribution status      Conditions
  ----------------------- ----------------------- -----------------------
  One candidate with      `confirmed`             No contradictory
  exact file hash match                           evidence
  and valid image/SBOM                            
  association                                     

  One candidate with      `probable` by default   May be upgraded only if
  exact path match and                            file ownership evidence
  exact image/SBOM                                is independently
  association                                     validated

  One candidate with      `probable`              Missing one or more
  incomplete path/package                         strong identifiers
  metadata                                        

  Multiple plausible      `ambiguous`             Candidate set retained
  candidates                                      

  No package candidate    `unattributed`          Search completed with
                                                  available metadata

  Container/image/SBOM    `unattributed`          Reason code identifies
  context missing                                 missing prerequisite

  Event type outside      `not_applicable`        No package attribution
  supported scope                                 attempted
  -----------------------------------------------------------------------

A `confirmed` result should require strong artifact-level evidence, not
merely a path match. If the first implementation cannot obtain
trustworthy file hashes or equivalent ownership evidence, it is
acceptable for most results to remain `probable`, `ambiguous`, or
`unattributed`. The implementation must not lower the evidence threshold
merely to increase the number of confirmed matches.

## 6. Candidate ranking and ambiguity handling

A runtime event may match more than one package record. Examples
include: - duplicate package records in an SBOM; - files shared by
multiple packages; - identical file content bundled by different
packages; - package metadata that does not distinguish architecture or
distribution variants; - multiple SBOM documents associated with an
image.

The engine must retain all plausible candidates until a documented
disambiguation rule can eliminate them.

A candidate ranking can be used to order results for inspection, but
ranking must not be confused with proof. If two candidates have
equivalent evidence, the result remains `ambiguous`.

Suggested candidate fields:

  -----------------------------------------------------------------------
  Field                               Description
  ----------------------------------- -----------------------------------
  `package_record_id`                 Candidate package record

  `match_rule`                        Rule that produced the candidate

  `evidence_strength`                 Categorical strength of the match

  `supporting_evidence_refs`          Evidence supporting the candidate

  `contradicting_evidence_refs`       Evidence that weakens or conflicts
                                      with the candidate

  `rank`                              Optional deterministic display
                                      order
  -----------------------------------------------------------------------

Tie-breaking may use stable identifiers for deterministic output, but it
must not change the semantic status from `ambiguous` to `confirmed`.

## 7. Confidence and explainability

### 7.1 Confidence score policy

The initial version should prioritize categorical attribution statuses
over numerical confidence scores.

A numerical score may be introduced only when: - the score has a
documented definition; - the inputs and weighting are versioned; - the
score is reproducible; - the score is evaluated against independently
established ground truth.

A score such as `0.95` must not be interpreted as a 95% probability of
correctness unless a calibration study supports that interpretation.

If the implementation uses a heuristic score, the API and documentation
must call it a **matching score** or **evidence score**, not a
probability. It may be preferable to leave `confidence_score` null in
the initial release.

### 7.2 Explanation record

Each attribution should be explainable through a structured record
containing:

-   selected container instance and image artifact;
-   selected SBOM document and its digest;
-   package candidate or candidate set;
-   matching rule and rule version;
-   evidence references;
-   missing evidence;
-   contradictory evidence;
-   final status;
-   reason code.

Suggested reason codes include:

  -----------------------------------------------------------------------
  Reason code                         Meaning
  ----------------------------------- -----------------------------------
  `container_context_missing`         Event could not be linked to a
                                      container

  `image_digest_missing`              Immutable image identity
                                      unavailable

  `sbom_not_found`                    No suitable SBOM located

  `sbom_invalid`                      Selected SBOM failed validation

  `package_file_metadata_missing`     No usable package/file index

  `file_hash_match`                   Exact file digest match

  `path_match_only`                   Path match without strong content
                                      evidence

  `multiple_package_candidates`       More than one candidate remains

  `no_package_candidate`              No candidate matched

  `conflicting_evidence`              Available evidence is inconsistent
  -----------------------------------------------------------------------

## 8. Reference algorithm

The following pseudocode describes the proposed initial decision flow.
It is intentionally conservative and leaves implementation-specific
database and adapter details outside the algorithm.

``` python
def attribute_runtime_event(event, repositories, rules):
    if not rules.is_supported_event(event.event_type):
        return result(status="not_applicable",
                      reason="unsupported_event_type")

    container = repositories.containers.resolve(event)
    if container is None:
        return result(status="unattributed",
                      reason="container_context_missing")

    image = repositories.images.resolve(container)
    if image is None:
        return result(status="unattributed",
                      reason="image_identity_unresolved")

    sbom = repositories.sboms.select_for_image(
        image=image,
        policy=rules.sbom_selection_policy
    )
    if sbom is None:
        return result(status="unattributed",
                      reason="sbom_not_found")

    if not rules.accept_sbom(sbom):
        return result(status="unattributed",
                      reason="sbom_invalid")

    candidates = repositories.package_files.find_candidates(
        sbom=sbom,
        executable_path=event.executable_path,
        file_path=event.file_path,
        executable_digest=event.executable_digest,
        file_digest=event.file_digest
    )

    evaluated = rules.evaluate_candidates(
        event=event,
        container=container,
        image=image,
        sbom=sbom,
        candidates=candidates
    )

    if len(evaluated.confirmed) == 1:
        decision = result(
            status="confirmed",
            candidate=evaluated.confirmed[0],
            reason="strong_artifact_match"
        )
    elif len(evaluated.plausible) > 1:
        decision = result(
            status="ambiguous",
            candidates=evaluated.plausible,
            reason="multiple_package_candidates"
        )
    elif len(evaluated.plausible) == 1:
        decision = result(
            status="probable",
            candidate=evaluated.plausible[0],
            reason=evaluated.plausible[0].reason
        )
    else:
        decision = result(
            status="unattributed",
            reason="no_package_candidate"
        )

    return repositories.attributions.persist(
        decision=decision,
        event=event,
        container=container,
        image=image,
        sbom=sbom,
        rule_version=rules.version
    )
```

The pseudocode is illustrative. The implementation must ensure that a
candidate cannot be marked `confirmed` unless the configured
strong-evidence conditions are satisfied and no contradictory evidence
remains.

## 9. Reprocessing and versioning

Correlation results depend on: - runtime event content; - container and
image identity mappings; - SBOM document version and content; -
package/file metadata; - correlation rules; - normalization behavior.

When any of these inputs or rules changes, the system should create a
new analysis run. Existing attribution records should remain available
for comparison.

Each run should record:

  Field                           Purpose
  ------------------------------- ---------------------------------------------
  `analysis_run_id`               Unique identifier for a processing run
  `started_at` / `completed_at`   Run timing
  `engine_version`                Correlation engine software version
  `rule_version`                  Matching rule-set version
  `input_snapshot`                Identifiers/digests of the input data
  `configuration_digest`          Digest or version of relevant configuration
  `status`                        `completed`, `partial`, or `failed`

The same input snapshot and rule version should produce deterministic
decisions, subject to documented nondeterministic external inputs.
Candidate ordering should be deterministic.

## 10. Error handling and degraded operation

The engine should distinguish data-quality problems from infrastructure
failures.

  -----------------------------------------------------------------------
  Condition                           Expected behavior
  ----------------------------------- -----------------------------------
  Malformed runtime event             Reject or retain as partial
                                      according to normalization policy;
                                      record validation reason

  Missing container mapping           Persist unresolved attribution with
                                      reason

  Missing image digest                Apply configured weaker-identity
                                      policy or return unresolved

  SBOM unavailable                    Return unattributed; do not infer
                                      package inventory

  Invalid SBOM                        Reject for strong attribution or
                                      process only under explicit
                                      degraded policy

  Missing package file list           Use only available evidence; do not
                                      invent ownership

  Conflicting package candidates      Return ambiguous

  Evidence store unavailable          Retry safely; avoid duplicate
                                      attribution on replay

  Runtime event duplicated            Apply source-aware idempotency
                                      rules

  Rule execution error                Record failed processing state and
                                      diagnostic reference
  -----------------------------------------------------------------------

A temporary failure to access storage or metadata must not be
represented as a valid `unattributed` analytical conclusion. The system
should distinguish `processing_failed` operational state from the
semantic attribution statuses.

## 11. Performance and scalability considerations

The correlation path should avoid scanning every package record for
every runtime event.

Initial optimization strategies:

1.  build a package-to-file index per SBOM document;
2.  index normalized file paths and file digests;
3.  cache resolved image-to-SBOM mappings;
4.  process events in bounded batches where appropriate;
5.  separate ingestion throughput from attribution throughput;
6.  expose queue depth, processing failures, and event delay;
7.  make cache invalidation depend on SBOM document digest and rule
    version.

Potential measurements:

-   events received per second;
-   events successfully normalized per second;
-   attribution throughput;
-   median and tail processing latency;
-   proportion of events left unattributed;
-   event loss and duplicate rates;
-   CPU and memory overhead of the correlation service.

No throughput or latency target should be claimed until it is measured
under a documented workload.

## 12. Testing strategy

Testing should verify both correct attribution and correct refusal to
attribute when evidence is insufficient.

### 12.1 Unit tests

  -----------------------------------------------------------------------
  Test case                           Expected result
  ----------------------------------- -----------------------------------
  Exact executable hash maps to one   `confirmed`
  package file                        

  Exact image digest and unique       `probable` by default
  package-owned path, no file hash    

  Process name matches package name   Not `confirmed`; normally
  but no file evidence exists         `unattributed`

  One path maps to two package        `ambiguous`
  records                             

  Runtime event has no container      `unattributed` with
  identity                            `container_context_missing`

  Container image digest has no       `unattributed` with
  matching SBOM                       `sbom_not_found`

  Event type is outside the supported `not_applicable`
  set                                 

  SBOM is invalid                     No confirmed attribution

  Event is replayed with the same     No duplicate logical attribution
  stable source ID                    

  Same event processed under a new    New analysis result with new
  rule version                        version
  -----------------------------------------------------------------------

### 12.2 Integration tests

Integration tests should cover:

-   runtime event ingestion from the selected sensor;
-   container identity resolution against Kubernetes/container runtime
    metadata;
-   SBOM ingestion and image-digest matching;
-   package/file index creation;
-   end-to-end attribution persistence;
-   consistency analyzer consumption of attribution records;
-   restart and replay behavior;
-   missing or delayed metadata;
-   duplicate and out-of-order events.

### 12.3 Ground-truth evaluation

The evaluation dataset should contain controlled images with known
package contents and known runtime behavior. Ground truth must be
established independently of the correlation engine.

Suggested cases:

1.  package installed and executable present, with an event generated by
    executing it;
2.  package installed but no execution event generated during the
    observation window;
3.  executable added to an image without corresponding package
    declaration;
4.  executable replaced or modified in a controlled manner;
5.  package metadata incomplete or conflicting;
6.  two packages containing files with the same path or similar names;
7.  image tag reused for a different image digest.

For each case, record expected package identity, expected attribution
status, available evidence, and known limitations.

### 12.4 Metrics

Report at least:

-   **Attribution precision:** proportion of package attributions that
    are correct;
-   **Attribution recall:** proportion of ground-truth attributable
    observations correctly attributed;
-   **F1-score:** harmonic mean of precision and recall;
-   **False attribution rate:** proportion of incorrect package
    associations among evaluated observations;
-   **Ambiguity rate:** proportion of observations returning multiple
    candidates;
-   **Unattributed rate:** proportion of eligible events for which no
    package attribution is produced.

Metrics must be computed against an explicitly defined unit of analysis.
For example, event-level precision and package-level discrepancy
detection are different measures and must not be combined into a single
score without explanation.

Report results by evidence class where possible. This reveals whether
performance depends on file hashes, package file lists, or weaker
path-based matching.

## 13. Known limitations

The initial correlation engine will have limitations that must be
documented:

-   Some SBOM generators do not provide complete package-to-file
    ownership data.
-   Runtime sensors may report process execution but not all file or
    library usage.
-   A process may load libraries dynamically that are not visible in the
    process execution event.
-   Files may be copied, replaced, bind-mounted, or introduced after
    image creation.
-   Distroless and minimal images may not contain package-manager
    databases.
-   Static binaries and application-bundled dependencies may not map
    cleanly to operating-system package records.
-   A package may contain multiple executables, and an executable may
    not have a one-to-one package relationship.
-   Image digest matching establishes artifact context but does not, by
    itself, prove package ownership.
-   File hashes can change because of legitimate build, packaging, or
    runtime transformations.

These limitations should be reflected in attribution status and result
explanations rather than hidden behind a single numerical score.

## 14. Initial implementation milestones

  ----------------------------------------------------------------------------
  Milestone               Deliverable                  Acceptance condition
  ----------------------- ---------------------------- -----------------------
  M1. Input normalization Runtime event and SBOM       Validated internal
                          adapters                     records with source
                                                       references

  M2. Identity resolution Container-to-image-to-SBOM   Digest-first resolution
                          mapping                      with explicit
                                                       unresolved states

  M3. Package/file index  Indexed package ownership    Candidate lookup is
                          metadata                     deterministic and
                                                       traceable

  M4. Basic correlation   Hash and path matching rules Unit tests cover
                                                       confirmed, probable,
                                                       ambiguous, and
                                                       unattributed cases

  M5. Provenance          Explanation and evidence     Every result identifies
                          references                   its inputs and rule
                                                       version

  M6. Evaluation          Controlled ground-truth test Accuracy and overhead
                          set and metrics              reported from
                                                       reproducible tests
  ----------------------------------------------------------------------------

## 15. Acceptance criteria for the first usable version

The first usable version of the Correlation Engine should satisfy the
following criteria:

-   accepts normalized process-execution events from the selected
    runtime adapter;
-   resolves container and image context where the required metadata is
    available;
-   ingests and selects CycloneDX or SPDX SBOM documents;
-   builds a package/file candidate index from available metadata;
-   supports at least exact-hash and exact-path matching rules, where
    input evidence permits;
-   returns `confirmed`, `probable`, `ambiguous`, `unattributed`, or
    `not_applicable` without forcing a match;
-   records the selected SBOM, image identity, evidence references,
    method, and rule version;
-   supports deterministic reprocessing under a specified rule version;
-   includes automated tests for positive, negative, and ambiguous
    cases;
-   documents evidence gaps and interpretation limits.

The acceptance criteria describe the intended first release. They must
not be read as a claim that these capabilities have already been
implemented.
