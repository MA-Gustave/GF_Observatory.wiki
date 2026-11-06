# Developer guide

The code is a Python 3.11+ local application with no runtime dependency on the GF toolchain or WordBench package for importing already exported pilot ZIPs.

## Local setup

```powershell
Set-Location 'C:\mycode\Grammatical-Framework\GF_Observatory'
$env:PYTHONPATH = (Join-Path (Get-Location) 'src')
py -3 -m unittest discover -s tests -v
py -3 -m gf_observatory --help
```

`pyproject.toml` provides package metadata and a `gf-observatory` console script. Source code is under `src/gf_observatory/`, local assets under `src/gf_observatory/web/` and tests under `tests/`.

## Contracts-first change checklist

1. Define which **source producer** owns the evidence; never rewrite source history or internal GF grammar.
2. Version a new input reader; never silently repurpose `defluens.pilot-batch/1.0` as canonical `gf-wordbench.*`.
3. Add fixture tests for valid, invalid, changed, missing and contradictory source evidence.
4. Preserve archive SHA, scope, source schema and evidence members in persisted observations.
5. Keep readiness and human acceptance conservative; **new source types default to unknown** until qualified.
6. Add negative ZIP, JSON, path, duplicate and size tests.
7. Keep HTTP GET-only and local-only unless a distinct security design is approved.
8. Keep public site export allowlisted; never send local candidate text or private DB to GitHub.
9. Update `README.md`, `docs/IMPLEMENTATION_STATUS_CURRENT.md`, changelog and this wiki with tested facts only.

## Testing

Test modules include `test_pilot_reader`, `test_real_source`, `test_security`, `test_service`, `test_cli` and `test_http`. Tests must pass from a clean extraction of the artifact. The repository contains a `tools/build_release.py` helper and `tools/release_audit.py` for release checks. Existing CI workflow is `.github/workflows/tests.yml`.

## Explicit non-goals

Do not add a WordBench launcher to Observatory. Multi-language grammar engineering, correction of `&+` candidates, human gold review and RuntimeSet activation belong in their respective source systems.
