# Troubleshooting

## The desktop does not open

Check Python 3.11+, Tkinter and the `.pyw` association. From PowerShell, run the batch launcher or `py -3 -m gf_observatory gui` with `PYTHONPATH` set to `src`. If the app has no window, run `doctor` to identify configuration errors. Do not install the GF compiler just to view existing evidence.

## Import is refused

| Error | Likely reason | Safe action |
|---|---|---|
| `OBS_ZIP_INTEGRITY` | ZIP damaged/unreadable or CRC member failure | Re-export using WordBench; retain original for diagnosis |
| `OBS_ZIP_PATH` | Traversal, unsafe member name, duplicate root or suspicious path | Do not bypass safeguards; correct the source exporter |
| `OBS_PILOT_SCHEMA` | Wrong or unsupported source schema/version | Verify this is a completed `full` pilot, not a canonical release ZIP |
| `OBS_PILOT_INCOMPLETE` | Missing attempts, invalid completion state or fewer scenarios | Run the full producer campaign first |
| `OBS_PILOT_INCONSISTENT` | Report counts, IDs, candidate sidecars or statuses disagree | Inspect original WordBench reports; do not edit inside Observatory |
| `OBS_PILOT_REVIEW_UNTRUSTED` | Source claims human review/gold without accepted contract | Obtain authorized review evidence; do not force approval |
| `OBS_SCOPE_INVALID` / `OBS_SCOPE_MISSING` | Language selection outside core 14 or absent from ZIP | Restrict selection to available core-14 codes |
| `OBS_BATCH_NOT_FOUND` | No requested import ID stored | List `batches` and import a verified archive |
| `OBS_READ_ONLY_API` | Browser attempted POST/PUT/etc. | Import via CLI or `.pyw` only |
| `OBS_HOST_DENIED` | HTTP Host not the configured loopback address | Visit `http://127.0.0.1:8765/` directly |
| `OBS_BACKUP_EXISTS` | Destination backup already exists | Choose a new filename; do not overwrite historic backups |

## A successful pilot still shows `R0`

Expected. Pilot ZIPs do not contain an accepted canonical producer manifest and source release gates. Technical `15/15` candidates and human approval are separate from canonical readiness.

## A page appears empty

First run `status` to confirm a batch has been imported. Check that no other process occupies the configured port. The dashboard reads private SQLite through local GET API; it does not import ZIPs itself.

## No ZIP bundled with the repository

Expected. WordBench exports can include raw logs and machine paths and are operator-owned; the source repo and wiki document the reader without redistributing them. Regenerate or locate the source archive in your WordBench output folder.
