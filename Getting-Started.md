# Getting started

**Audience:** a WordBench operator who already has a completed `defluens-batch-full-*.zip` export. **No GF executable is needed to run Observatory.** Python 3.11+ is required.

## Fastest Windows route

1. Back up any existing `GF_Observatory` folder, especially its private `.gf-observatory` database.
2. Extract the **complete GF Observatory 1.0.0rc1 repository archive** to `C:\mycode\Grammatical-Framework`, producing `GF_Observatory\`.
3. Run `Tester_GF_Observatory.bat` to execute its synthetic tests.
4. Launch `Lancer_GF_Observatory.bat` (or double-click `GF_Observatory.pyw`).
5. Click **Importer un ZIP pilote WordBench…** and select your own completed full-pilot archive.
6. Click **Ouvrir le tableau de bord**. The local URL is `http://127.0.0.1:8765/` by default.

The GUI verifies the entire archive before committing derived observations to SQLite. Reimporting the same archive and selected scope is a replay, not an extra language test.

## Auditable PowerShell alternative

```powershell
Set-Location 'C:\mycode\Grammatical-Framework\GF_Observatory'
$env:PYTHONPATH = (Join-Path (Get-Location) 'src')
py -3 -m gf_observatory doctor

$zip = 'C:\path\to\defluens-batch-full-<batch-id>.zip'
py -3 -m gf_observatory verify-pilot $zip
py -3 -m gf_observatory import-pilot $zip
py -3 -m gf_observatory status
py -3 -m gf_observatory languages
py -3 -m gf_observatory matrix Fre
py -3 -m gf_observatory serve
```

Replace the example ZIP path with the **actual** downloaded filename. `verify-pilot` checks input without writing a local observation; `import-pilot` verifies then persists a snapshot. The server serves **GET-only** reports; importing from a browser is deliberately unavailable.

## After import

Use [[CLI Reference|CLI-Reference]] or [[Desktop Application|Desktop-Application]] to examine a language and its scenarios. Read [[Understanding Results|Understanding-Results]] before interpreting `candidate_for_review` and `R0`. The next steps are collecting proper linguistic approvals and canonical producer release evidence, **not** forcing every tense or adding unneeded language capabilities.
