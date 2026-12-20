# CLI reference

## Options

| Option | Meaning |
| --- | --- |
| `-u, --url <URL>` | Connection URL; also read from `DATABASE_URL` (see [Connection URLs and TLS](Connection-URLs-and-TLS)) |
| `--engine <mysql\|postgres\|demo>` | Force the engine instead of URL detection |
| `--config <PATH>` | TOML settings file (see [Configuration](Configuration#where-settings-come-from); env `QPROF_CONFIG`) |
| `--store <PATH>` | SQLite file for saved views, query history and plans (see [Configuration](Configuration#path-rules)) |
| `--refresh-secs <SECS>` | Auto-refresh interval; `0` disables (default: config or 10) |
| `--max-rows <N>` | Aggregates fetched per refresh (default: config or 5000) |
| `--demo` | Synthetic dataset; no server needed (see [Demo mode](Demo-Mode)) |
| `-h, --help` / `-V, --version` | Help / version |

## Headless subcommands

```sh
qprof views list [--json]
qprof views export --out FILE [--name NAME]
qprof views import FILE [--overwrite]
qprof history clear [--target TARGET]
qprof settings save
qprof settings flush
```

- `views`: see [Saved views](Saved-Views).
- `history clear`: see [History and plan tracking](History-and-Plan-Tracking#clearing-history).
- `settings save` / `settings flush`: see [Configuration](Configuration#saving-and-resetting-settings).

`--config`, `--store`, `--refresh-secs` and `--max-rows` are global options, so
they may appear before or after the subcommand
(`qprof views list --config team.toml`).
`views list/export/import` also honor the config store path.
