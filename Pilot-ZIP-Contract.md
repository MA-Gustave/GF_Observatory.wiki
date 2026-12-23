<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Observatoire indépendant, lecture et analyse des preuves GF; pas compilateur, ni arbitre, ni orchestrateur de release. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Accepted practical pilot ZIP contract

**Supported source format:** a completed WordBench/Defluens practical **`full`** batch ZIP with `batch_summary.json` schema `defluens.pilot-batch/1.0`. This is **not** the canonical WordBench release manifest format.

## Conceptual layout

```text
defluens-batch-full-<batch-id>.zip
└── defluens-batch-full-<batch-id>/
    ├── batch_summary.json
    ├── batch_summary.csv
    ├── README.txt
    └── languages/
        └── defluens-pilot-<Lang>-<run-id>/
            ├── pilot_run.json
            └── scenarios/
                ├── factual-present.candidate.txt
                ├── ...
                └── ... stdout/stderr/details as exported by WordBench
```

Only declared/recognized metadata is normalized. The importer reads the ZIP **in place without extracting source members**. Extra files may exist if they meet archive safety limits; they are still covered by an independently computed member hash tree.

## Required assertions

- Exactly one batch summary under one archive root, with `schema_id=defluens.pilot-batch`, `schema_version=1.0`, `mode=full`, `status=completed_unverified`.
- Batch ID must match the archive root; source timestamps and language identifiers must be valid.
- `languages_requested` and ordered batch entries agree; each source language has one corresponding `defluens.pilot-run/1.0` report.
- Every pilot report has the exact **15** required scenario identifiers in order.
- Every scenario has a recognized status (`candidate_for_review`, `probe_failed`, `timeout`, `unverified`), and its flags and counts are consistent.
- Each successful candidate has exit code `0`, nonempty text and a matching UTF-8 `.candidate.txt` sidecar.
- Per-language and aggregate totals reconcile, and all languages from the source batch were attempted.
- An unsupported assertion of approved human review or gold matching causes rejection, not a promotion.

The reader verifies the source **before** persisting the selected normalized subset. The import operation returns an explicit `source_manifest=NONE_IN_PILOT_ZIP` and `canonical_readiness=R0`.

See [[Import and Integrity|Import-and-Integrity]], [[Troubleshooting|Troubleshooting]], [[Canonical WordBench Adapter|Canonical-WordBench-Adapter]].
