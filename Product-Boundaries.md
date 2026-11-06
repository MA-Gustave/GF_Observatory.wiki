# Product boundaries and responsibilities

**GF Observatory is an evidence consumer**, not a competing language-development workflow.

| Component | Owns | Observatory must not take over |
|---|---|---|
| **GF / Resource Grammar Library** | Syntax/grammar source and compilation behavior | Compile or patch GF grammar sources |
| **GF WordBench** | Automated per-language tests, practical pilot results, canonical manifests, review inputs | Run campaigns or rewrite source status |
| **Ars Magna Defluens** | Coordination and selected language-work strategy | Orchestrate promotion or invent release gates |
| **SemantiK Architect** | Runtime language/semantic contracts and RuntimeSet | Activate or release RuntimeSets |
| **GF Observatory** | Local observation snapshots, diagnostics and derived reports | Claim ownership of producer evidence |

## Independent facts that must never be collapsed

1. ZIP integrity: the bytes available locally were read and independently hashed.
2. GF technical outcome: WordBench recorded a candidate or probe failure.
3. Human linguistic acceptance: an authorized reviewer approved text for the exact version.
4. Canonical WordBench qualification/release: a producer-owned, versioned evidence contract confirms the gates.
5. External publication/RuntimeSet activation: separate owner-issued evidence exists.

The rc1 pilot reader establishes (1) and conveys (2). It **does not** establish (3)–(5). A `200` HTTP response or green UI indicator also cannot establish them.

## Practical versus canonical evidence

A `defluens.pilot-batch/1.0` export is *different* from a canonical `gf-wordbench.artifact-manifest/1.0` plus `gf-wordbench.run-summary/1.0` pair. Both are genuine producer-side objects but they are **not interchangeable schemas or maturity proofs**.

See [[Evidence and Provenance|Evidence-and-Provenance]], [[Matrix and Readiness|Matrix-and-Readiness]], [[Current Status|Current-Status]].
