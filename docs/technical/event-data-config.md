# Event registry schema

`event-data/config/events.json` — the live event/day/facility registry for
`sage-tools-api`'s sync feature, fetched and cached at runtime. See [sync
pipeline](sync-pipeline.md) for how it's fetched/cached/validated; this page
is the shape.

Editing and committing this file (on `main`) is how you add an event, add a
day, or fix a wrong sheet ID — **no `sage-tools-api` redeploy needed**;
every running instance re-checks it within `SYNC_CONFIG_TTL_MS` (~60s by
default).

## Shape

```jsonc
{
  "version": 1,
  "livePush": true,                   // optional: false turns live push off (written by Control Center's Sync method switch)
  "defaults": {
    "matchesSheetName": "CSV",
    "standingsSheetName": "STANDINGSCSV"
  },
  "events": {
    "<event-key>": {
      "type": "dual-meet",              // or "standard" or "team" — required by every page, picks the layout
      "archived": false,                // optional: hides from the console's picker and turns score entry off
      "pagesArchived": true,            // optional, console-only: its pages are in the site's events/archives/
      "title": "PNF × BUP Dual Meet",   // optional, console-only: masthead label
      "attendance": "desks",            // optional: "console" | "desks" — staff check-in; absent means none
      "scoreEntry": "links",            // optional: "console" | "links" — entering scores; absent means off
      "days": {
        "<day-key>": {
          "label": "Day 1 · Aug 15",
          "date": "2026-08-15",         // optional: day order, go-live, progress, desk and scorer links (below)
          "isLive": "auto",             // "auto" | true | false — the go-live override target
          "facilities": [
            { "name": "Main", "sheetId": "1hbjqbH3H1..." }
          ]
        }
      },
      "display": {                      // optional — console shows raw codes without it
        "divisions": { "LI": "Low Intermediate" },
        "events":    { "MD": "Men's Doubles" },
        "clubs":     { "PNF": "Pickle & Friends Community" }
      }
    }
  }
}
```

- `<event-key>` must match this event's folder name under `events/` in
  `sage-match-control.github.io` **and** its folder name in `event-data`.
- `type` picks the layout and how team codes split, on every page that reads the
  registry: Control Center, the Hub, the schedule board, the scorer page and the
  desk page. Not inferred: an unmatched code would fail *silently* the moment the
  code shape ever changes, so it's required and explicit, and Control Center and
  the Hub show a configuration error without it. `sage-tools-api` does not require
  it, but reads it in two places: a `"team"` day publishes its roster tab
  (`rosterSheetName`, below), and attendance picks where a roster comes from by it
  (`Teams` for a team event, `STANDINGSCSV` otherwise).
- A `"team"` event takes its team names from `STANDINGSCSV` and needs no
  `display` block, except `display.pairs` when its pair labels aren't the
  defaults and `display.teamColors` when its teams have colours (`display.teamLogos` when they have logos). `sage-tools-api`
  never reads `display`.
- `archived: true` hides the event from Control Center's picker, and
  `sage-tools-api` treats score entry as off for it: a score save, a scorer link
  and the Accepting / Stopped switch are all refused. Leave it off an event whose
  pages are still in use (`pagesArchived` is the one that says where its pages are).
- `date` (`YYYY-MM-DD`) orders a day among the event's days and lets the console
  default to today. The Hub's go-live (`"auto"`) and the facility progress card's
  estimate need it, a desk link lasts to the end of it, and a scorer link can't be
  issued after 06:00 Manila the morning after it.
- `display.pairs` (team events only) labels each pair of a matchup, keyed by
  the pair number in a team code (the `3` of `A_3`):
  `"3": { "full": "Mixed Doubles", "short": "XD" }`. Both labels are non-empty
  strings. A type that repeats is numbered ("XD 1", "XD 2"). Without it the
  labels are MD, WD, XD 1 and XD 2; a malformed map falls back to those with
  a console warning on the page, and a pair number the map lacks reads
  "Pair <n>". The Hub, the board, the scorer page and Control Center read it.
- `display.teamColors` (team events only, optional) gives each team a colour,
  keyed by its group-stage team code: `"Red": "#D55E00"`. Values are hex
  colours (`#RGB` or `#RRGGBB`); any other value is dropped with a console
  warning on the page. Each coloured team gets a **mark**, its colour on a shape
  of its own, before its name wherever the name appears, and a matchup card or
  board card is tinted from one team's colour to the other's. The shapes follow
  the map's order: the first team is a circle, then square, triangle, diamond,
  star, hexagon, plus and an upside-down triangle, and a ninth team starts them
  again. A playoff side gets its team's mark once the organiser has typed the
  team into its slot; a team the map lacks gets none. The Millennium
  Invitational's colours are from the Okabe–Ito palette, which stays apart for
  most colour-blind readers, and the shape tells teams apart where colour
  can't. The Hub, the board and Control Center read it.
