# How it works

1. **Startup.** The CLI parses the connection URL, opens the SQLite store for
   saved views, and connects to the server. The engine is detected from the URL
   scheme (`mysql://`, `mariadb://`, `postgres://`, `postgresql://`) or forced
   with `--engine`. TLS is configured from URL parameters (see
   [Connection URLs and TLS](Connection-URLs-and-TLS)). The connection is
   opened before the full-screen TUI starts, so connection errors abort
   immediately. The first batch of query aggregates then loads in the
   background (the status line shows “Loading…”); query/permission errors
   appear in the TUI status line.
2. **Fetch.** The tool issues one aggregate `SELECT` per refresh:
   - MySQL: `performance_schema.events_statements_summary_by_digest`, ordered by
     `SUM_TIMER_WAIT`, limited to `--max-rows` (default 5000).
   - PostgreSQL: `pg_stat_statements`, ordered by `total_exec_time` (or
     `total_time` before PostgreSQL 13), limited to `--max-rows`.

   Each row is mapped to a common `QueryRow` (engine-neutral fields). Missing
   engine-specific metrics stay empty and are rendered as `—`. See
   [Metrics](Metrics) for the column mapping.
3. **Local processing.** Table names are extracted heuristically from the
   normalized SQL text (`FROM`, `JOIN`, `UPDATE`, `INTO`, `ALTER/CREATE TABLE`;
   CTE names, aliases and table-valued functions are handled). Your filters and
   sort column are then applied **in memory** over the fetched rows, so the
   ordering is exact across everything fetched. Query filters and sorting are
   never pushed to the server.
4. **Render.** The TUI (ratatui + crossterm) draws the query table, a live
   sessions table and the saved-views table. All database work (refreshes,
   sessions, table metadata, EXPLAIN) runs on a background worker thread that
   owns the connection, so the screen stays responsive while the server is
   slow; requests run one at a time, in order, and results are drawn as they
   arrive. A refresh requested while one is still running is skipped.
   Auto-refresh re-runs step 2 every `--refresh-secs` seconds (or the delay set
   with `I` in the TUI) on the Queries or Sessions tab (paused while a popup is
   open). If the connection has died, it is reopened once and the request
   retried.
5. **Details and diagnosis.** `Enter` opens the query detail: full statement,
   engine metrics, a heuristic diagnosis, table metadata, and on `x` an EXPLAIN
   plan. See [Query details and table metadata](Query-Details-and-Table-Metadata)
   and [Diagnosis and EXPLAIN](Diagnosis-and-EXPLAIN).
6. **Sessions.** The Sessions tab is loaded lazily the first time you open it,
   then refreshed on demand or by auto-refresh. MySQL uses
   `performance_schema.threads`; PostgreSQL uses `pg_stat_activity`.
7. **Saved views and history.** Views (filters + sort) and recorded query
   history live in a local SQLite file (WAL mode); path rules are in
   [Configuration](Configuration#path-rules). See [Saved views](Saved-Views) and
   [History and plan tracking](History-and-Plan-Tracking).

## Read-only guarantee

The tool only issues read-only statements (`SELECT`/catalog queries and plain
`EXPLAIN`) against the monitored server: it never resets counters, writes data,
changes configuration, or uses `EXPLAIN ANALYZE`/`ANALYZE`.

## Time window

`Calls` and `Total` are cumulative counters, not values for the refresh
interval. `Calls/s` and `Time/s` show recent activity instead. See
[Metrics](Metrics#what-calls-and-total-time-cover).
