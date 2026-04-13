# Security Policy

## Reporting

If you find a security issue in this repository or deployment, report it privately to the project maintainers before public disclosure.

## Baseline Controls

- No secrets should be committed to source control.
- Keep third-party dependencies pinned where possible.
- Review external scripts/assets before updates.

## Hardening Recommendations

- Serve over HTTPS only.
- Apply CSP headers appropriate to deployed asset origins.
- Add Subresource Integrity where compatible with deployment pipeline.
