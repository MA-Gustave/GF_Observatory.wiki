# Future canonical WordBench evidence adapter

**Not implemented/qualified in 1.0.0rc1.** This page describes an explicit future gate, not a hidden capability.

The current working reader handles `defluens.pilot-batch/1.0` full-pilot ZIPs. Canonical WordBench runs instead use producer-owned `gf-wordbench.artifact-manifest/1.0` and `gf-wordbench.run-summary/1.0` contracts. Their schema ID, field names, artifact roles, completion semantics and hash coverage differ.

## Required before qualifying the new reader

1. Obtain at least one **real completed** canonical manifest + summary pair with all required declared artifacts (not just schema definitions or screenshots).
2. Obtain a failure/incomplete example to test fail-closed behavior.
3. Validate exact producer version, run/project identity, completion/revision semantics and artifact role mapping.
4. Independently rehash every declared byte stream according to the **producer's** published rules.
5. Map WordBench language IDs to GF codes using explicit versioned identities, never filename heuristics.
6. Keep proof dimensions separate: source integrity, GF execution, scenario validation, reviewed golds, accepted regression and release gates.
7. Add real fixtures, Windows path/security tests, versioned migrations and acceptance approval.

Only then may canonical signals be marked as `OBSERVED` and readiness progress from `R0` when their **specific gate evidence** exists. Never upgrade a successful pilot because the filename contains `manifest` or `passed`.

Relevant repo documents: `docs/contracts/WORDBENCH_ARTIFACT_CONTRACT.md`, `docs/contracts/SCHEMA_ALIGNMENT_PROTOCOL.md`, `docs/IMPLEMENTATION_STATUS_CURRENT.md` and `docs/analysis/MATURITY_AND_READINESS.md`.
