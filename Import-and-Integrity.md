# Import workflow and integrity checks

## Verify first (no database import)

```powershell
$env:PYTHONPATH = (Join-Path (Get-Location) 'src')
py -3 -m gf_observatory verify-pilot 'C:\path\to\defluens-batch-full-<id>.zip'
```

This reads and validates the archive, reporting independently calculated ZIP SHA-256, source batch identity, full producer totals, selected languages/scenarios, warning metadata and **absence of canonical/human verification**.

## Import to private local history

```powershell
py -3 -m gf_observatory import-pilot 'C:\path\to\defluens-batch-full-<id>.zip'
```

By default, the selected scope is all fourteen supported languages. Use the optional `--languages Eng Fre ...` to select a **subset only**. Invalid or duplicate language codes are refused.

After successful import, use `status`, `languages`, `scenarios`, `matrix`, `trends` or `report`. The importer is **idempotent by archive SHA-256 and normalized selected scope**: a repeated import returns `replayed=true`, not a second source run.

## Archive defenses

- Refuses absolute/traversing, ambiguous, nested-too-deep and case-colliding ZIP paths.
- Refuses ZIP symlink entries and suspicious compressed/uncompressed expansion ratios.
- Enforces bounded ZIP sizes, member counts and JSON parsing.
- Reads each member to completion via `zipfile`, checking CRC and independently computing SHA-256.
- Checks the source file stat identity before and after import to catch concurrent replacement.
- Validates summary and per-language report identity, counts and candidate-text sidecars.
- Persists **only after** verification; on rejection the CLI returns an error and records a failed attempt (when the local store was opened).

A calculated hash proves *local byte identity* and **does not** certify origin, linguistic correctness, producer signatures, or release gates. The operator-owned original ZIP is not changed or redistributed.

## Review policy

A success-looking sentence with `&+` may be flagged `GF_UNRESOLVED_GLUE_MARKER` as a **heuristic**, not a definitive grammar verdict. All candidates—including those without warnings—remain unreviewed.

See [[Evidence and Provenance|Evidence-and-Provenance]] and [[Real Campaign Evidence|Real-Campaign-Evidence]].
