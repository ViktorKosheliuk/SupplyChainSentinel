# Experimental Methodology

## 1. Purpose and Evaluation Scope

This document defines a reproducible methodology for evaluating
SupplyChainSentinel's proposed SBOM-to-runtime consistency verification
workflow. The evaluation focuses on whether runtime evidence can be
attributed to software packages declared in an SBOM and whether the
resulting package-level findings accurately describe the relationship
between declared metadata and observed execution.

The methodology separates three questions:

1.  **Attribution correctness:** Can a runtime process or executable be
    linked to the correct package record?
2.  **Consistency-detection correctness:** Can the analyzer correctly
    classify declared and observed packages, including discrepancies?
3.  **Operational cost:** What resource and processing overhead is
    introduced by collecting runtime evidence and performing correlation
    and consistency analysis?

The evaluation must distinguish implemented capabilities from planned
integrations. Results should only be reported for components, sensors,
formats, and scenarios that have actually been implemented and executed.
Any illustrative values in design documents or proposal material must
not be presented as experimental results.

## 2. Research Questions

The experimental study is organized around the following research
questions.

-   **RQ1 --- Attribution accuracy:** How accurately does the
    Correlation Engine associate runtime executable evidence with
    package records in an SBOM?
-   **RQ2 --- Discrepancy detection:** How accurately does the
    Consistency Analyzer identify packages that are declared and
    observed, declared but not observed, or observed but not declared?
-   **RQ3 --- Evidence quality:** How do different evidence types (for
    example, file hashes, package file ownership, executable paths, and
    image identity) affect attribution confidence and the rate of
    unresolved or ambiguous results?
-   **RQ4 --- Operational overhead:** What CPU, memory, storage, and
    processing-latency overhead is introduced by runtime event
    collection and analysis under controlled workloads?
-   **RQ5 --- Reproducibility:** To what extent can the same input
    artifacts, runtime evidence, configuration, and software versions
    reproduce the same findings?

RQ1 and RQ2 are the primary correctness questions. RQ3 explains the
contribution of evidence sources, while RQ4 and RQ5 assess operational
suitability and reproducibility.

## 3. Experimental Environment

### 3.1 Physical Kubernetes Infrastructure

Experiments are conducted on a dedicated five-node physical Kubernetes
cluster consisting of one control-plane node and four worker nodes. Each
node is equipped with an Intel Core i9-12900 processor (16 cores and 24
threads). The cluster is interconnected through 10 Gbps Ethernet.

The aggregate cluster capacity is 80 physical CPU cores, 120 hardware
threads, 384 GB of DDR4 memory, and approximately 10 TB of NVMe storage.
The actual memory allocation and available storage per node must be
recorded for each experimental run because cluster-level totals do not
describe the resources available to an individual workload.

The cluster is used for development, integration, controlled workload
execution, and experimental evaluation. The infrastructure configuration
and deployment procedures should be documented so that other researchers
can reproduce the environment or construct an equivalent testbed. The
methodology does not assume a mandatory commercial cloud subscription or
a proprietary infrastructure-management service.

### 3.2 Software Environment

For each experiment, record the exact versions and configuration of:

-   Kubernetes and the container runtime (containerd);
-   the runtime monitoring component (the selected sensor, such as
    Tetragon or Falco);
-   the SBOM generator (for example, Syft);
-   the SBOM format and specification version (SPDX or CycloneDX);
-   the Correlation Engine and Consistency Analyzer;
-   the operating system and kernel;
-   the database or evidence-storage backend;
-   the workload images and their immutable digests.

Only the runtime sensor actually used in a given evaluation should be
listed as active. Falco and Tetragon must not be described as jointly
deployed unless that configuration has been implemented and tested.

A run manifest should capture the versions, configuration files, image
digests, node allocation, sensor settings, and experiment identifier.
Where possible, configuration files and scripts should be
version-controlled alongside the evaluation code.

## 4. Test Dataset and Ground Truth

### 4.1 Dataset Design

