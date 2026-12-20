# Code layout

Cargo workspace; the crate boundaries keep the layering one-way
(`qprof_core` ← `qprof_db` ← `qprof`). See
[ARCHITECTURE.md](https://github.com/jbmittet/qprof/blob/HEAD/ARCHITECTURE.md)
for architecture diagrams and the history storage schema.

```
crates/core/      qprof_core: no terminal or database-driver dependencies
  model/          engine-neutral rows, Interval, columns/sorting, filters/views, PlanReport, PlanSignature/diffs
  rates.rs        per-refresh interval deltas (Calls/s, Time/s)
  history/        counter deltas and coalesced metric segments
  sha256.rs       pure-Rust SHA-256 helper
  fmt.rs          number/duration/byte/cost formatting
  sql/            SQL lexing helpers, EXPLAIN validation, placeholders,
                  heuristic table extraction (sql/tables.rs)
  diagnose.rs     counter and SQL-pattern heuristics
  attribution/    SQL span scanning, table/clause attribution, highlighted segments
crates/db/        qprof_db: query-performance sources
  lib.rs          QuerySource trait, URL detection/redaction, target_key
  worker.rs       background DB thread (DbHandle) used by the TUI
  plan_common.rs  shared EXPLAIN cost roll-up / JSON helpers
  pg_plan.rs      driver-free PostgreSQL JSON/TEXT EXPLAIN parser (shared by postgres and demo)
  mysql/          performance_schema provider (mod, conn, plan/{mod,json})
  postgres/       pg_stat_statements provider (mod, tls)
  demo/           synthetic dataset, schemas, EXPLAIN generator, and seeded history for --demo and tests
src/              qprof binary (TUI)
  main.rs         startup orchestration (config resolution, connection, app wiring)
  cli.rs          CLI arguments and non-interactive subcommands (views, history, settings)
  terminal.rs     RAII terminal lifecycle, mouse-wheel reporting, and TUI event loop
  app/            application state split by concern (mod, ports, input, columns,
                  views, details, history, settings)
  ui/             ratatui rendering split by concern (mod, tables, popups,
                  history + HistoryChartModel, tests)
  palette.rs      terminal colors for plan-step attribution
  tab.rs          top-level tabs
  clipboard.rs    OSC 52 / native clipboard copy
  config.rs       TOML schema, XDG + local loading, validation, save/reset, CLI precedence
  store/          unified SQLite database (mod: saved views + JSON import/export;
                  history: coalesced metric segments & structural plan versions)
ARCHITECTURE.md   workspace layering, coalescing pipeline & SQLite ER diagrams
qprof.toml.sample committed settings template (all defaults)
qprof.toml        optional project-local settings override (git-ignored)
```

Build requirements: see the README (Rust 1.88+).
