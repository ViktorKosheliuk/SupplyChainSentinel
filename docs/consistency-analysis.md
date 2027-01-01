# SupplyChainSentinel Consistency Analysis

> **Status:** Proposed design for the initial implementation\
> **Related documents:** [`architecture.md`](architecture.md),
> [`data-model.md`](data-model.md),
> [`correlation-engine.md`](correlation-engine.md)\
> **Scope:** Comparison of package declarations in an SBOM with
> package-level runtime observations attributed by SupplyChainSentinel.

## 1. Purpose

The Consistency Analyzer compares the package inventory declared in a
selected Software Bill of Materials (SBOM) with runtime evidence
collected from the corresponding container image and workload.

Its purpose is to identify and explain differences between:

-   what the SBOM declares about an image;
-   what the runtime sensors observed during a defined observation
    window;
-   what the Correlation Engine could reliably attribute to package
    records.

The analyzer does not treat an SBOM as a complete record of runtime
behavior, and it does not treat runtime observations as a complete
inventory of software installed in an image. It reports evidence-backed
relationships and unresolved differences.

The primary output is a set of package-level consistency results,
accompanied by the observation window, selected SBOM, image identity,
attribution records, rule version, and interpretation limitations.

## 2. Analysis objectives

The analyzer must:

1.  compare a specific SBOM document with runtime attribution results
    associated with the same image artifact;
2.  use a clearly defined observation window;
3.  distinguish positive runtime evidence from absence of observed
    evidence;
4.  identify packages declared in the SBOM and packages observed but not
    declared;
5.  preserve unresolved and ambiguous cases;
6.  avoid counting weak or ambiguous attributions as confirmed package
    observations;
7.  record the evidence and rules used for every classification;
8.  support repeatable analysis and comparison between analysis runs.

## 3. Scope and terminology

### 3.1 Declared package

A **declared package** is a `PackageRecord` contained in the selected
`SBOMDocument`. It is part of the inventory represented by that
document, subject to the document's format, producer, and validation
limitations.

A declaration does not prove that the package was loaded or executed
during runtime.

### 3.2 Observed package

An **observed package** is a package for which one or more runtime
events have been attributed by the Correlation Engine with sufficient
evidence under the configured analysis policy.

For the initial implementation, a confirmed observation should normally
require an attribution status of `confirmed`. A `probable` attribution
may be included in a separate qualified-evidence view, but must not
silently be treated as confirmed.

### 3.3 Observation window

The **observation window** is the interval during which runtime events
are considered for a particular analysis run.

It is represented by `window_start` and `window_end`. The analysis must
also record the relevant cluster, workload/container scope, image
identity, and sensor configuration where available.

A package not observed during this interval may still be used by the
application outside the window or through behavior not visible to the
configured sensors.

### 3.4 Consistency

Consistency is evaluated between a particular SBOM document and runtime
evidence associated with the artifact described by that document.
Results are not globally valid for all versions of an image, all
workloads, or all future execution periods.

## 4. Inputs and outputs

### 4.1 Required inputs

  -----------------------------------------------------------------------
  Input                   Required information    Purpose
  ----------------------- ----------------------- -----------------------
  SBOM document           Document ID and digest, Declared package
                          format, validation      inventory
                          status, package records 

  Image artifact          Image digest or         Binds SBOM and runtime
                          explicit weaker         context
                          identity status         

  Container instances     Image association and   Defines relevant
                          lifecycle interval      runtime instances

  Runtime events          Normalized event        Runtime observations
                          records and timestamps  

  Attribution records     Package candidate,      Package-level runtime
                          status, rule version,   evidence
                          evidence references     

  Analysis configuration  Observation window,     Reproducibility
                          attribution policy,     
                          scope, analyzer version 
  -----------------------------------------------------------------------

An analysis must not proceed as a normal completed comparison if the
SBOM-to-image association is unresolved. It may produce a partial result
with an explicit limitation, but must not imply that the selected SBOM
is verified to describe the running image.

### 4.2 Outputs

The analyzer produces:

-   an analysis-run record;
-   package-level consistency results;
-   artifact-level summary counts;
-   references to supporting and contradicting evidence;
-   warnings and limitations;
-   an optional machine-readable report.

Each result must identify the SBOM document and analysis run that
produced it.

## 5. Consistency classifications

