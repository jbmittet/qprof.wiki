# qprof wiki

qprof is a terminal UI for finding and comparing slow SQL queries on **MySQL**
(`performance_schema`) and **PostgreSQL** (`pg_stat_statements`). Installation
and a quick start are in the
[README](https://github.com/jbmittet/qprof#readme); this wiki holds the
detailed reference.

Each topic lives on exactly one page; other pages link to it rather than
repeating it.

## Getting connected

| Page | Content |
| --- | --- |
| [Connection URLs and TLS](Connection-URLs-and-TLS) | URL schemes, sockets, IPv6, TLS options per engine |
| [Credentials and password managers](Credentials-and-Password-Managers) | 1Password, Bitwarden, LastPass, Keychain, Secret Service |
| [Server setup and permissions](Server-Setup-and-Permissions) | Grants and server settings for MySQL and PostgreSQL |
| [Troubleshooting](Troubleshooting) | Verification queries and common errors |

## Using qprof

| Page | Content |
| --- | --- |
| [How it works](How-It-Works) | Startup, fetch, local processing, rendering, worker thread |
| [CLI reference](CLI-Reference) | Options and headless subcommands |
| [Configuration](Configuration) | TOML settings, precedence, paths, saving/resetting settings |
| [Keyboard shortcuts](Keyboard-Shortcuts) | Keys, scrolling, mouse, copying text |
| [Queries table and columns](Queries-Table-and-Columns) | Column window, sort popup, pins, weights, hidden columns |
| [Metrics](Metrics) | Column definitions per engine, time window, rates |
| [Query details and table metadata](Query-Details-and-Table-Metadata) | Detail popup and catalog lookups |
| [Diagnosis and EXPLAIN](Diagnosis-and-EXPLAIN) | Heuristic diagnosis, EXPLAIN, cost breakdown, step coloring |
| [History and plan tracking](History-and-Plan-Tracking) | Recorded history, watch, timeline, plan changes |
| [Saved views](Saved-Views) | Views and JSON sharing |
| [Demo mode](Demo-Mode) | What `--demo` contains |
| [Limitations](Limitations) | Known limits and design notes |

## Contributing

| Page | Content |
| --- | --- |
| [Code layout](Code-Layout) | Cargo workspace and source tree |
