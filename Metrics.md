# Metrics

The same column names are used for both engines. A dash means the engine does
not expose that metric; engine-specific source names are noted in the UI sort
popup and below.

| UI name | MySQL (`events_statements_summary_by_digest`) | PostgreSQL (`pg_stat_statements`) |
| --- | --- | --- |
| Calls | `COUNT_STAR` | `calls` |
| Total time | `SUM_TIMER_WAIT / 1e9` (ps → ms) | `total_exec_time` (PG < 13: `total_time`) |
| Mean time | total / calls | total / calls |
| Max time | — | `max_exec_time` (PG < 13: `max_time`) |
| Rows examined | `SUM_ROWS_EXAMINED` | — (not tracked) |
| Rows returned | `SUM_ROWS_SENT` | `rows` |
| No index used | `SUM_NO_INDEX_USED + SUM_NO_GOOD_INDEX_USED` | — |
| Disk temp tables | `SUM_CREATED_TMP_DISK_TABLES` | — |
| Blocks touched | — | `shared_blks_hit + shared_blks_read` |
| Cache hit % | — | `shared_blks_hit / (hit + read)` |
| User | — (see below) | `rolname` |
| Schema / database | `SCHEMA_NAME` | database name (`datname`) |
| Table | parsed from query text | parsed from query text |
| First seen | `FIRST_SEEN` | — |
| Last seen | `LAST_SEEN` | — |

Which columns are shown or selectable per engine, and how to arrange them, is
covered in [Queries table and columns](Queries-Table-and-Columns).

## Notes

- **Engine-specific detail rows.** The query detail popup only renders what the
  connected engine exposes. MySQL hides PostgreSQL-only rows (User, Max time,
  Blocks touched, Cache hit); PostgreSQL hides MySQL-only rows (Rows examined,
  No index used, Disk temp, First seen, Last seen). Common rows (Calls, Total,
  Mean time, Rows returned, Schema / database, Table) remain. Demo mode keeps
  both families visible.
- **MySQL user attribution**: digest statistics aggregate by schema and digest,
  not by account. The User column is therefore `—` for MySQL; use the
  **Sessions** tab (`performance_schema.threads`) to see users. Filtering the
  Queries tab by user on MySQL returns no rows.
- **PostgreSQL rows examined**: `pg_stat_statements` does not track tuples read.
  Use *Blocks touched* or *Rows returned* as a proxy. Sorting by *Rows examined*
  on PostgreSQL has no effect on the ordering (all values are empty; ties fall
  back to total time), and a minimum *Rows examined* filter cannot exclude
  anything because the metric is unavailable.
- **Table** is a best-effort extraction of table references from the normalized
  SQL text. Schema-qualified and quoted names work; CTE names, subquery aliases
  and table-valued functions are handled heuristically. Very dynamic SQL may not
  resolve every table for filtering or metadata.
- **Only the top `--max-rows` aggregates by total time are fetched.** Filtering
  and sorting happen over that set; whenever the server has more digests than
  the limit, the Queries header displays `⚠ capped at N (--max-rows)`. If you
  need statements with a small total time but many calls, raise `--max-rows`.
  The Sessions tab is separately capped at 500 rows; saved views are not capped.

## What “Calls” and “Total time” cover

There is **no fixed time window**. Both are cumulative counters:

- **MySQL**: accumulation starts when the digest row is created — i.e. after the
  server starts or the performance_schema digest table is reset. The detail
  popup shows `FIRST_SEEN` and `LAST_SEEN` for the row.
- **PostgreSQL**: accumulation starts when `pg_stat_statements` statistics were
  last reset, when the extension was loaded, or when the server restarted.
  PostgreSQL 14+ exposes `stats_since`, but this tool does not display it.
- **Mean time** is derived as `Total / Calls` over the same cumulative period.
- `--refresh-secs` (and the TUI `I` delay) only re-reads the counters; it never
  resets them. Recent activity is shown separately as rates (below).
- `Total` is the sum of execution durations across calls. With concurrent
  executions it can exceed wall-clock elapsed time; summing it across digests is
  not a measure of wall-clock time.

To measure a specific interval, reset the statistics (careful: this affects
everyone using them):

```sql
-- MySQL
TRUNCATE TABLE performance_schema.events_statements_summary_by_digest;
-- or: CALL sys.ps_truncate_all_tables(FALSE);

-- PostgreSQL
SELECT pg_stat_statements_reset();
```

Then observe. Usually you do not need to: the rate columns below show recent
activity without touching the server's statistics.

## Recent activity: “Calls/s” and “Time/s”

Each refresh is compared with the previous one, statement by statement, so you
can see what is busy **now** rather than over the whole cumulative period:

- **Calls/s**: calls since the previous refresh, divided by the elapsed time.
- **Time/s**: execution time since the previous refresh, divided by the elapsed
  time. `2.31 s` means the statement kept about 2.3 connections busy on
  average; `4.00 ms` means it used 0.4% of one connection. Sort by it to find
  what is loading the server right now.

The divisor is the **real time between the two snapshots**, not the configured
interval, so rates stay comparable after a manual refresh (`r`), a pause (popup
open, auto-refresh off) or a change of interval with `I`. The header shows the
window (`rates over last 10.2 s`) and the query detail shows the statement's
rates. Statements are matched across refreshes by digest/query id, schema,
database and user.

A rate shows `—` when it cannot be computed: on the first snapshot (the header
says `rates after next refresh`), for a statement that just entered the top
`--max-rows`, and when a counter went down because statistics were reset on the
server. Rates cover only the last interval; there is no longer history of rates
(see [History and plan tracking](History-and-Plan-Tracking) for recorded
history).
