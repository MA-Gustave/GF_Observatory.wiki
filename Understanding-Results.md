# Understanding results and statuses

## Read the labels literally

| Field or label | Meaning | What it does **not** prove |
|---|---|---|
| `completed_unverified` | WordBench marked its pilot campaign finished without external linguistic verification | Approved language release |
| `candidate_for_review` | Technical candidate text was generated and recorded | Correct wording, grammar, gold approval |
| `probe_failed` | Source-side probe failed | The language lacks the semantic capability in principle |
| `timeout` | The individual producer probe timed out | A definitive grammar defect |
| `unverified` | Required suitability/review evidence is absent | Failure or success |
| `GF_UNRESOLVED_GLUE_MARKER` | Suspected `&+` surface marker in candidate text | Conclusive linguistic invalidity |
| `technical_15_of_15_languages` | Number of selected languages with fifteen technical candidates | Number of linguistically qualified languages |
| `canonical_readiness=R0` | No qualifying canonical release evidence was imported | A claim that no GF compilation occurred |
| `canonical_maturity=null` | Maturity score **not evaluated** | A numeric score of zero |

## Typical inspection

```powershell
py -3 -m gf_observatory status
py -3 -m gf_observatory languages
py -3 -m gf_observatory scenarios --language Fre
py -3 -m gf_observatory matrix Fre
py -3 -m gf_observatory report --format markdown
```

`status` is an overview; `languages` gives per-language counts; `scenarios` contains the normalized scenario text and source-reported technical status; `matrix` gives canonical evidence gaps. The last command renders a human-readable report with the non-certification warning.

## Important privacy rule

The **local** CLI/API may display imported candidate texts. Do not copy their raw output to a public website without authorization. The `export-static` command uses a distinct field allowlist and **does not publish candidate strings**.

See [[Static Status Export|Static-Status-Export]] and [[Security|Security]].
