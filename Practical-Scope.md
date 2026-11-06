# Practical qualification scope: 14 × 15

The **fixed, code-enforced** rc1 policy includes fourteen languages:

| Code | Language | Code | Language |
|---|---|---|---|
| `Eng` | English | `Fre` | French |
| `Spa` | Spanish | `Ger` | German |
| `Dut` | Dutch | `Swe` | Swedish |
| `Dan` | Danish | `Nor` | Norwegian |
| `Nno` | Norwegian Nynorsk | `Fin` | Finnish |
| `Est` | Estonian | `Afr` | Afrikaans |
| `Ita` | Italian | `Por` | Portuguese |

## Fifteen required semantic intents

| Family | Scenario IDs |
|---|---|
| Facts / temporal reference | `factual-present`, `past-event`, `past-state`, `future-reference`, `factual-negation` |
| Relations and attribution | `temporal-order`, `condition-real`, `possibility`, `source-attribution` |
| Data and space | `quantity`, `location` |
| Procedural actions | `instruction`, `prohibition`, `obligation`, `conditional-instruction` |

**Excluded optional intents:** `anteriority`, `process-ongoing`, `passive-or-rephrase`, `counterfactual`, `habitual`.

These are **communication capabilities**, not a mandate to implement every morphological verb tense, aspect, mood, passivization scheme or literary construction. A target language may express temporal reference differently without violating the scope.

## What `14 × 15 = 210` means

A full selected-scope pilot has 210 scenario results. A `candidate_for_review` indicates GF/WordBench generated a candidate for that scenario. It does not mean the sentence is linguistically approved, stylistically good or ready for a RuntimeSet.

The full source archive may include six additional languages. Their **aggregate producer totals** can be recorded for provenance, but rc1 reports and matrices do not silently extend to them. Import selection can narrow the 14, never expand beyond them.

To add a language/capability, change `policy.py` and the versioned reader/profile **only after** producer fixtures, acceptance tests and owner approval. Do not bypass the allowlist with a filename guess.