The initial model uses five classifications.

  --------------------------------------------------------------------------
  Classification             Definition              Interpretation
  -------------------------- ----------------------- -----------------------
  `declared_and_observed`    A package is declared   The package is both
                             in the selected SBOM    declared and observed
                             and has qualifying      under the configured
                             runtime evidence        conditions.
                             attributed to it during 
                             the observation window. 

  `declared_not_observed`    A package is declared   No qualifying
                             in the selected SBOM,   observation was
                             but no qualifying       collected; this is not
                             runtime evidence was    proof of non-use.
                             attributed to it during 
                             the observation window. 

  `observed_not_declared`    Qualifying runtime      A discrepancy exists
                             evidence is attributed  between runtime
                             to a package that is    attribution and the
                             absent from the         selected declaration.
                             selected SBOM.          

  `modified_or_mismatched`   Evidence supports a     A specific mismatch was
                             mismatch between an     detected; the evidence
                             observed file/artifact  and comparison method
                             and the expected image  must be recorded.
                             or package-file         
                             evidence.               

  `unresolved`               Available data is       Further evidence or
                             insufficient or         investigation is
                             conflicting, so a       required.
                             reliable consistency    
                             classification cannot   
                             be made.                
  --------------------------------------------------------------------------

### 5.1 `declared_and_observed`

Assign this classification when:

-   the package exists in the selected SBOM;
-   the SBOM is accepted under the analysis policy;
-   the SBOM-to-image association is sufficiently established;
-   at least one qualifying runtime attribution points to that package;
-   the attribution meets the configured evidence threshold;
-   no unresolved contradiction invalidates the association.

The result should reference the package record and the attribution
records supporting it.

### 5.2 `declared_not_observed`

Assign this classification when:

-   the package exists in the selected SBOM;
-   the analysis window and runtime scope are valid;
-   runtime evidence collection was sufficiently operational for the
    analysis policy;
-   no qualifying attribution to the package exists during the window.

This classification must not be described as "unused", "unnecessary",
"dead dependency", or "safe to remove". It is limited to the absence of
qualifying observations in the recorded conditions.

If the sensor was unavailable, dropped events, lacked relevant event
types, or had incomplete coverage, the result must include those
limitations. Depending on their severity, the analyzer may classify the
package as `unresolved` instead of `declared_not_observed`.

### 5.3 `observed_not_declared`

Assign this classification when:

-   qualifying runtime evidence is attributed to a package;
-   the package is not present in the selected SBOM;
-   the selected SBOM and image association are sufficiently
    established;
-   the package identity is sufficiently specific to support the
    comparison.

The analyzer should not classify a process name or an unattributed
executable as an observed package. If the runtime evidence cannot
establish package identity, the result is `unresolved`, not
`observed_not_declared`.

Possible explanations include incomplete SBOM coverage, a package
introduced after image creation, an incorrect SBOM association, or a
false attribution. The classification is a discrepancy, not proof of
malicious activity.

### 5.4 `modified_or_mismatched`

Use this classification only when there is positive evidence of a
mismatch between expected and observed artifact state.

Potential evidence includes:

-   an observed file digest differs from the expected digest for the
    corresponding package file;
-   a file is observed at a package-owned path but its content does not
    match the expected package-file content;
-   a controlled comparison establishes that a file was replaced or
    modified after the image was built.

The analyzer must distinguish an actual mismatch from missing
information. A missing hash, absent file list, path difference, or
unavailable sensor field is not sufficient by itself to prove
modification.

Where the system cannot determine whether a mismatch is caused by
legitimate runtime behavior, a packaging transformation, or an
unauthorized change, it should report the evidence and avoid assigning a
security verdict.

### 5.5 `unresolved`

Use this classification when the available evidence cannot support one
of the other classifications. Examples include:

-   no reliable SBOM-to-image link;
-   invalid or conflicting SBOM metadata;
-   ambiguous package attribution;
-   insufficient package identity information;
-   runtime sensor coverage too incomplete for the intended conclusion;
-   conflicting file or package evidence;
-   incomplete observation interval or container lifecycle metadata.

The result should include machine-readable reason codes and
human-readable limitations.

## 6. Analysis scope and eligibility

Before comparing package records, the analyzer must establish the scope
of the analysis.

A scope should identify:

