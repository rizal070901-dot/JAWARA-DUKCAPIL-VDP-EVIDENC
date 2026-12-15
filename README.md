# Jawara Dukcapil – VDP Evidence

This repository contains **redacted, non-sensitive supporting materials** for a responsible vulnerability disclosure report concerning Jawara Dukcapil and its related public portal.

## Reporter
- Name: Muchamad Shaiful Rizal
- Contact: rijalimen07@gmail.com

## Scope and handling
- Target domains: `jawara-dukcapil.jakarta.go.id` and `portal-dukcapil.jakarta.go.id`.
- Evidence is limited to passive review and unauthenticated public responses already observed.
- No citizen records were accessed, no credentials were replayed, and no production data was modified.
- Potential personal identifiers, server paths/ports, and credential-like values are redacted from public derivatives.

## Published evidence
The `public-evidence/` directory contains 12 reviewed text/JSON/header derivatives:
- Anonymous API response summaries and redacted application details for application IDs 7 and 8.
- HTTP response headers for the observed public resources.
- Redacted OAuth configuration, authorization/token-flow observations, and production-linkage assessment.

Only redacted derivatives are published. Original/raw evidence remains outside this public repository.

## Important limitations
- The presence of a value named `client_secret` in a public JavaScript bundle does not by itself prove that the value is active or that the authorization server accepts it.
- A 16-digit identifier observed in a response is not confirmed to be a NIK without verification by the system owner; the value is omitted from public evidence.
- Metadata disclosure does not prove that internal ports are externally reachable.
- No token exchange using the exposed value, account access, citizen-record access, or production modification was attempted.

These observations require validation by JakartaProv-CSIRT. Please report security concerns through the official disclosure channel rather than publishing secrets or personal data.
