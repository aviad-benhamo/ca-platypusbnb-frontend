# Media Review

## Purpose

This document records the current media cleanup and screenshot baseline for the
frontend repository. It is intended to support future README work without
changing runtime behavior unnecessarily.

## Documentation Screenshots

Safe local screenshots were captured from the local demo flow and stored under
`assets/screenshots/`.

- `assets/screenshots/platypusbnb-home.png`
- `assets/screenshots/platypusbnb-trips-empty.png`

These screenshots were captured from local demo routes that do not require
private credentials or real customer data.

## Removed Unused Media

The following files were removed after confirming that they were not used by
runtime imports or active public paths:

- `public/img/react.svg`
- `public/img/vite.svg`
- `public/img/platy.jpg`
- `src/assets/logo-original.png`

## Runtime Media Still In Use

The following runtime media remains active and should stay in place unless the
corresponding import or public path changes:

- `public/img/noTrips.png`
- `public/img/smallLogoInverted.png`
- `src/assets/logo.png`

## Size Review

Notable tracked media and sample-data sizes at review time:

- `public/img/noTrips.png`: 220,445 bytes
- `public/img/smallLogoInverted.png`: 254,251 bytes
- `src/assets/logo.png`: 107,926 bytes
- `src/assets/data/stay.json`: 4,289,322 bytes
- `src/assets/data/order.json`: 14,303 bytes

## Review Notes

- The screenshot baseline now exists, so the README issue can reference
  repository-managed screenshots instead of deferring media entirely.
- The largest tracked payload in this area is still `src/assets/data/stay.json`.
  That file is primarily a demo-data concern rather than a documentation-media
  concern, so it was reviewed but not rewritten in this issue.
- Runtime import paths were preserved. No active code paths were updated for
  the removed files because they were already unused.
