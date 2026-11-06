# Windows installation and operations

## Prerequisites

- Windows 10 or 11; CPython **3.11+** with Tkinter for the desktop app.
- PowerShell 7 recommended for CLI/audit commands; ordinary Windows batch scripts are included.
- No GF binary, RGL checkout, WordBench Python installation or external service required **to observe an existing ZIP**.
- Access to an operator-owned, completed `defluens-batch-full-*.zip` exported by WordBench.

## File layout

```text
C:\mycode\Grammatical-Framework\GF_Observatory\
  GF_Observatory.pyw
  Lancer_GF_Observatory.bat
  Tester_GF_Observatory.bat
  Installer_GF_Observatory.ps1
  observatory.example.toml
  src\gf_observatory\
  tests\
  docs\
  .gf-observatory\              # created locally; private, not committed
```

## Install and test

```powershell
Expand-Archive `
  -LiteralPath "$env:USERPROFILE\Downloads\GF_Observatory_REPO_COMPLET_v1.0.0rc1_C_mycode.zip" `
  -DestinationPath 'C:\mycode\Grammatical-Framework' -Force

& 'C:\mycode\Grammatical-Framework\GF_Observatory\Tester_GF_Observatory.bat'
& 'C:\mycode\Grammatical-Framework\GF_Observatory\Lancer_GF_Observatory.bat'
```

`-Force` overwrites matching files. Create a backup **before** extracting if you have local changes or a prior private database; do not wipe WordBench data or completed ZIPs.

## Database and backups

The default database is `.gf-observatory\observatory.sqlite3` under the repository. It uses SQLite WAL. To create a consistent backup:

```powershell
Set-Location 'C:\mycode\Grammatical-Framework\GF_Observatory'
$env:PYTHONPATH = (Join-Path (Get-Location) 'src')
py -3 -m gf_observatory backup "$env:USERPROFILE\Documents\GF_Observatory_backup.sqlite3"
```

A backup must not already exist and must be outside the active database directory. Do not copy only the `.sqlite3` file from a running WAL database instead of using this command.

## Operating safely

Stop the local server with Ctrl+C. A full WordBench campaign is started in **WordBench**, never in Observatory. Windows junction/reparse-point edge cases and end-to-end Windows acceptance are still an outstanding release gate for rc1.

See [[Configuration|Configuration]], [[Troubleshooting|Troubleshooting]] and [[Tests and Acceptance|Tests-and-Acceptance]].
