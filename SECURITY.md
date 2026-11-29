# Security Policy

## Supported versions

Only the latest version on `main` and the most recent `vX.Y.Z` tag are supported.

## Reporting a vulnerability

- **Do not open a public issue, pull request or discussion** for a security problem.
- Email **<eerenyilmazz1@gmail.com>** with the subject `[Security] agent-playbook`.
- Include what is affected (component, version or commit), the impact you expect, and steps to reproduce or a proof of concept. Suggested fixes are welcome.

## What to expect

- Acknowledgement within 7 days. This is a small project; later steps are best effort.
- An assessment of the report and, if it is confirmed, a fix plan. You are kept informed until it is resolved.
- Please do not disclose the issue publicly until a fix is released, or for 90 days after your report, whichever comes first.
- Credit in the release notes, unless you prefer otherwise.

## Scope

In scope:

- Rules, skills or examples that would lead an agent to insecure behaviour (for example leaking secrets, skipping authorisation or disabling a security control).
- Secrets, credentials or personal data committed to this repository.
- The scripts in `scripts/` and the CI workflow.

Out of scope:

- Projects that use this playbook; report those to the project's owner.
- Vulnerabilities in third-party dependencies or services; report them to their maintainers.
- Denial of service by volume, social engineering and physical attacks.

## Security design

Security rules for projects live in [`company/security-basics.md`](company/security-basics.md) and [`company/security-details.md`](company/security-details.md).
