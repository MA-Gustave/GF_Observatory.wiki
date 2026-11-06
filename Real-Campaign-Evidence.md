# Real campaign evidence: November 5, 2026

**Source:** operator-provided completed archive `defluens-batch-full-20261105T233034Z-3874400.zip`. It is **not** included in the repository or this wiki.

| Item | Observed result |
|---|---|
| Source schema | `defluens.pilot-batch/1.0` |
| Source status | `completed_unverified` |
| Full source campaign | 20 languages; 300 probes |
| Source total | 223 `candidate_for_review`, 77 `probe_failed`, 0 timeouts |
| rc1 selected scope | 14 languages × 15 required intents |
| Selected technical candidates | **210 of 210** |
| Selected technical failures | **0** |
| Heuristic surface warnings | **4** |
| Confirmed human reviews | **0** |
| Canonical WordBench manifest present in pilot ZIP | **No** |
| Canonical readiness | `R0`, no canonical release evidence |

## Four recorded surface warnings

| Language | Intent | Warning |
|---|---|---|
| `Fre` | `factual-negation` | `GF_UNRESOLVED_GLUE_MARKER` |
| `Fre` | `prohibition` | `GF_UNRESOLVED_GLUE_MARKER` |
| `Est` | `possibility` | `GF_UNRESOLVED_GLUE_MARKER` |
| `Est` | `obligation` | `GF_UNRESOLVED_GLUE_MARKER` |

The warning detects a suspicious GF `&+` marker. It is a **heuristic diagnostic**, not an exhaustive grammar validator. The **206 unflagged candidates remain unreviewed** just like the four flagged candidates. The six source languages outside the selected core-14 remain visible only in producer aggregate totals.

This is a technically valuable, reproducibly inspected pilot **but not a linguistic certification**. The wiki records evidence and its limits rather than inferring R5–R7.

For archive SHA-256 and rehashed member-tree digests, consult `docs/practical/REAL_BATCH_ACCEPTANCE_2026_11_05.md` inside the released repository. Re-verify the operator-owned archive locally with `verify-pilot` instead of relying on a copied hash alone.