-   `analysis_run_id`;
-   `sbom_document_id` and `document_digest`;
-   `image_artifact_id` and image digest, if available;
-   cluster and workload/container scope;
-   `window_start` and `window_end`;
-   runtime event source and relevant sensor configuration;
-   attribution rule version and minimum accepted attribution status;
-   analyzer version and configuration digest.

Container events should be included only when their lifecycle overlaps
the observation window and their image identity matches the selected
artifact under the configured identity policy.

If a workload has multiple containers or image versions, the analyzer
must not aggregate them into one package inventory unless the report
explicitly separates their identities. A pod-level label or workload
name is not a substitute for image identity.

## 7. Package identity and normalization

Package comparison must avoid false differences caused by inconsistent
identifiers.

### 7.1 Preferred identity

Use PURL as the preferred package identifier when it is present, valid,
and sufficiently specific. The package ecosystem, namespace, name,
version, qualifiers, and subpath must be interpreted according to PURL
semantics.

### 7.2 Fallback identity

If PURL is unavailable, use a documented composite identity based on
available fields, for example:

``` text
package_type + supplier/namespace + normalized_name + version
```

The exact fields depend on the package ecosystem. Name-only matching is
not sufficient for a confirmed package-level comparison where names can
collide across ecosystems or suppliers.

### 7.3 Version handling

Version strings must not be compared using generic lexical ordering. The
analyzer should initially compare normalized version strings for
identity, not attempt to infer semantic equivalence across package
ecosystems.

If ecosystem-specific version normalization is added, it must be
implemented through a documented adapter and covered by tests.

### 7.4 Duplicate records

An SBOM may contain duplicate or related component records. The analyzer
must preserve their source `bom_ref` values and document how duplicates
are handled.

The initial implementation should not silently merge package records
solely because their names match. Where multiple records represent the
same normalized package identity, the analyzer may group them for
summary purposes while preserving links to all source records.

## 8. Attribution eligibility policy

Consistency analysis depends on the quality of package-to-process
attribution. The default policy should be conservative.

  -----------------------------------------------------------------------
  Attribution status                  Default treatment
  ----------------------------------- -----------------------------------
  `confirmed`                         Qualifying positive runtime
                                      evidence

  `probable`                          Qualified evidence; report
                                      separately, not counted as
                                      confirmed by default

  `ambiguous`                         Unresolved candidate evidence

  `unattributed`                      No package-level observation
                                      established

  `not_applicable`                    Excluded from package-level
                                      comparison
  -----------------------------------------------------------------------

The analysis configuration may permit `probable` attributions to
contribute to a separate "possible observation" result. It must not
combine them with confirmed observations without labeling the policy.

For example, a package with only probable evidence may be reported as:

-   primary classification: `unresolved`;
-   supplementary indicator: `possible_runtime_observation`.

Alternatively, an implementation may retain the five core
classifications and attach a `qualified_observations` field. The
selected representation must be consistent and documented.

An ambiguous attribution must not be assigned to every candidate package
as if all candidates were observed.

## 9. Analysis algorithm

### 9.1 Overview

The analyzer operates on one selected SBOM document and one defined
image/runtime scope per analysis run.

``` mermaid
flowchart TD
    A["Create analysis run"] --> B["Validate scope and time window"]
    B --> C{"SBOM and image link valid?"}
    C -- "No" --> U["Record unresolved / partial analysis"]
    C -- "Yes" --> D["Load package records"]
    D --> E["Load eligible runtime attributions"]
    E --> F["Normalize package identities"]
    F --> G["Group qualifying evidence by package"]
    G --> H["Compare declared and observed sets"]
    H --> I["Check file/content mismatch evidence"]
    I --> J["Assign package classifications"]
    J --> K["Attach evidence and limitations"]
    K --> L["Persist results and summary"]
    U --> L
```

### 9.2 Formal sets

For a selected SBOM (S) and observation window (W), define:

-   (D(S)): normalized package identities declared in the SBOM;
-   (O(W)): package identities supported by qualifying runtime
    attributions during the window;
-   (P(W)): package identities supported only by probable attributions;
-   (A(W)): ambiguous candidate package identities;
-   (M(W)): package/file identities with positive mismatch evidence.

The default confirmed observation set is:

\[ O(W) = {p
`\mid `{=tex}`\exists `{=tex}a, a.package=p, a.status=`\texttt{confirmed}`{=tex},\
a.event_time `\in `{=tex}W} \]

The declared-but-not-observed set is:

\[ D\_{`\mathrm{noobs}`{=tex}} = D(S) `\setminus `{=tex}O(W) \]

The observed-but-not-declared set is:

\[ O\_{`\mathrm{extra}`{=tex}} = O(W) `\setminus `{=tex}D(S) \]

The common set is:

\[ D\_{`\mathrm{observed}`{=tex}} = D(S) `\cap `{=tex}O(W) \]

These set expressions are conceptual. In implementation, each identity
must retain links to the original SBOM package records and attribution
records. Ambiguous and probable evidence must be tracked separately
rather than silently inserted into (O(W)).

### 9.3 Step-by-step procedure

1.  Create an analysis run and persist its configuration.
2.  Validate the selected SBOM document and image association.
3.  Validate the observation window and determine eligible container
    instances.
4.  Load runtime attributions whose event times fall within the window
    and whose container/image context matches the analysis scope.
5.  Exclude `not_applicable` records and separate confirmed, probable,
    ambiguous, and unattributed records.
6.  Normalize package identities from SBOM records and attribution
    candidates.
7.  Group confirmed observations by normalized package identity.
8.  Compare declared and observed package sets.
9.  Evaluate positive mismatch evidence independently.
10. Assign the primary classification to each relevant package or
    discrepancy.
11. Attach supporting evidence, contradictory evidence, and limitations.
12. Persist results and summary counts with the analyzer and rule
    versions.

### 9.4 Pseudocode

``` python
def analyze_consistency(scope, repositories, policy):
    run = repositories.analysis_runs.create(scope, policy)

    sbom = repositories.sboms.get(scope.sbom_document_id)
    if sbom is None:
        return repositories.analysis_runs.fail(run, "sbom_not_found")

    image = repositories.images.get(scope.image_artifact_id)
    if not policy.accepts_sbom_image_link(sbom, image):
        return repositories.analysis_runs.complete_partial(
            run,
            reason="sbom_image_identity_unverified"
        )

    package_records = repositories.packages.list_for_sbom(sbom.id)

    attributions = repositories.attributions.list_for_scope(
        image=image,
        containers=scope.container_instance_ids,
        start=scope.window_start,
        end=scope.window_end
    )

    confirmed = [
        a for a in attributions
        if a.status == "confirmed"
    ]
    probable = [
        a for a in attributions
        if a.status == "probable"
    ]
    ambiguous = [
        a for a in attributions
        if a.status == "ambiguous"
    ]

    declared = normalize_declared_packages(package_records)
    observed = normalize_confirmed_packages(confirmed)

    results = []

    for package in declared:
        if package.identity in observed:
            results.append(make_result(
                package=package,
                classification="declared_and_observed",
                evidence=observed[package.identity]
            ))
        else:
            results.append(make_declared_not_observed_or_unresolved(
                package=package,
                probable=probable,
                ambiguous=ambiguous,
                coverage=scope.sensor_coverage,
                policy=policy
            ))

    for package_identity, evidence in observed.items():
        if package_identity not in declared:
            results.append(make_result(
                package_identity=package_identity,
                classification="observed_not_declared",
                evidence=evidence
            ))

    results = apply_positive_mismatch_rules(
        results=results,
        attributions=attributions,
        scope=scope,
        policy=policy
    )

    return repositories.analysis_runs.persist_results(
        run=run,
        results=results,
        analyzer_version=policy.analyzer_version,
        rule_version=policy.rule_version
    )
```

The pseudocode illustrates the processing stages. Production code must
handle duplicate package records, multiple SBOMs, incomplete sensor
coverage, conflicting evidence, and package identity normalization
explicitly.

## 10. Sensor coverage and negative evidence

The most important interpretive risk is treating a missing runtime
observation as proof that a package was not used.

The analyzer should track sensor coverage and data quality for the
observation window. Relevant indicators include:

-   sensor availability and restart intervals;
-   event source connection status;
-   event drop or buffer overflow indicators, where available;
-   supported event types and configured policies;
-   time gaps in event ingestion;
-   container lifecycle coverage;
-   delayed or out-of-order events;
-   known blind spots of the selected sensor.

### 10.1 Coverage states

A simple initial coverage model may use:

  -----------------------------------------------------------------------
  State                               Meaning
  ----------------------------------- -----------------------------------
  `adequate`                          Available coverage meets the
                                      configured requirements for the
                                      intended analysis

  `partial`                           Some coverage gaps or sensor
                                      limitations exist

  `insufficient`                      Coverage is too incomplete to
                                      support negative conclusions

  `unknown`                           Coverage cannot be established from
                                      available telemetry
  -----------------------------------------------------------------------