The evaluation dataset consists of container images, their generated
SBOM documents, controlled runtime workloads, and the runtime evidence
collected during execution. The dataset should include a range of
package types and execution patterns rather than relying on a single
demonstration image.

The image set should include, where available:

-   images containing packages that are expected to execute;
-   images containing installed packages that are not invoked during the
    observation window;
-   images with executables whose package ownership can be resolved;
-   images containing files that are not represented as package-owned
    files in the SBOM;
-   images with multiple versions or similarly named packages, to test
    identifier normalization;
-   images containing application-specific or locally copied
    executables;
-   controlled image variants in which a file is changed while the image
    is rebuilt and assigned a new digest.

The test set should cover multiple package ecosystems where the selected
SBOM generator and available metadata support them. The actual
ecosystems, image count, package count, and runtime-event count must be
reported from the generated dataset; they must not be estimated or
invented.

### 4.2 SBOM Generation and Validation

Generate an SBOM for each test image using a pinned version of the
selected SBOM generator. Record:

-   the image reference and immutable image digest;
-   the SBOM format and specification version;
-   the generator name and version;
-   the generation timestamp;
-   the package identifiers, including PURLs where available;
-   file-level metadata and hashes where available.

The image digest is the primary identity for associating an SBOM with a
deployed image. Mutable tags may be retained for human readability but
must not be treated as sufficient evidence of image identity.

Validate each SBOM before the experiment. Invalid or incomplete
documents should be excluded from the primary accuracy calculation and
reported separately. Missing file hashes or package file-ownership
information must be recorded as metadata limitations rather than
silently interpreted as evidence that a package or file does not exist.

### 4.3 Controlled Runtime Workloads

Deploy the selected images as Kubernetes workloads and execute
predefined actions that exercise known executables and package files.
Workloads should include both positive and negative cases:

-   **Positive cases:** a known executable belonging to a declared
    package is invoked.
-   **Non-execution cases:** a declared package is present in the image
    but its executable is not invoked during the observation window.
-   **Unmanaged executable cases:** a runtime executable is present but
    cannot be mapped to a package record using the available SBOM
    metadata.
-   **Mismatch cases:** a controlled file or executable differs from the
    corresponding expected artifact, where the test setup provides
    reliable evidence of the difference.
-   **Ambiguous cases:** multiple package records or insufficient
    metadata make a unique attribution impossible.

Each workload action should have a test-case identifier and a predefined
expected outcome. Workload scripts should be deterministic where
possible and should record their start and end times.

### 4.4 Ground-Truth Construction

Ground truth must be established independently of the Correlation Engine
output. It should be derived from the known construction of the test
images and controlled workload definitions.

For each test case, maintain a ground-truth record containing:

-   test-case and workload identifiers;
-   image digest;
-   expected executable or file path;
-   expected package identity (preferably PURL);
-   whether the executable is expected to be invoked;
-   expected attribution status;
-   expected consistency classification;
-   the evidence used to establish the expected result.

For package ownership, use the package-manager database, build manifest,
or image-build records where available. For controlled modifications,
retain the original and modified file hashes and the build steps that
introduced the change. These records provide an independent reference
for evaluating the system's attribution and mismatch findings.

Ground truth should distinguish a genuinely absent package from a
package that cannot be identified because the SBOM lacks sufficient
metadata. The latter is an unresolved case, not automatically a false
attribution or a confirmed discrepancy.

## 5. Experimental Scenarios

