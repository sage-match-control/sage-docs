# Schedule board

A standalone page per event (`events/<event-key>/schedule.html`, public URL
`/events/<event-key>/schedule`) — a wall display for the venue: courts as
columns, time slots as rows, one face-off card per match, color-coded by
category, live matches highlighted and results filling in as they're
played. Deliberately **unlisted** — nothing on the public site links to it;
Mission Control is its only entry point (see [Control
Center](control-center.md)).

## Why a separate page, not a tab

- **Opposite audience needs.** The public `index.html` is a phone lookup
  tool for a player finding their own match — hero, search, day picker, tab
  bar. The board is a passive wall display where every one of those costs a
  match row; its masthead is 48px.
- **Theme collision.** This page uses the SAGE *tools* theme
  (`scoresheet-generator.html` / `tournament-calculator.html`'s palette),
  not the event pages' dark theme — both define `--paper`, `--ink`, `.cell`,
  `.legend`, `.dot`, so sharing a document risks cross-contaminating them.
- **Weight.** The event `index.html` is already substantial; the board is a
  fraction of that standalone. Folding it in would tax every phone visitor
  for a view they'll never open.

It needs almost none of the shared config surface (the division and event labels,
clubs, search, standings, or bracket logic) — just the event/day key, the
data-repo location, and a category color map. The page is a shell of the
[site engine](site-engine.md): its markup, its palette and a settings script
(`EVENT_KEY`, `DAY_KEY`, `CAT_META` passed as `categoryColors`, and a dual
meet's `CLUB_ORDER` as `clubOrder`) that calls `mountScheduleBoard` in
`lib/v1/apps/schedule-board.js`; its styles are `lib/v1/css/schedule-board.css`.

## Match cell

Symmetric: team 1 left, score centered, team 2 right, mirrored. Player names
stack two lines, truncating with an ellipsis. Each name line keeps its height
while empty (`.fo-name`'s `min-height`), so a cell whose names aren't in yet
is already the height it will be once they are, on a phone too, where the
cell's own `min-height` is dropped. Club is read **per side** from
the team-code prefix, never assumed by position — semifinals in a dual-meet
bracket are intra-club (e.g. `PNF_LIWD_SF_1` vs. `PNF_LIWD_SF_2`), so a cell
can legitimately be the same club on both sides; hardcoding "club A always
left" would be wrong.

A **stage pill** beside the category chip reads the ladder position off the
same regexes as the `roundKeyword()` classification the rest of the site uses
(`lib/v1/domain/codes.js`; the board's stage table is in
`lib/v1/apps/schedule-board.js`), so this page classifies a code exactly as
Standings and Live Matches do. Change one and change the other. Pool play renders as a quiet outline `RR`
(it's the large majority of cells); playoff rounds (`R16`/`QF`/`SF`/
`BRONZE`/`FINAL`) invert to solid navy so they're findable at a glance
across a wall of cells.

Four states: **upcoming** (no scores, full opacity, `VS` centered),
**live** (green ring + glow, `● COURT n` pill, driven by the `court` column
being non-empty), **completed** (dimmed to 84% opacity, shows the score —
84% specifically, since a lower value pushed the darkest category's text
under the 4.5:1 AA contrast floor), and **not needed** (`.not-needed`, greyed
with a "Not needed" tooltip): a series Final's game after the decider, a team
playoff tiebreaker the matchup no longer needs, or a best-of-3 meeting's game
after a side has won two (`unneededSeriesGames`).

## Court filter — state lives in the URL

`?courts=1-5` / `?courts=1,2,7-9`. This is the point: a two-screen venue
setup bookmarks one URL per screen (`?courts=1-5` on screen A,
`?courts=6-9` on screen B), and each boots straight into its range after a
refresh or power cycle with nobody touching the machine. Clicking a court
pill rewrites the URL live (`history.replaceState`). The **legend** follows
the filter (it keys what's visible). The **match count** doesn't: it covers
the whole board on every screen, so the same label doesn't mean different
things on two split screens. Only the scope text changes.

## The operator board and the crowd wall — `?halves=1`, `?wall=1`

Two modes of the same page, read once at mount; without either the board is
unchanged. `?wall=1` wins if a link asks for both. Both turn on the **slot in
play**, `slotInPlay(rows)` in `lib/v1/domain/slot-window.js`: the index of the
earliest of `buildScheduleData`'s rows holding a match left, as Mission Control's
progress counts one (`isLeft`: not played, not `notNeeded`, not a BYE; spare rows
are never board rows), else the last row; `-1` for a day with none. It never
reads the clock.

**`?halves=1`** wraps `#grid` and a second grid, `#grid2`, in two scrolling
`.half` panes inside `.grid-wrap.halves` and splits the shown courts with
`splitCourts` (the first half of the list, the extra court on top, over the
rest). Both grids take the larger half's column count and one fixed row height
(`--half-row`), so their rows line up. A cell is `halfCellHTML`: match number,
pair (or category), the two sides' codes, the score, under each code its two players
(`.hc-names`, a `.hc-side` each, `.hc-pl` per player; `Lineup TBD` while a player cell
is empty, holds the side's code or holds a code), a division's `--div` stripe,
and in the staff view `.hc-notin` when a player isn't in (a team event's too) and
`.att-not-in` on that player. The rows are 84 px (`--half-row`); the column-head row
takes its own height (`grid-template-rows:auto`). The
slot in play's time cell and cells take `.slot-now`. A scroll of either pane sets
the other's `scrollTop`; a scroll the board didn't make (`scrollingByBoard`)
records the time and shows `#backToNow`. `backToNowState(last, now)` gives
`following`, `away` or `return` (after `BACK_TO_NOW_MS`, 60 s): every re-render
and a timer put the slot in play's row under the column heads unless the
operator scrolled away within the minute.

**`?wall=1`** adds `body.board-wall`, which hides the day and venue filters and the
**PDF** button and keeps the grid from scrolling. The court filter and the chevron stay:
every schedule screen opens one link and picks its courts (written to `?courts=` by
`syncUrl`), and the chevron's `?compact=1` hides the filter with the rest of the header,
after which the wall is redrawn to size its type for the larger room. `slotWindow(rows, { slotParam,
wallsSchedule })` gives the rows shown: four from the link's `&slot=` (`HHMM`,
matched with `slotKey`), else from the snapshot's `walls.schedule` (a held start
time; `"auto"` or absent follows the play), else from the slot in play; a time that
is no slot is skipped. The board sets `--wall-fs` on the grid from the screen, the
larger of two fits between 16 and 40px: side by side (a column 22 type-sizes wide,
the slots 26 high) or, with narrow columns, `.wall-stacked`, the two teams one over
the other with each score beside its team (12 wide, 44 high). A done cell takes
the page's `--wall-final` (optional; `--green-dark` without it) and a **Final** pill
(`.cell-final`); a live cell the theme's `--green`. Every wall and halves rule sits
in `@media screen`, and `buildPrintPages` never passes either mode, so a printed
sheet is the normal board's.

Every redraw of a grid (the normal board, the wall, each half) goes through
`views/morph.js`'s `morph(el, html)`: the grid's nodes are kept and only the text,
attributes and nodes that differ are written, so a refresh never blinks a cell or
moves the page.

## Day picker — `?day=`

A page whose markup has `<div class="dayfilter" id="dayfilter" hidden></div>`
(every template's, before the venue filter) reads the event's days from
`events.json` and, with two or more, fills it with a **Day** select. The day
shown is `?day=` when it names one of the event's days, else the day whose
`date` is today in the browser's time zone, else the page's `DAY_KEY`
(`lib/v1/domain/board-day.js`, `boardDay`); with `events.json` unreadable it
is `DAY_KEY`. Choosing a day reloads the page with `?day=` set and `?courts=`
and `?venue=` dropped, so the snapshot, the live channel and the staff view
all start on the new day. A page without the container reads no `events.json`
(unless it is a team event's) and shows `DAY_KEY` only. The compact header
hides the picker. In fixture mode the data is the fixture state's whatever
the day.

## Venue filter — `?venue=`

On a day with more than one venue, a **Venue** row (All + one button per
venue) sits before the court filter. The venue list comes from the
snapshot's `facilities[].name`, so there's nothing to configure. With one
venue the row is hidden. `?venue=PCPH%20Annex` narrows the board to that
facility's matches. It is bookmarkable like `?courts=` and composes with it
(`?venue=PCPH%20Annex&courts=6-7`). A name the snapshot doesn't have shows
every venue.

Court numbers run on across a day's venues (Main 1–4, Annex 5–9), so the
grid is still sized from every venue's highest `CourtAssignment`. A venue
view shows the span of courts its own matches use (5–9), and the court
filter offers only those. A match with no usable court falls into one of
the venue's own lanes. Switching venue clears the court selection, since
one venue's court numbers mean nothing at another. It rebuilds from the
last fetched snapshot, with no new request. The sub line, the print
header and the match count all name and count the chosen venue. A venue
with nothing published yet shows a message instead of an empty grid.

A venue view also sidesteps a limit of the all-venues board. Slots are
ordered by first appearance in `matchNumber` order. Within one venue,
numbers rise with time. Across venues numbered in separate ranges (1001…,
2001…) they don't, so the all-venues board takes its slot order from the
first-numbered venue and adds any time only a later venue uses at the
bottom.

The header opens with the S.A.G.E. landscape logo in white,
`/assets/logo-landscape-white.png` (an `<img class="bezel-logo">` in the
shell, 34px tall, 26px collapsed or on a narrow screen), and a thin rule
before the event title. It stays white on any event's bar colour.
`/assets/logo-landscape.png` is the same artwork in its own navy and green;
both are cut from `logo-landscape.jpeg` with a transparent ground and
cropped to the artwork. The `.bezel-logo` rules are in `schedule-board.css`.
A shell that still carries the square `logo.png` and the `.eyebrow` line
keeps working as it did.

An event with a title graphic draws the header as the Hub's bar does on a
computer: the shell's `.bezel` adds `bezel-art-on`, its logo is the colour
`/assets/logo-landscape.png`, and an `<img class="bezel-art">` (the Hub
banner's graphic, `assets/title.webp`) follows it. `schedule-board.css` then
gives the bar the page's paper (`--hub-bar-art-bg`, else `--paper`) with a 3px
`--green` rule under it, the graphic 62px tall (44px on a narrow screen) and
the logo 34px, both kept when the header is folded; the `h1` is visually hidden
(still read by screen readers and for the print sheets' title), and the bar's
text, filters and buttons are in `--ink`, the live dot in `--green`. The
Pampanga Inter-Club's `schedule.html` is the one shell that does.

A shell can name the event's organiser with a `<div class="bezel-org" hidden>`
after `.courtfilter`: a `<span>` label ("Organized by:") and an `<img>` (the
logo, `width`/`height` 34). The markup is hidden; `schedule-board.css` shows it
(`display:flex`, `margin-left:auto`, a rule on its left, the logo 34px) only
under `.board-wall` from 1280px up, at the end of the first row, where the
crowd wall's header (no day picker, no PDF button) has room for it without a
row more. On the board itself and on narrower screens it stays hidden, so it
never makes the header taller. A cached older stylesheet leaves it hidden too.
The Inter-Club's shell carries Daily Rally's.

On the crowd wall (`?wall=1`) the bar's line (`#sub`) is the wall's name and
its courts, as the Hub's walls head theirs: `<b class="wall-title">Schedule</b>`
then `<span class="wall-scope">` with "All courts", "Court 3" or "Courts 1–12"
(from the court filter, in both the folded and the open header).

A collapsible header (chevron, state also carried in the URL as
`?compact=1`, composable with `?courts=`, `?venue=` and `?staff=1`) hides operator
chrome — the venue and court filters and the PDF button — while keeping the
color legend, since a viewer still needs that to read the board at all.

## Staff view

The staff view is the URL parameter `?staff=1`. `mountScheduleBoard` reads it itself (it takes no new setting, since it rejects unknown ones), beside
`?courts=`, `?venue=` and `?compact=`; `syncUrl()` keeps it in the address when the filters rewrite it.
Without a sign-in the board is the public board, byte for byte.

- **Sign-in.** The board creates an operator-session channel with `answer: false`
  (`data/operator-session.js`, [Control Center § Shared sign-in](control-center.md#shared-sign-in)) and asks
  once. A Control Center tab that is open and signed in answers with `{ token, expiresAt }`. The board keeps the token in
  memory only (never in storage or the address), never answers another page's ask, drops it on a
  `signed-out` message, and stops at `expiresAt`. Another device or browser has no tab to ask, so it stays public.
- **Data.** `data/attendance-status.js` (`createAttendanceStatus`, the reader Control Center uses too) reads every
  facility's attendance list of the snapshot's day with the token and re-reads on a nudge, on coming back into view
  and on a reconnect. The facilities come from `SNAPSHOT.facilities`, so the reader starts when the first snapshot
  has loaded. A refused or failed read leaves `index()` empty, and nothing is added to the board.
- **Marks.** `gridHTML(shown, rows, staff)` passes the index to `cellHTML(m, staff)`. A match still to be played
  (not done and not `notNeeded`) of a standard or dual-meet event gets `att-not-in` on the names the roster
  says are not in (`isNotIn`, with `domain/attendance-marks.js`'s key) and, in its top line, a `.cell-notin` tag
  counting the different players. A team event's cards get nothing. The badge (`#staffBadge`) is added to the
  header bar with the first list that loads, and the bar gets `staff-view`.
- **Never printed.** `buildPrintPages()` calls `gridHTML` without the index, and the staff rules in `schedule-board.css`
  are switched off under `@media print`, so the sheets are as before.
- **Fixtures.** On localhost, `?fixture=<name>` with `?staff=1` needs no Control Center tab: the board takes a
  fixture sign-in and the reader reads the fixture's attendance CSVs.

## Category colors come from the workbook, not invented

*Team events colour by bracket, not category.* A team event's board keys its
colour off the match's bracket (Bracket 1, Bracket 2, Bracket 3) or, for any playoff
match, a single Playoffs colour, chosen from the event's own artwork because
the team workbook's SCHEDULE tab is uncoloured. Each card also names both teams
above their players and carries the pair label; a side whose lineup isn't set
(its first player cell is empty or holds the side's own code) reads *Lineup TBD*.
A team card's players are larger than its team names (14px to 12px on screen, 13px
to 11.5px on a phone; the PDF keeps its own sizes), and *Lineup TBD* keeps both
player lines' height, so a card is the same height before and after its lineup is
in and the board doesn't grow as lineups come in (`.cell.team` in
`schedule-board.css`).
The page sets `type: 'team'`, and the board reads the event's `display.pairs`
from `events.json` for the pair chip (`MD`, `XD 1`), and its `display.teamColors`
for each team's mark and the card's tint, and its `display.teamLogos` for a logo in the mark's place: a board row carries each side's group-stage team
(`base1`/`base2`), the board looks up its mark with `teamMarkOf` (`views/team-mark.js`), and a
card with a mark takes `.team-tint`, a gradient from the left team's colour to the right's; its left
edge and chip keep the bracket's colour. The colour key is
`CAT_META` with one entry per bracket, keyed `G<n>`, and `PO` for every
playoff; a bracket with no entry reads `BR <n>` in grey. A team cell keeps its
chips on one line (`.cell.team`).

A team event with a second round robin keys its Round 2 brackets `R2-<n>` (from `events.json`'s
`round2`; with no entry `R2 <n>` in grey), and a tiebreaker match `TB` (*Tiebreaker* in grey without
an entry). A team event with division colours (`events.json`'s `divisions`, read as
`EventConfig.divisionColors`) marks every match of a listed division with the division's colour: a
7px stripe down the cell's left edge in place of the bracket's (4px on paper) and a chip with the row's
`divisionLabel` (`Select · A`, `Prime`) in place of the bracket chip, whose bracket it names; the
cell's tint and the legend still key the bracket. The board sets `--div` and `--div-text` on the cell
and adds `.div`, whose chip row wraps rather than run off a narrow cell. Such a match that isn't needed
(a Prime XD decider once its matchup is 2–0) reads **Not needed** in words in place of its score
(`.fo-not-needed`), greyed, on screen and in print. A division the map lacks, and every event without
the map, shows none of this. On a day of two divisions `buildScheduleData` also drops each team's own
division in brackets from its name (`domain/team-division-view.js`'s `stripDivision`, keyed by the day's
`division` column), so `team1`/`team2` read *Bangers Team 1*, not *Bangers Team 1 (Prime)*; Control Center
reads these rows only for their slots. The rest of this section describes category-coloured events.

Read directly off the color-coded SCHEDULE tab of the source spreadsheet so
the wall display and the workbook's own printed schedule agree. These are
**not exportable** — cell fills are formatting, absent from both the CSV
and gviz exports, and Sheets paints its own grid to a `<canvas>` with
nothing recoverable from the DOM — so they're recovered by sampling
rendered pixels and cross-checked, and **must be re-read by hand if the
sheet is ever recolored**; nothing detects that drift. Applied as
a 40% tint over white (the measured contrast ceiling for navy body text on
the darkest category) with the solid hue as a left rule; chip text color is
derived per-category from luminance rather than hardcoded, since the
palette spans light berry to near-black berry.

## Print / PDF export

A `PDF` button builds print-only pages and calls `window.print()` — the
browser's own "Save as PDF" covers the PDF ask, and the same output prints
on paper. Deliberately **not** a canvas render (unlike
`bracket-generator.html`'s export): re-implementing every face-off cell in
Canvas 2D and hand-chunking pages would be a second layout implementation
that drifts from the CSS the moment either changes, whereas printing gets
page breaking, paper size, and DPI from the browser for free, off the same
grid-rendering function the live board already uses.

Both axes (courts, time slots) can overflow a sheet independently, so
pagination chunks both and takes the cross product — courts as the outer
loop, so one court group's whole day lands on consecutive sheets, chunked
**balanced** (9 courts at 4/page → 3+3+3, never 4+4+1). Time slots are cut
by **height**, not count: a card prints 20px for an open court, 41.6px for a
pair (or a matchup whose lineup is not set) and 52.8px for a team matchup
with its lineup (`PRINT_CARD_PX`), a row is as tall as its tallest card
among the courts printed, and each sheet takes up to `PRINT_ROWS_PX` (636px)
of rows: what a landscape A4 or Letter page leaves under the header and
column heads. The day is cut into as few sheets as that allows, as evenly as
that count allows, and every court group shares the same time windows. Those
card heights are measured from the print stylesheet, so a change to the
print sizes in `css/schedule-board.css` means re-measuring them. `print-color-adjust:
exact` is required or the category tints — the whole point of the board —
print blank; the "completed" dimming is forced back to full opacity on
paper, since ink is cheap and a dimmed printed row just reads muddy.

Each sheet's header starts with the logo in its own colours,
`/assets/logo-landscape.png` (`.print-logo`, 30px), then the event title
behind a thin rule; the right side names the venue, courts and time window,
and the page count. The header is 46px tall, or 66px on Letter when a long
title wraps, and `PRINT_ROWS_PX` allows for either. A print snapshot does
not wait for images, so the board loads the logo once at mount, and the
**PDF** button waits for it (3 s at most) before opening the dialog. A
Ctrl+P print cannot wait and uses the copy loaded at mount. The `<img>` also
carries `height="30"`, so a sheet printed against an older cached stylesheet
still gets a header-sized logo.

## Data & live polling

Reads the same published snapshot the event pages already fetch. Court
placement is defensive: a valid, parseable `CourtAssignment` places
directly; anything blank, unparseable, or a duplicate falls to the first
free lane; a genuinely full slot **surfaces rather than drops** a match — a
`+n` badge on the time cell lists the overflow match numbers in a tooltip.
Row order must never be trusted as an implicit court assignment. It can
appear to work — row order often does line up with courts — and that is
exactly what makes it dangerous: an undocumented contract that breaks
silently the first time someone reorders a row.

Receives pushed snapshots over the same live channel as the event pages and
falls back to the same poll interval and cache-busting convention as the rest
of the site (see [sync pipeline](sync-pipeline.md#live-push-delivery)); a
failed poll leaves the last good board on screen rather than showing an error — a wall display showing
stale data beats one showing an error message. Re-rendering preserves the
current court filter and scroll position.

---
**Features:** [Schedule board](../features/schedule-board.md) · [launching it from Mission Control](../features/control-center.md#mission-control)
**Spec:** [`schedule-screen-spec.md`](../specs/implemented/schedule-screen-spec.md) (full layout spec, pagination math, acceptance checklist).
