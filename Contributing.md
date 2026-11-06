# Contributing

Contributions must preserve the project's **read-only evidence consumer** role and narrow practical qualification policy.

## Before a change

1. Read [[Product Boundaries|Product-Boundaries]] and [[Security|Security]].
2. Identify whether a proposed field is producer-issued source truth, Observatory's local derived state, or a public projection.
3. Check that the change does not promote technical candidates to human-reviewed or released status.
4. Version schema/reader changes; no silent migration of source semantics.
5. Add negative and positive tests, especially for ZIP validation and source identity.

## Local verification

```powershell
$env:PYTHONPATH = (Join-Path (Get-Location) 'src')
py -3 -m unittest discover -s tests -v
py -3 -m gf_observatory doctor
```

Document changed commands, route surfaces and accepted/rejected evidence in the main repo's `README.md`, `docs/IMPLEMENTATION_STATUS_CURRENT.md` and wiki. Avoid committing `.gf-observatory`, `.sqlite3`, local ZIP archives, private WordBench logs, or generated static output containing unchecked data.

## Review checklist

- No WordBench process launch or producer database mutation.
- No unqualified new language or tense coverage.
- Hash and schema checks remain mandatory.
- No public exposure of local candidate text, machine paths or credentials.
- Real source report/manifest compatibility verified before readiness change.
- Windows-native evidence supplied for a release claim.

For repo-specific contribution process see `CONTRIBUTING.md` and `AGENTS.md` in the source repository.
