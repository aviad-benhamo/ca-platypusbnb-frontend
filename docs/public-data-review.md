# Public Data Review

## Purpose

This document records the public-safety review of repository-managed sample
data and credential-shaped demo literals for the frontend repository baseline.

## Reviewed Files

- `src/assets/data/stay.json`
- `src/assets/data/order.json`
- `src/services/user/user.service.local.js`
- `src/pages/Login.jsx`
- `src/cmps/LoginModal.jsx`
- `src/pages/StayCheckout.jsx`
- `src/services/upload.service.js`

## Findings

### Demo login literals

The repository previously used hardcoded strings such as `secret` and
`mySecretPassword` in demo login flows and seeded local users.

Resolution:

- Replaced these values with clearly non-sensitive demo-only literals.
- The local mock login flow remains non-production and is not used as a real
  authentication boundary.

### Payment form placeholders

The checkout UI uses prefilled example payment values for presentation only.

Resolution:

- Replaced the card placeholder with a clearly recognizable test card number.
- These fields are not connected to a real payment processor in this frontend
  repository.

### Sample stay and order data

The tracked JSON files contain large public-facing sample records with host
profiles, review text, listing descriptions, public image URLs, and generated
avatar URLs.

Risk assessment:

- No committed API keys, access tokens, or backend credentials were found in
  these files.
- The content appears to be demo/sample marketplace-style data rather than
  private application records created by this repository.
- The data still carries provenance and realism risk because names, bios,
  review text, and externally hosted profile images look real-world.

Repository decision for this issue:

- Keep the sample data temporarily to avoid breaking existing local demo flows.
- Document the provenance risk explicitly instead of silently rewriting the
  dataset in this issue.
- Treat future dataset replacement or minimization as separate scoped cleanup if
  a safer first-party sample dataset becomes available.

### Google Maps and browser-only config

The repository reads the Google Maps browser key from
`VITE_GOOGLE_MAPS_API_KEY`.

Resolution:

- Verified the key remains environment-based and is not committed.
- Documented that only browser-restricted keys should be used locally.

### Cloudinary upload config

The frontend includes a Cloudinary cloud name and upload preset for client-side
uploads.

Risk assessment:

- No Cloudinary API secret is committed in the repository.
- Browser upload presets are not equivalent to private API secrets, but they
  should still be reviewed in the paired deployment environment.

## Follow-Up Recommendation

If this repository is kept public long term, consider replacing the current
sample dataset with a smaller, first-party curated dataset whose provenance is
fully documented inside the repository.
