# Changelog and next acceptance gates

## 1.0.0rc1 — November 5, 2026

- Delivered a complete local Python application with `.pyw` desktop UI, CLI, read-only web dashboard and HTTP API.
- Added strict real `defluens.pilot-batch/1.0` ZIP import and local integrity checking.
- Added immutable SQLite history, replay/deduplication, backup, technical candidate trends and reports.
- Fixed scope to 14 languages and 15 useful intents; retained canonical `R0`/`null` for pilot-only evidence.
- Added redacted static status generation (manual only).
- Exercised the supplied genuine WordBench pilot archive; recorded 210 candidate results and four heuristic alerts in the core scope.

## Future gates (not shipped in rc1)

1. Validate `.pyw`, PowerShell launch, Windows ZIP/path edge cases and server lifecycle on actual Windows 10/11.
2. Obtain real **canonical** WordBench manifest/summary pairs and implement a separately versioned reader, with negative fixtures and source completion semantics.
3. Establish explicit reviewer/gold provenance, policy acceptance and full linguistic qualification gates.
4. Evaluate R1–R7 canonical readiness and formal maturity only from qualifying source records.
5. Expand diagnostics and richer UI as justified by verified evidence, not by feature-count alone.
6. Review and optionally publish the static redacted site and this Wiki through their **separate explicit** Git procedures.

## Not on the roadmap without a distinct architecture decision

A duplicate GF compiler runner inside Observatory, live WordBench workspace modification, automatic RuntimeSet activation or a public remote API. Product boundaries are intentional, not missing functionality.

For source-history details see `CHANGELOG.md` in the released repository and [[Current Status|Current-Status]].
