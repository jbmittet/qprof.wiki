# Query details and table metadata

`Enter` on a query opens the detail view: metrics for the connected engine (see
[Metrics](Metrics#notes)), the full statement, a heuristic Diagnosis section
([Diagnosis and EXPLAIN](Diagnosis-and-EXPLAIN)), and—for the tables referenced
by the query—lazily loaded columns, indexes, row estimate and size of up to
eight tables:

- **MySQL**: `information_schema.TABLES`, `.COLUMNS`, `.STATISTICS`
- **PostgreSQL**: `pg_class`, `pg_attribute`, `pg_attrdef`, `pg_index`, plus
  `pg_get_indexdef()` and `pg_relation_size(indexrelid)` for definitions and
  real index sizes

Metadata is fetched only when the popup opens and is cached for the session
(`R` clears the cache). It is rendered below the SQL text; the summary near the
top (“Schema objects”) shows each table's column/index counts. Unqualified names
use the digest schema on MySQL; PostgreSQL resolves them through `search_path`.
Columns/indexes are capped at 80/40 per table in the popup; the summary shows
the full counts. If a table cannot be resolved or the catalog is not readable,
the popup shows a note instead of failing.

On live PostgreSQL, index sizes are real (`pg_relation_size(indexrelid)`), shown
when the role has `SELECT` on the table (the same privilege EXPLAIN needs);
MySQL's `information_schema.STATISTICS` has no per-index size, so MySQL index
lines omit it.

Catalog visibility depends on grants; see
[Server setup and permissions](Server-Setup-and-Permissions#catalog-visibility).
The [demo dataset](Demo-Mode) includes very large tables to exercise this popup.
