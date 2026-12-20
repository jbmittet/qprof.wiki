# Configuration

## Where settings come from

Settings follow the XDG Base Directory specification by default, with a
project-local override:

1. `--config PATH` or `QPROF_CONFIG` (explicit)
2. `./qprof.toml` if present in the current directory
3. `$XDG_CONFIG_HOME/qprof/config.toml` (fallback: `~/.config/qprof/config.toml`,
   or `%APPDATA%\qprof\config.toml` on Windows)
4. Built-in defaults (no file is required)

An explicitly requested file, or an existing `./qprof.toml` / XDG config file,
must be valid — errors abort startup with the file path and TOML location.
Unknown keys are rejected, so typos and accidental credential sections fail
loudly. Connection URLs/passwords are intentionally not config keys; keep using
`--url`/`DATABASE_URL`.

The repository ships `qprof.toml.sample`, a commented template containing the
built-in defaults. To create a personal or project-local config:

```sh
# Personal XDG config:
qprof settings flush
# Or a project-local override (git-ignored):
cp qprof.toml.sample qprof.toml
```

## File reference

```toml
[refresh]
enabled = true
seconds = 10          # must be > 0 even when enabled = false

[queries]
sort_by = "total_time" # total_time, mean_time, max_time, calls, rows_examined,
                       # rows_returned, no_index_used, blocks_touched,
                       # cache_hit, user, schema, tables, query, last_seen,
                       # calls_per_sec, time_per_sec
descending = true
# Column names in the table header and sort popup: "full" (default) or
# "compact" (abbreviated, so more columns fit).
column_labels = "full"
# Columns pinned left of the sliding window (Query is always pinned).
sticky_columns = ["calls", "total_time"]
# Columns omitted from the table; a red warning shows while any are hidden.
hidden_columns = []
# Optional display weights (higher = further left, 0/missing = default):
# [queries.column_weights]
# total_time = 10
# calls = 1
# schema = -5

[fetch]
max_rows = 5000

[store]
# Omit to use the XDG data default ($XDG_DATA_HOME/qprof/qprof.sqlite3,
# fallback ~/.local/share/qprof/qprof.sqlite3). A relative path resolves
# against this config file's directory.
# path = "qprof.sqlite3"

[explain]
# Where the step-colored query appears: "after" the execution plan (default),
# or "first" above the cost breakdown.
query_position = "after"

[history]
enabled = true
interval_secs = 30                # throttle TUI history writes
plan_check_secs = 300             # background EXPLAIN cadence for active watched queries
retention_days = 30               # prune older segments on startup (0 keeps forever)

[startup]
tab = "queries"       # queries, sessions, views, history
```

The sort columns are described in [Queries table and columns](Queries-Table-and-Columns);
`query_position` in [Diagnosis and EXPLAIN](Diagnosis-and-EXPLAIN#query-step-coloring-best-effort);
the `[history]` keys in [History and plan tracking](History-and-Plan-Tracking).

## Precedence

**CLI flags > settings file > built-in defaults.**

| Setting | Config key | CLI override |
| --- | --- | --- |
| Auto-refresh enabled | `refresh.enabled` | `--refresh-secs N` enables when N > 0; `--refresh-secs 0` disables; `A` toggles in the TUI |
| Auto-refresh interval | `refresh.seconds` | `--refresh-secs N` or the `I` popup |
| Default query order | `queries.sort_by`, `queries.descending` | none (use `s` in the TUI) |
| Column name style | `queries.column_labels` | none (use `L`, then `W`) |
| Sticky table columns | `queries.sticky_columns` | none (use `Space` + `W` in the sort popup) |
| Hidden table columns | `queries.hidden_columns` | none (use `h` + `W` in the sort popup) |
| Column display weights | `queries.column_weights` | none (use `+` / `-` / `0`-`9` and `W` in the sort popup) |
| Fetch limit | `fetch.max_rows` | `--max-rows N` |
| Saved-views SQLite path | `store.path` | `--store PATH` |
| Step-colored query position | `explain.query_position` | none (TOML setting) |
| Startup tab | `startup.tab` | none |

## Path rules

- By default, SQLite data lives at `$XDG_DATA_HOME/qprof/qprof.sqlite3`
  (fallback `~/.local/share/qprof/qprof.sqlite3`, or
  `%LOCALAPPDATA%\qprof\qprof.sqlite3` on Windows). Parent directories are
  created automatically. The file holds saved views and query history, in WAL
  mode.
- A relative `[store].path` is resolved **against the settings file's
  directory**, so a project-local config moved with its project keeps working.
  `--store` on the command line remains relative to the current working
  directory.
- When no explicit `--config`/`QPROF_CONFIG` is given, `./qprof.toml` takes
  precedence over `~/.config/qprof/config.toml` if present.

## Saving and resetting settings

From the TUI:

- **`W`** writes the current settings to the active TOML file: current sort
  column/direction, auto-refresh on/off, current tab as the startup tab, sticky
  and hidden columns, column weights and label style, plus the effective store
  path, max rows, refresh interval (also editable with `I`) and
  `explain.query_position`. CLI overrides are therefore persisted. It also
  works in read-only popups (help, sort picker, query/EXPLAIN detail, errors);
  in the sort picker the highlighted column and the direction previewed with
  `d` are applied before saving, so `A` then `W` saves both changes together.
  Saving the active column without a previewed direction keeps its current
  direction rather than flipping it. `I` changes the delay for the session and
  `W` then saves it.
- **`Ctrl+W`** asks for confirmation and then overwrites the file with the
  commented built-in defaults. The running session keeps its current values;
  restart the tool for the reset to take effect.
- Saving settings is separate from saving filter views (`Ctrl+S`, see
  [Saved views](Saved-Views)).

Headless equivalents:

```sh
qprof settings save
qprof settings flush
```

- `settings save` writes the effective startup configuration (config + CLI
  overrides). It does not need a database connection and creates the file and
  parent directories if needed, including with `--config new.toml`.
- `settings flush` rewrites the active/default file with the commented defaults.
  It deliberately skips reading/validating the old file, so it can repair an
  invalid config.
- The active path is `--config`/`QPROF_CONFIG`, otherwise `./qprof.toml` if it
  exists, otherwise `~/.config/qprof/config.toml`.
- `[store].path` is omitted when it equals the default XDG store path; otherwise
  it is written relative to the config directory when inside it, or absolute, so
  a later load keeps pointing at the same SQLite file.