- `display.teamLogos` (team events only, optional) gives each team a logo,
  keyed by its group-stage team code: `"A1": "assets/teams/A1.png"`. A path is
  relative to the event's own folder (`events/<key>/`, or
  `events/archives/<key>/` once `pagesArchived` is set, so archiving needs no
  edit), or starts with `/` for a file from the site's root. Only letters,
  digits, `.`, `_`, `-` and `/`, ending `.png`, `.webp`, `.jpg`, `.jpeg` or
  `.svg`, are used; any other value is dropped with a console warning on the
  page. A team with a logo shows it where its mark would sit, before its name
  wherever the name appears, the Hub's crowd walls included; a team in both maps
  shows its logo, and its colour still tints its cards. A playoff side gets its
  team's logo once the organiser has typed the team into its slot. The Pampanga
  Inter-Club's 87 teams each have one, its club's logo, from the files in
  `events/pampanga-interclub-2026/assets/teams/`, named by team code. The Hub,
  the board and Control Center read it.
- `display.seedLabels` (team events only, optional) is each playoff side's
  placeholder until the organiser types its team in: `"Br-1": "Rank 3"` reads
  "Rank 3 · TBD" (`sideLabel`). Non-empty strings only; a side the map lacks
  reads "Seed <n> · TBD". The Hub, the board and the scorer page read it.
- `display.playoffSeats` (standard events only, optional) labels a playoff seat the
  round robin fills, for the bracket chart: `{ "<category code or shape key>":
  { "<slot>": "<label>" } }`. The outer key is a category code (`"HIMD"`) or a shape
  key `<brackets>x<advance>` (`"3x2"`), which a category's own entry beats seat by
  seat; the slot is the seat's code without its category (`"SF_1"`, `"QF_4"`,
  `"R16_5"`, matching `/^(R32|R16|QF|SF|F|B)_\d+$/`) and the label a non-empty
  string. The site shows the label on a seat that is empty and not filled by a match,
  unless the workbook labels that seat itself (`STANDINGSCSV`'s `seat` column,
  Standard Tournament Generator 1.4.0), which wins; it reads **Qualifier** where
  there is neither. It never works out who qualifies.
  Anything malformed is dropped with a console warning on the page. `sage-tools-api`
  never reads it. Control Center and the Hub read it.
- `scoring` (optional) is the game's own rule, for the score dialog's warnings:
  `{ "to": 11, "winBy": 1, "podiumWinBy": 2 }`. `to` is the points a game is
  played to (default 11). `winBy` is `1` (the game ends when a side reaches
  `to`) or `2` (from `to - 1` all, play goes on until a side leads by 2, with no
  cap). `podiumWinBy` is the same for the final and the bronze match (default:
  `winBy`). Without it the dialog warns as for a game to 11, win by 2. Anything
  malformed is ignored with a console warning on the page. Control Center and
  the scorer page read it; `sage-tools-api` never does.
- `headToHeadQuotient` (team events with `teamScoring: "games"`, optional): `false`
  sends two teams level on wins and at 1–1 head-to-head straight to **Tied**,
  skipping the head-to-head quotient. Anything else keeps the quotient.
  `sage-tools-api` never reads it.
- `pointMeasure` (team events only, optional): `"differential"` (points for minus
  points against) or `"quotient"`, the default. It picks which of the two the
  public pages show beside PF and PA and which a ranking compares; Control Center
  shows both. The Pampanga Inter-Club sets `"differential"`. `sage-tools-api`
  never reads it.