These states describe evidence collection quality, not a guarantee that
all runtime activity was observable.

### 10.2 Handling packages with no observations

For a declared package with no qualifying attribution:

-   if coverage is `adequate`, the analyzer may assign
    `declared_not_observed`, with the observation window and coverage
    assumptions attached;
-   if coverage is `partial`, it may assign `declared_not_observed` with
    a prominent limitation or use `unresolved`, depending on policy;
-   if coverage is `insufficient` or `unknown`, the safer default is
    `unresolved`.

A coverage state must never be inferred solely from the fact that some
events were received.

## 11. Modified or mismatched artifact analysis

This classification requires a separate evidence path from ordinary
package presence/absence comparison.

### 11.1 Required evidence

At least one explicit comparison must be available, such as:

-   expected package-file digest from trusted image/package metadata;
-   observed file digest from a trusted runtime inspection or event
    source;
-   matching file identity and a documented comparison context.

The comparison must account for: - file path normalization; - file
ownership and package mapping; - image digest and layer context where
available; - legitimate runtime writes; - mounted volumes and generated
files; - file replacement and overlay filesystem behavior.

### 11.2 Result details

A mismatch result should include:

-   expected file identity and digest;
-   observed file identity and digest;
-   source of each digest;
-   package record and SBOM document;
-   container and image context;
-   event time and observation window;
-   comparison method and rule version;
-   any known alternative explanation.

If expected or observed digest is missing, the analyzer should record an
evidence gap rather than classify the file as modified.

## 12. Result precedence and multiple findings

A package can have more than one relevant finding. For example, a
package may be declared in the SBOM and observed at runtime, while a
particular file associated with it has a content mismatch.

The data model should therefore preserve individual evidence findings
and avoid forcing all evidence into one mutually exclusive label.

For a simple package-level summary, use this precedence:

1.  `modified_or_mismatched` when positive mismatch evidence applies to
    the package and file;
2.  `declared_and_observed` when a qualifying confirmed attribution
    exists and no applicable mismatch overrides the summary;
3.  `observed_not_declared` for confirmed observed package identities
    absent from the selected SBOM;
4.  `declared_not_observed` for declared packages without qualifying
    observations when coverage permits;
5.  `unresolved` when the available evidence cannot support a reliable
    conclusion.

This precedence is a reporting convention, not a statement that one
finding cancels another. The detailed result must retain all underlying
findings. In particular, a mismatch should not erase the fact that a
package was observed.

An implementation may represent package-level status and file-level
mismatch findings as separate result types. This is preferable where a
package contains many files and only one file is mismatched.

## 13. Result and report schema

### 13.1 Analysis run

An analysis run should record:

  Field                          Description
  ------------------------------ --------------------------------------------------
  `analysis_run_id`              Unique run identifier
  `sbom_document_id`             Selected SBOM
  `sbom_document_digest`         Digest of exact SBOM bytes
  `image_artifact_id`            Selected image artifact
  `image_digest`                 Image digest, if available
  `scope`                        Cluster/workload/container scope
  `window_start`, `window_end`   Observation interval
  `coverage_state`               `adequate`, `partial`, `insufficient`, `unknown`
  `analyzer_version`             Analyzer software version
  `rule_version`                 Classification rule version
  `configuration_digest`         Relevant configuration identity
  `started_at`, `completed_at`   Run timestamps
  `status`                       `completed`, `partial`, `failed`

### 13.2 Consistency result

Each package-level result should include:

  -----------------------------------------------------------------------
  Field                               Description
  ----------------------------------- -----------------------------------
  `id`                                Result identifier

  `analysis_run_id`                   Parent run

  `package_record_id`                 Declared package record, if
                                      applicable

  `package_identity`                  Normalized package identity

  `classification`                    One of the five consistency classes

  `supporting_attribution_ids`        Runtime attribution records
                                      supporting the result

  `ambiguous_attribution_ids`         Ambiguous evidence relevant to the
                                      package

  `evidence_refs`                     Source evidence references

  `reason_codes`                      Machine-readable explanation

  `limitations`                       Known evidence gaps and
                                      interpretation caveats

  `created_at`                        Result creation time
  -----------------------------------------------------------------------

