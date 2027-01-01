# Contributing to SupplyChainSentinel

Thank you for your interest in contributing to SupplyChainSentinel. Contributions can include source code, tests, documentation, issue reports, design reviews, and reproducibility improvements.

SupplyChainSentinel is focused on evidence-backed correlation between software packaging metadata (including SBOMs) and runtime observations from containerized workloads. Contributions should support this purpose and preserve the project's emphasis on traceability, conservative attribution, and reproducible analysis.

## 1. Before you start

Before making a change:

1. Read the project [README](README.md).
2. Review the relevant design documents in [`docs/`](docs/):
   - [Architecture](docs/architecture.md)
   - [Data Model](docs/data-model.md)
   - [Correlation Engine](docs/correlation-engine.md)
   - [Consistency Analysis](docs/consistency-analysis.md)
   - [Experimental Methodology](docs/experimental-methodology.md)
   - [Implementation Roadmap](docs/implementation-roadmap.md)
3. Search existing issues and pull requests to check whether the topic is already being discussed.
4. For substantial changes, open an issue first to discuss the problem, proposed approach, and impact on existing interfaces or semantics.

If an issue tracker or a particular project workflow is not yet configured, use the repository's available GitHub discussion or issue facilities, or contact the maintainers through the repository's published channels.

## 2. Contribution areas

Useful contributions include:

- SBOM ingestion, validation, and normalization;
- SPDX, CycloneDX, and Package URL (PURL) handling;
- container and immutable image-digest identification;
- runtime event collection and normalization;
- package-to-process correlation rules and evidence handling;
- consistency analysis and coverage-aware reporting;
- schemas, examples, test fixtures, and documentation;
- reproducible deployment and experimental procedures;
- performance, reliability, and security improvements.

Please avoid introducing integrations or dependencies without explaining why they are needed and how they affect the project's scope and reproducibility.

## 3. Development principles

All contributions should follow these principles.

### Evidence-backed results

Attributions and consistency findings must be traceable to the evidence and rules that produced them. Do not silently convert weak contextual matches into confirmed package attribution.

### Preserve uncertainty

The following attribution outcomes must remain distinguishable:

- `confirmed`
- `probable`
- `ambiguous`
- `unattributed`
- `not_applicable`

Do not force an unresolved or ambiguous case into a positive match.

### Respect immutable identity

Use an immutable image digest as the authoritative image identity when available. A mutable image tag must not be treated as an equivalent substitute.

### Be conservative with absence-based findings

A package that was not observed during an observation window must not automatically be described as unused, unnecessary, or safe to remove. Interpret absence in light of sensor coverage and collection limitations.

### Require positive evidence for mismatch claims

A `modified_or_mismatched` finding requires positive evidence of a mismatch, such as a verified file-digest difference. Missing hash information alone is not proof of modification.

### Keep source evidence and derived results separate

Avoid destructive transformations of original SBOM documents and runtime events. Derived attributions and consistency results should retain enough provenance to support auditing and reprocessing.

### Document assumptions and limitations

Describe evidence requirements, unsupported cases, failure modes, and relevant assumptions. Do not claim that a feature or integration is complete unless it has been implemented and validated.

## 4. Git workflow

Use a separate branch for each feature, fix, or documentation change. Suggested branch prefixes include:

- `feature/` — new functionality;
- `fix/` — bug fixes;
- `docs/` — documentation changes;
- `test/` — tests and test infrastructure;
- `refactor/` — internal restructuring.

Example:

```bash
git switch main
git pull --ff-only
git switch -c docs/update-correlation-guidance
```

Make the change, review it, and commit it with a clear message:

```bash
git status
git diff
git add <files>
git commit -m "docs: clarify package attribution evidence"
```

Push the branch:

```bash
git push -u origin docs/update-correlation-guidance
```

Then open a pull request against the repository's `main` branch.

Do not commit directly to `main` when working through the contribution workflow.

## 5. Code and documentation quality

### Code changes

- Keep components focused and avoid unnecessary coupling.
- Validate external input, including SBOM documents and runtime events.
- Handle missing, malformed, and conflicting metadata explicitly.
- Avoid logging secrets or unnecessary workload data.
- Make error conditions observable without exposing sensitive information.
- Add tests for new behavior and regression tests for fixed defects.
- Keep dependencies justified and documented.
- Follow the formatting and linting conventions established by the relevant component. If no convention has yet been established, propose one in the pull request rather than silently introducing a repository-wide rule.

### Documentation changes

- Use clear English for project documentation.
- Use consistent names for entities, statuses, classifications, and rule identifiers.
- Keep examples consistent with the current data model and schemas.
- Label proposed behavior as planned or target behavior.
- Do not invent benchmark results, dataset sizes, performance figures, or completed integrations.
- Update cross-references when files or sections are renamed.

### Tests and experimental claims

For changes to correlation or consistency logic:

- include test cases for positive, negative, ambiguous, and incomplete-evidence conditions where relevant;
- explain the evidence that is expected to support each result;
- test coverage-related behavior separately from package attribution;
- avoid treating synthetic fixtures as real-world validation;
- report measured results only when the measurement procedure and environment are recorded.

The repository's [Experimental Methodology](docs/experimental-methodology.md) describes the planned evaluation approach. Follow the current implementation's actual test commands and configuration; do not assume that a particular test runner or CI workflow is available unless it is present in the repository.

## 6. Pull request checklist

Before submitting a pull request, check the following:

- [ ] The change has a clear purpose and is within the project scope.
- [ ] Relevant documentation has been reviewed and updated.
- [ ] Tests have been added or updated where appropriate.
- [ ] Existing tests and applicable checks have been run; results are stated in the pull request.
- [ ] New dependencies and external integrations are justified.
- [ ] Data-model, API, schema, and rule changes are described.
- [ ] Evidence provenance and uncertainty are preserved.
- [ ] No credentials, tokens, private keys, secrets, or sensitive runtime data are included.
- [ ] No unverified performance or accuracy claims are introduced.
- [ ] The pull request description explains limitations and any follow-up work.

A pull request should describe:

1. **Purpose:** What problem does the change address?
2. **Changes:** What was added, modified, or removed?
3. **Validation:** Which tests or checks were run, and what were the results?
4. **Compatibility:** Are data formats, APIs, or rule semantics affected?
5. **Limitations:** What remains unsupported or unverified?

## 7. Reporting bugs and proposing features

When reporting a bug, include:

- a concise description of the observed behavior;
- expected behavior;
- steps to reproduce;
- relevant software versions and environment details;
- sanitized logs or minimal test data, where useful;
- whether the issue is reproducible.

Do not attach real secrets, personal data, confidential SBOMs, or sensitive production runtime events to a public issue.

For feature proposals, explain the use case, expected benefit, alternatives considered, and implications for evidence quality, data retention, and reproducibility.

## 8. Security issues

Do not report suspected vulnerabilities in public issues or pull requests. Follow the private reporting process in [SECURITY.md](SECURITY.md).

## 9. Licensing of contributions

By submitting a contribution, you confirm that you have the right to submit it and that, to the best of your knowledge, it can be distributed under the project's applicable license.

Do not submit copied material, third-party code, datasets, or documentation unless their license and attribution requirements are compatible and have been checked. If the repository's license has not yet been selected or published, clarify licensing before contributing substantial third-party material.

## 10. Questions

For questions about the architecture or technical direction, open a discussion or issue using the repository's available GitHub facilities. For suspected security vulnerabilities, use the private process described in [SECURITY.md](SECURITY.md).

Thank you for helping make software supply-chain metadata and runtime evidence more transparent, traceable, and reproducible.
