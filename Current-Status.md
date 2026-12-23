# Current version and status

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The installed reader imports completed WordBench/Defluens practical full pilot ZIPs; the 14-language/15-intent scope is technical candidate evidence, not linguistic certification. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**Version:** GF Observatory **1.0.0rc1** (release candidate, November 5, 2026).

## Implemented scope

- Local read-only import of genuine complete `defluens.pilot-batch/1.0` ZIPs.
- Independent member checksum/CRC analysis, archive-level SHA-256 and consistency checks.
- Fixed policy of 14 languages and 15 required practical intents each.
- Private immutable SQLite batch/scenario history and deterministic replay.
- Conservative four-zone/fourteen-signal matrix; explicit canonical gaps.
- Source-run technical trends, diagnostics and Markdown/JSON reports.
- Tkinter `.pyw`, CLI, local read-only web dashboard and API.
- Optional **manual, redacted local** four-file static export.

## What remains **unverified**

- Native Windows end-to-end acceptance for this rc1 artifact.
- Canonical WordBench release reader and owner-issued producer release evidence.
- Human reviewed linguistic golds and approved quality decisions.
- Formal canonical maturity or readiness beyond `R0` for pilot-only evidence.
- External GitHub publication, RuntimeSet release and activation.
- A continuous background watcher or remote hosted application (not within current product scope).

## A common misconception

`210/210 technical candidates` is **not** `210/210 linguistically certified sentences`. Four `&+` alerts demonstrate the limits of simple technical success; no alert is not proof of correctness either. Keep `source_status`, `human_review_completed`, `canonical_readiness`, `published` and `activated` distinct.

## Documentation precedence

The **1.0.0rc1 source code** (`src/gf_observatory/`), current `README.md`, `docs/IMPLEMENTATION_STATUS_CURRENT.md` and `docs/OPERATIONS_WINDOWS.md` describe what actually runs. Earlier inherited docs in `/docs` may say `Implementation status: Not implemented` and document the future full product. Treat those as historical/architectural contracts, **not as executable CLI instructions** for rc1.

See [[Tests and Acceptance|Tests-and-Acceptance]] and [[Canonical WordBench Adapter|Canonical-WordBench-Adapter]].
