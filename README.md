# Jawara Dukcapil – VDP Evidence

This repository is intended to host **redacted, non-sensitive supporting materials** for a responsible vulnerability disclosure report concerning Jawara Dukcapil and its related public portal.

## Reporter
- Name: Muchamad Shaiful Rizal
- Contact: rijalimen07@gmail.com

## Scope and handling
- Target domains: `jawara-dukcapil.jakarta.go.id` and `portal-dukcapil.jakarta.go.id`.
- Evidence is limited to passive review and unauthenticated public responses already observed.
- No citizen records were accessed, no credentials were replayed, and no production data was modified.
- Potential personal identifiers and credential-like values must be fully redacted from all public files.

## Evidence status
This repository is being prepared for public sharing. Supporting evidence files have **not yet been uploaded**. Only reviewed, redacted derivatives should be added.

## Planned structure
- `01-OAUTH-EXPOSURE/` – redacted public-bundle and OAuth-flow observations.
- `02-POTENTIAL-PERSONAL-DATA-EXPOSURE/` – redacted API response summary and metadata.
- `03-HTTP-EVIDENCE/` – selected redacted request/response headers and status evidence.
- `04-INTEGRITY/` – SHA-256 manifest for the published files.

## Important limitation
The presence of a value named `client_secret` in a public JavaScript bundle does not by itself prove that the value is active or that the authorization server accepts it. Likewise, a 16-digit identifier is not confirmed to be a NIK without verification by the system owner. These observations require validation by JakartaProv-CSIRT.

Please report security concerns privately to the official JakartaProv-CSIRT disclosure channel rather than using this repository to publish secrets or personal data.
