# Queries table and columns

The principal table shows a pinned **Query** column followed by a sliding
window of metric columns:

`Query │ Calls · Total time · Mean time · Rows examined · Schema / database · Table · Calls/s · Time/s · Rows returned · User · Max time · No index used · Blocks touched · Cache hit % · Last seen`

Column definitions and per-engine sources are in [Metrics](Metrics). The
column-related keys all live in the **sort popup** (`s`); see
[Keyboard shortcuts](Keyboard-Shortcuts) for the full key list.

## Layout

- Columns are separated by a muted vertical rule with one blank cell on each
  side, and a muted horizontal rule closes the header row. The wider gap makes
  wide tables easier to scan, but fewer columns fit per window.
- **Schema / database** is the digest schema on MySQL and the database name on
  PostgreSQL. The per-table schema appears in the detail popup after metadata is
  loaded.
- **Table** shows the first referenced table (plus a `+N` count of the rest).
  Names are unqualified when they match Schema / database; tables from another
  schema stay qualified, so cross-schema joins remain readable.
- The window only renders the columns that fit. Press `←` / `→` to slide it;
  **Query** and any pinned columns never move. When something is off-screen the
  title shows the position (`cols 3-9/13 ◀▶`) and the footer advertises
  `←→ cols`. On a wide terminal everything fits, so those hints disappear and
  the keys have nothing to do.
- Minimum comfortable terminal size is about 95×28.
- Columns an engine cannot populate are hidden from the table and sort popup:
  MySQL omits **Blocks touched** and **Cache hit %**; PostgreSQL omits
  **Rows examined**, **No index used** and **Last seen**. `User` and
  `Max time` stay selectable on MySQL and render `—`.

## Sort popup (`s`)

The popup lists the columns the connected engine can populate: the active sort
column first, then pinned columns, then the rest, each group in weighted order
(`COLUMN_ORDER` as tie-breaker). `Query` is last, or first when it is the sort
column. Available sort columns are the `sort_by` values listed in
[Configuration](Configuration#file-reference).

| Key | Action |
| --- | --- |
| `↑` `↓` | move the highlight; does **not** change the sort, only selects the row that the keys below act on |
| `d` | select the highlighted column and flip its direction immediately; the list reorders and that column moves to the first pinned slot |
| `Enter` | keep the highlighted column (or toggle the active column when `d` was not used) |
| `Esc` | revert the sort chosen with `d` (pins, hides and weights are **not** reverted) |
| `Space` | pin / unpin the highlighted column |
| `h` / `H` | hide / show the highlighted column / all hideable columns |
| `+` `-` (or `=` `_`), `0`-`9` | display weight |
| `A`, `W` | still work (auto-refresh, save settings) |

`Enter` (or `W`) applies the highlighted column when you are done. Press `W`
(or run `qprof settings save`) to persist both the sort column and direction as
`[queries] sort_by` and `descending` ([saving settings](Configuration#saving-and-resetting-settings)).
Pins, hides and weights are session state until `W` saves them.

### Sticky (pinned) columns

Sticky columns are always visible while the rest slides. `Calls` and
`Total time` are pinned by default; `Space` pins or unpins the highlighted
column and `W` saves the set to `[queries] sticky_columns`. At the left edge the
sticky columns sit immediately after Query. The **active sort column is always
the first sticky column** — sorting by an unpinned column pins it first for the
session without changing `sticky_columns`. Pins an engine cannot populate are
ignored for that session but stay in the file.

### Column weights

Weights reorder columns within the pinned group and within the sliding window;
they never move an unpinned column ahead of a pinned one. Higher is further
left, `0`/missing keeps the default position, and negative moves right. Ties
follow the built-in order, so an empty weight set restores the default layout
exactly. The active sort key still stays first, and `Query` cannot be weighted.

`+` / `-` raise or lower the highlighted column's weight by one (`=`/`_` are
accepted too); a digit `0`-`9` sets it directly (`0` clears the weight and
restores the default position). `W` saves them to `[queries.column_weights]`.

### Column names

Names can be full (`Total time`, `Rows examined`, default) or compact (`Total`,
`Rows exam`) with `L`; `W` saves the choice to `[queries] column_labels`. The
table widens columns as needed so a full name and its sort arrow are never
truncated, which reduces how many columns fit.

### Hidden columns

`h` hides or shows the highlighted column (a red `✕` marks hidden rows in the
popup); `H` hides every hideable column, or shows them all again when every one
is already hidden. While any column is hidden, the table border and title turn
red and show `⚠ N hidden` so the state cannot be missed; with none hidden there
is no warning at all. `W` saves the set to `[queries] hidden_columns`. Pinned
columns and the active sort column cannot be hidden (unpin or sort by another
column first), and `Query` is always visible.