- `teamRanking` (team events only, optional): `"inter-club"`
  ranks each bracket by the Pampanga Inter-Club's rules ([spec](../specs/in-progress/pampanga-interclub-year-end-2026-spec.md) §2):
  matchups won; two teams level by their head-to-head matchup, or, while they
  have not met, by matches won and then the point measure (`pointMeasure`) over
  the whole bracket; three or more by matches won and then the point measure over
  the whole bracket, two left level going to the two-team rules and three still
  level reading **Tied**. A bracket of the division `Select` (`STANDINGSCSV`'s
  `division`) ranks by matches won first: two level by head-to-head (the point
  measure while they have not met), three or more by matchups won and then the
  point measure. A bracket of the division `Prime` ranks by matchups won; two
  level by head-to-head if they met, then match points (3 for a win with the
  opponent winning no match, 2 for any other win, 1 for a loss with a match won,
  0 otherwise), then the point measure; three or more by head-to-head among them
  if every one met every other, then match points, then the point measure, three
  still level being the organiser's call. Prime's PF and PA leave out its XD
  decider. A team typed into a playoff slot takes that slot's place on every
  public table. It also turns on the Hub's Standings tabs and team summary card, and
  Control Center's two-column Live Matches and its **Wall screens**, **Schedule
  wall**, **Standings TV** and **Bracket progress** cards.
  Such an event decides a matchup on matches won, as
  `teamScoring: "games"` does, unless it sets `teamScoring`. Anything else is
  ignored with a console warning on the page. `sage-tools-api` never reads it.
- `round2` (team events only, optional): a second round robin fed by the first
  round's bracket winners, `{ "<Round 2 bracket>": ["<Round 1 bracket>", ...] }`
  (`"1": ["A", "B", "C"]`). A match whose side is a Round 2 slot (`RR2-A`, or
  `RR2-A3` once a team is typed in) belongs to the Round 2 bracket listing its
  slot's letter or its typed team's Round 1 bracket; the schedule board colours it
  as `R2-<n>`. Malformed entries are dropped with a console warning on the page.
  `sage-tools-api` never reads it.
- `divisions` (team events only, optional): a hex colour per division, keyed by
  `STANDINGSCSV`'s `division` column (`"Select": "#3E5C76"`). Every match of a
  listed division carries the colour as a stripe and a chip on the schedule
  board, on screen and in print. A placeholder side's division comes from its
  slot: a bracket the slot names (`QF-1A`), else the one division whose initial
  the slot starts with (`SF-S1`); on a day with one division, every side has it.
  Not `display.divisions`, a standard event's labels. `sage-tools-api` never
  reads it.
- `teamScoring` (team events only, optional) is the event's scoring rule.
  `"points"`, the default, decides a matchup on total points and ranks a
  bracket on points scored. `"games"` decides a matchup on matches won and then
  total points, and ranks a bracket on matches won, then, for two teams level,
  head-to-head wins and the head-to-head quotient, and for three or more, the
  overall quotient (two still level going to the two-team rules); a tie left
  after that reads **Tied** once the round robin is over. Anything else reads as `"points"`, with a
  console warning on the page. The Hub, the board, Control Center and its Awards
  podium read it; `sage-tools-api` does not.