The following scenarios define the minimum evaluation matrix. A scenario
should only be marked as completed after the corresponding test has been
executed and its output retained.

  --------------------------------------------------------------------------------
  ID                Scenario          Controlled        Expected behavior
                                      condition         
  ----------------- ----------------- ----------------- --------------------------
  S1                Exact package     A known           Attribute the event to the
                    attribution       package-owned     correct package using
                                      executable is     strong evidence.
                                      invoked and its   
                                      file hash is      
                                      available.        

  S2                Path-based        A package-owned   Produce a lower-strength
                    attribution       executable is     attribution or an
                                      invoked, but a    unresolved result,
                                      usable file hash  according to the
                                      is unavailable.   configured rules.

  S3                Declared but not  A package is      Report
                    observed          present in the    `declared_not_observed`,
                                      SBOM but no       subject to adequate sensor
                                      associated        coverage.
                                      executable is     
                                      observed during   
                                      the window.       

  S4                Observed but not  A controlled      Report
                    declared          executable is     `observed_not_declared` or
                                      observed but no   an unresolved finding if
                                      matching package  identity evidence is
                                      record exists in  insufficient.
                                      the selected      
                                      SBOM.             

  S5                Ambiguous package Available         Preserve the ambiguity; do
                    mapping           evidence matches  not force a unique
                                      more than one     attribution.
                                      candidate         
                                      package.          

  S6                File mismatch     A controlled file Report
                                      differs from the  `modified_or_mismatched`
                                      expected artifact with supporting evidence.
                                      and the           
                                      difference is     
                                      verifiable.       

  S7                Image identity    The same tag      Select the SBOM associated
                    change            refers to a       with the deployed digest,
                                      rebuilt image     not merely the tag.
                                      with a different  
                                      digest.           

  S8                Incomplete sensor Events are        Mark coverage as partial
                    coverage          intentionally     or insufficient and avoid
                                      unavailable or    treating non-observation
                                      collection is     as proof of absence.
                                      interrupted.      

  S9                Reprocessing      The same retained Reproduce the same
                                      inputs are        findings and evidence
                                      analyzed with the references.
                                      same software and 
                                      rule versions.    
  --------------------------------------------------------------------------------

Scenarios S1--S6 evaluate the core attribution and consistency logic.
S7--S9 test identity handling, coverage awareness, and reproducibility.

## 6. Experimental Procedure

For each test case, follow the same sequence:

1.  Build or select the container image and record its immutable digest.
2.  Generate the SBOM and validate its structure and required
    identifiers.
3.  Store the SBOM and its provenance metadata.
4.  Deploy the image to the Kubernetes cluster.
5.  Start runtime evidence collection and verify that the sensor is
    operational.
6.  Execute the predefined workload actions.
7.  Record the observation-window start and end times.
8.  Retain the raw runtime events and relevant workload/container
    identity metadata.
9.  Run the Correlation Engine against the selected SBOM and runtime
    evidence.
10. Run the Consistency Analyzer over the resulting attributions.
11. Compare the findings with the independent ground-truth records.
12. Record resource utilization, processing time, errors, and coverage
    indicators.
13. Repeat the run according to the repetition plan and preserve each
    run separately.

The raw SBOM documents and runtime events should be retained
independently from derived attribution and consistency results. This
allows the same evidence to be reprocessed after changes to correlation
rules or analyzer versions.

## 7. Evaluation Metrics

### 7.1 Package-to-Process Attribution

Evaluate attribution at the level of a runtime executable or process
instance mapped to a package identity. Define a true positive (TP) as a
correctly attributed runtime item, a false positive (FP) as an
attribution to an incorrect package, and a false negative (FN) as a
ground-truth package attribution that the engine failed to produce.

Calculate:

\[ Precision = `\frac{TP}{TP + FP}`{=tex} \]

\[ Recall = `\frac{TP}{TP + FN}`{=tex} \]

\[ F1 = 2
`\cdot `{=tex}`\frac{Precision \cdot Recall}{Precision + Recall}`{=tex}
\]

If a denominator is zero, report the metric as undefined rather than
assigning an arbitrary value.

Report the number of confirmed, probable, ambiguous, and unattributed
cases alongside the metrics. The primary precision/recall calculation
should use a clearly stated attribution policy. A recommended primary
analysis counts only `confirmed` attributions as accepted predictions; a
secondary analysis may include `probable` attributions, but must report
them separately and explain the resulting trade-off.

### 7.2 False Attribution Rate

