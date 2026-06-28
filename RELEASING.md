# Argus Release Playbook

This is the canonical org-wide release policy for the [Codyssey](https://github.com/codysseydev) org. Each package repo (`argus`, `argus-api`, `argus-ui`) has its own `RELEASING.md` with package-specific steps. Those per-repo docs reference this policy.

## Semantic Versioning

All Argus packages follow [Semantic Versioning 2.0.0](https://semver.org/).

| Increment | When |
|-----------|------|
| **PATCH** `x.y.Z` | Backwards-compatible bug fixes |
| **MINOR** `x.Y.0` | Backwards-compatible new features |
| **MAJOR** `X.0.0` | Breaking changes |

A breaking change in `argus` (core) is a breaking change for the entire suite. Coordinate major bumps across packages.

## Mandatory Release Order

The packages have a hard dependency chain. **Always release in this order:**

1. **`argus` (core)** — must be on Packagist before the API package can resolve its `^x.y` constraint.
2. **`argus-api`** — depends on the core. Tag only after the core's new version appears on Packagist (usually within minutes of the core tag being pushed).
3. **`argus-ui`** — no Composer dependency, but it targets the API. Tag after the API release is confirmed.

Never tag `argus-api` or `argus-ui` simultaneously with `argus`. Wait for Packagist to index the core first.

## Commit Convention

Use [Conventional Commits](https://www.conventionalcommits.org/) for all commits:

```
<type>(<scope>): <summary>

[optional body]

[optional footer — BREAKING CHANGE: ...]
```

Common types: `feat`, `fix`, `perf`, `refactor`, `docs`, `chore`, `test`, `ci`.

A `BREAKING CHANGE:` footer or a `!` after the type (e.g. `feat!:`) signals a major bump.

## CHANGELOG

Each repo maintains a `CHANGELOG.md` following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) conventions.

Before tagging:

1. Move everything under `[Unreleased]` into a new versioned section: `## [X.Y.Z] — YYYY-MM-DD`.
2. Add a comparison link at the bottom: `[X.Y.Z]: https://github.com/codysseydev/<repo>/compare/vX.Y.Z-1...vX.Y.Z`.
3. Leave an empty `[Unreleased]` section above the new entry.
4. Commit the CHANGELOG update as `chore: prepare release vX.Y.Z` on `main`.

## Tagging and Publishing

### PHP packages (argus, argus-api)

Packagist watches the GitHub repo via webhook and indexes automatically when a tag is pushed. There is no manual upload step.

```bash
# 1. Ensure main is clean and CHANGELOG is updated.
git checkout main
git pull origin main

# 2. Tag.
git tag -a vX.Y.Z -m "Release vX.Y.Z"
git push origin vX.Y.Z

# 3. Create a GitHub Release from the tag (can be done via gh CLI or web UI).
gh release create vX.Y.Z --title "vX.Y.Z" --notes "$(cat CHANGELOG.md | awk '/^## \[X.Y.Z\]/,/^## \[/' | head -n -1)"
```

Packagist will pick up the new tag within a few minutes. Verify at `https://packagist.org/packages/codysseydev/<package>`.

### UI (argus-ui)

The UI is not published to npm. The release is a GitHub Release only.

```bash
# 1. Ensure main is clean and CHANGELOG is updated.
git checkout main
git pull origin main

# 2. Build.
npm ci
npm run build

# 3. Tag and create release. Attach the dist archive if desired.
git tag -a vX.Y.Z -m "Release vX.Y.Z"
git push origin vX.Y.Z
gh release create vX.Y.Z --title "vX.Y.Z" --notes "..."
```

## First-Time Setup Checklist

For each new package repo under `codysseydev`:

- [ ] Create the repo under the `codysseydev` org on GitHub.
- [ ] Add a `CHANGELOG.md` with an initial `[Unreleased]` section.
- [ ] Add a `RELEASING.md` referencing this document.
- [ ] For PHP packages: submit to Packagist once at `https://packagist.org/packages/submit` using the GitHub repo URL.
- [ ] For PHP packages: add the Packagist auto-update webhook to the GitHub repo:
  - Go to repo Settings > Webhooks > Add webhook.
  - Payload URL: `https://packagist.org/api/github?username=<packagist-username>`
  - Content type: `application/json`
  - Secret: the Packagist API token (from Packagist profile settings).
  - Trigger: "Just the push event".
- [ ] Verify the webhook fires on first push to confirm auto-update works.

## Rollback and Yanking

### If a tag was pushed in error (before a release is created)

```bash
# Delete the tag locally and remotely.
git tag -d vX.Y.Z
git push origin :refs/tags/vX.Y.Z
```

If a GitHub Release was already created, delete it on GitHub first (web UI or `gh release delete vX.Y.Z`), then delete the tag.

### If a bad release reached Packagist

Packagist does not support true yanking (unlike npm). Options:

1. **Patch release** — Publish a `vX.Y.Z+1` patch immediately with the fix. Update the CHANGELOG to note the bad version.
2. **Mark abandoned** — Only use this if the package is being replaced entirely. Do not mark a single bad version; mark abandoned at the package level.
3. **Version comment** — Add a note in the CHANGELOG and GitHub Release description warning against the bad version and pointing to the patch.

### Publishing a patch

Follow the standard release flow with a PATCH version bump. For PHP packages, increase the constraint only if the bad version introduced a broken API; otherwise a `^X.Y.0` constraint already excludes nothing and the patch is picked up automatically.

## Per-Repo Specifics

Per-package release steps (running tests, updating version constants, composer.json constraints, etc.) live in each repo's own `RELEASING.md`. This document is the umbrella policy.
