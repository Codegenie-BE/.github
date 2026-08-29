# Contributing to Codegenie open source

Thank you for contributing. Repository-specific documentation and contribution rules take precedence over this organization default.

## Before starting

- Search existing issues and pull requests to avoid duplicate work.
- Open an issue before a large, breaking or architecture-changing proposal.
- Keep changes focused on a demonstrated bug, risk or maintainability improvement.
- Do not add dependencies, abstractions or infrastructure without clear value.

## Development expectations

- Preserve documented public APIs unless a breaking change is explicitly accepted.
- Follow the repository's existing language, framework and formatting conventions.
- Add or update regression tests for behavior changes and risk-sensitive fixes.
- Update documentation and release notes when users need to know about the change.
- Run every validation command documented by the repository.
- Never commit secrets, credentials, personal data, production logs or customer data.

## Pull requests

A pull request should explain:

- the problem and its impact;
- the chosen solution and why it is appropriately small;
- tests and validation performed;
- compatibility, security, privacy and upgrade implications;
- any remaining limitations or follow-up work.

Keep unrelated refactors out of the same pull request. Maintainers may ask for a smaller scope when that improves reviewability or release safety.

## Security reports

Do not disclose suspected vulnerabilities in a public issue or pull request. Follow `SECURITY.md` instead.
