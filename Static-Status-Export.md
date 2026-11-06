# Static status export and GitHub Pages

This feature is **not GitHub Wiki**. It is an optional, separately hosted *public status website* that shows redacted technical counts. The wiki documents the software; the status website displays a selected stored snapshot.

## Generate four local files

```powershell
py -3 -m gf_observatory export-static `
  "$env:USERPROFILE\Downloads\gf-observatory-status" `
  --acknowledge-candidate-publication
```

For a specific stored batch add `--batch-id <import-id>`. Output is exactly:

```text
gf-observatory-status/
  index.html
  app.js
  style.css
  status.json
```

The output reports technical candidates, warning counts and explicit `review_status=NOT_REVIEWED`, `linguistically_certified=false`, `canonical_readiness=R0`, `released=false`, `activated=false`. Raw candidate sentences, source file paths and compiler logs are **not** included.

## Safety gates

- `--acknowledge-candidate-publication` is mandatory and confirms you understand the data are **not** linguistic certifications.
- The exporter rejects unsafe output locations, overlap with the private database, symlink targets and directories containing unrelated files.
- Files are staged and local output is replaced only when the candidate can be completed. Previous output is restored after certain replacement failures.
- **No `git push`** occurs; generated files remain local until an operator independently publishes them.

## Optional manual GitHub Pages deployment

Create a separate public repository of your choosing (the original docs propose `gf-observatory-status`) and configure GitHub Pages from its `main` branch root. Copy only the four generated files, inspect them, then commit/push **manually** using your own Git credentials. Do not upload the application ZIP, `.gf-observatory` database or original WordBench ZIP.

The status site's browser JS reads the relative `status.json`. It does not contact your local Observatory API. This public deployment is **not** required to use the local app.

See [[Security|Security]], [[Reports and Trends|Reports-and-Trends]], [[Publishing this Wiki|Publishing-this-Wiki]].
