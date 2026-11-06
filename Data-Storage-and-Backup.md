# Private SQLite storage, replay and backup

The local SQLite database is an Observatory-owned **derived record**, never the producer's source-of-truth database.

## Default path

`.gf-observatory/observatory.sqlite3` inside the repository (unless configured otherwise). The directory is git-ignored and must never be shipped in a public source archive.

## Persisted tables (schema v1)

| Table | Meaning |
|---|---|
| `batches` | Source ID, import ID, SHA-256, times, selected scope, aggregate totals and hash tree. |
| `language_results` | Per-selected-language candidate/failure/timeout counts and unreviewed states. |
| `scenarios` | Intent-level normalized status, candidate text, source report digest, warnings and no-approved-review flag. |
| `ingestion_attempts` | Local success, replay or rejection audit entries. |

The schema uses SQLite foreign keys and WAL. Source ZIPs are not extracted, modified or copied into the private DB as raw ZIP content.

## Content identity and deduplication

The `import_id` is derived from **original ZIP SHA-256 + normalized selected language scope**. Importing the same source bytes and selected scope twice returns `replayed=true`. Selecting another subset creates a distinct local observation (even when ZIP bytes are identical). This does not rerun the producer campaign.

## Backup

```powershell
py -3 -m gf_observatory backup "$env:USERPROFILE\Documents\gf_observatory_backup.sqlite3"
```

Uses SQLite's backup API for a consistent copy while WAL may be active. The output must be outside the active DB directory and must **not already exist**. Restore only after stopping the application; first retain the broken DB for audit. There is no automatic external backup or cloud sync.

## Security implications

SQLite includes candidate text. Avoid committing the private database, posting it online, or treating it as already-redacted. Public output must use [[Static Status Export|Static-Status-Export]] instead.
