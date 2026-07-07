# Release Readiness

## Purpose

This document records the current release baseline for the frontend repository
and defines the documentation expectations that must be satisfied before a
public `v0.1.0` milestone is proposed.

## Current Status

Current release readiness: Not Ready

The repository should remain in a pre-release state until the approved
remediation work is complete and the final GRS verification confirms that the
repository is ready for a public milestone.

The repository homepage currently points to the experimental public demo at
<https://platypusbnb.onrender.com/>. That live URL improves visitor clarity,
but it does not change the release decision for this repository.

## Why The Repository Is Not Ready Yet

- The public homepage now points to a live demo, but the deployment story is
  still only partially documented and remains coupled to sibling backend
  delivery assumptions.
- The default production build still writes to `../backend/public`, so the
  deployment story remains coupled to the sibling backend workflow.
- The repository has validation and support documents, but it does not yet have
  the final documentation baseline expected for a public release decision.
- Dependency security remediation must remain resolved and verified before a
  public release can be proposed.
- `package.json` intentionally remains at version `0.0.0` until the repository
  is approved for a real public version.

## Current Versioning Position

- Current package version: `0.0.0`
- Recommended public baseline after approved remediation: `v0.1.0`
- Recommendation timing: only after final verification and explicit approval to
  prepare a release

This issue does not create a tag, does not publish a GitHub Release, and does
not promote the repository to a release-ready state.

## Release Source Of Truth

Future release preparation must follow these GRS sources:

- `GRS.md`
- `docs/github-cli-release.md`

Use the GRS release workflow to confirm documentation state, validation, tag
format, release notes structure, and release gating before any public release
action is taken.
