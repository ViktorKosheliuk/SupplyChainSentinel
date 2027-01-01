# Security Policy

SupplyChainSentinel is an open-source project focused on collecting and correlating software packaging metadata and runtime evidence from containerized workloads.

Security reports are welcome. This document explains which versions are covered, how to report a vulnerability privately, and what information is useful to the maintainers.

## 1. Supported versions

Until the project publishes its first versioned release and support schedule, security fixes are considered on a best-effort basis for the current development version on the default branch.

After versioned releases are introduced, this section should be updated to list the explicitly supported release branches and their security-maintenance periods. Do not assume that older releases receive security updates unless they are listed here.

## 2. Reporting a vulnerability

**Please do not disclose suspected vulnerabilities in public GitHub issues, discussions, pull requests, or other public channels.**

Use GitHub's private vulnerability reporting feature for this repository, if it is enabled:

1. Open the SupplyChainSentinel repository on GitHub.
2. Select the **Security** tab.
3. Look for **Report a vulnerability** or the repository's private vulnerability reporting option.
4. Submit the report privately with the details requested by GitHub.

If private vulnerability reporting is not enabled, contact the repository maintainers through a private contact address or reporting channel explicitly published in the repository. Do not guess an email address or send sensitive details to an unverified address. The maintainers should publish a verified security contact here before inviting confidential reports through email.

If neither private reporting route is available, you may first contact the maintainers through a non-sensitive public channel to request a private reporting route. Do not include exploit details, credentials, personal data, or other sensitive information in that public request.

## 3. What to include in a report

A useful report should include, where possible:

- a concise description of the suspected vulnerability;
- the affected component, file, endpoint, or integration;
- affected version, commit, or branch;
- deployment context and relevant configuration;
- prerequisites and impact;
- clear reproduction steps or a minimal proof of concept;
- relevant logs, request examples, or screenshots with secrets and personal data removed;
- any suggested mitigation or fix.

Please provide enough information to reproduce and assess the issue, but avoid destructive testing, unauthorized access, or testing against systems that you do not own or have permission to assess.

## 4. Examples of security-relevant issues

The following are examples of issues that may warrant a private report:

- unauthorized access to runtime events, SBOM documents, reports, or stored metadata;
- exposure of credentials, tokens, secrets, or sensitive workload information;
- injection or unsafe processing of untrusted SBOM documents or runtime-event data;
- authentication, authorization, or API access-control weaknesses;
- container or Kubernetes privilege-boundary failures introduced by the project;
- unsafe handling of file paths, image metadata, or package records;
- integrity or provenance failures that allow evidence or analysis results to be tampered with;
- vulnerabilities in project-maintained dependencies or deployment configuration that materially affect SupplyChainSentinel.

False positives, uncertain attribution results, and ordinary detection-quality concerns are not necessarily security vulnerabilities. They may be more appropriate for a public issue, provided the report contains no sensitive information.

## 5. Coordinated disclosure

Please allow the maintainers reasonable time to investigate, reproduce, and address a privately reported vulnerability before public disclosure.

The maintainers will make reasonable efforts to:

1. acknowledge receipt of a report;
2. assess its validity and potential impact;
3. coordinate with the reporter on reproduction and mitigation;
4. prepare and verify a fix where appropriate;
5. coordinate disclosure and release information with the reporter.

Response and remediation times may depend on project capacity, severity, reproducibility, and the availability of affected maintainers. No fixed response-time or remediation-time guarantee is made by this policy.

Please do not publicly disclose an unpatched vulnerability or its exploit details before coordinated disclosure has been agreed.

## 6. Handling sensitive data

SupplyChainSentinel may process SBOM documents, image identifiers, process metadata, runtime events, and workload context. These records can reveal information about software composition and infrastructure.

When reporting an issue:

- redact credentials, tokens, private keys, and secrets;
- remove personal or customer-identifying information;
- sanitize internal hostnames, addresses, and other sensitive infrastructure details where they are not necessary;
- provide a minimal reproducible example whenever possible;
- do not upload confidential production SBOMs or raw runtime logs to public issue trackers.

The project should retain only the data needed for its documented purpose and protect stored evidence and reports according to the deployment's security requirements.

## 7. Security design considerations

The project should treat SBOM documents, runtime events, container metadata, and external integration responses as untrusted input.

Implementations and contributions should consider:

- input validation and resource limits for imported documents;
- authentication and authorization for APIs and stored evidence;
- least-privilege permissions for runtime sensors and Kubernetes access;
- protection of data in transit and at rest where applicable;
- safe handling of paths and file metadata;
- integrity and provenance of source evidence and derived results;
- logging that supports investigation without leaking secrets;
- explicit documentation of sensor coverage and collection limitations.

A package attribution or consistency finding is an analytical result, not by itself proof that a workload is compromised or safe.

## 8. Third-party dependencies

Please report vulnerabilities in project-maintained code through the private process above. For vulnerabilities in third-party dependencies, use the upstream project's security reporting process as appropriate and notify SupplyChainSentinel maintainers privately if the issue affects this project.

Do not assume that a third-party component is safe merely because it is listed in an SBOM or because no vulnerability was detected by a particular scanner.

## 9. Policy maintenance

This policy should be reviewed when the project introduces versioned releases, public deployment endpoints, authentication mechanisms, additional runtime integrations, or a dedicated security contact.

For non-sensitive development questions and ordinary bug reports, see [CONTRIBUTING.md](CONTRIBUTING.md).
