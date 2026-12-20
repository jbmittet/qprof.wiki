# Server setup and permissions

Use a dedicated read-only monitoring account. To check that everything works,
see [Troubleshooting](Troubleshooting).

## MySQL

```sql
SHOW VARIABLES LIKE 'performance_schema';           -- must be ON
SELECT NAME, ENABLED
FROM performance_schema.setup_consumers
WHERE NAME LIKE 'statements%';                      -- statements_digest must be ON

CREATE USER 'qprof'@'%' IDENTIFIED BY '…';
GRANT SELECT ON performance_schema.* TO 'qprof'@'%';
GRANT SELECT ON `app`.* TO 'qprof'@'%';             -- table metadata + EXPLAIN
```

`SELECT` on the application schemas is what makes table columns/indexes visible
in the detail popup; `information_schema` visibility follows those grants. If
other users' sessions are not visible in the Sessions tab, the account may
additionally need the `PROCESS` privilege.

## PostgreSQL

```sql
ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements';
-- restart PostgreSQL

CREATE EXTENSION IF NOT EXISTS pg_stat_statements;  -- in the database you connect to
CREATE ROLE qprof LOGIN PASSWORD '…';
GRANT CONNECT ON DATABASE app TO qprof;
GRANT pg_monitor TO qprof;                          -- all sessions + unmasked SQL
```

The extension must exist in the database named in the URL; the counters are
cluster-wide, but the `pg_stat_statements` view is created per database. Create
the extension there with a superuser (or your provider's admin mechanism).
`pg_monitor` includes `pg_read_all_stats`, which is normally required to see
other sessions and unmasked statement text. Nested statements are only tracked
when `pg_stat_statements.track = all` is set.

## EXPLAIN privileges

EXPLAIN additionally requires the privilege to run the statement (for a
SELECT, `SELECT` on the referenced tables; for DML, the corresponding write
privilege—even though EXPLAIN does not execute it). A monitoring account that
can read performance statistics may therefore still get a permission error from
EXPLAIN; see [Diagnosis and EXPLAIN](Diagnosis-and-EXPLAIN).

## Catalog visibility

MySQL's `information_schema` only exposes objects the account has privileges
on. PostgreSQL's `pg_catalog` views are readable by any role, so table metadata
can appear for tables outside the role's grants; statement text exposure is
still controlled by `pg_read_all_stats`/`pg_monitor`.
