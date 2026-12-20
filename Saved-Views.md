# Saved views

A saved view stores the filter set **and** the sort column/direction. Views are
kept in the local SQLite store (path rules: [Configuration](Configuration#path-rules))
and can be exported/imported as JSON, so two people can exchange them over
Slack/Teams.

## In the TUI (Saved views tab)

- `Enter` applies the highlighted view and jumps back to Queries.
- `n` saves the current filters and ordering as a new view (also `Ctrl+S` on the
  Queries or Views tabs; on Sessions it shows a hint instead).
- `d` deletes (with confirmation).
- `e` exports the highlighted view, `E` exports all views.
- `i` imports a JSON file. Existing names are preserved; clashes are renamed to
  `name (imported)`, `name (imported 2)`, … . The headless
  `views import --overwrite` updates same-named views instead.

## Headless

```sh
qprof views export --out slow-queries.json
qprof views export --name "slow reads" --out slow-reads.json
qprof views import slow-queries.json
qprof views import slow-queries.json --overwrite
qprof views list
qprof views list --json
```

## File format (version 1)

Legacy `"db-tools-views"` envelopes, a bare array of views, or a single view
object are also accepted on import.

```json
{
  "format": "qprof-views",
  "version": 1,
  "exported_at": "2026-10-27T11:18:01Z",
  "views": [
    {
      "name": "slow reads",
      "description": "",
      "engine": "postgres",
      "filters": {
        "query_contains": "",
        "schema": "shop",
        "table": "orders",
        "user": "alice",
        "min_calls": 100,
        "min_total_ms": 500.0,
        "min_mean_ms": 100.0,
        "min_rows_examined": null,
        "min_rows_returned": null,
        "only_no_index": false,
        "only_tmp_disk": false
      },
      "sort": { "column": "mean_time", "desc": true },
      "created_at": "2026-10-27T11:18:01Z",
      "updated_at": "2026-10-27T11:18:01Z"
    }
  ]
}
```

`engine` is optional; `null`/absent means the view applies to every engine. It
is informational — the TUI still applies a view saved for another engine and
notes it in the status line. Views never contain credentials.
