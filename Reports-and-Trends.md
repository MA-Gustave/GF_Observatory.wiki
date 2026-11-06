# Reports, diagnostics and trends

## Reports

`report` projects already imported/persisted data. It does not run GF, reread the producer workspace or recompute linguistic acceptance.

```powershell
py -3 -m gf_observatory report --format json --output '.\report.json'
py -3 -m gf_observatory report --format markdown --output '.\report.md'
```

The Markdown report names the source batch, SHA-256, the selected scope, technical candidate/failure counts and an explicit **unreviewed/canonical R0** notice.

## Scenarios and diagnostics

```powershell
py -3 -m gf_observatory scenarios --language Fre
py -3 -m gf_observatory matrix Fre
```

`scenarios` may include private candidate text; `matrix` shows the canonical evidence gaps. The local API `/api/v1/diagnostics` exposes sanitized ingestion-attempt metadata. Pilot errors are technical source outcomes, not proof that a linguistic construction is impossible.

## Trends

```powershell
py -3 -m gf_observatory trends Fre
```

A trend compares **candidate counts across distinct source archive SHA-256s** for the selected language. Its labels are `TECHNICAL_IMPROVEMENT`, `TECHNICAL_REGRESSION`, `UNCHANGED`, or `NO_COMPARABLE_BASELINE`. Duplicate import of the same archive is **not** a new point. Do not describe this metric as a native-speaker linguistic regression test.

When the scope differs between runs, verify that the language is included in each batch; source provenance is retained. The tool does not automatically compare grammar diffs, style quality, human acceptance or semantic coverage beyond the explicitly recorded pilot scenario set.

See [[Understanding Results|Understanding-Results]] and [[Real Campaign Evidence|Real-Campaign-Evidence]].
