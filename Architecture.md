<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Observatoire indépendant, lecture et analyse des preuves GF; pas compilateur, ni arbitre, ni orchestrateur de release. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Architecture

GF Observatory rc1 uses a **single modular local Python application**. It does not host or mutate producer repositories.

```text
WordBench/Defluens completed full-pilot ZIP
       │  read-only ZIP and schema validation
       ▼
pilot_reader.py ──> verified normalized PilotImport
       │                         │
       └──────────────> service.py (single application boundary)
                                 │
                                 ▼
                       store.py (private SQLite WAL)
                         │        │        │
                         ▼        ▼        ▼
                   analysis.py  report   trends
                         │
               ┌─────────┼──────────┐
               ▼         ▼          ▼
            CLI       Tkinter      GET-only HTTP
                                   local dashboard
               │
               └──── explicit redacted static export
```

## Code layout (rc1)

| Source | Responsibility |
|---|---|
| `policy.py` | Fixed 14 languages / 15 intents; disallowed optional capabilities. |
| `pilot_reader.py` | Validates the real ZIP, all member SHA-256s, counts and candidate sidecars. |
| `service.py` | Single interface for import, status, scenarios, matrix, trend and report. |
| `store.py` | SQLite migration/WAL, immutable rows, attempts, deterministic replay and backup. |
| `analysis.py` | Conservative 4-zone/14-signal matrix and technical-only trends. |
| `cli.py` | Argument parsing, calls to application service and error exit codes. |
| `api.py` | Loopback GET-only HTTP adapter and response envelopes. |
| `desktop.py` | Tkinter import UI and local browser launcher. |
| `static_export.py` | Redacted candidate-only site generation and local atomic replacement. |
| `config.py` | Database path and loopback configuration; denies source writes. |
| `jsonsafe.py` | Bounded JSON and hashing support. |

## Lifecycle

1. Operator explicitly selects a source ZIP.
2. The reader validates it **before** a snapshot is persisted.
3. SQLite stores normalized immutable batch, language and scenario rows.
4. Analysis projects conservative technical outcomes, without changing source states.
5. UI, CLI and GET API read the same persisted state; trend is computed from distinct archive hashes.
6. Optional static export generates **four local files**. External Git deployment is a separate manual decision.

No hidden background scanning, daemonized WordBench execution, cloud backend or distributed transaction is required. Source ownership stays with WordBench.

See [[Data Storage and Backup|Data-Storage-and-Backup]] and [[Security|Security]].