- `lineupReveal` (team events only, optional): `true` makes the Hub and the
  schedule board show a match's lineup only once the published `CSV` tab's
  `lineupShown` column is `TRUE` for it (at the Millennium Invitational a formula
  reads it from the `MatchUps` tab's **Show lineup** tick box, one per matchup);
  until then they read it as a lineup not set
  (`buildDayModel`'s `hideUnshownLineups`, `buildScheduleData`'s option of the
  same name). Control Center always shows every lineup and marks a matchup whose
  lineup isn't shown yet. The names are still in the published snapshot, so this
  controls what the pages show, not who can read the data.
- `lineupRules` (team events only, optional) is what Control Center checks each
  lineup against, as warnings for operators (the public pages show none, and a
  warning blocks nothing). `pairs` gives each pair number a kind: `"mens-high"`
  (two men, at least one with a level in `advancedLevels`), `"mixed"` (a man and
  a woman), `"womens"` (two women) or `"open"` (any two). `advancedLevels` lists
  the roster levels that count as advanced, ignoring case; empty, the level isn't
  checked. `captainNotMixed: true` keeps a team's captain, the first player in its
  roster, out of the mixed pair. `allowed` names players the organiser lets into
  a kind whatever its gender rule says (`{ "Gian": ["womens"] }`: a man who may
  play Women's; he still counts as a man in Mixed). Every event with `lineupRules` also gets: a
  player plays once per round (matchup), a tiebreaker game not counting, and a round whose pairs are all in leaves
  no rostered player out. A player is matched to the roster by name, ignoring case
  and spaces; a check that needs a gender or level the roster doesn't give is
  skipped. Example: `"lineupRules": { "pairs": { "1": "mens-high", "2": "mixed", "3": "womens", "4": "open" }, "advancedLevels": ["HA", "HI"], "captainNotMixed": true }`.
- `display` maps are all `code → label`; **order comes from key order**, so
  there's no separate ordering config to keep in step. No logo field —
  `display.clubs` maps to a plain name string only; the console shows the
  3-letter code, not a logo, on every row.
- `attendance` turns on [event attendance](event-attendance.md):
  `"console"` lets operators mark people in Control Center, `"desks"` also
  allows desk links. Anything else is rejected on load. A day used with desk
  links needs a `date`.
- `scoreEntry` turns on entering a match's score from Control Center and the API
  (see [Entering a score](../features/score-entry.md)):
  `"console"` for signed-in operators, `"links"` for operators **and** scorer
  links (see [Scorer page](scorer-page.md)). Absent means off. Anything else is
  rejected on load. Mission Control's **Scorer links** switch moves an event between
  `"links"` and `"console"` by writing this value (`PUT
  /v3/events/{event}/score-entry`); it never turns score entry on or off, so adding
  the setting is a commit here. Every facility workbook of the event must be shared
  with the API's service account as **Editor**, as for attendance, or a save fails
  with a message naming the account.
- A facility with an empty/missing `sheetId` is treated as "not set up yet"
  and skipped rather than fetched — lets you add a day's entry before its
  spreadsheet exists.
- `matchesSheetName`/`standingsSheetName` can be overridden per day, if that
  spreadsheet's tabs are literally named something else. So can
  `rosterSheetName`, the team roster tab a `"team"` event publishes (default
  `Teams`; other types publish no roster). **Deliberately no
  GID equivalent** — a GID is assigned per-workbook and doesn't carry over
  if a spreadsheet is ever duplicated from another event's; a tab name
  does.
- A `"_comment"` string key is allowed anywhere in the tree for notes that
  have no other home in JSON; ignored by validation.

## Validation

Enforced on every load; a file failing any rule is **rejected wholesale** —
the service keeps serving whatever it last loaded successfully (or its
bundled fallback seed) rather than partially applying a broken commit:

- `version` must match the supported version.
- Every event key and day key must match `^[a-z0-9][a-z0-9-]*$` — both
  become path segments/filenames, so an invalid key is refused rather than
  sanitized.
- Day keys must be **globally unique across every event** — a day key is
  also a path segment of every sync (`/v3/days/{day}/…`), so two events sharing one would race to
  publish into each other's data.
- Each day needs a non-empty `label` and a `facilities` array (can be
  empty).
- `isLive`, if present, must be `true`, `false`, or the literal string
  `"auto"`.
- `walls`, if present, must be an object whose keys are `standings` (`auto`, `round1`, `round2`, `playoffs`), `standingsSelect` (`auto`, `groups`, `playoffs`), `standingsPrime` (`auto`, `eliminations`, `playoffs`) and `schedule` (`auto`, or a slot's start time `HHMM` from `0900` to `2359`). It is written by Control Center's Standings TV
  and Schedule wall cards (`PUT /v3/days/{day}/walls`) and carried in the day's snapshot; see
  [Sync pipeline § The wall settings](sync-pipeline.md#the-wall-settings).
- `attendance`, if present, must be `"console"` or `"desks"`, and `scoreEntry`,
  if present, must be `"console"` or `"links"`.
- `livePush`, if present, must be `true` or `false`. `false` makes every
  sync and Live/Hide publish to GitHub alone; absent or `true` leaves live
  push to Cloud Run's environment. Normally written by Control Center's
  **Sync method** switch, not by hand.
- Facility names must be unique within a day.
- At least one event, each with at least one day.

If unsure whether an edit is valid before committing, check `GET
/v3/diagnostics/sync` (`X-Sync-Secret` header or an operator token; Control Center's
**Check connection** shows the same) after committing — it reports which
config revision is actually live, and whether the service fell back to its
bundled seed because the commit failed validation.

## Sheet IDs are effectively public

`event-data` is public (GitHub Pages requires it on the free plan), so this
file publishes every registered facility spreadsheet's ID. An ID alone opens
nothing: a facility workbook's **General access** is **Restricted**, shared by
name with its staff and with the API's service account, which is how
`sage-tools-api` reads it (see
[Event attendance § Reading the workbook](event-attendance.md#reading-the-workbook)).
The published snapshots already contain everything on the synced tabs. A
workbook left as *Anyone with the link* (an older event's) is open to anyone
who reads its ID here, every tab of it, so set it to Restricted, and never keep
private notes in an extra tab of a workbook that is still link-shared.

---
**Full reference:** `event-data/config/README.md` (this page is a condensed version).
**Related:** [Adding a new event](adding-a-new-event.md), [sync pipeline](sync-pipeline.md).
