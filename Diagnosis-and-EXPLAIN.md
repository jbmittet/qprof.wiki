# Diagnosis and EXPLAIN

## Diagnosis

The query detail popup always includes a **Diagnosis** section. It is heuristic;
use `x` to confirm it with the real plan.

Counter-based findings (only from metrics the engine exposes):

- MySQL: share of executions that reported no index use, rows examined vs rows
  returned and per execution, on-disk temporary tables, and wide mean-vs-max
  variation.
- PostgreSQL: low shared-buffer cache hit ratio, blocks touched per execution,
  rows returned per execution, and wide mean-vs-max variation.
- Both: an average execution time above one second.

Static SQL findings, limited to predicate regions (`WHERE`/`ON`/`HAVING`) plus a
few statement-wide checks:

- leading-wildcard `LIKE '%…'` / `ILIKE '%…'`
- functions wrapping a column (`DATE(...)`, `LOWER(...)`, `CAST(...)`,
  `DATE_FORMAT(...)`, `EXTRACT(...)`, …)
- `OR`, `NOT IN`, `<>`/`!=`
- subqueries in predicates
- `SELECT *` and `OFFSET`

All of these are phrased as possibilities. They cannot prove a plan problem and
are never a substitute for EXPLAIN.

## Running EXPLAIN

Press `x` inside an open query detail (the query-list view has no EXPLAIN key).
A separate popup opens once the server answers (the detail stays open and
responsive meanwhile; closing it discards the pending plan) with plan warnings,
a fidelity note, an estimated-cost breakdown when the server provides planner
costs, and the plan itself. `Esc` (or `q`/`Enter`) in that popup returns to the
query detail; press `x` from the detail again to reopen the **cached** plan
without another database round-trip. The cache lives until the query detail is
closed (or another detail is opened), and the plan's scroll position is
preserved. Long plans are capped in the popup; the scrollbar and bottom-border
percentage show the current position.

The tool runs **plain EXPLAIN only**:

- MySQL: `EXPLAIN FORMAT=TREE <statement>` when the server supports it
  (MySQL 8.0.16+; cost annotations on later 8.0 releases). `?` is replaced with
  `1`. If TREE is unavailable or has no cost annotations, it falls back to
  `EXPLAIN FORMAT=JSON` for table-level cost estimates (including MariaDB), and
  finally to traditional `EXPLAIN` with no cost breakdown.
- PostgreSQL: `EXPLAIN (FORMAT JSON) <statement>` after replacing every `$n`
  placeholder with `NULL`. If JSON is unavailable or cannot be parsed, it falls
  back to `EXPLAIN (FORMAT TEXT)` without a cost breakdown. The driver's Parse
  step rejects multi-statement text, so only one statement reaches the server;
  the plan is approximate because parameter values are absent.

Only data statements are accepted. `SELECT` and `WITH` are allowed on both
engines; MySQL additionally accepts `INSERT`/`UPDATE`/`DELETE`/`REPLACE`, and
PostgreSQL accepts `INSERT`/`UPDATE`/`DELETE`/`MERGE`. DDL, utility statements,
multiple statements, and text that already starts with `EXPLAIN` are rejected.
The tool never uses `EXPLAIN ANALYZE`, so the statement is **not executed** and
no actual timing/disk figures are produced—only estimates.

### Estimated cost breakdown

Shown when the server provides planner costs:

- Each contributor is a plan node's **self cost** (its inclusive estimated
  cost minus its children's subtree costs), divided by the root total.
- Percentages are planner cost shares, not elapsed time and not milliseconds.
- MySQL TREE gives per-iterator estimates; the JSON fallback gives table-level
  estimates plus derived unattributed/optimizer overhead.
- PostgreSQL JSON gives per-node estimates.
- Missing cost fields suppress percentages, and shares may not sum exactly to
  100% because of rounding or unavailable estimates.

### Query step coloring (best effort)

When the plan has per-node cost shares, the popup shows the normalized SQL with
table references and top-level clauses colored by **plan step**. This is
**attribution, not per-fragment time**:

- Steps are numbered in plan order (root first) and every positive-cost node
  gets a color. The execution plan prefixes each step line with a colored `▌N`
  marker, the top-contributor list marks each displayed contributor the same
  way, and the execution-plan section includes a `Step colors` legend mapping
  `▌N` to the node label and its estimated share.
- Table/alias references and top-level `JOIN ... ON`, `WHERE`, `GROUP BY`,
  `HAVING`, `ORDER BY`, `LIMIT` and `OFFSET` are considered.
- A table reference uses the access step: the deepest matching scan node. For
  example, when a Bitmap Heap Scan has a Bitmap Index Scan child, the table name
  gets the index step's color. A clause uses its highest-share associated node,
  so `WHERE` gets the heap/filter step's color.
- A fragment can be influenced by several steps. The attribution entries list
  each association separately as a colored `[N kind pct%]` tag; the color on
  the SQL text is the region's primary step. A table entry also shows the sum of
  its associated steps (`~x% total`).
- A plan node can cover several SQL fragments, and scan-filter cost is part of
  the scan node's cost. A colored clause therefore shows the step it is
  associated with, not an exact cost of the predicate text.
- Colors identify steps only; standalone percentage labels are plain text, not
  cost-band colors (the percentage inside a step tag is part of that step's
  colored tag). Step numbers remain visible, so color is never the only cue. The
  12-color palette repeats after 12 steps; the numbers disambiguate them.
- The displayed text is the database's normalized digest (`?`/`$n`
  placeholders), not the literal original statement. CTEs, subqueries, aliases
  and quoted/case variations can leave parts uncolored.
- Plans without per-node costs (traditional EXPLAIN or the PostgreSQL text
  fallback) show the query uncolored with an explicit note.

By default the step-colored query is **below** the execution plan. Set:

```toml
[explain]
query_position = "first"
```

to put it above the cost breakdown and plan. `W`/`settings save` preserves the
setting; it is not available as a CLI flag.

## Caveats

- MySQL TREE availability and cost annotations depend on the server version;
  MariaDB/older MySQL use the JSON table-level fallback, and servers supporting
  neither format show no percentages.
- PostgreSQL normally supports JSON EXPLAIN; the text fallback preserves the
  plan but has no cost breakdown.
- Cost percentages are planner estimates (self cost / root cost), not
  measurements.
- Placeholder values affect selectivity and plan shape; treat the plan as a
  strong hint, not ground truth.
- Step coloring is approximate: it associates table references and top-level
  clauses with plan nodes; it cannot give exact per-token or per-predicate
  timing. Normalized/truncated SQL and complex CTE/subquery/alias cases may be
  partially unattributed. Literals, comments and original formatting are
  unavailable.
- MySQL EXPLAIN uses the digest schema; PostgreSQL cannot recover the original
  session's `search_path`, so unqualified names resolve in the tool connection.
- MySQL digest text that is truncated (ends with `...`) is not EXPLAINed: the
  missing tail could change the plan, so the tool refuses rather than guessing.
- PostgreSQL refuses to EXPLAIN a digest that belongs to a different database;
  connect to that database instead.
- EXPLAIN needs privileges on the queried objects (see
  [Server setup and permissions](Server-Setup-and-Permissions#explain-privileges)).
  A stats-only account may get a permission error; it is shown in the status
  line and the detail stays open so the cache/back behavior is unaffected.