For `observed_not_declared`, there may be no `package_record_id` because
the package is absent from the SBOM. The normalized observed package
identity and attribution references must still be retained.

### 13.3 Example report

``` json
{
  "analysis_run": {
    "analysis_run_id": "analysis-2026-001",
    "sbom_document_id": "sbom-001",
    "sbom_document_digest": "sha256:example",
    "image_digest": "sha256:example-image",
    "window_start": "2026-12-30T10:00:00Z",
    "window_end": "2026-12-30T11:00:00Z",
    "coverage_state": "adequate",
    "analyzer_version": "0.1.0",
    "rule_version": "0.1.0",
    "status": "completed"
  },
  "summary": {
    "declared_and_observed": 12,
    "declared_not_observed": 8,
    "observed_not_declared": 1,
    "modified_or_mismatched": 0,
    "unresolved": 2
  },
  "results": [
    {
      "package_identity": "pkg:deb/debian/example@1.2.3",
      "classification": "declared_and_observed",
      "supporting_attribution_ids": ["attr-001"],
      "reason_codes": ["confirmed_runtime_attribution"],
      "limitations": []
    },
    {
      "package_identity": "pkg:deb/debian/another@2.0.0",
      "classification": "declared_not_observed",
      "supporting_attribution_ids": [],
      "reason_codes": ["no_qualifying_runtime_attribution"],
      "limitations": [
        "No qualifying event was observed during the stated window."
      ]
    }
  ]
}
```

All values in this example are illustrative and do not represent
experimental results.

## 14. API and export considerations

The initial implementation should expose analysis results through a
versioned API or machine-readable export.

Recommended operations:

  -----------------------------------------------------------------------
  Operation                           Purpose
  ----------------------------------- -----------------------------------
  Create analysis run                 Submit SBOM, image, scope, window,
                                      and policy references

  Get analysis run                    Retrieve status, configuration, and
                                      summary

  List consistency results            Filter by classification, package,
                                      image, or run

  Get result details                  Retrieve evidence, reason codes,
                                      and limitations

  Export report                       Produce JSON and, where useful, a
                                      CycloneDX/SPDX-compatible
                                      representation
  -----------------------------------------------------------------------

Any export into CycloneDX or SPDX must use supported standard fields or
clearly documented extensions/properties. The system must not imply that
custom fields are part of the base standard.

Integration with GUAC or another metadata aggregation system may be
considered later. It is not required for the initial analyzer.

## 15. Testing strategy

### 15.1 Unit tests

  -----------------------------------------------------------------------
  Scenario                            Expected result
  ----------------------------------- -----------------------------------
  Declared package has one confirmed  `declared_and_observed`
  attribution in window               

  Declared package has no qualifying  `declared_not_observed`
  attribution and coverage is         
  adequate                            

  Declared package has only probable  `unresolved` or explicitly
  attribution                         qualified possible observation, per
                                      policy

  Declared package has only ambiguous `unresolved`
  attribution                         

  Confirmed observed package is       `observed_not_declared`
  absent from SBOM                    

  Process event has no package        Must not create
  attribution                         `observed_not_declared`

  Sensor coverage is insufficient     No unsupported negative conclusion

  Event falls outside observation     Excluded
  window                              

  Container image digest differs from Analysis rejected or
  selected SBOM subject               partial/unresolved

  File digest positively differs from `modified_or_mismatched`
  expected package-file digest        

  Expected or observed file digest is No modification claim
  missing                             

  Duplicate SBOM package records      Source records preserved and
  normalize to same identity          grouping deterministic
  -----------------------------------------------------------------------

### 15.2 Integration tests

Integration tests should verify:

-   SBOM ingestion and validation;
-   image digest association;
-   retrieval of runtime attributions by image, container, and time;
-   package identity normalization;
-   sensor coverage metadata handling;
-   classification and evidence persistence;
-   repeat analysis under a new rule version;
-   report export and schema validation.

### 15.3 Ground-truth scenarios

Use controlled images and workloads with independently known package
inventories and expected behavior:

1.  a declared package whose executable is deliberately invoked;
2.  a declared package that is not invoked during the observation
    window;
3.  a package or executable intentionally omitted from the SBOM;
4.  a file with a known baseline digest that is modified in a controlled
    test;
5.  an image tag reused for a different digest;
6.  incomplete or conflicting SBOM package metadata;
7.  runtime sensor interruption or event loss;
8.  ambiguous package/file ownership.