The False Attribution Rate (FAR) measures the proportion of accepted
attributions that point to an incorrect package:

\[ FAR = `\frac{FP}{TP + FP}`{=tex} \]

Under the same prediction set, FAR is the complement of precision. It is
useful to report it explicitly because an incorrect package-to-process
link can create misleading supply-chain conclusions.

Do not combine ambiguous or unresolved cases with false attributions.
Report their counts and rates separately, since they indicate
insufficient evidence rather than a confidently incorrect mapping.

### 7.3 Consistency Classification

Evaluate consistency findings against the ground-truth classification at
the package or file level, depending on the granularity of the test
case. Report a confusion matrix and per-class precision, recall, and F1
for:

-   `declared_and_observed`;
-   `declared_not_observed`;
-   `observed_not_declared`;
-   `modified_or_mismatched`;
-   `unresolved`.

For multi-finding cases, define the evaluation unit before calculating
metrics. For example, if one package contains several executable files,
file-level mismatch findings should not be silently collapsed into a
single package-level label. Report both levels if both are evaluated.

A `declared_not_observed` result is only eligible for correctness
scoring when sensor coverage is adequate for the relevant workload and
observation window. If coverage is partial, insufficient, or unknown,
the result must be treated as coverage-limited or unresolved rather than
as definitive evidence of non-execution.

### 7.4 Evidence and Attribution Outcomes

Report the distribution of attribution outcomes by evidence class and
rule identifier, including:

-   exact content-hash matches;
-   immutable image identity matches;
-   package file-ownership matches;
-   exact executable-path matches;
-   metadata/context-based candidate matches;
-   ambiguous matches;
-   no-candidate and unresolved-identity outcomes.

This analysis helps determine which evidence sources contribute to
correct attribution and where metadata gaps cause uncertainty. A
numerical confidence score should not be evaluated unless it has been
explicitly implemented and calibrated against the ground-truth dataset.

### 7.5 Runtime and Resource Overhead

Measure the following operational indicators:

-   CPU utilization of the runtime sensor and analysis components;
-   memory consumption of those components;
-   storage volume generated by raw runtime events and derived results;
-   event ingestion throughput, where supported by the implementation;
-   event-to-attribution processing time;
-   end-to-end analysis time for a defined dataset or observation
    window.

Define each measurement boundary precisely. For example,
event-to-attribution processing time should specify whether it begins at
sensor event creation, event receipt by the collector, or persistence in
the evidence store. Do not compare measurements with different start/end
boundaries.

Where repeated measurements are available, report the number of runs and
summarize central tendency and variability (for example, mean and
standard deviation, or median and interquartile range). Report
percentile latency only if the underlying timestamps and sample size
support its calculation.

## 8. Repetition, Controls, and Validity

### 8.1 Repetition

Run each deterministic scenario multiple times under the same
configuration. The number of repetitions must be selected before the
final evaluation and reported explicitly. If a scenario is executed only
once, identify it as a single-run observation and do not imply
statistical stability.

Use a clean or documented cluster state between runs. Record background
workloads and avoid running unrelated resource-intensive tasks during
measurements.

### 8.2 Baseline and Instrumented Runs

For overhead evaluation, compare a baseline workload run without the
runtime monitoring component against an instrumented run with monitoring
enabled. Keep the image, workload actions, resource requests and limits,
node placement policy, and observation duration as consistent as
possible.

If the sensor cannot be disabled without changing other components,
document the resulting limitation and use the closest technically valid
baseline. Do not attribute all observed differences to the sensor if
other configuration changes are present.

### 8.3 Threats to Validity

Potential threats include:

-   **Dataset representativeness:** a limited image set or package
    ecosystem may not represent production container workloads.
-   **Ground-truth errors:** package ownership metadata or build records
    may be incomplete or incorrect.
-   **Sensor visibility:** kernel, runtime, or sensor configuration may
    omit events, affecting non-observation conclusions.
-   **Metadata quality:** SBOM generators may omit file hashes,
    ownership data, or package identifiers.
