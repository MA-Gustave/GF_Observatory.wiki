# Frequently asked questions

**Does Observatory compile GF?**  
No. It imports **already completed** WordBench pilot archives. Use WordBench for `check`, `smoke`, `full` and GF execution.

**Why only fourteen languages when the ZIP contains twenty?**  
The rc1 policy intentionally selects the fourteen previously documented languages. All twenty count toward the full producer totals but only fourteen enter the core observation matrix.

**Does `15/15` mean a language is good?**  
It means fifteen required probes produced **technical candidates**. Human correctness/fluency review is separate.

**Why does a batch with 210 candidates have `R0`?**  
A pilot ZIP is not a canonical released WordBench manifest; no canonical qualification gates or reviewed golds were supplied.

**What about the four French/Estonian warnings?**  
They indicate suspected `&+` glue markers, a heuristic. They are neither exhaustive error detection nor proof that every unflagged sentence is correct.

**Where are my imports stored?**  
By default in the private `.gf-observatory/observatory.sqlite3` SQLite database, not in the WordBench source ZIP.

**Can I safely import the same ZIP again?**  
Yes. Same ZIP bytes and same selected scope return a replay; they are not counted as a new technical run.

**Is the API accessible from the internet?**  
Not by default. It is bound to 127.0.0.1 and rejects mismatched Host headers. Do not expose it through port forwarding.

**How do I publish a status site?**  
Run `export-static` with explicit acknowledgment, review its four redacted files, then manually publish a separate GitHub Pages repository. The site is distinct from this GitHub Wiki.

**Does the repository include the raw campaign ZIP?**  
No. It may include private logs and local Windows paths. Keep it operator-owned.

**Can I choose other RGL languages or extra verb tenses?**  
Not in rc1. The narrow useful-profile scope is deliberate. Any expansion requires versioned source fixtures and tests.

**Is 1.0.0rc1 the final production release?**  
No. It is a functional candidate requiring Windows-native acceptance and canonical source/human-review qualification.
