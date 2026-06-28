# Security Policy

This policy covers all packages in the Argus suite:

- **codysseydev/argus** — PHP/Laravel core
- **codysseydev/argus-api** — PHP/Laravel API layer
- **codysseydev/argus-ui** — React/TypeScript dashboard

## Supported Versions

| Package | Supported |
|---------|-----------|
| argus latest minor | Yes |
| argus previous minor | Security fixes only |
| argus-api latest minor | Yes |
| argus-api previous minor | Security fixes only |
| argus-ui latest release | Yes |

Older versions receive no security updates. Upgrade to the current minor series before reporting.

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Use one of these two channels:

1. **Email** — Send details to davorminchorov@gmail.com. Encrypt with PGP if the details are sensitive (key available on request).
2. **GitHub private security advisory** — Open a draft advisory in the affected repo via Security > Advisories > New draft security advisory. This keeps details private until a fix is ready.

When reporting, include:

- Which package and version is affected
- A description of the vulnerability and its potential impact
- Steps to reproduce or a minimal proof of concept
- Any suggested remediation, if you have one

## Response Timeline

| Step | Target |
|------|--------|
| Acknowledgement | Within 48 hours |
| Initial assessment | Within 5 business days |
| Fix or mitigation | Depends on severity; critical issues are prioritized |
| Public disclosure | Coordinated with reporter after fix is released |

## Disclosure Policy

We follow coordinated disclosure. We ask that you give us reasonable time to investigate and release a fix before public disclosure. We will credit reporters in the changelog and release notes unless you prefer to remain anonymous.