-   **Workload coverage:** a finite observation window cannot establish
    that a package is never used.
-   **Environment dependence:** performance results from one physical
    cluster may not generalize to different CPUs, kernels, storage
    systems, or network conditions.
-   **Rule dependence:** changes to correlation rules can alter
    attribution outcomes; rule versions must therefore be recorded.
-   **Granularity mismatch:** process-level observations and
    package-level SBOM records do not always have a one-to-one
    relationship.

Mitigate these threats by retaining provenance, reporting coverage,
using independent ground truth, and separating confirmed findings from
ambiguous or unresolved cases.

## 9. Reproducibility and Artifact Management

Each experimental run should have a unique identifier and a
machine-readable manifest. At minimum, the manifest should contain:

-   run identifier and timestamp;
-   scenario and test-case identifiers;
-   image digest and workload configuration;
-   SBOM file identifier, format, and generator version;
-   Kubernetes, kernel, container runtime, and sensor versions;
-   Correlation Engine and Consistency Analyzer versions;
-   rule-set version and configuration;
-   observation-window boundaries;
-   sensor-coverage status;
-   output artifact locations and integrity hashes.

Retain the following artifacts where licensing and security
considerations permit:

1.  SBOM documents;
2.  image and workload manifests;
3.  ground-truth records;
4.  raw or suitably sanitized runtime evidence;
5.  attribution outputs;
6.  consistency reports;
7.  resource and timing measurements;
8.  scripts and configuration used to reproduce the runs.

Sensitive runtime data should be sanitized before public release. Any
transformation or exclusion must be documented so that the released
dataset remains interpretable.

## 10. Reporting Requirements and Acceptance Criteria

The final experimental report should state the actual environment and
versions, dataset composition, number of test cases, number of
repetitions, coverage status, and all metric definitions. It should
include:

-   attribution confusion matrix and Precision, Recall, and F1;
-   False Attribution Rate;
-   per-class consistency-analysis metrics;
-   counts of ambiguous, unresolved, and coverage-limited outcomes;
-   evidence-class and rule-level attribution breakdown;
-   CPU, memory, storage, and processing-time measurements;
-   limitations and deviations from the planned methodology.

The following are evaluation criteria, not claims of already achieved
performance:

-   **Correctness:** the engine must not silently convert ambiguous
    evidence into a confirmed attribution.
-   **Traceability:** each finding must reference its source SBOM, image
    identity, observation window, rule version, and supporting evidence.
-   **Coverage awareness:** absence-based findings must account for
    sensor coverage.
-   **Reproducibility:** identical retained inputs and software/rule
    versions should produce equivalent outputs.
-   **Operational transparency:** overhead measurements must use
    documented boundaries and comparable baseline conditions.

Numerical performance targets should be defined only after the initial
dataset and implementation capabilities are established. If targets are
introduced, they should be justified by the intended use case and
evaluated on a held-out or otherwise clearly separated test set.

## 11. Interpretation of Results

The results should be interpreted as evidence about the tested images,
workloads, sensor configuration, and cluster environment. High
attribution precision does not by itself establish complete runtime
visibility, and a low number of observed discrepancies does not prove
that an SBOM is complete.

In particular:

-   `declared_not_observed` means that no qualifying runtime evidence
    was observed within the defined window; it does not mean that the
    package is unused or safe to remove.
-   `observed_not_declared` indicates a runtime item without a matching
    declared package record under the available metadata and correlation
    rules; it does not necessarily prove malicious activity.
-   `modified_or_mismatched` requires positive evidence of a difference,
    such as a verified file-digest mismatch. Missing hashes alone are
    insufficient.
-   `ambiguous` and `unresolved` are meaningful outcomes that expose
    limitations in evidence or metadata and should not be hidden to
    improve headline accuracy.

The principal contribution should therefore be assessed not only by
aggregate detection metrics, but also by the quality, traceability, and
conservativeness of the evidence-based attribution decisions.
