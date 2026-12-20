# Troubleshooting

## Verifying the server

```sql
-- MySQL
SELECT COUNT(*) FROM performance_schema.events_statements_summary_by_digest;
SELECT COUNT(*) FROM performance_schema.threads WHERE PROCESSLIST_ID IS NOT NULL;

-- PostgreSQL
SHOW shared_preload_libraries;
SELECT COUNT(*) FROM pg_stat_statements;
SELECT COUNT(*) FROM pg_stat_activity;
```

## Common errors

| Symptom | Likely cause |
| --- | --- |
| `cannot detect database engine from URL` | URL scheme not recognized; prefix it or pass `--engine` |
| `Connection refused` | host/port wrong, firewall, or missing SSH tunnel/cloud proxy |
| MySQL TLS/`require_secure_transport` error | add `root_cert_path` (or another SSL option) to the URL ([TLS](Connection-URLs-and-TLS#tls)) |
| MySQL empty Queries tab / permission error | `performance_schema` off or account lacks `SELECT` on it ([setup](Server-Setup-and-Permissions#mysql)) |
| `relation "pg_stat_statements" does not exist` | extension not created in the connected database ([setup](Server-Setup-and-Permissions#postgresql)) |
| PostgreSQL query text masked / sessions missing | grant `pg_monitor`/`pg_read_all_stats` |
| PostgreSQL TLS verification failure | wrong `sslrootcert`, hostname mismatch, or use `sslmode=require` |
| EXPLAIN permission error | account lacks rights on the queried objects ([EXPLAIN privileges](Server-Setup-and-Permissions#explain-privileges)) |
| Copy works locally but paste is empty on Linux | install native clipboard tools ([copying text](Keyboard-Shortcuts#copying-text)) |
