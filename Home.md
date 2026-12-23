<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Observatoire indépendant, lecture et analyse des preuves GF; pas compilateur, ni arbitre, ni orchestrateur de release. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# GF Observatory — GitHub Wiki

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The current source confirms the independent, read-only GF evidence-observation boundary.
>
> **Version/scope: ** 1.0.0rc1 (independent evidence reader). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

**Repository documentation for GF Observatory 1.0.0rc1.** The app is a local-first, independent, read-only evidence consumer, not a GF compiler or a language release authority.

> **Release posture:** the code can import genuine completed WordBench/Defluens *practical pilot* ZIP files and inspect the 14-language / 15-intent scope. These pilots contain **technical candidates awaiting human review**. Import of canonical WordBench `artifact-manifest` + `run-summary` releases, Windows native acceptance and formal linguistic certification are **not yet qualified**.

## Start here

- **[[Getting Started|Getting-Started]]** — install, verify and open the first report.
- **[[Windows Installation|Windows-Installation]]** and **[[Desktop Application|Desktop-Application]]** — Windows GUI and launcher.
- **[[CLI Reference|CLI-Reference]]** / **[[Local HTTP API|Local-HTTP-API]]** — exact implemented command and route surfaces.
- **[[Practical Scope|Practical-Scope]]** — 14 languages, 15 required capabilities, five excluded optionals.
- **[[Import and Integrity|Import-and-Integrity]]** — safe inspection and immutable import of real pilot archives.
- **[[Understanding Results|Understanding-Results]]** — candidates, errors, review, canonical readiness, maturity and alerts.
- **[[Architecture|Architecture]]** / **[[Security|Security]]** — boundaries and defensive design.
- **[[Current Status|Current-Status]]** — what passed, what is blocked, what the project does not claim.

## How the products fit

```text
GF / RGL                     → grammar execution
GF WordBench                 → test campaigns and source evidence
Ars Magna Defluens           → approved cross-language coordination
GF Observatory               → local evidence import, verification, reporting
```

Observatory **never** runs GF or WordBench, rewrites their sources, approves linguistic golds, activates a RuntimeSet, or pushes to GitHub automatically.

## Technical evidence: November 5, 2026

The supplied producer archive `defluens-batch-full-20261105T233034Z-3874400.zip` contained **20** attempted languages and **300** probes (223 candidate results, 77 failures, zero timeouts). The policy-selected **core 14** contained **210/210 technical candidates** across 15 intents each, with **four surface-marker warnings**; this is *not* evidence that 210 sentences are linguistically correct. Source ZIP is not redistributed as part of the repository.

Read [[Real Campaign Evidence|Real-Campaign-Evidence]] for provenance and limitations. The wiki is versioned against **1.0.0rc1**; newer source or contracts may differ.
