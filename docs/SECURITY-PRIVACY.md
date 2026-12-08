# Security and privacy

## CURRENT data boundary

The repository is public and the app is static. No user accounts, Firebase, API, database, telemetry integration, persistent file storage, or server upload code in reviewed analyzers. FileReader reads local CSV/KML into browser memory. Raw points, filenames, callsigns, timestamps and altitude correction metadata remain in page state; charts are rendered locally. New file replaces active analysis; reload discards state. Failure clears visible analysis, not a secure memory-erasure guarantee.

The browser contacts the Pages host and jsDelivr for Chart.js 4.4.7. External script executes in the page context: local processing is not a guarantee against compromised dependencies, browser extensions or device compromise. No SRI attribute or explicit CSP in reviewed analyzer markup. Do not claim offline operation or confidentiality against all third parties.

## Threats and controls

| Risk | Current / required discipline |
|---|---|
| Malicious or malformed imports | XML parse errors and position checks; limited parser validation, no size limit; treat imported values as untrusted, continue using textContent for dynamic strings |
| Resource exhaustion | Large files are parsed/rendered in memory; no dedicated size bound; use reasonable file sizes |
| Dependence on CDN | Pinned Chart.js version; future review SRI/local vendoring, CSP and dependency updates |
| Disclosure through public Git/Pages | Never commit real flight logs, screenshots, personal identifiers, internal coordinates, restricted manuals, credentials or service information; use synthetic fixtures |
| Misinterpretation | Preserve datum warnings and unverified reference labels; no operational or compliance claims |
| CI credentials | Current workflow contents: read; do not add secrets to client files or logs; respect least privilege |

KML descriptions are read as text and stripped with a simple regex for numeric fallback; do not render imported markup. No authentication means published files are accessible to anyone. Do not share sensitive datasets through issues/PRs, even temporarily; deletion from latest commit does not remove history. Review diffs for secrets and sensitive data before publication.

## TARGET

Explicit file size/schema/range validation, KML altitudeMode handling, dependency integrity and CSP review, security review for any future remote import/storage. Adding backend, access controls, external integrations or real-data handling requires explicit approval and updated data/security documents. No claim of audited or certified security.


## Incomplete approach handling (v1.1.18)

Gap quality metadata is calculated locally; the new regression uses synthetic KML, never the real uploaded flight.
