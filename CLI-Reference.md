# Command-line interface — implemented in rc1

Run from the repository root with `PYTHONPATH=src`, or install the Python package via your approved workflow. On Windows:

```powershell
Set-Location 'C:\mycode\Grammatical-Framework\GF_Observatory'
$env:PYTHONPATH = (Join-Path (Get-Location) 'src')
py -3 -m gf_observatory --help
```

## Supported commands

| Command | Purpose |
|---|---|
| `doctor` | Validate local configuration and report supported reader/scope. |
| `verify-pilot ZIP [--languages Eng Fre ...]` | Check a real full pilot ZIP, **without** writing observations. |
| `import-pilot ZIP [--languages Eng Fre ...]` | Verify and persist the selected core-14 subset. |
| `batches` | List stored batch metadata and provenance. |
| `status [--batch-id ID]` | Technical status of a stored batch; latest by default. |
| `languages [--batch-id ID]` | Per-language technical summary. |
| `scenarios [--batch-id ID] [--language Fre]` | Normalized scenario results. |
| `matrix Fre [--batch-id ID]` | Four-zone canonical evidence matrix for one selected language. |
| `trends Fre` | Technical candidate-count trend across distinct source batches. |
| `report [--batch-id ID] [--format json\|markdown] [--output FILE]` | Render persisted evidence as JSON/Markdown. |
| `backup FILE` | Consistent SQLite backup outside active DB directory. |
| `export-static DIRECTORY [--batch-id ID] --acknowledge-candidate-publication` | Write four redacted local static files; no network publication. |
| `serve` | Start loopback-only, read-only HTTP dashboard. |
| `gui` | Open Tkinter desktop app. |

Global `--config PATH` may appear **before** the subcommand. `verify-pilot` is a read-only validation step; import mutates only Observatory's private SQLite, never source ZIPs or WordBench.

## Useful sequences

```powershell
$zip = 'C:\path\to\defluens-batch-full-<id>.zip'
py -3 -m gf_observatory doctor
py -3 -m gf_observatory verify-pilot $zip
py -3 -m gf_observatory import-pilot $zip
py -3 -m gf_observatory status
py -3 -m gf_observatory report --format markdown --output '.\report.md'
py -3 -m gf_observatory backup "$env:USERPROFILE\Documents\observatory_backup.sqlite3"
```

For an import of only English and French, append `--languages Eng Fre` to `verify-pilot` and `import-pilot` separately. The returned import ID includes the selected subset. Repeating the same content/scope yields `replayed=true`.

## Exit behavior

Successful commands return exit code `0`. `ObservatoryError` rejection returns `4` with a structured `OBS_*` error object on stderr; OS/value failures return `5` with `OBS_IO_ERROR`. **Never interpret exit code zero from Observatory as a passed GF language certification.**

## Historical documentation caveat

Some older canonical `/docs/usage/CLI_REFERENCE.md` commands (for example `workspace add`, `observe --all`, `contracts check`) describe the **intended future product** and are **not** implemented by this rc1 executable. Use this page and `python -m gf_observatory --help` for the actual CLI.
