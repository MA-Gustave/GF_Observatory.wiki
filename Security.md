# Security, privacy and source mutability

## Ingestion policy

A ZIP file is untrusted input. The rc1 reader **does not extract or execute** its members. It enforces path restrictions, duplicate-member checks (including case collision), symlink denial, size/ratio limits, JSON and schema checks, every-member hashing, status-count reconciliation and candidate-sidecar equality. An import is rejected before persistence if integrity checks fail.

The measured source ZIP SHA-256 is a **local integrity observation**, not a cryptographic producer signature or a guarantee of correctness.

## Local service policy

- Server bound to `127.0.0.1` only.
- Rejects nonmatching Host headers.
- No browser/HTTP mutation routes (`POST`/`PUT`/`PATCH`/`DELETE` return `405`).
- Read-only `GET` API shares the same local persisted evidence as the CLI.
- Response protections include no-store cache policy, CSP, Referrer-Policy and MIME sniffing denial.
- Raw scenario candidate text may appear in **local API** responses; never port-forward or expose externally.

## Public status projection

Only code/name/count/alert and explicit non-certification information is exported by the static projector. It **does not** include source paths, raw logs, candidate texts, PGFs, secrets, private SQLite or producer source files. Operator confirmation is required. GitHub publication remains **manual and external**.

## Trust chain

A verified ZIP does not authorize human review, release or runtime activation. Observatory may display failures or warnings but cannot fix the grammar or approve gold text. Rejected archives and incomplete producer states are not silently reclassified as success.

## Operator checklist

- Keep original ZIPs and private `.gf-observatory` state in appropriate private directories.
- Verify the archive's provenance and scope before sharing any report.
- Review redacted `status.json` before uploading it to GitHub Pages.
- Avoid putting credentials into configs or ZIP paths copied into public reports.
- Run provided tests before upgrading or changing evidence reader contracts.

See [[Import and Integrity|Import-and-Integrity]], [[Static Status Export|Static-Status-Export]], [[Product Boundaries|Product-Boundaries]].
