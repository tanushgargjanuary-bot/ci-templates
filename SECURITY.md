# Security Policy

## Reporting a Vulnerability

Do not disclose security vulnerabilities, exploitable workflow issues, or credentials in public issues or pull requests.

Please report suspected vulnerabilities privately using **GitHub Private Vulnerability Reporting** (Security tab -> Report a vulnerability) when enabled, or contact the repository owner through a private channel.

Include:
- Affected workflow file (e.g., `.github/workflows/_node-ci.yml`) and commit/ref.
- Potential impact (e.g., script injection, excessive token permissions, supply-chain risk).
- Reproduction steps or a minimal caller workflow demonstrating the issue.
- Suggested remediation, if available.

Never include real secrets, tokens, or private repository data in reports.

## Supported Versions

Only the latest commit on `main` is actively maintained.

## Guidance for Consumers

Because these reusable workflows execute inside caller repositories:
- Pin workflow references to a full commit SHA rather than a mutable branch ref (`@main`).
- Grant least-privilege token permissions (`permissions: { contents: read }`) in caller workflows.
- Do not pass `secrets: inherit` to these templates; none of them require secrets.
- Review upstream action updates before bumping pinned tags or SHAs.
