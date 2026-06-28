# codysseydev/.github

This repository holds org-wide community-health files and the canonical release playbook for the [Codyssey](https://github.com/codysseydev) GitHub organization.

## What lives here

| Path | Purpose |
|------|---------|
| `profile/README.md` | Org landing page shown on github.com/codysseydev |
| `CODE_OF_CONDUCT.md` | Contributor Covenant v2.1, applies to all repos |
| `SECURITY.md` | Vulnerability reporting policy for all Argus packages |
| `RELEASING.md` | Canonical org-wide release playbook (SemVer, tag-driven flow, release order) |
| `.github/ISSUE_TEMPLATE/` | Shared issue forms (bug report, feature request) |
| `.github/PULL_REQUEST_TEMPLATE.md` | Default PR template |

## Per-repo files

Each package repo (`argus`, `argus-api`, `argus-ui`) has its own `RELEASING.md` with package-specific steps. This repo's `RELEASING.md` is the umbrella policy those per-repo docs reference.
