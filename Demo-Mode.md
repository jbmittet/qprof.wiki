# Demo mode

`qprof --demo` runs against a synthetic dataset; no database is required.

- **Live counters.** The demo's counters grow while it runs (some statements
  idle, one recently slowed down), so `Calls/s` and `Time/s` show activity from
  the second refresh (see [Metrics](Metrics#recent-activity-callss-and-times)).
- **Plans.** Normal plans contain several cost-bearing nodes (scans, joins,
  sorts, aggregates and limits), so the estimated-cost breakdown has multiple
  contributors ([Diagnosis and EXPLAIN](Diagnosis-and-EXPLAIN)).
- **An intentionally huge query** (second row when sorted by total time):
  `warehouse.fact_sales` joined to seven dimensions, with a long SQL statement,
  wide table metadata, large indexes and a long synthetic EXPLAIN plan. Use it
  to exercise scroll up/down in both the query detail and plan modals.
- **Very large tables.** The dataset deliberately includes several tables
  (hundreds of millions to billions of rows, some over a terabyte) with large
  composite or full-text indexes; demo index lines carry synthetic sizes. This
  exercises long/large metadata ([Query details](Query-Details-and-Table-Metadata)).
- **History.** Demo mode seeds an in-memory multi-day history (including an
  index-added improvement, a counter reset, and a regression) so you can try the
  History tab and timeline ([History and plan tracking](History-and-Plan-Tracking)).
- **Both engine families** of detail rows stay visible.
- **Row cap.** `--demo` applies `--max-rows` to its 21-row dataset, so you can
  test it and the `⚠ capped` badge locally.
