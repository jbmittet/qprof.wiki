# Keyboard shortcuts

Press `?` / `F1` in the TUI for the built-in help. The footer's first shortcut
line is identical on every tab (movement, refresh, auto-refresh, interval,
settings save, help, quit); the second line shows the active tab's keys, or the
open popup's keys.

| Key | Action |
| --- | --- |
| `1` `2` `3` `4`, `Tab` / `Shift+Tab` | Queries / Sessions / Saved views / History |
| `j` `k`, `↑` `↓`, `PgUp` `PgDn`, `Home` `End` (`g`/`G`) | move the selection / scroll a modal |
| `←` `→` | slide the Queries column window; Query and sticky columns stay visible |
| Mouse wheel | scroll long detail/EXPLAIN/help popups, or move the Queries/Sessions/Saved views selection |
| `Enter` | query details or session details; apply a saved view |
| `y` | copy the relevant text (see [Copying text](#copying-text)) |
| `Y` | in a query/plan/session detail, copy the whole panel |
| `x` | inside an open query detail: run/reopen EXPLAIN; on History tab or timeline: capture/check live EXPLAIN plan |
| `w` | watch/unwatch a query (marked with `★`) |
| `t` | open the Query timeline chart & plan-change log (from Queries, Query detail or History) |
| `Esc` | close/cancel the current popup; in EXPLAIN, return to the query detail (plan stays cached) |
| `s` | sort popup: choose, pin, hide and weight columns |
| `L` | toggle compact / full column names |
| `f` | filter form (`Tab`/`↑↓` move, `Space` toggles, `Enter` applies, `Esc` cancels) |
| `c` | clear all filters |
| `Ctrl+S` | save the current filters + ordering as a view (Queries/Views tabs) |
| `W` | save current settings to the TOML file (works in read-only popups too) |
| `Ctrl+W` | reset the TOML settings file to defaults (confirmation; restart to apply) |
| `r` / `R` | refresh current tab / everything (also clears the metadata cache) |
| `A` | toggle auto-refresh (also in read-only popups) |
| `I` | set the auto-refresh delay in seconds (`Enter` applies; `W` applies and saves; `Ctrl+U` clears the field) |
| `?` / `F1` | help |
| `q` / `Ctrl+C` | quit |

Where to read more:

- Sort popup keys (`d`, `Space`, `h`, `H`, `+`/`-`, `0`-`9`): [Queries table and columns](Queries-Table-and-Columns#sort-popup-s).
- `W` / `Ctrl+W`: [Configuration](Configuration#saving-and-resetting-settings).
- `x`, EXPLAIN: [Diagnosis and EXPLAIN](Diagnosis-and-EXPLAIN#running-explain).
- `w`, `t`, History tab keys: [History and plan tracking](History-and-Plan-Tracking).
- Saved-views tab keys (`n`, `d`, `e`, `E`, `i`): [Saved views](Saved-Views).

## Scrolling

Long query-detail and EXPLAIN popups show a **vertical scrollbar** on the right
and a **scroll percentage** in the bottom border, so you can see where you are
in the document; they appear only when the content overflows. Scroll with the
arrow keys, `PgUp`/`PgDn`, `Home`/`End` (or `g`/`G`), or the **mouse wheel**.

The mouse wheel also moves the highlighted row in the Queries, Sessions and
Saved views lists (3 rows per notch), with the same batching/throttling as the
modal scroll.

## Copying text

`y` copies plain text (no colors/escape codes):

- Queries/Sessions lists: the selected SQL statement.
- Query detail: the SQL statement.
- EXPLAIN plan, session detail or error popup: the plain popup body.
- Saved views: there is no SQL to copy.

Inside a query detail, **`Y`** copies the complete panel — metrics, diagnosis,
table schema/indexes and the SQL — as plain text. In a plan or session detail,
`Y` copies the same plain body as `y`. The query-detail footer shows `Y panel`
to distinguish it from `y SQL`; the plan/session footers show only `y copy`
because both keys copy the same body there.

Copying first tries a native clipboard command:

- macOS: `pbcopy`.
- Windows: `clip`.
- Linux: `wl-copy` (Wayland), then `xclip -selection clipboard -in` and
  `xsel --clipboard --input` (X11). Install `wl-clipboard` on Wayland or
  `xclip`/`xsel` on X11.

It also writes the terminal **OSC 52** sequence, which is what makes copying
work over SSH. Some terminals or multiplexers ignore OSC 52; Ubuntu's default
GNOME Terminal/VTE is one, so install the native tools there:

```sh
sudo apt install wl-clipboard   # Wayland
sudo apt install xclip          # X11 (or xsel)
```

If only OSC 52 is available on Linux, the status line warns that paste may be
empty and suggests those packages. For tmux, enable `set-clipboard on`. Over
SSH, native tools run on the remote/forwarded display; use an OSC 52-capable
local terminal, X forwarding, or an appropriate clipboard tool on the remote.
There is no arbitrary drag-selection inside the TUI; terminal-native
Shift/Option+drag selection remains available. Paste behavior is unchanged.
