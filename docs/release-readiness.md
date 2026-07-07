# Release Readiness

## Purpose

This document records the current release baseline for the frontend repository
after the approved `v0.1.0` release and defines the documentation state that
future changes should preserve.

## Current Status

Current release status: Released (`v0.1.0`)

The approved `v0.1.0` release was published on `2026-07-07`. The repository
remains experimental in product maturity, but its version metadata,
documentation, tag, and GitHub Release should now stay aligned with that
published baseline.

The repository homepage currently points to the experimental public demo at
<https://platypusbnb.onrender.com/>. That live URL is part of the released
baseline, but it does not imply that the frontend has a standalone deployment
pipeline independent of the sibling backend flow.

## Current Release Baseline

- `package.json` version: `0.1.0`
- `package-lock.json` root version: `0.1.0`
- Git tag: `v0.1.0`
- GitHub Release: `v0.1.0`
- `CHANGELOG.md` keeps a fresh empty `Unreleased` section above the released
  `0.1.0` entry

## Ongoing Constraints

- The default production build still writes to `../backend/public`, so the
  deployment story remains coupled to the sibling backend workflow.
- The public homepage is still an experimental live demo, not a standalone
  frontend release platform.
- Future documentation or code changes should be recorded under
  `## [Unreleased]` until the next approved release is prepared.

## Release Source Of Truth

Future release preparation and post-release consistency checks should follow
these GRS sources:

- `GRS.md`
- `docs/github-cli-release.md`

Use the GRS release workflow to confirm documentation state, validation, tag
format, release notes structure, and release gating before any future release
action is taken.
