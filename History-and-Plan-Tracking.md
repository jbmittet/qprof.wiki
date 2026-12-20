# History and plan tracking

While the TUI is running, refreshes automatically record coalesced per-digest
metric history into the unified local SQLite database (location: see
[Configuration](Configuration#path-rules)). The `[history]` keys (`enabled`,
`interval_secs`, `plan_check_secs`, `retention_days`) are in the
[file reference](Configuration#file-reference).

- **Change-based coalescing**: consecutive refreshes with steady performance
  are folded into a single segment by summing exact counter deltas (exact
  weighted means, with an anchor check to detect gradual drift). Meaningful
  shifts in latency, rows/blocks per call, no-index share, cache hit %, disk
  temp/sort spills, plan changes, counter resets, or gaps over 30 minutes start
  a new segment.
- **Watch & plan tracking (`w`)**: press `w` on Queries (or inside a query
  detail) to mark a digest with `★`. Watched queries run background
  `EXPLAIN FORMAT=JSON` checks whenever their metric regime shifts or after
  `[history].plan_check_secs` while active; manual `x` EXPLAINs also record
  plan versions. Only structural plan changes (tables, join order, access type,
  chosen index, key parts, filesort/temp/join-buffer flags) create a new plan
  version — volatile cost and row estimates are ignored.
- **Privacy**: on MySQL 8.0+, `QUERY_SAMPLE_TEXT` is used strictly in memory
  for more accurate `EXPLAIN` plans; only normalized `DIGEST_TEXT`, numeric
  segments, and literal-free structural plans are written to SQLite.
- **History tab (`4`) and Timeline (`t` / `Enter`)**: lists tracked queries
  with segment/plan counts, trend deltas, and inline sparklines. Opening a
  query's timeline displays a Braille step chart with plan-change (`P1`, `P2`, …)
  and counter-reset (`R`) markers, engine-filtered metric switching
  (`←`/`→`/`m`), time-window selection (`[`/`]`), and inspectable plan diffs
  (`Tab` switches between Plan changes and Segments; `Enter` opens the stored
  plan and diff from the previous version).
- **Demo mode** seeds an in-memory multi-day history; see [Demo mode](Demo-Mode).

## Clearing history

Run `qprof history clear` to wipe all recorded targets, tracked queries,
segments, and plan versions and compact (`VACUUM`) the SQLite database while
preserving your saved views. Pass `--target <KEY>` (for example
`qprof history clear --target postgres://db.internal:5432/app`) to clear history
for a single database target only.

For diagrams of the coalescing pipeline, structural plan hashing, and SQLite
schema, see [ARCHITECTURE.md](https://github.com/jbmittet/qprof/blob/HEAD/ARCHITECTURE.md).
