# Security Policy

## Supported Versions

This repository is an experimental Coding Academy frontend and does not publish
stable release branches yet.

| Version | Supported |
| --- | --- |
| `main` | Yes |
| historical branches and snapshots | No |

## Reporting A Vulnerability

Please do not open a public GitHub issue for suspected vulnerabilities,
credential exposure, or sensitive-data concerns.

Instead:

1. Contact the repository owner privately.
2. Include a clear description of the issue, affected files or flows, and any
   reproduction steps.
3. If the report involves accidental data exposure, include the exact path or
   URL and avoid redistributing the exposed material further.

The project will review good-faith reports and decide on remediation scope based
on repository state, public exposure risk, and whether the issue belongs in this
frontend repository or its paired backend environment.

## Scope Notes

- Frontend environment values such as `VITE_GOOGLE_MAPS_API_KEY` must remain
  local-only and uncommitted.
- Public demo/sample data is reviewed as repository content risk, even when it
  is not a secret in the traditional sense.
- Third-party browser upload flows must avoid private API secrets in client-side
  code.
