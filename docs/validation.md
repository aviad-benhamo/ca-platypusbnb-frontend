# Validation Commands

## Purpose

This document defines the current repeatable validation baseline for the
frontend repository and is intended to support future README integration.

## Clean Checkout Setup

Install dependencies from a clean checkout:

```sh
npm ci
```

## Validation Commands

Run the lint baseline:

```sh
npm run lint
```

Run the standard local production build:

```sh
npm run build
```

Run the CI-safe production build that does not write into the sibling backend
directory:

```sh
npm run build:ci
```

## Validation Notes

- `npm run lint` is intentionally a lightweight baseline for the current legacy
  codebase. It keeps ESLint active while avoiding a repository-wide cleanup
  requirement in this issue.
- `npm run build` preserves the current repository behavior and still defaults
  to the backend-coupled output path from `vite.config.js`.
- `npm run build:ci` overrides the output directory to `dist-ci`, which keeps
  GitHub Actions and other automated validation runs isolated from sibling
  backend artifacts.
- The GitHub Actions workflow for this baseline lives at
  `.github/workflows/frontend-validation.yml`.

## Current Known Limitations

- The build currently emits CSS nesting warnings during minification.
- The production bundle currently exceeds Vite's default chunk-size warning
  threshold.
- These warnings do not block the current validation baseline, but they should
  be considered future frontend quality follow-up work.
