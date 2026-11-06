# Desktop application (`.pyw`)

The optional Tkinter entry point is `GF_Observatory.pyw`, launched by `Lancer_GF_Observatory.bat`. It is a thin client of the same `Observatory` application service as the CLI.

## Controls

| Control | What it does |
|---|---|
| **Importer un ZIP pilote WordBench…** | Choose a completed `full` pilot ZIP and run read-only integrity/schema checks, then persist eligible normalized evidence. |
| **Ouvrir le tableau de bord** | Start the local read-only HTTP server if necessary, then open `http://127.0.0.1:8765/`. |
| **Actualiser** | Refresh the display from locally persisted observations without re-running GF or reimporting source archives. |

The main panel shows the last imported batch ID, source ZIP SHA-256, 14-language scope, scenario and technical-candidate counts, and language-level candidate status. It explicitly states **0 verified human reviews** and canonical `R0` for pilot-only input.

## Expected failure handling

If a ZIP is incomplete, inconsistent, unsupported, dangerous, or contains invalid review claims, import fails rather than reinterpreting it optimistically. The GUI displays a rejection and does not award readiness. Imports run on a worker thread so the window remains responsive. Do not force-close the application during a long import; if you must close it, inspect the existing database and re-import afterwards.

## What the GUI does not do

It does not offer a compiler button, select GF tenses, change the WordBench validation profile, edit RGL, approve linguistic golds, publish GitHub Pages or activate a RuntimeSet. Those responsibilities remain with their source owners. The web UI is a separate **read-only viewer**.

Related: [[Getting Started|Getting-Started]], [[Pilot ZIP Contract|Pilot-ZIP-Contract]], [[Security|Security]].
