# Evidence matrix, maturity and readiness

The project defines **four zones and fourteen signals**. rc1 displays them for each selected language but remains conservative because the source is a **practical pilot**, not a canonical validated WordBench release.

| Zone | Signals | Meaning |
|---|---|---|
| **A — Structure/identity** | `IDNT`, `CONF`, `SCHE`, `MANI` | Identity, configuration, schema and canonical manifest |
| **B — Evidence** | `SUMM`, `RAWE`, `HASH`, `FRESH` | Structured summary, raw evidence, canonical integrity, freshness |
| **C — Technical capabilities** | `COMP`, `SCEN`, `ARTF` | Compiler outcome, scenarios and source artifacts |
| **D — Qualification** | `GOLD`, `REGR`, `GATE` | Golds/human acceptance, regression and source release gates |

## Implemented pilot matrix behavior

`IDNT`, `SUMM`, `RAWE` and `SCEN` can be marked `OBSERVED` based on the pilot's verified structure. **`SCHE`, `MANI` and `HASH` remain `INCOMPATIBLE` for canonical WordBench evidence**, because a pilot ZIP's locally calculated digest is **not** the producer's canonical manifest verification. Remaining unavailable signals remain `MISSING` with reason codes.

The matrix uses `score=null`, `confidence=null`, `maturity=null`, `readiness=R0`, `health=UNKNOWN`, and `practical_generation_status=unverified` for pilot-only input. The presence of `candidate_for_review` does **not** automatically set canonical `COMP` or `R4`.

## Intended future readiness ladder

`R0` no qualifying evidence; `R1` artifacts located; `R2` identity/schema; `R3` canonical manifest/integrity; `R4` GF execution; `R5` linguistic validation families; `R6` accepted regression/golds; `R7` producer-approved release readiness. These descriptions come from the original accepted architecture, **not all implemented evaluation stages**. Do not equate the technical pilot with a passed R7 gate.

## Distinct statistics

- **Technical candidate coverage** = number of `candidate_for_review` scenario outcomes. It can be `15/15` while human review is 0.
- **Canonical readiness/maturity** = source-evidenced release gates. Currently `R0`/`null` for these pilot imports.
- **Practical suitability** = separately qualified linguistic coverage. Currently `unverified`.

See [[Understanding Results|Understanding-Results]], [[Canonical WordBench Adapter|Canonical-WordBench-Adapter]].
