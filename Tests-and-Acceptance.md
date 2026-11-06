# Tests and acceptance evidence

## Local automated tests

The rc1 repository ships Python `unittest` modules for the real pilot reader, negative archive/security cases, SQLite/service behavior, CLI, HTTP and genuine-source fixture acceptance.

```powershell
Set-Location 'C:\mycode\Grammatical-Framework\GF_Observatory'
& '.\Tester_GF_Observatory.bat'
```

Or:

```powershell
$env:PYTHONPATH = (Join-Path (Get-Location) 'src')
py -3 -m unittest discover -s tests -v
```

The release candidate's build was tested with a clean ZIP extraction and real supplied pilot sample. However, these are **not** a replacement for Windows-native qualification: test the `.pyw`, Windows paths, PowerShell scripts and long-running local server on your own machine.

## Acceptance dimensions

| Dimension | rc1 state |
|---|---|
| Real full pilot ZIP ingestion and structural/hash checks | Implemented and exercised |
| Core 14 and 15-intent policy | Enforced and tested |
| SQLite immutable replay and backup | Implemented and tested |
| Read-only dashboard/API | Implemented and tested |
| Windows-native GUI and filesystem acceptance | **Still required** |
| Real canonical WordBench `artifact-manifest` + `run-summary` release reader | **Not qualified** |
| Human linguistic review or gold decision provenance | **Not supplied** |
| Canonical readiness beyond R0 and formal maturity | **Not evaluated** |
| External GitHub Pages and Wiki publishing | Operator action; not automated by Observatory |

## After Windows testing

Retain the test output, the exact archive SHA-256, a redacted `doctor` result, proof of `verify-pilot`/`import-pilot` and observations of the desktop and web UI. Do **not** post private candidate texts or absolute paths by default.

See [[Current Status|Current-Status]], [[Troubleshooting|Troubleshooting]].
