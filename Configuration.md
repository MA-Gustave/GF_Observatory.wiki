# Configuration

GF Observatory loads optional `observatory.toml` from the current working directory or from `--config PATH`. Environment variable `GF_OBSERVATORY_CONFIG` can also select the config file.

## Example

```toml
[api]
bind = "127.0.0.1"
port = 8765

[state]
database = ".gf-observatory/observatory.sqlite3"

[security]
source_writes = false
```

`observatory.example.toml` in the repository is the starting template. A relative database path is interpreted relative to the **configuration file directory**. If the config file does not exist, safe built-in defaults apply.

## Constraints

- **`api.bind` must be `127.0.0.1`**; public/all-interface binds are rejected.
- `api.port` must be an integer between `1` and `65535`.
- **`security.source_writes` must be `false`**; enabling it is refused.
- The database belongs in private local state, **not** an exported WordBench run directory.

Use `doctor` to display actual settings:

```powershell
py -3 -m gf_observatory --config '.\observatory.toml' doctor
```

Avoid storing passwords, API keys or GitHub tokens in Observatory's config. The code does not require remote account credentials. Real source ZIPs are selected explicitly by the operator, not harvested from a hidden background watcher.

See [[Security|Security]], [[Windows Installation|Windows-Installation]].
