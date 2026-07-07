# PlatypusBNB Frontend

## Badges

![Status: Experimental](https://img.shields.io/badge/status-experimental-orange)
![Release: v0.1.0](https://img.shields.io/badge/release-v0.1.0-blue)
![Node: 24.x](https://img.shields.io/badge/node-24.x-339933)

## Project Status

PlatypusBNB Frontend is an experimental React and Vite application with an
approved `v0.1.0` release baseline.

- Current package version: `0.1.0`
- Current release status: `Released`
- Current GitHub Release: [`v0.1.0`](https://github.com/aviad-benhamo/ca-platypusbnb-frontend/releases/tag/v0.1.0)
- Public homepage / demo: <https://platypusbnb.onrender.com/>
- Deployment status: experimental public demo is available, but the repository
  still does not document a standalone frontend release flow

See [docs/release-readiness.md](docs/release-readiness.md) for the current
release baseline and [RELEASE_NOTES_v0.1.0.md](RELEASE_NOTES_v0.1.0.md) for
the published release notes source.

## Overview

This repository contains the frontend application for the PlatypusBNB project.
It provides the browsing, booking, account, host-listing, and dashboard user
interfaces for an Airbnb-style lodging experience.

The PlatypusBNB project is split into two separate repositories:
- **Frontend Client**: [ca-platypusbnb-frontend](https://github.com/aviad-benhamo/ca-platypusbnb-frontend)
- **Backend API**: [ca-platypusbnb-backend](https://github.com/aviad-benhamo/ca-platypusbnb-backend)

The project currently supports two runtime modes:

- Local demo mode backed by in-repository mock data and a dummy socket service
- Remote mode backed by a separate PlatypusBNB backend API and Socket.IO server

The frontend remains coupled to a sibling backend deployment flow because the
default production build output still targets `../backend/public`.

The current public repository homepage points to the experimental PlatypusBNB
demo at <https://platypusbnb.onrender.com/>. That URL is part of the released
repository baseline, but it should still be treated as a live project preview
rather than evidence that the frontend repository has a standalone deployment
pipeline.

## Features

- Browse stays, search by route parameters, and view stay details pages
- Review listing galleries, amenities, highlights, host details, and reviews
- Continue to checkout with booking dates, guest counts, and price summaries
- Use account-oriented pages such as wishlist, trips, and user profile screens
- Manage host-facing areas for listings, orders, and dashboard analytics
- Switch between local mock data mode and backend-connected remote mode
- Display Google Maps-powered location views in supported flows
- Connect to a Socket.IO backend in remote mode for realtime user and chat
  events

## Screenshots / Demo

Experimental public demo:

- Live homepage: <https://platypusbnb.onrender.com/>

Repository-managed screenshots:

![PlatypusBNB home page](assets/screenshots/platypusbnb-home.png)

![PlatypusBNB trips empty state](assets/screenshots/platypusbnb-trips-empty.png)

Additional media notes are documented in
[docs/media-review.md](docs/media-review.md).

## Quick Start

### Prerequisites

- Node.js 24.x
- npm
- Optional local PlatypusBNB backend running on `localhost:3030` for remote
  mode

### Install

```sh
npm ci
```

### Create local environment file

Copy `.env.example` to `.env` and replace the placeholder values.

Tracked variables:

- `VITE_LOCAL`
- `VITE_GOOGLE_MAPS_API_KEY`
- `VITE_BUILD_OUT_DIR`

### Start in local mock-data mode

Windows Command Prompt:

```sh
npm run dev:local
```

macOS/Linux:

```sh
npm run dev:local:mac
```

### Start in remote backend mode

```sh
npm run dev:remote
```

### Build

Standard build using the backend-coupled default output path:

```sh
npm run build
```

CI-safe build using `dist-ci`:

```sh
npm run build:ci
```

## Configuration

Configuration is based on `.env.example`.

### Runtime modes

- `VITE_LOCAL=true` enables local mock services for stay, user, order, and
  review data, and uses a dummy socket service
- Any other `VITE_LOCAL` value uses the remote service implementations

### Backend and API assumptions

- Development API base URL in remote mode: `//localhost:3030/api/`
- Development Socket.IO server in remote mode: `//localhost:3030`
- Production API expectation: relative `/api/` requests served from the same
  origin as the deployed frontend

### Build output

- Default output directory: `../backend/public`
- Override when needed with `VITE_BUILD_OUT_DIR`

### External browser configuration

- `VITE_GOOGLE_MAPS_API_KEY` should be a browser-restricted Google Maps key
- Do not commit real secrets or private keys
- Client-side image uploads use a Cloudinary cloud name and unsigned upload
  preset already embedded in the frontend code, so the paired deployment
  environment should review that integration before public release

See [docs/runtime-configuration.md](docs/runtime-configuration.md) for the
current runtime and build baseline.

## Design Principles

- Preserve the current application behavior while improving repository
  documentation and validation posture
- Support both isolated local demo flows and backend-connected development flows
- Keep browser-only configuration environment-based instead of committing real
  credentials
- Prefer narrow, reviewable remediation over broad refactors in this legacy
  codebase

## Project Structure

```text
.
|-- assets/
|   `-- screenshots/
|-- docs/
|-- public/
|-- src/
|   |-- assets/
|   |-- cmps/
|   |-- customHooks/
|   |-- pages/
|   |-- services/
|   `-- store/
|-- CHANGELOG.md
|-- LICENSE
|-- SECURITY.md
`-- vite.config.js
```

## Architecture

- `src/RootCmp.jsx` defines the main route tree and shared layout components
- `src/pages/` contains page-level views such as stay browsing, stay details,
  checkout, trips, wishlist, login, and dashboard flows
- `src/cmps/` contains reusable UI building blocks, preview cards, forms, map
  components, and dashboard widgets
- `src/store/` holds Redux reducers and actions for user, stay, order, review,
  and system state
- `src/services/` separates stay, user, order, and review access into local and
  remote implementations, with switching controlled by `VITE_LOCAL`
- `src/services/http.service.js` targets the backend REST API, while
  `src/services/socket.service.js` manages realtime Socket.IO connectivity in
  remote mode

## Development

Primary commands:

- `npm ci`
- `npm run dev:local`
- `npm run dev:remote`
- `npm run build`
- `npm run build:ci`
- `npm run lint`

Validation baseline:

- `npm run lint` is currently a lightweight baseline and still reports existing
  repository warnings
- `npm run build:ci` is the recommended verification build for automation and
  local CI-safe checks
- The GitHub Actions workflow lives at
  `.github/workflows/frontend-validation.yml`

Known documentation and release context:

- Validation notes: [docs/validation.md](docs/validation.md)
- Public sample-data review: [docs/public-data-review.md](docs/public-data-review.md)
- Release baseline: [docs/release-readiness.md](docs/release-readiness.md)
- Release notes source: [RELEASE_NOTES_v0.1.0.md](RELEASE_NOTES_v0.1.0.md)
- GitHub Release: [v0.1.0](https://github.com/aviad-benhamo/ca-platypusbnb-frontend/releases/tag/v0.1.0)

## Roadmap

No dedicated `ROADMAP.md` exists yet.

Near-term repository work is currently focused on:

- Completing the remaining GRS remediation items
- Maintaining alignment between repository metadata, README, and release
  readiness documentation
- Clarifying the long-term deployment target for standalone frontend vs.
  backend-coupled delivery

## Changelog

Release history and pending documentation changes are tracked in
[CHANGELOG.md](CHANGELOG.md).

## License

This repository is licensed under the [MIT License](LICENSE).

Additional repository policies:

- Security policy: [SECURITY.md](SECURITY.md)