The ground-truth dataset should document image digests, SBOM document
digests, package identities, test actions, expected observations, and
sensor configuration.

## 16. Evaluation metrics

Metrics must be reported with their unit of analysis and ground-truth
definition.

  -----------------------------------------------------------------------
  Metric                  Definition              Notes
  ----------------------- ----------------------- -----------------------
  Package classification  Correct package-level   Report per class where
  accuracy                classifications divided possible
                          by evaluated            
                          package-level cases     

  Observed-package        Correctly identified    Depends on
  precision               observed packages       confirmed/qualified
                          divided by all packages policy
                          classified as observed  

  Observed-package recall Correctly identified    Requires independent
                          observed packages       ground truth
                          divided by all          
                          ground-truth observed   
                          packages                

  F1-score                Harmonic mean of        Do not mix with
                          observed-package        event-level F1
                          precision and recall    

  Discrepancy detection   Detected ground-truth   Define discrepancy
  rate                    discrepancies divided   types
                          by all ground-truth     
                          discrepancies           

  False discrepancy rate  Incorrect discrepancy   Report by discrepancy
                          findings divided by all type
                          discrepancy findings    

  Unresolved rate         Cases classified as     A higher rate may
                          unresolved divided by   reflect conservative
                          all evaluated cases     evidence thresholds

  Mismatch detection      Correct file mismatch   Evaluate separately
  precision/recall        findings against        from package presence
                          controlled ground truth 

  Analysis duration       Time required to        Report dataset size and
                          complete an analysis    environment
                          run                     

  Resource overhead       CPU and memory consumed Separate from runtime
                          by analysis             sensor overhead
  -----------------------------------------------------------------------

A conservative analyzer may have a non-zero unresolved rate. This is not
necessarily a defect: it may be preferable to an unsupported package
attribution or discrepancy claim. Evaluation should therefore report
both correctness and coverage.

## 17. Operational and security considerations

### 17.1 Reproducibility

Every report must retain: - input document and image digests; -
observation window; - scope; - sensor coverage state; - attribution and
analyzer rule versions; - configuration digest; - evidence references.

A report generated from different SBOM documents or observation windows
must not be presented as directly comparable without qualification.

### 17.2 Data retention

Runtime evidence may contain operationally sensitive information. The
analyzer should retain only fields necessary for package comparison and
evidence traceability. Retention periods and access controls should be
configurable.

### 17.3 Failure isolation

A failed analysis run must not be represented as a completed run with
zero discrepancies. Run status must distinguish `completed`, `partial`,
and `failed`.

### 17.4 Human interpretation

The analyzer provides evidence and classifications. It does not
automatically remove packages, block workloads, declare a system
compromised, or approve an image for deployment.

## 18. Initial implementation boundaries

The first implementation should include:

-   package-set comparison for a selected SBOM and image;
-   ingestion of attribution records from the Correlation Engine;
-   explicit observation windows;
-   the five consistency classifications;
-   conservative handling of probable and ambiguous attributions;
-   basic sensor coverage metadata;
-   evidence references, reason codes, and limitations;
-   JSON report output;
-   automated unit and integration tests.

The following are deferred unless required by evaluation results:

-   ecosystem-specific package version equivalence;
-   automatic merging of multiple SBOM documents;
-   advanced file-integrity monitoring;
-   policy enforcement and automated remediation;
-   broad export profiles for external aggregation platforms;
-   statistical confidence calibration.

## 19. Acceptance criteria

The first usable Consistency Analyzer should:

1.  compare one explicitly selected SBOM document with runtime
    attribution records for a defined image and observation scope;
2.  enforce image/SBOM identity checks and expose unresolved identity;
3.  normalize package identities without relying on package name alone;
4.  distinguish confirmed, probable, ambiguous, and unattributed runtime
    evidence;
5.  implement all five consistency classifications;
6.  avoid interpreting `declared_not_observed` as proof of non-use;
7.  require positive evidence for `modified_or_mismatched`;
8.  preserve source evidence, rule versions, observation windows, and
    sensor coverage limitations;
9.  produce deterministic results for the same input snapshot and rule
    version;
10. include automated tests and a documented ground-truth evaluation
    procedure.

These criteria describe the intended implementation target. They are not
a claim that the analyzer has already been implemented or experimentally
validated.
