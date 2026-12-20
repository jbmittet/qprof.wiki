# Limitations

Details live on the linked pages; this is the index of known limits.

- **Top-N fetch.** Only the top `--max-rows` aggregates by total time are
  fetched; filtering and sorting happen over that set. See
  [Metrics](Metrics#notes).
- **Rates need two snapshots** and cover only the last interval. See
  [Metrics](Metrics#recent-activity-callss-and-times).
- **MySQL per-user metrics** are unavailable in digest statistics, and
  **PostgreSQL does not track rows examined**. See [Metrics](Metrics#notes).
- **Heuristic table extraction.** See [Metrics](Metrics#notes).
- **Diagnosis is heuristic**; `x`/EXPLAIN is the confirmation step. See
  [Diagnosis and EXPLAIN](Diagnosis-and-EXPLAIN).
- **EXPLAIN is an approximation**: placeholders substituted, plain EXPLAIN only
  (no actual timings), planner-estimate cost shares, MySQL plan-format
  variability, heuristic step coloring, EXPLAIN privileges. See
  [Diagnosis and EXPLAIN](Diagnosis-and-EXPLAIN#caveats).
- **Connection handling is CLI-only** (no in-TUI dialog, `.pgpass`/`.my.cnf`,
  or built-in SSH tunnel), PEM client certificates are not supported for
  PostgreSQL, and credentials passed on the command line are visible in shell
  history and the process list. See
  [Connection URLs and TLS](Connection-URLs-and-TLS#not-supported) and
  [Credentials](Credentials-and-Password-Managers#credential-exposure).
- **Store.** `rusqlite` with bundled SQLite, WAL mode; path resolution in
  [Configuration](Configuration#path-rules).
