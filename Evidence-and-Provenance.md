# Evidence identity, immutability and provenance

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** SQLite qualified-history ingestion, comparisons and reports do not compile GF or alter the RGL or review decisions. Canonical release producer adapters and formal R5–R7 qualification remain distinct. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


Observatory stores a **derived private read model**. It never becomes the authority that produced the GF/WordBench evidence.

## Identities

- **Source batch ID:** produced by WordBench (for example `20261105T233034Z-3874400`).
- **Archive SHA-256:** independently calculated over the original complete ZIP bytes.
- **Member-tree SHA-256:** deterministic hash over member name, member content digest and member size, for audit/replay.
- **Observatory `import_id`:** local identity derived from archive SHA-256 plus the explicitly selected set of core languages.
- **Language/scenario IDs:** recognized WordBench language codes and the fixed fifteen practical intents.

Do not confuse any of these with a reviewer signature, a producer release ID, an active RuntimeSet or a canonical source manifest. A source ZIP can be reimported without adding a new observation; different source ZIP bytes remain distinguishable.

## What is persisted

Private SQLite stores batch metadata, 14-language (or selected subset) summaries, normalized scenario candidate texts and statuses, member digest references, surface warnings and import attempt records. It does **not** write back into WordBench or extract the full ZIP into its source directory. A standalone source archive is operator-owned and kept separate.

## Confidence boundaries

| Evidence | Can rc1 establish? |
|---|---|
| ZIP readable and independently hashed | **Yes**, locally |
| Per-run/source pilot counts consistent | **Yes**, within the pilot schema |
| WordBench recorded a GF candidate or failed probe | **Yes**, as a *source-reported technical status* |
| Candidate linguistically correct | **No**, human review not supplied |
| WordBench canonical manifest verified | **No**, canonical export not supplied |
| Language released / RuntimeSet activated | **No** |

Old source evidence remains inspectable in the private database even if the original ZIP is moved. Historical integrity metadata is retained, but a missing original archive cannot be reconstructed from only normalized rows.

Related: [[Data Storage and Backup|Data-Storage-and-Backup]], [[Matrix and Readiness|Matrix-and-Readiness]].
