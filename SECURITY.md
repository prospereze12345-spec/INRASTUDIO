# Security Policy

## Reporting a vulnerability

Please do not publish exploitable security details in a public issue.

Report suspected vulnerabilities privately to the repository maintainer through GitHub's private vulnerability reporting feature, if enabled. Include:

- A concise description and affected route/component.
- Reproduction steps and expected versus actual behaviour.
- Impact and any safe proof of concept.
- A suggested mitigation, if known.

Do not include real user data, access tokens, passwords or production secrets in a report.

## Security expectations

- Keep secrets on the server; never expose them through `NEXT_PUBLIC_*` variables.
- Do not commit `.env` files, tokens, credentials or private user uploads.
- Enforce authorization on the backend; hiding a frontend control is not access control.
- Validate API responses and uploaded-file metadata before using them.
- Use HTTPS for production API and asset delivery.
- Review dependency alerts and update vulnerable packages deliberately.
