# Runtime And Build Configuration

## Purpose

This document captures the current frontend runtime assumptions and the
repository-specific build output behavior. It is intended to support future
README integration without changing the current application flow.

## Node.js Runtime

- Recommended runtime: Node 24
- Repository marker: `.nvmrc`
- `package.json` also declares `engines.node` as `24.x`

## Frontend Environment Variables

Create a local `.env` file from `.env.example` and replace the placeholder
values before running the app in modes that require external services.

Tracked example variables:

- `VITE_LOCAL`
- `VITE_GOOGLE_MAPS_API_KEY`
- `VITE_BUILD_OUT_DIR`

## Local Vs Remote Service Mode

The repository currently supports two frontend data modes.

### Local mode

- Start command: `npm run dev:local`
- Effect: sets `VITE_LOCAL=true`
- Behavior: the frontend uses the local in-repository mock services for stay,
  user, order, and review data
- Socket behavior: a dummy socket service is used instead of a live backend

### Remote mode

- Start command: `npm run dev:remote`
- Default behavior: any `VITE_LOCAL` value other than the literal string `true`
  uses the remote service implementations
- HTTP API in development: `//localhost:3030/api/`
- Socket server in development: `//localhost:3030`
- Production API expectation: relative `/api/` requests served by the deployed
  backend origin

## Google Maps Key

- Variable name: `VITE_GOOGLE_MAPS_API_KEY`
- Expected value: a browser-restricted Google Maps key
- Git policy: never commit a real key to the repository
- Restriction guidance: use Google Cloud HTTP referrer restrictions for the
  local and deployed frontend origins that are allowed to load the map

## Build Output Behavior

The current default build output remains coupled to a sibling backend flow.

- Default output directory: `../backend/public`
- Source of truth: `vite.config.js`
- Current behavior is preserved for compatibility with the existing backend
  deployment setup

The output directory can now be overridden explicitly when a standalone build is
needed.

Example:

```sh
VITE_BUILD_OUT_DIR=dist npm run build
```

On Windows PowerShell:

```powershell
$env:VITE_BUILD_OUT_DIR = "dist"
npm.cmd run build
```
