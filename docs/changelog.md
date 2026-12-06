# Changelog

What changed in these docs, release by release. The other pages describe the
system as it is; the history of how the docs got there lives here.

## How the docs are versioned

The docs carry a version, `MAJOR.MINOR.PATCH`, shown in the footer of every page.
What a reader would notice decides which number goes up:

| Bump | When | Examples |
| --- | --- | --- |
| **MAJOR** | A page or nav section is removed, renamed or moved, so a bookmark or a link from another repo stops working. | Splitting a tab in two; deleting a page and sharing its content out. |
| **MINOR** | Something new to read: a new page or section, a page updated for a change in the product, or a new spec or a spec moving status folder. | A features page for a new tool; a feature's new behaviour; a spec moving to `implemented/`. |
| **PATCH** | A correction that changes nothing in the product: a wrong fact, a broken link, a typo, clearer wording. | Fixing a menu name; repointing a link. |

A spec's URL includes its status folder, so a status move is MINOR, not MAJOR.
Cite specs by filename, as the [Specs index](specs/README.md#citing-a-spec)
describes, and a status move breaks nothing.

### Releasing a version

Every change that reaches `main` carries its version, in the same commit (or the
last commit of its pull request):

1. Add an entry at the top of this page: `## [x.y.z] — YYYY-MM-DD`, dated in Manila
   time. A pull request with several changes gets one entry, with the largest bump
   among them.
2. Set the same version in `mkdocs.yml`'s `copyright` line.

The deploy workflow refuses to publish when the two disagree.

An entry groups its lines under **Added**, **Changed**, **Removed** and **Fixed**.
**History** records facts taken out of the pages because they describe the past
rather than the system: renames, earlier versions, measurements of a design that
has been replaced.

---

## [2.149.0] — 2026-12-06

### Changed

- [Calculator team format](specs/not-started/calculator-team-format-spec.md): checked against the Pampanga
  Inter-Club. Its three divisions as played (§1.1), what the model gives for each (§4), and the open questions Q11–Q14:
  a second round robin, a partial round robin, a gap before each playoff round, and what **Save image** and
  **Copy text** share for a team plan (§7.5). Dry-run again at the current calculator: E15's anchor moved, the other
  28 unchanged, the 9 tests pass.
- [Team Tournament Master](specs/not-started/team-tournament-master-spec.md): §2.3, what the hand-built Pampanga
  workbooks got wrong, with a verify check for each; a decider is a `_TB` row; rosters of two players per pair,
  entered pair by pair; per-division inputs, partial and second round robins, and the gap between playoff rounds (§4);
  the formula-load audit as a design principle; a Pampanga verify scenario; open questions Q6–Q8.
- [Ranking rules](specs/not-started/ranking-rules-spec.md) §2.3: only the Dual Meet Master ranks (`SORTBYWINS`);
  a standard workbook ranks nothing, and a team workbook's later playoff slots fill by formula. Open questions D7–D8:
  head-to-head quotient for standard events, the owner's order.

---

## [2.148.0] — 2026-12-06

### Changed

- [Team workbook](features/team-workbook.md): matchups of several matches (`display.pairs`), the adapted copies
  that stand in for a master (Millennium, Ladies' Dink, Pampanga), Pampanga's named playoff slots in
  `Standings` column N and what typing a slot does, and the team code, `bracket` and `division` formats.
- [event-data config](technical/event-data-config.md): `teamRanking: "inter-club"` with the Choice, Select and
  Prime rules, typed slot wins, and the Hub and Control Center features it turns on.
- [Build the workbooks](usage/build-the-workbooks.md), [Rehearse](usage/rehearse.md) and
  [Run the day](usage/run-the-day.md): the Pampanga workbook shape, playoff slot placeholders and the hold
  order, **Check in team**, the crowd walls, the Walls cards and Bracket progress.
- [Event spec template](specs/event-spec-template.md): questions for venue screens, title artwork and the
  organiser's logo; the [Team] facts and `events.json` keys for divisions, Round 2, slots, `teamRanking`,
  `pointMeasure` and `display.teamLogos`.
- [Ranking rules](specs/not-started/ranking-rules-spec.md): revised against the inter-club rankers, `pointMeasure`,
  the hold order and typed slots, with three new presets and rules (`muWon`, `matchPoints`, `measure`,
  `h2hMatchups`), the `inter-club` numbers source, and a division form of `ranking` (a list per division plus a `default`),
  decided as D6.
- [Team Tournament Master](specs/not-started/team-tournament-master-spec.md) §2.1 and §4: Pampanga's matchups
  of two or three matches, divisions, the `RR2` and `TB` stages and named playoff slots.
- [Calculator team format](specs/not-started/calculator-team-format-spec.md): how the December event ran against
  its draft; a second group stage is out of scope.
- [Automated dry run](specs/not-started/automated-dry-run-spec.md): the fixture sets there are now, and the
  team and inter-club checks.

## [2.147.0] — 2026-12-06

### Changed

- [Team Tournament Master](specs/not-started/team-tournament-master-spec.md) §2.2: in a generated team workbook,
  the organiser types only the group-stage qualifiers. Every later playoff slot (semifinals, Gold, Bronze) is a
  formula that takes the winner, or Bronze's loser, at 2 match wins, keeps its placeholder until then, and has
  an override cell beside it. Q3 is answered; §4, the verify script and Phase 3 follow.

## [2.146.0] — 2026-12-06

### Fixed

- [Control Center](features/control-center.md), its [technical page](technical/control-center.md) and
  [Run the day](usage/run-the-day.md): a team day of two or more divisions has one podium per division on the
  Awards tab (**Select Team Championship**, **Prime Team Championship**), each from its own Final and Bronze
  (`buildTeamPodiums`), each with its own **Export image**.

## [2.145.0] — 2026-12-06

### Changed

- [Pampanga Inter-Club spec](specs/in-progress/pampanga-interclub-year-end-2026-spec.md) §2.2 and the
  [site engine page](technical/site-engine.md): three or more Select teams level on matches won go by **matchups
  won** before point differential.
- The same pages: a team the organiser types into a bracket's quarterfinal slot (Prime: semifinal seed) takes that
  slot's place on every table, wall and team card, whatever the ranking rules say. A slot whose name the workbook
  replaced with the team (`QF-SC5 v QF-2B`) is found by its position. Mission Control's bracket row still checks
  the typed team against the rules.

## [2.144.0] — 2026-12-06

### Fixed

- [Control Center](features/control-center.md) and the [sync pipeline page](technical/sync-pipeline.md): a live
  socket that misses its pong is replaced at once instead of waiting for the browser's late close event, the
  browser coming back online reconnects at once, and the **Live updates** line follows the connection as it
  changes (`createLiveChannel`'s `onStatus`). The attendance signal drops a dead socket the same way.
- [Control Center](features/control-center.md) and its [technical page](technical/control-center.md): the court
  dialog's **Next up** no longer offers a match that will never be played, such as a matchup's tiebreaker game once
  one side has won its other games (`courtSuggestions` applies `unneededSeriesGames`).

## [2.143.0] — 2026-12-05

### Changed

- [Tournament Hub](features/tournament-hub.md) and the [engine page](technical/site-engine.md): the Hub's Standings,
  its standings wall and Match Finder's pair and team cards keep a bracket in the workbook's order, with no rank,
  no tie and no leaders, until the bracket is settled: the workbook has filled every next-round place it feeds, or,
  with none, its matches are all played (`domain/bracket-settled.js`). Control Center still ranks live.

## [2.142.0] — 2026-12-05

### Added

- [Event attendance](features/event-attendance.md), the [desk handout](usage/desk-handout.md),
  [Event attendance (technical)](technical/event-attendance.md) and [API](technical/api.md): **Check in team** (**Check in both**
  on a pair) marks everyone on a card not yet in after a confirmation that lists them, through the new
  `POST /v3/days/{day}/facilities/{facility}/attendance-marks` (API 3.11.0, one Sheets read and one write for all of them).

### Changed

- [Event attendance (technical)](technical/event-attendance.md): after a mark the page re-reads the list once its taps have
  stopped for 2 s, not after every tap; the Sheets read quota per user is raised to 300 a minute. The desk handout
  explains *Google Sheets is busy*.

## [2.141.0] — 2026-12-05

### Changed

- [Tournament Hub](features/tournament-hub.md), [Control Center](features/control-center.md) and the
  [engine page](technical/site-engine.md): a pair's summary card in Match Finder links back to Standings
  (**See *category* in Standings ›**), which opens on the pair's category with its round-robin row ringed.

## [2.140.0] — 2026-12-05

### Changed

- [Schedule board](features/schedule-board.md), [Tournament Hub](features/tournament-hub.md) and the
  [engine page](technical/site-engine.md): the match number is a dark corner tab on the schedule board's cards and
  its wall, as on Match Finder's tickets (a dark chip on paper and on the operator board's halves), and leads the
  live wall's court cards, large and white on dark.

## [2.139.0] — 2026-12-05

### Changed

- [Tournament Hub](features/tournament-hub.md) and its [engine page](technical/site-engine.md): a Select table, the
  standings wall's Select tables and a Select team's summary card have no matchups won–lost (MU) column, since Select
  ranks by matches won.
- [Control Center](features/control-center.md) and the [engine page](technical/site-engine.md): at the Pampanga
  Inter-Club a team's Standings row opens the team in Match Finder with its summary card, and the card's rank block and
  Progression rows open Standings again, as on the Hub.

## [2.138.0] — 2026-12-05

### Changed

- [Tournament Hub](features/tournament-hub.md), its [engine page](technical/site-engine.md) and the Pampanga Inter-Club
  [spec](specs/in-progress/pampanga-interclub-year-end-2026-spec.md) §2.2 (Q30): a Select bracket ranks by matches won
  first, then head-to-head for two (point differential while they have not met) and point differential for three or
  more. Choice keeps matchups won first.

## [2.137.0] — 2026-12-05

### Changed

- [Control Center](features/control-center.md#live-matches) and its [technical page](technical/control-center.md#attendance-marks):
  a team event's Live Matches rows mark who is not in yet (the greyed names and the **N not in** chip), as the
  operator schedule board does.

## [2.136.0] — 2026-12-05

### Changed

- [Tournament Hub](features/tournament-hub.md#at-the-venue-the-crowd-walls-team-events) and its [engine page](technical/site-engine.md): the
  Hub's bracket tables and the standings wall list the teams in rank order without rank numbers (the wall has no
  **#** column); Control Center still shows them.

## [2.135.0] — 2026-12-05

### Changed

- [Tournament Hub](features/tournament-hub.md): in an inter-club bracket still being played, two teams level on
  matchups won that have not met yet are ordered by matches won across the bracket, then point differential, instead
  of keeping their sheet order; once they have met, their head-to-head matchup decides as before, so a finished
  bracket ranks the same ([technical](technical/site-engine.md)). The Pampanga Inter-Club
  [spec](specs/in-progress/pampanga-interclub-year-end-2026-spec.md) §2 and §5.4 say so.

## [2.134.0] — 2026-12-01

### Changed

- [Tournament Hub](features/tournament-hub.md): an event can name its organiser in the bar beside its title graphic,
  **Organized by:** and its logo (above the date and venue on a phone, after them on a computer, left out where a
  computer's bar has no room), and on the crowd walls' headers before the day; the bar and headers keep their
  height. The Inter-Club names Daily Rally, and its footer now carries Dr. Daily's badge alone
  ([technical](technical/site-engine.md)).
- [Schedule board](features/schedule-board.md): the Inter-Club's crowd wall shows the same at the end of its
  header's first row, from 1280 px wide ([technical](technical/schedule-board.md)).

## [2.133.0] — 2026-12-01

### Changed

- [Schedule board](features/schedule-board.md): at the Inter-Club the board's header looks like the Hub's bar on a
  computer (the S.A.G.E. logo, the title graphic, the cream with an orange rule), kept full height when folded; the
  crowd wall's header reads **Schedule** and the courts it shows; the 49"/29" court split (1–12, 13–18)
  ([technical](technical/schedule-board.md)).
- [Tournament Hub](features/tournament-hub.md): the crowd walls' headers the same way, and the standings wall's reads
  **Standings** then its stage ([technical](technical/site-engine.md)).

## [2.132.0] — 2026-12-01

### Changed

- [Tournament Hub](features/tournament-hub.md): the Pampanga Inter-Club's Hub shows no QR panel, and its title
  graphic takes the full width; the hub board's render still reads the QR from the page.

## [2.131.0] — 2026-12-01

### Changed

- [Tournament Hub](features/tournament-hub.md): every row of a team event's Standings table is the same height: a
  name stops at two lines (three on a phone) with … past them, and Advances and Tied are a bar down the row's left
  edge with a key under the table, not a pill on a line of its own; the same in
  [Control Center](features/control-center.md) ([technical](technical/site-engine.md)).
- [Tournament Hub](features/tournament-hub.md): the standings wall's key to its columns sits at the top, under the
  title, above the tables ([technical](technical/site-engine.md)).

## [2.130.0] — 2026-12-01

### Changed

- [Tournament Hub](features/tournament-hub.md): a Prime team's pairs in Match Finder are its WD and MD alone, with no
  XD decider line; a decider's players still find it by name ([technical](technical/site-engine.md)).

## [2.129.0] — 2026-12-01

### Changed

- [Tournament Hub](features/tournament-hub.md): in a team event's Match Finder result, the team's name on a
  player's roster opens that team, and a teammate's name opens that player, in Control Center too
  ([technical](technical/control-center.md)).

## [2.128.0] — 2026-12-01

### Changed

- [Tournament Hub](features/tournament-hub.md): an inter-club event's Standings key names the open division's
  columns only: Select's has no Pts, Prime's has Pts and no M ([technical](technical/site-engine.md)).

## [2.127.0] — 2026-12-01

### Changed

- [Tournament Hub](features/tournament-hub.md): an inter-club event's Standings key (what MU, M, PD and Pts mean)
  sits above the bracket tables, not below them ([technical](technical/site-engine.md)).

## [2.126.0] — 2026-12-01

### Added

- [Printables](usage/printables.md#the-hub-boards-qr-panel): an event can have its own hub board, in its colours,
  with its title graphic, its organiser's logo, its own Hub screenshots (invented names only) and its own wording;
  the Pampanga Inter-Club's is the first ([technical](technical/adding-a-new-event.md)).

## [2.125.0] — 2026-12-01

### Changed

- [Control Center](features/control-center.md): the **Schedule wall** card's ◀ and ▶ wait for the presses to stop:
  each press moves the card at once, and the walls move once, about 2 s after the last press
  ([technical](technical/site-engine.md)).

## [2.124.0] — 2026-12-01

### Changed

- [Tournament Hub](features/tournament-hub.md): on a day of two divisions
  (the Pampanga Inter-Club's Day 2) the bar ends with a **Select | Prime** row, and Match Finder, Standings and
  Teams show the division it picks; the search still covers both and opens the team's division; suggestions name a
  team's division ("Select · Bracket A", "Prime"); Live Matches' rows carry a division chip; and a team's name drops
  its own division ("Bangers Team 1 (Prime)" reads "Bangers Team 1") on the Hub and its walls.
- [Schedule board](features/schedule-board.md): on a day of two divisions a team's name drops its own division too,
  every match carrying its division's chip ([technical](technical/schedule-board.md)). Control Center, the scorer
  page and the attendance desk keep the workbook's names.
- [Site engine](technical/site-engine.md): `domain/team-division-view.js`; `createTeams`' `divisionBar`,
  `divisionChips` and `onViewChange`; `createHubBar`'s `divisionsEl`. A word bracket reads "Prime", not "Bracket
  Prime", in Match Finder and the Teams tab, Control Center's too.
- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): §6.6, the Hub's
  division row.

## [2.123.3] — 2026-11-30

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): the workbooks'
  state brought up to date. §4.2 says how `MatchUps` picks each pair's players (column N's roster codes, column O's
  names); both workbooks have every matchup's codes typed in roster order (Prime's XD decider rows left for the
  desk) and hold no test data: no scores, no `Court Control` matches, Day 1's slots back at their placeholders.
  What is left in them is Prime's tiebreaker match and live sync (§4.2, §4.4, §7.2, §7.15).

## [2.123.2] — 2026-11-30

### Fixed

- [Schedule board](technical/schedule-board.md#print-pdf-export): printed sheets cut the day by height, not by a fixed
  15 time slots. A team matchup's card is a line taller than a pair's, so Pampanga Day 2's sheets of 12 matchup rows
  ran past the page and printed their last row on a sheet of its own (12 pages for "page 1 of 10").

## [2.123.0] — 2026-11-30

### Changed

- [Tournament Hub](features/tournament-hub.md): the bar shows a banner's title graphic on a cream strip (the Pampanga
  Inter-Club); a refresh changes only what changed. The crowd walls: the live wall's court on a dark **Court** tile;
  the standings wall's type fitted to the screen with no name cut off or wrapped and every number in its column, a key
  to the columns, and Gold and Bronze in their medal colours.
- [Schedule board](features/schedule-board.md): the operator board shows each side's players; the crowd wall is one
  link, each screen picking its courts in the board's **Courts** filter.
- [Control Center](features/control-center.md): **Wall screens** lists one schedule wall link.
- [Site engine](technical/site-engine.md): `views/morph.js`, `views/wall-fit.js`, the bar's title graphic, the wall
  tables' column groups and `wallScreenLinks`' one schedule link. [Schedule board (technical)](technical/schedule-board.md):
  the operator board's players, the wall's court filter and redrawing in place.

## [2.122.1] — 2026-11-30

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): status brought
  up to date. Phases 1 to 12 are merged to `main` in every repo, `sage-tools-api` 3.10.0 first; the team names and
  rosters are in both workbooks (§4, §4.2, §4.4), and what is left is `qr.png`, Day 2's lineups and Prime's
  tiebreaker match, Day 1's dry-run data, live sync and Phase 13.

## [2.122.0] — 2026-11-30

### Added

- [Event data config](technical/event-data-config.md): `display.teamLogos`, a team event's logo per team code, each
  path in the event's own folder. [Site engine](technical/site-engine.md): `EventConfig.teamLogos`,
  `teamMarkOf`'s logos, `.team-logo`, and the logos on the Hub's walls. [Tournament Hub](features/tournament-hub.md),
  [Schedule board](features/schedule-board.md), [Schedule board (technical)](technical/schedule-board.md) and
  [Register and build the site](usage/register-and-build-the-site.md): a team's logo in front of its name.

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): Phase 12 built,
  a logo per team code rather than per club (§5.7, §7.14); Q29 answered, so no question is open, and the
  workbooks' `club` column is no longer needed.

## [2.121.0] — 2026-11-30

### Changed

- [Tournament Hub](features/tournament-hub.md): a crowd wall's link takes `&day=`, so a day's walls can be
  rehearsed before its date. [Control Center](features/control-center.md): the Wall screens tile adds it to the
  two Hub walls for any day but today. [Site engine](technical/site-engine.md): `wallDayIndex` and
  `wallScreenLinks`' `pinDay`.
- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): the status line
  brought up to date (Phases 7–11 pushed to the branch; nothing merged; the logo files are in) and §6.1's
  `&day=` on the Hub walls.

## [2.120.0] — 2026-11-30

### Added

- [API](technical/api.md) and [Sync pipeline](technical/sync-pipeline.md): `GET` and `PUT /v3/days/{day}/walls`,
  a day's wall settings in `events.json`, republished with the day's snapshot as `walls` beside `isLive`
  (`sage-tools-api` 3.10.0). [Event data config](technical/event-data-config.md): the `walls` key.
- [Control Center](features/control-center.md): Mission Control's **Schedule wall** card (◀, ▶, Hold, Auto) and
  **Standings TV** card (Auto or a view, a row per half on Day 2); Bracket progress follows the setting.
- [Tournament Hub](features/tournament-hub.md) and [Schedule board](features/schedule-board.md): the walls follow
  those cards; a link's fixed view or slot still wins.
- [Site engine](technical/site-engine.md): `wallStandingsPlan`'s `walls`, `standingsTvRows`, `wallKeyOf`,
  `scheduleWallState`, `stepSlot`, `holdSlot` (Pampanga Inter-Club Phase 11).

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): Phase 11 built.

## [2.119.0] — 2026-11-30

### Added

- [Control Center](features/control-center.md): at the Pampanga Inter-Club, Live Matches in two columns (courts
  1–9 beside 10–18) on a wide screen; Standings with the Hub's round or division tabs and dropdown, and on a phone
  the last column **PD · Q**; Mission Control's **Wall screens** tile (the day's crowd and operator-board links)
  and **Bracket progress** card (a row per bracket of the round the standings TV shows, who won, the slot to type
  them into, **Done**, **Tied**).
- [Site engine](technical/site-engine.md): `domain/bracket-progress.js`, `renderLiveMatches`' `columns`
  option, the stacked quotient (`.gt-q-sub`, `.gt-q-col`) and `team-stages.js`'s `slotsNamed` export
  (Pampanga Inter-Club Phase 10).

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): Phase 10 built.

## [2.118.2] — 2026-11-30

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): the Hub's title is
  the title graphic, and the Daily Rally badge is in; only `qr.png` is still to come.

## [2.118.1] — 2026-11-30

### Fixed

- [Tournament Hub](features/tournament-hub.md) and [Site engine](technical/site-engine.md): an event on point
  differential (the Pampanga Inter-Club) gives each side's PD under its name on a matchup card, not its
  quotient; Control Center gives both.

## [2.118.0] — 2026-11-30

### Added

- [Tournament Hub](features/tournament-hub.md): the crowd walls, `?wall=live` (every court in two columns,
  face-off cards) and `?wall=standings` (Day 1 Round 1 → Round 2 → Playoffs tree by itself, Day 2 a half per
  division, each on its own), and the links that fix a view.
- [Site engine](technical/site-engine.md): `mountWall` in `apps/hub.js`, `domain/team-wall.js`,
  `views/hub-wall.js`, `css/hub-wall.css` (Pampanga Inter-Club Phase 9).

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): Phase 9 built.

## [2.117.0] — 2026-11-30

### Added

- [Tournament Hub](features/tournament-hub.md): the Pampanga Inter-Club's Standings in tabs (Round 1 · Round 2 ·
  Playoffs, or Select · Prime) with a dropdown, one bracket with where its teams go and its matchups, rows that
  open the team; Match Finder's team summary card with its pairs, status, rank and Progression, and links back
  into Standings.
- [Site engine](technical/site-engine.md): `domain/team-stages.js` (a day's shape, the stage in play, where a
  bracket feeds, a team's path), `views/team-summary.js`, `teamStandingsTabsHTML` and the new `createTeams`
  options (Pampanga Inter-Club Phase 8).

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): Phase 8 built.

## [2.116.1] — 2026-11-30

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): Phase 7 built (the
  Hub, the desk page and the scorer page); Phases 3 to 6 pushed to the branch.

## [2.116.0] — 2026-11-30

### Added

- [Site engine](technical/site-engine.md): `domain/tiebreakers.js`, a tiebreaker match not needed while its slots
  are placeholders (the model, progress, the board, the cards, the score dialog), to 7 for the score dialog, its
  Tiebreaker stage and TBD sides; a team event's Gold and Bronze as podium matches; a Prime decider judged as a
  full match (Pampanga Inter-Club Phase 6).
- [Sync pipeline](technical/sync-pipeline.md): the completion stamp's tiebreaker-match rule (`sage-tools-api`
  3.9.1).
- [Schedule board](features/schedule-board.md), [Score entry](features/score-entry.md) and
  [Tournament Hub](features/tournament-hub.md): tiebreaker matches.

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): Phase 6 built.

## [2.115.0] — 2026-11-30

### Added

- [Site engine](technical/site-engine.md): Prime's records (the decider counting for the matchup and its match
  points, never for PF, PA or PD), `rankPrime`, the Prime table (MU, Pts, PF, PA, PD), a word bracket named by
  itself, and the **XD decider** label on cards and Live Matches (Pampanga Inter-Club Phase 5).
- [Tournament Hub](features/tournament-hub.md): Prime's matchup, table and ranking.

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): Phase 5 built.

## [2.114.0] — 2026-11-30

### Added

- [Site engine](technical/site-engine.md): `domain/team-rounds.js` and `model.team.round2`, a second round
  robin's brackets, seats and semifinal slots; Round 1 and Round 2 apart in Standings (Pampanga Inter-Club
  Phase 4).
- [Tournament Hub](features/tournament-hub.md): a second round robin's Standings.

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): Phase 4 built.

## [2.113.0] — 2026-11-30

### Added

- [Site engine](technical/site-engine.md): `domain/team-divisions.js` (a team's and a placeholder's
  division from `STANDINGSCSV`'s `division`), `domain/team-ranking.js` (bracket records from matchups,
  match points, the inter-club ranking, the point measure), `EventConfig.pointMeasure` and
  `teamRanking`, the inter-club bracket table (MU, M, PF, PA, PD) and its key, PD in place of the quotient
  for an event on the differential, and Control Center's both measures (Pampanga Inter-Club Phase 3).
- [Tournament Hub](features/tournament-hub.md) and [Control Center](features/control-center.md): an
  inter-club event's tables and ranking; point differential.
- [Event data config](technical/event-data-config.md): `teamRanking`.

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): Phase 3 built.

## [2.112.0] — 2026-11-30

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md) moves from
  `not-started/` to `in-progress/`: Phases 1 and 2 are built and pushed to the branch `pampanga-interclub-2026`.
  The whole spec is now built on that one branch in each repo it touches, Phases 1 and 2 included, and merged
  once at the end; live sync is set up after the merge.

## [2.111.0] — 2026-11-30

### Added

- [Schedule board](features/schedule-board.md) and its [technical page](technical/schedule-board.md): two modes
  set in the link. `?halves=1`, the operator board: the courts in two halves on one screen, scrolling together,
  the slot in play outlined and kept in view, **Back to now**, and a not-checked-in dot in the staff view.
  `?wall=1`, the crowd wall: the slot in play and the next three in type sized from the screen, live and
  **Final** colours, `&slot=` to hold it. Both follow the play, never the clock (`domain/slot-window.js`).
- [Site engine](technical/site-engine.md): `slot-window` in the list of domain modules.

## [2.110.0] — 2026-11-30

### Added

- [Event data config](technical/event-data-config.md): three team-event settings, `pointMeasure`
  (`"differential"` or `"quotient"`), `round2` (the Round 1 brackets feeding each Round 2 bracket) and
  `divisions` (a colour per division).

### Changed

- [Schedule board](features/schedule-board.md) and its [technical page](technical/schedule-board.md): a
  second round of brackets has its own colours and chips (**R2 1** …), a tiebreaker match reads
  **Tiebreaker**, and an event with divisions marks every card with its division's colour, a stripe and a
  chip (**Select · A**, **Prime**), on screen and on paper; a Prime XD decider reads **XD decider**, and
  **Not needed** once its matchup ends 2–0.
- [Site engine](technical/site-engine.md): `bracketKeyOf` reads a bracket named by a capitalised word
  (`Prime`); `EventConfig` carries `round2` and `divisionColors`; the board's rows carry `division` and
  `divisionLabel`, and its categories `R2-<n>` and `TB`.

## [2.109.0] — 2026-11-30

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): §4.2 and §4.4
  describe the two workbooks as they are, both now built to the workbook contract: how they work (the `SCHEDULE`
  grid, the readouts that stack all 18 courts, the slots typed in `Standings`), each day's matchups, match numbers,
  slots and placeholders, `STANDINGSCSV`'s columns, and what is left in each (Day 2's rosters and Prime's tiebreaker
  match, the team names, the club codes, Day 1's dry-run data). §4 gives both workbooks' sheet IDs. A note at the
  top: the event uses point differential wherever another uses the quotient. §4.1 says `STANDINGSCSV` has one row
  per team and an extra column is ignored. Phase 1 lists every `display.pairs` and `display.seedLabels` entry; the
  briefing describes a fixture's shape and how it is removed before a commit; the people's tasks and the dry run
  follow the workbooks' state. Q18 is answered, with the team codes (no hyphen), Day 2's Select slot names and the
  point measure. The schedule walls follow the play, the earliest slot with a match not yet played, instead of
  the clock, and Mission Control's new Schedule wall card moves both (◀, ▶, Hold, Auto) through Phase 11, now the
  wall overrides: one `walls` setting per day in `events.json`, carried in the snapshot, set by
  `PUT /v3/days/{day}/walls`; `&slot=` is the backup link. §6.5 describes Control Center on a phone: the new
  Mission Control cards after Scorer links, Wall screens in Pages and tools, and Standings' PD · Q column.

## [2.108.0] — 2026-11-29

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md): §7's phases are
  reordered by what depends on what and by the owner's priority, the schedule board first so each day's schedule
  can be printed to PDF early, and each is now a brief an implementer can build from without other context: a
  briefing (the repos, what to read first, the rules, the dependencies), the people's tasks, and for every phase
  its goal, what to build, the tests to write first, the checks and the docs. Thirteen phases: the event and the
  print-ready board, the board's operator and wall modes, the engine (divisions and rankings, Round 2, Prime,
  tiebreaker matches), the Hub and staff pages, the Hub's Standings and Match Finder, the crowd walls, Control
  Center, the Standings TV override, club logos and the dry run. New `events.json` settings: `round2`,
  `divisions`, `teamRanking` and `pointMeasure`. The event's title is "Pampanga Pickleball Club Inter-Club
  Tournament Year-End 2026".

## [2.107.0] — 2026-11-29

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md) gains §6.6, Day 2
  on the same screens: a colour for each division (Select slate blue, Prime maroon) on every match, courts mixed as
  the workbook schedules them, Prime's XD decider shown until it is needed or not, the standings wall as two
  independent halves each with its own override, and the Hub's Standings tabs following the day (divisions on
  Day 2). §4.4 records the Day 2 workbook's first read (still a copy of Day 1) and what it needs; §4.2 brings the
  Day 1 workbook's findings up to date, including the `bracket` header both workbooks now spell `Acket`; the
  Round 2 placeholders are `RR2-A` … `RR2-N`, as the workbook now has them.

## [2.106.0] — 2026-11-29

### Changed

- [Pampanga Inter-Club Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md) gains §6, the
  screens: every screen at the venue and the desk with its link, the crowd screens (the schedule across two
  ultrawides, the live matches wall with players prominent, the standings wall moving from Round 1 to Round 2 to a
  playoffs tree, with PF and PA), the operator board in two halves, Live Matches in two columns, Mission Control's
  Wall screens tile, Standings TV override and Bracket progress card, and on the Hub the team summary card on team
  and player searches with its Progression, round tabs with a bracket dropdown in Standings, and links between
  Standings and Match Finder both ways. A new event setting, `pointMeasure`, picks point differential or quotient on
  the public pages; Control Center shows both. The phases grow to twelve, the screen work in the owner's order.

## [2.105.0] — 2026-11-29

### Added

- [Pampanga Pickleball Club Inter-Club Tournament, Year-End 2026](specs/in-progress/pampanga-interclub-year-end-2026-spec.md),
  in `not-started/`: the event (5–6 December 2026, Pampanga Pickleball Center, 18 courts, one workbook per day), the
  Choice, Select and Prime divisions' formats, rankings and scoring, the workbook contract the site is built against
  before the workbooks exist, the Day 1 workbook's first read and the fixes it needs, the labels, what the team
  engine does not do yet (a second round robin, Prime's counting decider, tiebreaker matches, club logos), the seven
  build phases, and the two questions still open.

## [2.104.0] — 2026-11-24

### Changed

- [Bracket Generator](features/bracket-generator.md) and its
  [technical page](technical/bracket-generator.md#the-images-title): the exported image never cuts the category
  title off with an ellipsis. It shrinks from 38px to as little as 28px to fit one line, and a title too long even
  then takes two lines, split where they come out most even.

## [2.103.2] — 2026-11-24

### Changed

- [The Ultimate Generation Cup 2026](specs/in-progress/ultimate-generation-cup-2026-spec.md) status: the QR image,
  live sync, both days' player names and the workbook checks are done; Day 1 has 162 matches. Left: the dry run,
  the QR panel print and the event.

## [2.103.1] — 2026-11-24

### Changed

- [The Ultimate Generation Cup 2026](specs/in-progress/ultimate-generation-cup-2026-spec.md) §3: Day 1's women's
  doubles is `IWD`, Intermediate Women's Doubles (the division `I`, Intermediate), 8 pairs in two brackets of 4;
  `LIXD` is 8 pairs (4, 4), `AMD` 5, and Day 1 84 pairs.

## [2.103.0] — 2026-11-24

### Changed

- [Tournament Hub](features/tournament-hub.md), [Control Center](features/control-center.md) and the
  [site engine](technical/site-engine.md#the-bar-the-banner-folds-into): on a phone the bar is two rows, the whole title
  (kept on one line, smaller where it must be, down to 13px) over a full-width menu button, with a day pill beside it at
  a multi-day event. Control Center's bar on a computer is two rows too; the Hub's stays one slim row. The bar's
  height is measured into `--hub-bar-h`, which everything under it reads.
- [Tournament Hub](features/tournament-hub.md) and [Control Center](features/control-center.md): a multi-day
  event opens on a day straight away (the one picked last time, else today's, else the nearest), from the new
  `domain/initial-day.js` ([site engine](technical/site-engine.md)); Control Center keeps the last day per event.
- [Rehearse](usage/rehearse.md): the bar and opening-day checks.

## [2.102.0] — 2026-11-23

### Changed

- [Site engine](technical/site-engine.md): with the bar on, a computer's Standings category heads keep `top:0`, since
  each column scrolls by itself; the bar's 54px offset is for heads pinned to the screen.
- [The Ultimate Generation Cup 2026](specs/in-progress/ultimate-generation-cup-2026-spec.md) §3.4: the board's
  Novice and Low Intermediate colours are one shade deeper, so those cells and their stripes stand out from the page.

## [2.101.2] — 2026-11-23

### Changed

- [The Ultimate Generation Cup 2026](specs/in-progress/ultimate-generation-cup-2026-spec.md): Day 1's `HIMD_F_2`
  bracket link and Day 2's match numbers are in the workbooks; the QR image, the player names, live-sync setup and
  the dry run are left.

## [2.101.1] — 2026-11-23

### Changed

- [The Ultimate Generation Cup 2026](specs/in-progress/ultimate-generation-cup-2026-spec.md): all four phases
  are built and on the site's `main` (the Day picker, the board with the `events.json` entry, the Hub, the desk
  page and checklist), and `npm run verify` passes. The QR image, Day 1's `HIMD_F_2` bracket link, the player
  names, live-sync setup and the dry run are left.

## [2.101.0] — 2026-11-23

### Changed

- The schedule board has a **Day** picker. At an event with more than one day, a **Day** select in the
  board's bar switches between them, and on each event day the board opens on that day by itself; on any
  other date it opens on the day its page is set to. Pages updated:
  - [Schedule board](features/schedule-board.md): one day at a time, the picker, and which day opens;
  - [Schedule board (technical)](technical/schedule-board.md#day-picker-day): the new *Day picker* section, `?day=`
    and how the day is chosen;
  - [Site engine](technical/site-engine.md): a board whose page has `#dayfilter` reads the event's days too;
  - [Event spec template](specs/event-spec-template.md): what each day is called, and a board that changes day
    by itself.
- [The Ultimate Generation Cup 2026](specs/in-progress/ultimate-generation-cup-2026-spec.md) moves from not
  started to in progress: Phase 1, the Day picker, is committed on the site's branch `gencup`, and nothing is
  pushed yet.

## [2.100.1] — 2026-11-23

### Changed

- [The Ultimate Generation Cup 2026](specs/in-progress/ultimate-generation-cup-2026-spec.md) is built on one
  branch, `gencup`, with one commit per phase: each phase keeps its own unit tests and browser checks,
  `npm run verify` runs once after Phase 4, and the site, `event-data` and the docs are pushed together at the end,
  on the owner's yes.

## [2.100.0] — 2026-11-23

### Added

- [The Ultimate Generation Cup 2026](specs/in-progress/ultimate-generation-cup-2026-spec.md), not started: the
  Pampanga Paddle Aces' two-day standard event at Kingcourts, San Fernando (28 November Next Gen, 29 November
  Gen X), re-skinned from its pubmat. It is built in four phases, the first an engine change: every schedule
  board made from a template gets a **Day** picker, opening on the day whose date it is, so nothing is pushed
  during the event. Then the board with both days in `events.json`, the Hub, and the desk page and checklist.
  Every site edit was dry-run on 23 November; it lands on the site by 24 November.

## [2.99.0] — 2026-11-23

### Changed

- The bar the banner folds into works by hand, and Control Center has it. On a phone the Tournament Hub's banner never
  shows: the slim bar is always at the top, and its menu holds the day picker before a day is loaded (its button
  reads *Choose a day*). On a computer the banner shows with the schedule board's chevron in its corner, which folds
  it into the bar, pinned; the bar's chevron brings it back, and the browser keeps the choice. Control Center gets
  the same bar over its banner, with its event picker in the phone's menu and its own kept choice, and a row of seven
  tabs that does not fit drops the sync line and scrolls sideways. Control Center's standard and dual-meet Standings
  rows now open the pair in its Match Finder, as the Hub's do. Pages updated:
  - [Tournament Hub](features/tournament-hub.md): the bar on a phone and a computer; Control Center's rows;
  - [Control Center](features/control-center.md): the bar; a Standings row opens its pair; the pinned search box;
  - [Site engine](technical/site-engine.md): `hub-bar.js`'s new options, folding, when it shows, fitting the row,
    `css/hub-bar.css`; Control Center's `onPairSelect`; the search-results and category-chip notes;
  - [Control Center (technical)](technical/control-center.md): how the page makes the bar and opens a row's pair;
  - [Hub player experience](specs/implemented/hub-player-experience-spec.md): its Divergences record the change
    after the build.

## [2.98.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md) moves to `implemented/`: all eight steps are
  merged into the site's `main` and live. Its status line, the specs index, both folder READMEs and the nav say so.

## [2.97.1] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md): the verify run after the last step passes,
  with the accepted harness entries for steps 2 to 8; the spec's status line, its Divergences (*The verify run*) and
  the two specs indexes say so. The owner's review and the merge are what is left.

## [2.97.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md), step 8 (jump to a category in a dual
  meet's Standings), is built; it is the last step. On a phone the Tournament Hub's dual-meet Standings pin a row of
  category chips (*LI WD*, *LI MD*, *LI XD*…) under the club bar, and a tap scrolls to that category's card, just
  under the pinned row, whichever way the Hub's bar stands; the chip of the category at the top of the screen is
  highlighted as the page scrolls. The page stays whole (nothing is filtered), the category headings stop pinning
  under the row, and the row scrolls sideways when the chips do not fit. Computers, Control Center, and standard and
  team events are unchanged. The spec's Divergences section records the 6 of 96 Standings harness cases that differ
  (the `dm-index` phone ones), how the jump allows for the bar before it shows, and the rule for the highlighted chip.
  The spec stays in `in-progress/` until the verify run, the owner's review and the merge are done. Pages updated:
  - [Tournament Hub](features/tournament-hub.md): the chips, on phones;
  - [Site engine](technical/site-engine.md): the `jumpChips` option, the chips and the scroll listener.

## [2.96.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md), step 7 (a dual meet's club score
  first, and *Pairs*), is built. At a dual meet whose day is live the Tournament Hub's Match Finder opens with the
  club bar Standings opens with, both clubs, their logos and their round-robin wins (*Pickle & Friends Community
  64 vs 48 1Bataan United Picklers*), above the day's counts; here it scrolls with the page instead of pinning, and a
  search shows its results without it. The middle count reads *Pairs* at every standard and dual-meet event, Control
  Center's Match Finder included, which draws no club bar; a team event's counts (*Matches*, *Matchups*, *Teams*)
  are as before. The spec's Divergences section records the 42 of 186 `finder` harness cases that differ (the plain
  `finder` view, in text and pixels), not every one, and the bar showing in `pre` as well. Pages updated:
  - [Tournament Hub](features/tournament-hub.md): the counts, and a dual meet's club bar;
  - [Control Center](features/control-center.md): the *Pairs* label, and no club bar;
  - [Site engine](technical/site-engine.md): the `introTop` option, the club bar module and its styles.

## [2.95.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md), step 6 (a podium on a finished
  category), is built. On the Tournament Hub a category's Standings card opens with a **Podium**: gold, silver
  and bronze with the pairs' names, and under gold the final, such as *Beat Makeen Fernandez / Noelle Mercado
  11–7 in the final* (no score for a series final). It shows once the podium is certain, by the rule Control
  Center's Awards tab uses, so the two agree: a category with no bronze match shows two places, one decided by
  its round robin alone shows three with no final line, and a tied or unfinished one shows none. A dual meet's
  names are followed by the club. A team event's Standings open with the event's podium, its final line in
  points or, at an event that ranks on games, pairs won (*Beat GRL POWER 2–1*, or *37–35 on points* when the
  Final was level on games). Control Center is unchanged. The spec's Divergences section records the 17 of 96
  Standings harness cases that differ (in text as well as pixels, three of them `mid`), and the points wording
  for a Final level on games. Pages updated:
  - [Tournament Hub](features/tournament-hub.md): the podium, and the team event's;
  - [Site engine](technical/site-engine.md): the `podium` options, the podium module and its styles;
  - [Rehearse an event](usage/rehearse.md): what the dry run checks on the Hub's Standings.

## [2.94.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md), step 5 (a Standings row opens that
  pair's matches), is built. On the Tournament Hub each named round-robin row ends with a **›**, and a tap or
  click on the row, or Enter on it, opens that pair in Match Finder: the tab switches, the search box holds
  the pair and its summary card and tickets show. On a phone the page lands on the results under the pinned
  search box (leaving room for the bar when it is showing); on a computer it goes to the search box. A slot
  with no names does nothing. Standard and dual-meet events; a team event's Standings and Control Center are
  unchanged. The spec's Divergences section records the 30 of 96 Standings harness cases that differ (in text
  as well as pixels) and what was measured on the live pages. Pages updated:
  - [Tournament Hub](features/tournament-hub.md): a Standings row opens the pair;
  - [Site engine](technical/site-engine.md): the `onPairSelect` option, the `openRows` threading and the
    row's markup and styles.

## [2.93.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md), step 4 (a status pill on each
  round-robin table, and tie pills), is built. Once the day is live every round-robin table's heading carries
  a pill, **In progress · 6/10** while meetings are left and **Final** once every one is played, and a pair
  level on wins with another carries a pill under its names saying how the table placed it: **Tie · won
  head-to-head 11–5**, **3-way tie · on quotient**, or a yellow **Tied**. A team event's bracket titles carry
  the status pill, with no tie pills. Control Center's Standings draw them too, through the shared views. The
  spec's Divergences section records the 81 of 96 Standings harness cases that differ (not every one), the
  tie pill drawn without a `<br>`, and two existing team-table assertions loosened for the pill in the
  bracket title. Pages updated:
  - [Tournament Hub](features/tournament-hub.md): the status pill, the five tie pills and a team bracket's pill;
  - [Control Center](features/control-center.md): the pills in Standings;
  - [Site engine](technical/site-engine.md): the `standings-status` domain module, `pairCell`'s `after` option
    and where the pills are drawn and styled;
  - [Rehearse](usage/rehearse.md): what the dry run checks in Standings.

## [2.92.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md), step 3 (the banner that folds
  into a bar), is built. Once the Tournament Hub's banner has scrolled away, a slim bar stays pinned to the
  top with the event's logo, date and venue, and title. On a phone its button (**Match Finder ☰**) opens a menu
  of the tabs, the day picker at a multi-day event and the sync line; on a computer the same three sit in a
  row on the right, with no menu, the sync line left out below 1100 px. The spec's Divergences section records
  the 42 harness cases whose steps scroll the page and so capture the bar. Pages updated:
  - [Tournament Hub](features/tournament-hub.md): the bar, on a phone and on a computer;
  - [Site engine](technical/site-engine.md): the `hub-bar` module, its options, when it shows, what it pins
    other elements under, and `reveal.js`'s allowance for it;
  - [Rehearse](usage/rehearse.md): what the dry run checks in the bar.

## [2.91.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md), step 2 (the next match on the pair
  summary card), is built. A navy block opens the card with where and when the pair plays next: **Next match**
  with the time, court and opponent of its next unplayed match, or **Playing now** with the court while one of its
  matches is on court. Before the day goes live the card is that block alone. Control Center's card has it too.
  The spec's Divergences section records which harness cases differ. Pages updated:
  - [Tournament Hub](features/tournament-hub.md): the block, and the card before the day is live;
  - [Control Center](features/control-center.md): Match Finder's card opens with it;
  - [Site engine](technical/site-engine.md): the `pair-schedule` module, `nextMatchHTML`, the card's three
    shapes and the `.ps-next` styles;
  - [Rehearse](usage/rehearse.md): what the dry run checks in the card.

## [2.90.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md), step 1 (the search shows its results),
  is built, and the spec moves to `in-progress/`. On a phone a search closes the suggestions and the keyboard and
  scrolls to the pair's results, a team chip does the same, and a returning visit lands on its saved search.
  **Find matches** now closes its suggestions, in Control Center too. Pages updated:
  - [Tournament Hub](features/tournament-hub.md): what a player sees after a search;
  - [Control Center](features/control-center.md): **Find matches** closes the suggestions;
  - [Site engine](technical/site-engine.md): the `reveal` module, the `onSearched` option and its two
    extension-point rows.

## [2.89.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md), step 3: the folding bar shows on a
  computer too, at the owner's request. There the tabs, the day picker and the sync line sit in a right-aligned row
  instead of the ☰ menu, and the sync line is left out below 1100 px. The owner's three answers are recorded:
  - D19: a row on a computer;
  - D20: the QR panel moves down under the bar;
  - D21: the search box isn't pinned on a computer.

  A desktop mockup and desktop and multi-day behaviour tests are added. Step 5's desktop scroll leaves room for
  the bar.

## [2.88.1] — 2026-11-23

### Fixed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md): on a computer, a team chip keeps scrolling
  to the top as today (step 1), and a Standings row tap brings the search box into view (step 5); each has a
  behaviour test. Its overview table says what each step changes in Control Center and on a computer.

## [2.88.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md) is rewritten as a build guide that can
  be followed without other context. Part 1 sets out:
  - the repositories, the engine's rules and why new code goes in new modules (so each step is one push);
  - the branch and who merges;
  - the unit tests, the comparison harness and a new behaviour test file for scrolling, the bar and the menu,
    which the harness's full-page screenshots can't see;
  - the four live event pages the engine already serves, to check by hand.

  Then it gives eight steps, one push each, with exact modules, functions, markup, CSS, tests and a
  "done when". The review against the code settled what the proposals left open:
  - the bar's offset for everything already pinned on a phone;
  - where the table pill goes on a table without bracket headers, and how a best-of-3 meeting counts;
  - tie pills only for pairs that have played;
  - when a category without a bronze shows its podium, and a series final's line;
  - which existing finder members open a pair from Standings;
  - the club bar left unpinned in Match Finder;
  - the chips' labels from the event's own codes.

  Part 2 keeps the background, the owner's picks and the dropped proposals, condensed.
- [Ranking rules](specs/not-started/ranking-rules-spec.md): D3 now points at the Hub player experience's tie pills
  (step 4) rather than its dropped P13.

### Fixed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md): its scope said no event page imports
  `lib/v1`; four do (ACSO, UPAP, Ladies' Dink and Millennium), and the build now checks them. P2's bar needs no
  safe-area padding: the templates' viewport tag has no `viewport-fit=cover`.

## [2.87.0] — 2026-11-23

### Changed

- [Hub player experience](specs/implemented/hub-player-experience-spec.md) is revisited against the site at
  `b89fda5`. A new §1.3 lists what the engine has gained since the spec was written and which proposals each
  change covers in part. The pair summary card covers P3 for a pair in the playoffs, P6 and P12 for one pair,
  and P14's quotient line. The PF and PA columns cover P14, Schedule time order is P3's rule, and the
  *Categories* label is half of P15. §3's table gains a "Covered so far" column.
  - **P3** becomes a next-match block at the top of the pair summary card, rather than a second card, with
    two new decisions: D15 (show the block before the day is live) and D16 (Control Center gets it too).
  - **P14** drops the quotient line, which the card's W, L, PF, PA and Q replace.
  - P4, P6, P12 and P15 say what is already on the page, and §1.1 is measured again.
  - The pictures for P1, P3, P6, P13, P14 and P15 are taken again on today's page.
- The same spec records the owner's picks (§3): P1, P2, P3, P5, P6, P12, P14, P15 and P16
  kept; P4, P7, P8, P9, P10, P11, P13 and P17 dropped, each section marked. Three kept
  proposals are redone to the owner's notes, with new mockups:
  - **P2** keeps the banner at the top of the page and folds it into a slim bar once it
    scrolls away.
  - **P5** puts the tabs, the day picker and the sync line in a menu on that bar, in
    place of a bottom tab bar.
  - **P6** is a status pill on each round-robin bracket (*In progress · 6/10*, *Final*)
    in place of a status line and a rules line.

  The owner approved the three new designs and answered every open decision (§23),
  among them two new ones: D17 (the menu holds the tabs, the day picker and the sync
  line) and D18 (the pill shows its count). D11 brings a team event's podium into P12
  now.
- At the owner's request, **P6** also gains tie pills on the tied rows that say how each
  tie was broken: *Tie · won head-to-head 11–5* for two pairs, *3-way tie · on quotient*
  for a circle, a yellow *Tied* when nothing separates them. The mockup shows a real
  three-way tie, a real unbroken tie, and the fixture with one result flipped for the
  two-way head-to-head case, which no event has had. The owner approved them, so the
  spec is ready to build.

### Removed

- The pictures of P2's shorter banner and P5's bottom tab bar, whose designs the owner
  turned down.

## [2.86.0] — 2026-11-23

### Changed

- [Lean deploy image](specs/not-started/lean-deploy-image-spec.md) is rewritten as a runbook that can be
  followed without other context. The build trigger's inline build runs `docker build --no-cache`, which
  is why every deploy stores a new 269 MB Chromium layer. The design now:
  - turns Docker's layer cache on instead of using a hand-built base image (now the fallback): a
    `Pull cache` step, `--cache-from` the last deploy's `latest` tag, and `push --all-tags`;
  - moves the build config into the repository as `sage-tools-api/cloudbuild.yaml`;
  - clears npm's download cache in the `Dockerfile`;
  - keeps 2 deploys for a one-step rollback from the console.

  Each deploy then stores about 16 MB, two take about 383 MB, and a deploy is about 80 s faster. Two
  throwaway builds on Cloud Build show that the cache hits (§11). The spec also records:
  - the owner's decisions (§3): the owner edits the trigger in the Console, and it is built when the
    owner says so;
  - the finding that the inline config's own secrets are stale and unused;
  - the steps and their checks (§7, §8), what to do if it fails (§10), and the old config for undoing it
    (Appendix A).

### Fixed

- [Lean deploy image](specs/not-started/lean-deploy-image-spec.md): a deploy stores one image plus two
  provenance attachments that `keepCount` doesn't count, so the cleanup policy keeps the last deploy with
  `keepCount` 1 (§2.2, §2.3).

## [2.85.0] — 2026-11-22

### Changed

- [7. Rehearse](usage/rehearse.md): Match Finder's summary card and the PF and PA columns are checked; the
  attendance check meets the **Mark … not present?** dialog; a new prize-draw check (one test spin to the
  `DRAWS` tab, which cleanup deletes), and a line for it in the "Ready" checklist.
- [8. Run the day](usage/run-the-day.md): the clock on a spare screen, and a **prize draw** section.
- [Roles, access and kit](usage/before-you-start.md): a screen for the prize draw.
- [Event spec template](specs/event-spec-template.md): the owner is asked about a raffle or door-prize
  draw, and the dry run rehearses it.

## [2.84.0] — 2026-11-22

### Changed

- [Event attendance](features/event-attendance.md), [Control Center](features/control-center.md) and
  the [desk handout](usage/desk-handout.md): turning a present person's switch off asks **Mark … not
  present?** first (**Keep present** / **Mark not present**), so a stray tap can't clear a check-in and its
  time. Marking someone in never asks. **Technical:** [Event attendance § The client](technical/event-attendance.md#the-client).

## [2.83.0] — 2026-11-22

### Added

- [Tournament Hub](features/tournament-hub.md) and [Control Center](features/control-center.md): Match
  Finder's summary card above a searched pair's matches: category, round-robin rank with W, L, PF, PA and
  Q, a row per playoff round reached (opponent, time, live court or result), and a status pill.
  **Technical:** [Site engine § The pair summary](technical/site-engine.md#the-pair-summary).

## [2.82.0] — 2026-11-22

### Changed

- [Tournament Hub](features/tournament-hub.md) and [Control Center](features/control-center.md): every
  round-robin standings table shows **PF** (points for) and **PA** (points against) between L and Q, added
  up from the pair's played matches. **Technical:** [Control Center § Round Robin
  brackets](technical/control-center.md), [Site engine](technical/site-engine.md).

## [2.81.0] — 2026-11-22

### Changed

- [Tournament Hub](features/tournament-hub.md) and [Control Center](features/control-center.md): a match
  number is a dark tab in the top-left corner of each Match Finder ticket and Live Matches row (a small dark
  tab in a team match line), and each ticket carries its category beside the round. A Live Matches court
  whose match has both scores in reads **Done** (a check mark on an amber cell, names greyed); Control
  Center counts those courts apart (**2 courts in play · 1 done**) and their court cell's hint reads
  **✎ Next match**. **Technical:** [Site engine § Match numbers, categories and done
  courts](technical/site-engine.md#match-numbers-categories-and-done-courts),
  [Control Center § Court control](technical/control-center.md#court-control).

## [2.80.1] — 2026-11-22

### Fixed

- [Clock (technical)](technical/clock.md): the digits use the whole height of the stage; the dock floats over
  them rather than taking room.

## [2.80.0] — 2026-11-22

### Added

- **Features:** [Clock](features/clock.md): the full-screen wall clock, its controls, settings and the links
  that set it. **Technical:** [Clock](technical/clock.md): settings, ticking, sizing, full screen and the
  wake lock.

### Changed

- [Control Center](features/control-center.md): **Pages and tools** gains **Open clock**; every tile is drawn
  as a button, and the tiles share one row on a desktop however many there are
  ([technical](technical/control-center.md)).

## [2.79.0] — 2026-11-22

### Added

- **Features:** [Prize draw](features/prize-draw.md), Lucky Dink: how a raffle or door-prize draw is set
  up, drawn, checked and recorded. **Technical:** [Prize draw](technical/prize-draw.md): the draw rule,
  the page's state, the reel and jar, the display window and the `DRAWS` tab.
- The prize draw spec is **implemented** (both phases): it moved from `not-started/` to
  [`implemented/`](specs/implemented/prize-draw-spec.md).

### Changed

- [API](technical/api.md): the two prize-draw routes (`GET …/prize-draws`, `PUT …/prize-draws/{drawId}/spins/{spin}`),
  their exception row, `draws_layout` and `draw_conflict`, and the auth table (API 3.9.0).
- [Control Center](features/control-center.md) lists the **Open prize draw** tile
  ([technical](technical/control-center.md)); [Site engine](technical/site-engine.md) lists
  `domain/prize-draw.js`.

## [2.78.0] — 2026-11-22

### Changed

- Open Men's Doubles' code in the Tournament Calculator's presets is `OMD`, beside `OWD` and
  `OXD`, and `OPEN` is not a preset code. **Features:**
  [Tournament Calculator](features/tournament-calculator.md#categories) shows the code and what a
  CSV or saved plan carrying `OPEN` does. **Technical:**
  [Tournament Calculator](technical/tournament-calculator.md#category-presets). The
  [share-estimate spec](specs/implemented/calculator-share-estimate-spec.md)'s status line records
  the change.

### History

- Open Men's Doubles' preset code was `OPEN` until 22 November 2026 (site `937d92b`).

## [2.77.0] — 2026-11-22

### Added

- The [Prize draw (Lucky Dink)](specs/implemented/prize-draw-spec.md) spec, not started: a raffle
  and door-prize draw at `/tools/prize-draw`, headed **S.A.G.E. Lucky Dink**, with a **Reel** and a
  **Pickle Jar** (up to 300 names), on the operator's screen or in a separate display window for the
  TV. Names come from a pasted list, the day's players, who has checked in, or ticket numbers. Prizes
  have quantities, can be drawn all at once and can be reordered at any time; **Draw again** replaces a
  winner who isn't there; **Unlock** works before the first spin and **Edit list** after it. Each winner
  is fixed by SHA-256 of a random draw code, the spin and the entry, so any draw can be checked. A
  Mission Control tile opens it. Phase 2 records each winner to a `DRAWS` tab in the event's workbook
  through two new `/v3` routes. Written for a build with no other context; its rules and Phase 2's API
  code were dry-run against the site at `937d92b` and the API at `60f43a8`.

## [2.76.0] — 2026-11-22

### Changed

- The Tournament Calculator's **Share the estimate** box and its Beginner and Open presets are
  built and live. **Features:** [Tournament Calculator](features/tournament-calculator.md) gains
  **Categories** and **Sharing the estimate**. **Technical:**
  [Tournament Calculator](technical/tournament-calculator.md) gains **Sharing the estimate** and
  **Category presets**. **Usage:** [1. Plan it](usage/plan-the-event.md) has a step for sending the
  estimate to the organizer.
- The [Calculator: share the estimate, more presets](specs/implemented/calculator-share-estimate-spec.md)
  spec moves from not started to implemented (site `194a95b`).

## [2.75.0] — 2026-11-21

### Added

- The [Calculator: share the estimate, more presets](specs/implemented/calculator-share-estimate-spec.md)
  spec, not started: a **Share the estimate** box in the Tournament Calculator, with **Save image**
  and **Copy text** built from one summary of the plan, and Beginner and Open Women's and Mixed
  Doubles presets. Written for a build with no other context and dry-run against the site at
  `c68e309`.

## [2.74.0] — 2026-11-21

### Changed

- The [Mission Control layout, shared sign-in and attendance marks](specs/implemented/mission-control-layout-spec.md)
  spec moves from in progress to implemented: all three phases are on the site's `main`.

## [2.73.0] — 2026-11-21

### Changed

- Mission Control's **Pages and tools** tiles share one row on a desktop, three or four of them, and **Open
  schedule (staff view)** sits next to **Open schedule**. **Features:** [Control
  Center](features/control-center.md#mission-control). **Technical:** [Control
  Center](technical/control-center.md#narrow-screens).

## [2.72.0] — 2026-11-21

### Changed

- Mission Control's explanations under **Public site status**, **Scorer links**, **Sync method** and the CSV
  fallback sit behind an **i** beside each title, shown on hover, keyboard focus or a tap. **Features:**
  [Control Center](features/control-center.md#mission-control). **Technical:** [Control
  Center](technical/control-center.md#narrow-screens).

## [2.71.0] — 2026-11-21

### Added

- Attendance marks in Control Center: for an event with attendance, signed in, a player not checked in yet is
  greyed with an amber ring in Match Finder, Live Matches and Standings, an unplayed match says **N not in**, and
  each venue's card in Live Matches says **Still to check in N**. **Features:** [Control
  Center](features/control-center.md#who-is-not-in-yet), [Event attendance](features/event-attendance.md).
  **Technical:** [Control Center § Attendance marks](technical/control-center.md#attendance-marks), [Site
  engine](technical/site-engine.md#extension-points) (`markPlayer`, `matchNote`). **Usage:** [Run the
  day](usage/run-the-day.md).
- The schedule board's staff view, `?staff=1`: the same marks and a **Staff view · attendance** badge, only in a
  browser with a signed-in Control Center tab open, and never printed. Control Center's **Pages and tools** gains
  **Open schedule (staff view)**. **Features:** [Schedule board](features/schedule-board.md#staff-view).
  **Technical:** [Schedule board](technical/schedule-board.md#staff-view).

### Changed

- Mission Control is a set of cards: on a desktop the sync card sits beside the public-site and scorer-link
  cards, on a phone they stack. **Pages and tools** (was **Public pages**) gains an **Open scoresheet
  generator** tile that opens the generator on the selected day, and **Troubleshooting**, closed until
  opened, holds **Check connection**, **Sync method** and **Use CSV export fallback**. The sign-in hint shows
  only while signed out. **Features:** [Control Center](features/control-center.md#mission-control),
  [Scoresheet Generator](features/scoresheet-generator.md). **Technical:** [Control
  Center](technical/control-center.md#narrow-screens). **Usage:** [Run the day](usage/run-the-day.md),
  [Troubleshooting](usage/troubleshooting.md), [Register and build the
  site](usage/register-and-build-the-site.md).
- Control Center tabs in one browser share the operator's sign-in over a same-origin `BroadcastChannel`: a new
  tab picks it up from an open one, and signing out in one signs the others out. **Technical:** [Control
  Center § Shared sign-in](technical/control-center.md#shared-sign-in), [Auth](technical/auth.md).
- The [Mission Control layout spec](specs/implemented/mission-control-layout-spec.md) moves from not started to
  in progress, with a Divergences section.

## [2.70.0] — 2026-11-21

### Added

- [Mission Control layout, shared sign-in and attendance marks](specs/implemented/mission-control-layout-spec.md),
  a build spec in three phases: Mission Control as cards that use a desktop's width, with the Scoresheet
  Generator a click away and the sign-in shared between a browser's open tabs; marks on players not checked
  in yet in Match Finder, Live Matches and Standings; and the same marks in a staff view of the schedule
  board.

## [2.69.0] — 2026-11-15

### Added

- An event's own game rule, `events.json`'s optional `scoring` (`to`, `winBy`, `podiumWinBy`), which the
  score dialog checks a score against in Control Center and on the scorer page. Without it the warnings are
  as before. **Features:** [Score entry](features/score-entry.md). **Technical:** [Site engine § The scoring
  rule](technical/site-engine.md#the-scoring-rule) (`domain/scoring.js`), [Control
  Center](technical/control-center.md) (the dialog's `scoringRule` option), [events.json](technical/event-data-config.md).

### Changed

- [UPAP 3rd Annual](specs/in-progress/upap-3rd-annual-tournament-spec.md) §9 records the event's rules: to 11
  side-out, win by 1 in the eliminations, win by 2 with no cap in the final and bronze match, ends at 6.

## [2.68.0] — 2026-11-14

### Changed

- The schedule board carries the S.A.G.E. landscape logo, in white on its header bar and in its own colours
  at the top of every printed sheet. **Features:** [Schedule board](features/schedule-board.md#pdf-and-paper).
  **Technical:** [Schedule board](technical/schedule-board.md#print-pdf-export) (the two logo files, the
  `.bezel-logo` and `.print-logo` rules, the PDF button waiting for the logo).

## [2.67.0] — 2026-11-14

### Changed

- [Court Control from Control Center](specs/in-progress/control-center-court-control-spec.md) moves from `not-started/`
  to `in-progress/`: it is built and live, and the owner's real-workbook checks are left.

## [2.66.0] — 2026-11-14

### Changed

- Court control from Control Center is built, on the `court-control` branches, awaiting the owner's
  checks (K1–K6 of its spec), so the spec stays in `not-started/`. **Features:** [Control
  Center](features/control-center.md#set-match) describes Live Matches' **Set match** / **Change**
  court cell and its dialog. **Technical:** [Control Center](technical/control-center.md#court-control)
  (the `courtCell` option, the court dialog, `fixtureSetCourt`, the `courtConflict=1` fixture flag),
  [Site engine](technical/site-engine.md) (`domain/courts.js`, `views/court-dialog.js`,
  `css/court-dialog.css`, `withCourtCell`), [API](technical/api.md) (the eighteenth `/v3` route, the
  exceptions row, five new error codes) and [Sync pipeline](technical/sync-pipeline.md#court-control-writes).
  **Usage:** [Run the day](usage/run-the-day.md#the-court-rhythm) and [Rehearse](usage/rehearse.md).
  API 3.8.0.

## [2.65.0] — 2026-11-14

### Changed

- [Court Control from Control Center](specs/in-progress/control-center-court-control-spec.md) goes from an
  outline to a build spec with every decision settled, written for a no-context build. Operators only; on
  when the event's `scoreEntry` is; the court's own cell in Live Matches is the button (**✎ Set match** /
  **✎ Change**). `PUT /v3/…/courts/{court}/match`, in a new `src/courts/` folder, finds a court's row by
  the number in column B: the team and dual-meet workbooks start their courts at row 6, not 5. The
  console's side is a `courtCell` option of `views/live-matches.js`, a new `domain/courts.js` and
  `views/court-dialog.js`, so the Hub and scorer page are unchanged. The score dialog's "put the next
  match on this court" prompt is a later phase, outlined only.

## [2.64.0] — 2026-11-14

### Changed

- [Team names on scoresheets](specs/implemented/scoresheet-team-names-spec.md) moves from `in-progress/` to
  `implemented/`: the named sheets were used at Ladies' Dink on 7 November 2026. Its §8 docs are in:
  [Scoresheet Generator](features/scoresheet-generator.md) (a team event's sheets print team names),
  [Scoresheet pipeline](technical/scoresheet-pipeline.md) (`withTeamNames`, `hasTeamNames`, quoted
  fields only for named CSVs), [Printables](usage/printables.md) (print playoff sheets after seating) and
  [Site engine](technical/site-engine.md) (`domain/scoresheet-names.js`).
- [Angeles City Employees Sportsfest](specs/implemented/acso-employees-sportsfest-spec.md) moves from
  `in-progress/` to `implemented/`: the event ran on 13 November 2026, every match played and the
  facility stamped complete. Its status line records what was built and what is not confirmed (the
  venue's Hub board print).
- [Code and access protection](specs/implemented/code-and-access-protection-spec.md) moves from
  `in-progress/` to `implemented/`, as its own status line said it would once an event built after
  §9.6–§9.9 ran with a Restricted workbook: the Angeles City Employees Sportsfest did. The owner's tasks
  of §9.4 and the settings of §2, §5, §6 and §7 stay open and are listed in its status line.
- [Double round robin, best-of-3 round robin and one-bracket finals](specs/in-progress/double-round-robin-and-finals-spec.md):
  the Standard Tournament Master runs Standard Tournament Generator 1.5.0, and the UPAP 3rd Annual
  Tournament's workbook was generated from it. The owner's scored-workbook checks and the dry run are left.

## [2.63.0] — 2026-11-14

### Changed

- [Sync pipeline § Score entry](technical/sync-pipeline.md): a score save reads `SCHEDULE` as values and
  as formulas at once, and writes the "who entered it" note alongside the publish instead of after it
  (API 3.7.1).

## [2.62.0] — 2026-11-13

### Changed

- [Tournament Hub](features/tournament-hub.md): Full tree's cards are wider than the chart's, with each
  player of a pair on a line of their own, so full names show. [Site engine](technical/site-engine.md)
  names the `fullTree` option and `FULL_TREE_DIMS`.
- [Control Center](features/control-center.md): on an exported podium image a long pair of names goes onto
  two lines, in smaller type if it has to, instead of running off the picture;
  [its technical page](technical/control-center.md) describes `fitMedalNameLines`.

## [2.61.0] — 2026-11-12

### Changed

- [Calculator team format](specs/not-started/calculator-team-format-spec.md) is revised against the
  calculator as it is now, the two team events since it was written (the Millennium Invitational and
  Ladies' Dink), and a draft plan for a two-day team event on 5–6 December. The playoff starts at a
  chosen round, from a Round of 16 down to Bronze + Final straight from the standings, and always
  ends in a Bronze and a Final. A tiebreaker game, in the playoffs only or in every matchup, adds a
  slot to each matchup or round that has one. The break before the playoffs is a checkbox, ticked at
  25 minutes. **Matches on court at once** gains a hint that matches sharing a player can't share a
  slot, and a plan whose matchups leave courts idle (3 matches 2 at a time, or a group-stage
  tiebreaker) gets an alert that the group stage could run shorter than the model's estimate. Its
  worked examples reproduce all three team events' finishes (4:05, 9:00 and 9:40 PM) and the
  December draft's Choice and Select divisions (7:50 and 2:50 PM); its Prime division rests teams
  between matchups, which the model leaves to the break. The owner answered all ten of its
  questions. It is written to be built with no other context: the calculator's 29 edits by anchor,
  a nine-case unit test of `calcTeam` against those examples, the docs changes and the browser
  checks, all dry-run on a copy of the calculator.

### Fixed

- The same spec said a team plan imported by an older copy of the calculator reports "no categories
  found". It imports as a standard plan and keeps the categories on screen.
- The same spec reused the after-10 PM alert unchanged, whose *one more court* figure is the
  standard format's arithmetic. For a team plan it now suggests the courts of one more lane, worked
  out with the team model.

## [2.60.0] — 2026-11-12

### Changed

- [Ladies' Dink 1st Club Tournament](specs/implemented/ladies-dink-club-tournament-spec.md) moves
  from **In progress** to **Implemented**: the event ran on 7 November 2026 and the facility was
  stamped complete; its pages are archived with live push off. The dry run and the workbook's
  Restricted sharing stay unconfirmed in its status.
- [After the event](usage/after-the-event.md) gains **Archive the event's pages, later**: moving the
  folder breaks the old address, so the short link the QR code opens is pointed at the new one the
  same day. Live push off now names the desk page too.

### Fixed

- [Control Center](technical/control-center.md) describes the console as built on the site engine.
  Its Standings, Match Finder, Teams tab, facility progress, Awards and team sections named functions
  the console no longer has; they now name the engine's (`createStandings`, `createFinder`,
  `createTeams`, `stageTablesHTML`, `buildPodiums(model)` and the rest) and say what stays in the
  page. The tab row has up to seven tabs, Awards is the second, and the page loads `qrcode-generator`
  from cdnjs for **Show QR**.
- [Event registry schema](technical/event-data-config.md): `type` is read by every engine page and,
  for rosters, by `sage-tools-api`; `archived` also turns score entry off in the API; `date` drives
  go-live, progress and both link kinds; facility workbooks are Restricted, so a published sheet ID
  opens nothing.
- [API](technical/api.md): thirteen of the seventeen `/v3` routes have a frozen twin, not sixteen; the
  people list takes a desk token too, as [Auth](technical/auth.md) now says.
- [Sync pipeline](technical/sync-pipeline.md): the site's copy of the completion rules is the engine's
  `lib/v1/domain/` with its parity test; a day's trigger runtime matches the measurements (50–60
  minutes, 105 at PickleDrive); the SAGE menu lists **Open Bracket Generator**; score entry's own
  `SheetsClient` and the lazy scoresheet import ([Scoresheet pipeline](technical/scoresheet-pipeline.md))
  are in `src/app.mjs`; `live` diagnostics carry `switch` and `active` (also
  [Deployment](technical/deployment.md)).
- [Architecture](technical/architecture.md) names `sage-docs` and the `AttendanceSignals` port.
- [Site engine](technical/site-engine.md)'s layout lists every module.
- [Schedule board](technical/schedule-board.md): a card's fourth state, **not needed**, and where its
  stage regexes live.
- Finished events' paths point at `events/archives/` in [Adding a new
  event](technical/adding-a-new-event.md), [Event attendance](technical/event-attendance.md) and the
  [implemented specs' index](specs/implemented/README.md).
- The changelog's links to the Ladies' Dink spec point at `implemented/`.

---

## [2.59.0] — 2026-11-12

### Added

- [Ranking rules](specs/not-started/ranking-rules-spec.md), a not-started spec: an event's
  standings ordered by a list of named rules in `events.json`, with blocks by group size and an
  optional restart, applied to each tied group in turn. The standard, `"points"` and `"games"`
  rankers become presets with parity tests. Display only. Its decisions are taken; it has no
  build date.

---

## [2.58.0] — 2026-11-12

### Added

- The [event spec template](specs/event-spec-template.md) gains §1.3, **several facilities, or
  several days**: each facility's workbook, match-number range and sync setup, and the board's one
  day, with the owner choosing between pushing it each evening and an engine phase that lets it
  pick its day. It also gains **Part 3**, the engine phase's skeleton to insert before the board:
  tests first, the API's half when the played or BYE rules change, the documentation, and the
  pushes, API first.

### Changed

- The event spec template's Phases 2 and 3 carry every command written out, as Phase 1 does. The
  line-endings table is replaced by `git ls-files --eol`, read when the spec is written. The
  contrast checks give each pair its WCAG line (4.5:1 body, 3:1 large text) and what a shortfall
  means. Part 1's §1.3–§1.7 become §1.4–§1.8.

---

## [2.57.0] — 2026-11-12

### Added

- The [event spec template](specs/event-spec-template.md), at the root of Specs: one template
  for every event type. Part 1 says how to write an event spec: gather the workbook, the pubmat
  and the owner's answers first; build in phases (the board with `events.json`, the Hub, the rest,
  and an engine phase first when one is needed); anchor every edit on one unique line, state each
  file's line endings and never use `sed -i`; check the Hub at 1024px as well as 375 and 1280; and
  dry-run the spec in a detached worktree. Part 2 is the skeleton, in the UPAP spec's shape, with
  Standard, Team and Dual meet blocks. The [specs index](specs/README.md#writing-an-event-spec)
  points to it.

---

## [2.56.0] — 2026-11-12

### Changed

- The [UPAP 3rd Annual Tournament spec](specs/in-progress/upap-3rd-annual-tournament-spec.md)
  moves from `not-started/` to `in-progress/`: all three phases are on the site's `main` and the
  workbook syncs. Its status line lists what is left (the QR image, the workbook checks, the dry
  run) and an open finding: the Hub's QR panel covers the right end of the title between 900 and
  about 1120px wide.

---

## [2.55.1] — 2026-11-12

### Fixed

- The [UPAP 3rd Annual Tournament spec](specs/in-progress/upap-3rd-annual-tournament-spec.md)'s
  §5.4(a) gives the theme comment it replaces as 19 lines, not 17. Its anchors and §5.5's line
  count were already right. §0.2 notes that the standard template's `index.html` is LF on disk,
  unlike the rest of the checkout.

## [2.55.0] — 2026-11-11

### Added

- [UPAP 3rd Annual Tournament](specs/in-progress/upap-3rd-annual-tournament-spec.md), in
  **Not started**: the site for the UP Alumni Pickleball Community's tournament on 22 November
  2026 at The Foundry, Cainta, eight one-bracket categories by age group and DUPR level on 4
  courts, built in three phases: the schedule board with the `events.json` entry, then the
  Tournament Hub, then the desk page and checklist. It instantiates the standard template,
  re-skins it from the pubmat (plum structure, the ball's green accent, the UPAP mark's colours
  and Comfortaa in the hero), sets the board's category colours, registers the event with five
  divisions, and lists the workbook checks.

### Changed

- The [double round robin spec](specs/in-progress/double-round-robin-and-finals-spec.md)'s D6
  names its first event, the UPAP 3rd Annual Tournament, and the in-progress table says so.

## [2.54.1] — 2026-11-10

### Fixed

- The [double round robin, best-of-3 and one-bracket finals spec](specs/in-progress/double-round-robin-and-finals-spec.md),
  the [Specs index](specs/README.md) and the in-progress folder's table say the work is built
  and live on `main`, not waiting on its branch, and list what is left: pasting the generator
  into the Standard Tournament Master, the real-workbook checks and the dry run.

## [2.54.0] — 2026-11-10

### Added

- [Tournament Calculator](features/tournament-calculator.md#how-the-round-robin-is-played),
  [Standard Tournament Generator](features/standard-tournament-generator.md#double-and-best-of-3-round-robins)
  and their technical pages describe the double round robin, best-of-3 round-robin meetings
  and the one-bracket `final` and `final_bronze` playoffs, with the `rr_legs` and `rr_best_of`
  plan columns, the `CSV` tab's score lookup by match number and its `bestOf` column, and the
  series W and L formulas.
- [Named Functions](technical/named-function-library.md#called-from-generated-formulas) says where
  the generator calls the column primitives from cells.
- The glossary gains *best-of-3 meeting*, *double round robin* and *final and bronze*.

### Changed

- [Sync pipeline](technical/sync-pipeline.md#facility-completion) and the
  [site engine](technical/site-engine.md) describe a best-of-3 round-robin meeting's game 3 after
  a 2–0 as never played; the [Hub](features/tournament-hub.md) and
  [schedule board](features/schedule-board.md) pages say it is greyed.
- [Plan the event](usage/plan-the-event.md) lists the round-robin choice and the four one-bracket
  playoffs.
- The [Standard Tournament Master spec](specs/implemented/standard-tournament-master-spec.md) lists
  the two new shapes (§5.5), their codes (§8), the new plan columns (§4) and validation (§9), and
  the `CSV` tab's score lookup and `bestOf` column (§10.5).
- [The double round robin spec](specs/in-progress/double-round-robin-and-finals-spec.md) moved from
  `not-started/` to `in-progress/`: built on a branch, not yet merged.

## [2.53.0] — 2026-11-10

### Changed

- [Double round robin, best-of-3 round robin and one-bracket finals](specs/in-progress/double-round-robin-and-finals-spec.md)
  (not started) adds best-of-3 round-robin meetings (`rr_best_of`) in any standard category,
  with the usual playoff after them: W and L count meetings won, the quotient counts every
  game's points, and game 3 after a 2–0 is not a match left. The plan covers the calculator,
  the Standard Tournament Generator 1.5.0 (series W and L formulas and a `bestOf` column on
  `CSV`), a compatible change in the site's `lib/v1/domain/`, and `sage-tools-api` 3.7.0's
  completion rule.

---

## [2.52.0] — 2026-11-10

### Changed

- [Standard Tournament Generator](features/standard-tournament-generator.md) 1.4.1: four brackets,
  top 2, cross bracket 1 with 2 and 3 with 4, a bracket's #1 and #2 still on opposite halves
  (QF-1 Br 1 #1 v Br 2 #2, QF-2 Br 3 #1 v Br 4 #2, QF-3 Br 2 #1 v Br 1 #2, QF-4 Br 4 #1 v Br 3 #2).
  Also in its [technical page](technical/standard-tournament-generator.md) and the
  [master spec](specs/implemented/standard-tournament-master-spec.md)'s §18.

### History

- Generator 1.4.0 crossed bracket 1 with 3 and 2 with 4.

---

## [2.51.0] — 2026-11-10

### Added

- [Double round robin and one-bracket finals](specs/in-progress/double-round-robin-and-finals-spec.md)
  (not started): a double round robin for a one-bracket standard category, and two more
  one-bracket playoffs, a one-game Final with a played 3 v 4 Bronze and a one-game Final with
  RR #3 taking bronze, in the Tournament Calculator and the Standard Tournament Generator
  1.5.0. Written to be built without other context.

---

## [2.50.1] — 2026-11-08

### Fixed

- [Adding a new event](technical/adding-a-new-event.md): archiving an event ends its old address, so its
  short link has to be pointed at the new one. The site's 404 page doesn't redirect.

---

## [2.50.0] — 2026-11-08

### Changed

- [Adding a new event](technical/adding-a-new-event.md) and
  [Event data config](technical/event-data-config.md): archiving an event moves its folder to
  `events/archives/` and sets `pagesArchived`.
- [Control Center](technical/control-center.md): the scorer-page check follows `pagesArchived`.
- [Site engine](technical/site-engine.md): lists `domain/event-pages`.
- [Event attendance](features/event-attendance.md): Pickle for Sight's page address.

---

## [2.49.0] — 2026-11-07

### Changed

- [Team names on scoresheets](specs/implemented/scoresheet-team-names-spec.md) moves from Not started to In
  progress: it is built and live, with its live-page checks and docs left.
- [Ladies' Dink 1st Club Tournament](specs/implemented/ladies-dink-club-tournament-spec.md): the status line
  says what is live and what is left on the day of the event.
- [Specs index](specs/README.md): the Team tournament entry links its template, which is built.

---

## [2.48.0] — 2026-11-07

### Changed

- [Team Tournament Master](specs/not-started/team-tournament-master-spec.md): the Show lineup column, the
  `lineupShown` formula and spare rows, from the Millennium Invitational and Ladies' Dink.

---

## [2.47.0] — 2026-11-07

### Changed

- [Ladies' Dink 1st Club Tournament](specs/implemented/ladies-dink-club-tournament-spec.md): the score dialog
  warns on a playoff tiebreaker short of 11, public pages hold a lineup until it is ticked, and Control Center
  warns when a player plays both of a matchup's games.
- [Control Center](features/control-center.md) and [Event data config](technical/event-data-config.md): a
  tiebreaker's pair may repeat a player.
- [Team workbook](features/team-workbook.md): a spare row with `-` as its team code isn't a match.

---

## [2.46.0] — 2026-11-07

### Changed

- [Ladies' Dink 1st Club Tournament](specs/implemented/ladies-dink-club-tournament-spec.md),
  [Team workbook](features/team-workbook.md), [Tournament Hub](features/tournament-hub.md) and
  [Site engine](technical/site-engine.md): a bracket tie's game can be entered as a `_TB` row, which settles
  the tie and counts for nothing else.

---

## [2.45.0] — 2026-11-07

### Changed

- [Ladies' Dink 1st Club Tournament](specs/implemented/ladies-dink-club-tournament-spec.md): two teams level on
  wins at 1–1 head-to-head go straight to a side-out game to 5, with no quotient.
- [Event data config](technical/event-data-config.md), [Site engine](technical/site-engine.md) and
  [Tournament Hub](features/tournament-hub.md): an event's `headToHeadQuotient: false`.

---

## [2.44.0] — 2026-11-06

### Changed

- [Ladies' Dink 1st Club Tournament](specs/implemented/ladies-dink-club-tournament-spec.md): the organiser's
  revised tiebreaker process. Two teams still level play one side-out game to 5; three or more play a round
  robin to 5, then first to 3, then a timed match; a playoff tiebreaker is to 11, with the pair submitted in a
  3-pair lineup.

---

## [2.43.1] — 2026-11-06

### Changed

- [Team names on scoresheets](specs/implemented/scoresheet-team-names-spec.md): rewritten so it can be
  built with no other context, with the exact code, tests, checks and doc text, all run on a throwaway
  copy of the repos.

---

## [2.43.0] — 2026-11-06

### Added

- [Team names on scoresheets](specs/implemented/scoresheet-team-names-spec.md): a new spec, not
  started, for printing each team's name beside its pair code on a team event's scoresheets.

---

## [2.42.0] — 2026-11-06

### Changed

- [Build the workbooks](usage/build-the-workbooks.md#team-the-pickledrive-copy): a copied team
  workbook gets the current sync script pasted in before it is connected, since it keeps the source
  workbook's otherwise.
- [Troubleshooting](usage/troubleshooting.md): **Sync now** showing raw JSON, and what to do.

---

## [2.41.0] — 2026-11-01

### Changed

- [Site engine](technical/site-engine.md) (the theme contract) and
  [Adding a new event](technical/adding-a-new-event.md): the standard and dual-meet templates' Hub
  and board, and the scorer template, restate the engine's house-coloured rules through the page's
  tokens too, so any template re-skins completely from its `:root` block.

---

## [2.40.0] — 2026-11-01

### Changed

- [Site engine](technical/site-engine.md) (the theme contract) and
  [Adding a new event](technical/adding-a-new-event.md): the team template's pages restate the
  engine's house-coloured tints and shadows through the page's tokens, so a re-skinned team event
  shows its own colours on a winning side, a live row and the dividers.
- [Adding a new event](technical/adding-a-new-event.md) and
  [Build the workbooks](usage/build-the-workbooks.md#team-the-pickledrive-copy): a team event of
  another shape copies the nearest past event's workbook and is adapted by hand, with the checks
  to run before connecting it.
- [Rehearse](usage/rehearse.md) and [Run the day](usage/run-the-day.md): the team checks for lineup
  reveal, team colours and roster edits (neither a **Show lineup** tick nor a `Teams` edit syncs by
  itself), and the playoff tiebreaker row on the day.

---

## [2.39.0] — 2026-11-01

### Changed

- [Control Center](technical/control-center.md): a team event's Standings keeps to the page's column
  on a desktop screen, with its brackets two across.
- The [Ladies' Dink spec](specs/implemented/ladies-dink-club-tournament-spec.md) and the in-progress
  and specs indexes: the logo, the Standings margins and the score dialog's tiebreaker warnings (a
  tiebreaker is to 7) are built; the two open questions are answered: the organiser decides a
  three-team tie on the day (Q10), and first serve is 3:30 PM (Q11).

---

## [2.38.0] — 2026-10-31

### Changed

- [Site engine](technical/site-engine.md), [Sync pipeline](technical/sync-pipeline.md),
  [Tournament Hub](features/tournament-hub.md), [Schedule board](features/schedule-board.md) and
  [Team workbook](features/team-workbook.md): a team playoff matchup's tiebreaker game (`_TB`, shown
  as TB, not counted once the matchup is settled), lettered brackets (`Bracket A`), and the Tied
  pill's generic wording (*Tied · playoff game* / *Tied · playoff*).
- The [Ladies' Dink spec](specs/implemented/ladies-dink-club-tournament-spec.md) moves from
  `not-started/` to `in-progress/`: its engine changes, pages and `events.json` entry are pushed.

---

## [2.37.0] — 2026-10-31

### Added

- [Ladies' Dink 1st Club Tournament](specs/implemented/ladies-dink-club-tournament-spec.md), not
  started: the site for a 16-team women's team event on 7 November 2026 at the Pampanga Pickleball
  Center, and the three compatible engine changes it needs first: a playoff matchup's tiebreaker game
  (`_TB` codes, to 7) that isn't counted once the matchup's other games settle it, in the site and the
  API's completion stamp; lettered brackets; and a Tied pill whose wording fits any event. Every edit is
  an exact Find/Replace, dry-run on copies of the site and the API, with a fixture script for the
  browser checks. The owner's answers are in §15; two questions are still open, neither blocking the
  build: what settles three teams level on wins and quotient, and whether first serve is 3:00 or
  3:30 PM. §14 records the event workbook's state and what is left to fix in it.

---

## [2.36.0] — 2026-10-26

### Added

- [Lean deploy image](specs/not-started/lean-deploy-image-spec.md), not started: a hand-built
  `sage-tools-api-base` image with Node and Chromium that the API's `Dockerfile` builds `FROM`, so a
  deploy stores about 20 MB in Artifact Registry instead of 361 MB, with optional `puppeteer-core`. It
  records the repository's cleanup policy, which keeps the last deploy.

### Fixed

- [Code and access protection](specs/implemented/code-and-access-protection-spec.md) §3 describes
  the cost controls in place: Cloud Run's maximum of 10 instances and the `cost-alert` budget ($1.00 a
  month, alerts at 50%, 90% and 100%, no spend cap). It said neither existed.

---

## [2.35.0] — 2026-10-26

### Changed

- [Millennium Invitational](specs/implemented/millennium-invitational-spec.md) moves from
  **In progress** to **Implemented**: the event ran on 24 October 2026, all 120 matches were published
  and the facility was stamped complete. Its status records the day's re-skin from the newer pubmat,
  pair 1 as Men's Doubles, and the pages' live push off.
- [Playoff bracket chart](specs/implemented/standings-bracket-chart-spec.md) moves from **In progress**
  to **Implemented**: the Standard Tournament Master carries generator 1.4.0, and the Sportsfest and
  Piggleball workbooks publish their bracket links.

### Fixed

- The changelog's links to both specs, and the Standard Tournament Master spec's links to the bracket
  chart spec, point at `implemented/`. One earlier entry still linked to the bracket chart spec's
  first folder, `not-started/`.

---

## [2.34.0] — 2026-10-26

### Added

- Spec [Hub player experience](specs/implemented/hub-player-experience-spec.md): proposals P9–P17
  from a comparison with Dinktator's spectator pages (§1.2): a tab's own address, Standings opening
  on a category on phones, *Final* once a day is over, a podium on a finished category, the row
  colours and ties explained, a Standings row opening its pair's matches, and for a dual meet the
  club score on the first screen, *Pairs* for *Teams*, category jump chips and a cross-club grid.
  Decisions D8–D14, and what is not taken from Dinktator (§21.2).
- Spec [Hub player experience](specs/implemented/hub-player-experience-spec.md): a picture for every
  proposal that changes the page, today beside a mockup, drawn on the engine's template pages and
  the harness's fixture data (`images/hub-player-experience/`).

### Fixed

- Spec [Hub player experience](specs/implemented/hub-player-experience-spec.md): a standings row is
  pink at a level record too, not only a losing one. P13's tie note follows the Hub's real order,
  head-to-head wins among all the pairs level and then quotient.

---

## [2.33.0] — 2026-10-24

### Changed

- Match Finder (Hub and Control Center): a team event's matchup cards carry a **Hide matches** button.
- Control Center: a team event's matchup cards on Standings open the score dialog, as in Match Finder.

---

## [2.32.0] — 2026-10-24

### Changed

- Tournament Hub: a team matchup reads *In progress* from the moment one of its matches is on court,
  not only once a score is in.

---

## [2.31.0] — 2026-10-24

### Changed

- Millennium Invitational spec: pair 1 is Men's Doubles (any two men, of any level), the organiser's
  rule of 24 October, labelled "MD"; `advancedLevels` is empty, and the Lineup check's "Men's High"
  wording on pair 1 is expected.

---

## [2.30.0] — 2026-10-22

### Changed

- The [Standard Tournament Generator](features/standard-tournament-generator.md) 1.4.0 seats three and four
  brackets, top 2, by the organisers' rules (the qualifier scaffold's slots come written in), and writes a
  `STANDINGSCSV` `seat` column, each empty round-robin seat's label (**Bracket 1 · #1**, **Best runner-up**),
  which the bracket chart shows before `display.playoffSeats`. **Add bracket links** adds it to older
  workbooks. [The generator](technical/standard-tournament-generator.md),
  [the site engine](technical/site-engine.md), [the config](technical/event-data-config.md), the
  [Standard Tournament master spec](specs/implemented/standard-tournament-master-spec.md) (§10.1, §10.4, §18)
  and the [bracket chart spec](specs/implemented/standings-bracket-chart-spec.md) §14 say so.
- The bracket chart on the [Tournament Hub](features/tournament-hub.md): on a computer a category's column
  keeps its **1 col** / **2 cols** width in List and Bracket, and shows one or two rounds at a time to match;
  the swipe window always settles on whole rounds, its cards stretched to the card's width; **Round Robin**
  and **Playoffs** are titled sections, with the List | Bracket switch at the end of the Playoffs title; and
  **Full tree** fills a computer's screen, enlarging the chart. [The site engine](technical/site-engine.md)
  and the [bracket chart spec](specs/implemented/standings-bracket-chart-spec.md) §14 say so.

---

## [2.29.0] — 2026-10-22

### Changed

- The [playoff bracket chart](specs/implemented/standings-bracket-chart-spec.md) keeps its lines on a phone,
  in portrait too: a chart too wide for its card is the same chart in a window that scrolls sideways, under
  chips that jump to a round, instead of a strip of rounds without lines. **Full tree** is under the chart on
  every screen, tablets included. [Tournament Hub](features/tournament-hub.md),
  [Control Center](features/control-center.md) and [the site engine](technical/site-engine.md) say so.

---

## [2.28.0] — 2026-10-21

### Added

- The playoff bracket chart in the docs: [Tournament Hub](features/tournament-hub.md) and
  [Control Center](features/control-center.md) (the List | Bracket switch, empty-seat text, the round strip and
  Full tree, click-to-score), the [Standard Tournament Generator](features/standard-tournament-generator.md)
  (the `STANDINGSCSV` `match` and `from` columns and **SAGE → Add bracket links**), and, on the technical side,
  [the site engine](technical/site-engine.md#the-bracket-chart), [the generator](technical/standard-tournament-generator.md#bracket-links),
  [Control Center](technical/control-center.md) and the `display.playoffSeats` setting in
  [the config](technical/event-data-config.md).

### Changed

- [Playoff bracket chart](specs/implemented/standings-bracket-chart-spec.md) moves from **Not started** to
  **In progress**: built and tested on a branch of each repo, not yet merged. Its §14 lists where the build
  differs from the text.
- The [Standard Tournament master spec](specs/implemented/standard-tournament-master-spec.md) §10.1, §10.4 and
  §18 record the link table and the two new columns; [Entering a score](features/score-entry.md) says a
  bracket card on Standings opens the score dialog.

---

## [2.27.0] — 2026-10-21

### Changed

- [Angeles City Employees Sportsfest](specs/implemented/acso-employees-sportsfest-spec.md) moves from
  **Not started** to **In progress**: the event's pages and its `events.json` entry are pushed, and the
  workbook syncs all 96 matches with the players' names.
- [Millennium Invitational](specs/implemented/millennium-invitational-spec.md)'s status: the workbook
  syncs, so sync setup is no longer left.

---

## [2.26.0] — 2026-10-21

### Added

- [Playoff bracket chart](specs/implemented/standings-bracket-chart-spec.md), in **Not started**: a
  List / Bracket switch on each standard category with two or more playoff rounds, on the Tournament
  Hub and in Control Center. The rounds sit side by side with lines from each match to the next; a
  phone shows one round at a time and a zoomable Full tree. The Standard Tournament Generator 1.3.0
  (or its Add bracket links menu, for older workbooks) writes the ladder's shape into two new
  `STANDINGSCSV` columns, an event may label empty seats in `display.playoffSeats`, and each
  qualifier is tagged with its bracket and finish once the sheet names it.

---

## [2.25.0] — 2026-10-21

### Added

- [Angeles City Employees Sportsfest](specs/implemented/acso-employees-sportsfest-spec.md), in
  **Not started**: the site for the Angeles City Sports Office's employees' pickleball tournament on
  13 November 2026, three categories on 8 courts at Pickle Place. It instantiates the standard
  template in the house theme with the organiser's logo and category colours, registers the event
  with team codes that have no division (`"divisions": { "": "" }`), and lists the workbook fixes
  still owed.

---

## [2.24.0] — 2026-10-21

### Changed

- Control Center's lineup badge names the pairs with issues (**⚠ 7 lineup issues · MD, WD, XD**), and each
  of those pairs' match lines is tinted with a red bar and pair chip:
  [Control Center](features/control-center.md) and [Control Center, technical](technical/control-center.md).

---

## [2.23.0] — 2026-10-20

### Changed

- A team event's schedule board shows players larger than team names, and a card whose lineup isn't
  set keeps the height it will have once it is, so the board doesn't resize as lineups come in:
  [the schedule board](features/schedule-board.md) and [its technical page](technical/schedule-board.md).

---

## [2.22.0] — 2026-10-20

### Changed

- Control Center shows each lineup warning on its match in every view, the Standings tab's bracket
  matchups and playoff cards included, and a matchup card with lineup issues stands out with a red edge
  and header: [Control Center](features/control-center.md),
  [Control Center, technical](technical/control-center.md) and [the site engine](technical/site-engine.md).

---

## [2.21.0] — 2026-10-20

### Changed

- A bracket of an event scored on games won (`teamScoring: "games"`) is ranked by the Millennium
  Invitational's revised tiebreakers: two teams level on wins by head-to-head wins, then the
  head-to-head quotient; three or more by their quotient, two still level going to the two-team rules.
  A tie only a playoff can settle reads **Tied · playoff game** or **Tied · playoff round robin** once
  the round robin is over: [Tournament Hub](features/tournament-hub.md),
  [Control Center](features/control-center.md), [events.json](technical/event-data-config.md),
  [the site engine](technical/site-engine.md) and the
  [Millennium Invitational](specs/implemented/millennium-invitational-spec.md) spec.

---

## [2.20.0] — 2026-10-20

### Added

- A team event can hold its lineups back (`lineupReveal`): the Hub and the board show a match's players
  only once the published `CSV` tab's `lineupShown` column is `TRUE` for it (at the Millennium
  Invitational, a **Show lineup** tick box per matchup in `MatchUps`), and Control Center marks each such matchup
  **Lineup hidden**. Each Control Center matchup card also carries a **⚠ N lineup issues** badge:
  [Tournament Hub](features/tournament-hub.md), [Control Center](features/control-center.md),
  [Control Center, technical](technical/control-center.md), [events.json](technical/event-data-config.md),
  [the site engine](technical/site-engine.md) and the
  [Millennium Invitational](specs/implemented/millennium-invitational-spec.md) spec.

---

## [2.19.0] — 2026-10-20

### Changed

- A team event scored on games won (`teamScoring: "games"`) shows PF, PA and the quotient beside W and L
  in its bracket table, and each matchup card gives each side's PF, PA and quotient in the matchup:
  [Tournament Hub](features/tournament-hub.md), [Control Center](features/control-center.md) and
  [the site engine](technical/site-engine.md).
- A team event can name its playoff placeholders (`display.seedLabels`): the Millennium Invitational's
  Final reads *Rank 1 · TBD* v *Rank 2 · TBD* and its Bronze *Rank 3 · TBD* v *Rank 4 · TBD*:
  [Tournament Hub](features/tournament-hub.md) and [events.json](technical/event-data-config.md).

---

## [2.18.0] — 2026-10-20

### Added

- A team event's **Lineup check** in Control Center: `lineupRules` in `events.json` gives each pair
  a kind (Men's High, Mixed, Women's, Genderless), the levels that count as advanced and whether a
  captain may play Mixed, and every lineup that breaks one, or plays someone twice in a round, is
  flagged for operators: [Control Center](features/control-center.md#lineup-check),
  [Control Center, technical](technical/control-center.md), [events.json](technical/event-data-config.md),
  [the site engine](technical/site-engine.md) and the
  [Millennium Invitational](specs/implemented/millennium-invitational-spec.md) spec's day-of section.

---

## [2.17.0] — 2026-10-19

### Added

- A team event's colours: `display.teamColors` in `events.json` puts a mark (the team's colour on a
  shape of its own) before each team name and shades each matchup card between the two teams'
  colours, on the Hub, the schedule board and Control Center:
  [events.json](technical/event-data-config.md), [the site engine](technical/site-engine.md),
  [the schedule board, technical](technical/schedule-board.md),
  [Tournament Hub](features/tournament-hub.md), [the schedule board](features/schedule-board.md)
  and the usage guide's register-and-build page.

---

## [2.16.0] — 2026-10-19

### Changed

- **Issue desk link** and **Issue scorer link** open a dialog that asks for the optional
  **Issued to** and **Note**, instead of two fields that stay on the panel:
  [Who a link was issued to](features/control-center.md#who-a-link-was-issued-to),
  [Control Center, technical](technical/control-center.md) and the usage guide's
  [run-the-day](usage/run-the-day.md) page.

---

## [2.15.0] — 2026-10-18

### Changed

- [Millennium Invitational](specs/implemented/millennium-invitational-spec.md) moves from
  **Not started** to **In progress**: the engine's `teamScoring: "games"`, the event's pages and
  its `events.json` entry are built and pushed.
- The team pages describe a matchup as won on total points, or, for an event whose
  `teamScoring` is `"games"`, on games won and then total points, with the bracket ranked by games
  won, total points, head-to-head wins and head-to-head points and shown as W, L and Pts:
  [Tournament Hub](features/tournament-hub.md), [Control Center](features/control-center.md),
  [the team workbook](features/team-workbook.md), [Control Center, technical](technical/control-center.md),
  [the site engine](technical/site-engine.md), [events.json](technical/event-data-config.md) and the
  usage guide's glossary, overview and run-the-day pages.

---

## [2.14.0] — 2026-10-18

### Added

- [Millennium Invitational](specs/implemented/millennium-invitational-spec.md), in **Not started**:
  the site for Millennium Pickleball Club's 2nd Invitational, a charity team tournament on
  24 October 2026. It adds an opt-in `teamScoring: "games"` to the engine's team rules (a matchup
  won on games won; a bracket ranked by games won, total points, then head-to-head wins and points), instantiates
  the team template with the club's colours, and lists the workbook fixes still owed.

---

## [2.13.1] — 2026-10-18

### Fixed

- [Code and access protection](specs/implemented/code-and-access-protection-spec.md), its row in
  the in-progress index and the specs index: the releases and the site it built are deployed
  (`sage-tools-api` 3.4.0 contains 3.1.1–3.3.0), so deploying them is no longer listed as left.

---

## [2.13.0] — 2026-10-18

### Changed

- [Push for attendance](specs/implemented/attendance-push-spec.md) moves from **Not started** to
  **Implemented**: `sage-tools-api` 3.4.0 and the site merged on 2026-10-13, and the Worker
  deployed on 2026-10-18. Its status line records what was built, two as-built details, and that
  the owner's checks P1–P7 had not run.

---

## [2.12.0] — 2026-10-13

### Changed

- [Event attendance](technical/event-attendance.md#push) (technical): the new **Push**
  section describes the data-free nudge, the Worker's separate attendance object, when the API
  nudges, and that nothing polls; the flow diagram, the list's cache and read-load paragraphs,
  and the client paragraph follow it. It replaces the note that the live Worker is not used for
  attendance.
- [Sync pipeline](technical/sync-pipeline.md#the-worker), [API](technical/api.md),
  [Control Center](technical/control-center.md#attendance-tab): the Worker also relays
  attendance nudges on a separate object per day; a write that changes the tab nudges it; the
  Attendance tab's attendance signal and when it is closed.
- [Event attendance](features/event-attendance.md), [Desk handout](usage/desk-handout.md):
  marks made on other devices appear within a second or two; if the page says *Live updates
  are off*, press **Refresh**.
- [Run the day](usage/run-the-day.md): the **Sync method** switch does not change attendance.

---

## [2.11.0] — 2026-10-13

### Changed

- [Push for attendance](specs/implemented/attendance-push-spec.md), by the owner's decision:
  a page's read on opening, on coming back into view, on reconnecting and on **Refresh** gets
  one follow-up read 11 s later, because it may have come from another instance's cache up to
  10 s old (D8, §5.2). The implementer commits to a feature branch instead of leaving the
  work uncommitted, one site commit per push (§0.3, §10.1).

### Fixed

- [Push for attendance](specs/implemented/attendance-push-spec.md), checked again against the
  code so it can be built without other context. §0.4 gains the facts the work depends on: how
  `LivePublisher` labels its errors, that `#reconcileFacility` isn't given the event, how the
  attendance tests build the service, where Control Center's Attendance tab mounts and tears
  down, the site's import rules, and the harness closing every live socket. §3 names `smoke.mjs`'s
  one combined key and numbers the new checks. §4 says how `nudge` reuses `#request`, where the
  back-off time is kept, and adds a wiring test. §5 spells out the per-facility load sequence,
  where the *Live updates are off* line goes, what closes Control Center's signal, and which
  harness cases to accept. §6 says what the local checks need, and to report rather than
  improvise when there is no Google access. §7 names the right bullet in *Run the day*.

## [2.10.0] — 2026-10-13

### Changed

- Specs: [sage-tools-api architecture hardening](specs/implemented/sage-tools-api-architecture-spec.md)
  and [Usage guide and docs restructure](specs/implemented/docs-usage-guide-spec.md) move from
  In progress to **Implemented**, by the owner's decision. Their status lines name the checks
  not run: the fresh-master check, the production acceptance and the Cloud Build filter; and
  the newcomer read-through.

## [2.9.1] — 2026-10-12

### Fixed

- [sage-tools-api architecture hardening](specs/implemented/sage-tools-api-architecture-spec.md):
  the workspace is a GitHub repo, `sage-match-control/sage-workspace`. Phase 7 has only the
  build-trigger filter left.
- [Usage guide and docs restructure](specs/implemented/docs-usage-guide-spec.md): D5's
  site-repo fixes are done (the dry-run checklist template's labels and scorer links, and
  `_templates/CLAUDE.md` step 13). Only the newcomer read-through is left.

## [2.9.0] — 2026-10-12

### Added

- Spec: [Push for attendance](specs/implemented/attendance-push-spec.md). A check-in on one
  desk reaches the other desks and Control Center within a second or two: the live Worker
  relays a nudge that carries no data, on its own object per day, and each page re-reads
  the list from the API. Nothing polls; **Refresh** stays. Not started.

## [2.8.0] — 2026-10-12

A facility workbook is Restricted and read by the API's service account, and the
attendance list comes through the API.

### Added

- [Event attendance](technical/event-attendance.md#reading-the-list): the
  people list route (`GET /v3/days/{day}/facilities/{facility}/people`), its rules, its
  10-second cache, and [how the API reads a workbook](technical/event-attendance.md#reading-the-workbook).
- [API](technical/api.md): the route, as the seventeenth `/v3` route and the one with no
  frozen twin.
- A `LICENSE` file (all rights reserved) in this repo.

### Changed

- [Build the workbooks](usage/build-the-workbooks.md#file-it),
  [Connect the workbooks](usage/connect-the-workbooks.md),
  [Troubleshooting](usage/troubleshooting.md) and
  [Adding a new event](technical/adding-a-new-event.md): a facility workbook's General
  access is **Restricted** and the service account is Editor on every event's workbooks.
  The first check when a sync fails is the service account, not General access. The two
  masters keep *Anyone with the link: Viewer*, which **Make a copy** needs.
- [Sync pipeline](technical/sync-pipeline.md), [Deployment](technical/deployment.md) and
  [Architecture](technical/architecture.md): the fetchers read as the service account;
  `GOOGLE_SHEETS_API_KEY` is the fallback; the CSV export fallback needs a link-shared
  workbook.
- [Control Center](technical/control-center.md) and its
  [feature page](features/control-center.md), and
  [Event attendance](features/event-attendance.md): signed out, the Attendance tab asks to
  sign in instead of listing people.
- [Site engine spec](specs/implemented/site-engine-spec.md) §12: row 28, the signed-out
  Attendance tab.
- Spec: [Code and access protection](specs/implemented/code-and-access-protection-spec.md)
  moves from `not-started/` to `in-progress/`. The code, the runbook and these docs are
  built; the owner's checks, the deploy and the account settings are left. It gains §9.10,
  where the build departs from the design.

## [2.7.0] — 2026-10-12

### Changed

- Spec: [Code and access protection](specs/implemented/code-and-access-protection-spec.md)
  gains §9, facility workbooks closed to link access (the server reads as its service
  account, the desk page and Control Center read the roster through a new API route), and
  §10, two fixes to `facilityCompletion.mjs`: how it reads a score's value, and its stale
  comments. Both are full designs with the owner's decisions recorded, written to be built
  without other context. §6 now has the service account as Editor on every facility
  workbook, and signed out, Control Center's Attendance tab is to show a sign-in prompt.
  §3 (a Cloud Run cap) and §4 (sign-in rate limiting) are not done, by the owner's
  decision, and §5 keeps to what GitHub's free plan includes, with the paid options in
  §11. Still not started.

## [2.6.0] — 2026-10-11

### Added

- Spec: [Code and access protection](specs/implemented/code-and-access-protection-spec.md).
  A to-do list for protecting the code and the workbooks at little or no cost. Not started.

## [2.5.0] — 2026-10-10

### Added

- Spec: [Hub player experience](specs/implemented/hub-player-experience-spec.md). Eight
  independent proposals to make the Tournament Hub quicker on a phone, each for the owner
  to keep or drop. Not started.

## [2.4.0] — 2026-10-09

Desk and scorer links name who they were issued to, and the workbook records it.

### Added

- [Who a link was issued to](features/control-center.md#who-a-link-was-issued-to):
  the optional **Issued to** and **Note** fields when issuing a desk or scorer link.
- [Who marked someone in](features/event-attendance.md#who-marked-someone-in): the
  `markedBy` column of the `ATTENDANCE` tab.
- [Who entered a score](features/score-entry.md#who-entered-a-score): the note on both
  score cells of a match.
- [Technical](technical/auth.md#who-a-scoped-token-was-issued-to): the `to` and `note` keys
  of a scoped token, the optional body of the two `/v3` issue routes, how `markedByColumn`
  picks a column, and the one-cell widening of the attendance write allowlist.

### Changed

- The scorer and desk pages show the label after the day.
- [Run the day](usage/run-the-day.md): issue one link per person, with their name and gate or
  courts. The [scorer](usage/scorer-handout.md) and [desk](usage/desk-handout.md) handouts say
  the page shows who the link was issued to, and not to pass it on.
- Spec: [Link attribution](specs/implemented/link-attribution-spec.md) moves from Not started
  to **Implemented**.

## [2.3.0] — 2026-10-08

### Added

- Spec: [Link attribution](specs/implemented/link-attribution-spec.md). Desk and scorer
  links name who they were issued to, and the workbook records it on every mark and
  score they make. Not started.

## [2.2.1] — 2026-10-08

### Fixed

- The [scorer handout](usage/scorer-handout.md) and [desk handout](usage/desk-handout.md)
  stand alone, with no way to reach another page. They no longer end with links to the
  Features pages, and a page template, `overrides/handout.html`, drops the menu, tabs,
  search, repository and edit links, and the footer. A scorer or desk volunteer sees
  only the one page.

## [2.2.0] — 2026-10-08

The roles match how SAGE works: the organizer hires SAGE and decides, and SAGE members
do the work.

### Changed

- [Roles, access and kit](usage/before-you-start.md) defines four roles. The
  **organizer** hires SAGE and decides; they do nothing in the workbooks or the
  system. The **coordinator**, a SAGE member, prepares the event: plan, workbooks,
  draw, rosters, printing. The **developer**, a SAGE member, does everything
  technical. The **operators** are the SAGE members on site on the day, and they set
  up and run the venue screens. Scorers and desk staff can be SAGE members or the
  organizer's volunteers.
- The operators' three jobs on the day: **calling matches** (Court Control, calling
  matches to courts, the qualifier draws), **scores and playoff names**, and **players
  and the organizer**. Jobs can overlap, but the operator calling matches never also
  coordinates with the organizer. [Run the day](usage/run-the-day.md) says which job
  does each part of play.
- New section: [What SAGE needs from the organizer](usage/before-you-start.md#what-sage-needs-from-the-organizer).
- Every Usage step names the coordinator, developer or operators as its owner. *Admin
  task* boxes are **Developer task** boxes.
- On the day, an operator types the qualifier draw, team lineups, playoff seeds and
  late changes into the workbook; the organizer decides them. Features and Technical
  say the same.
- Glossary: Coordinator, Developer, Operator and Organizer.

## [2.1.1] — 2026-10-08

### Fixed

- Stray headings in the middle of paragraphs. A wrapped line starting with `#1` or
  `#2` rendered as a page title (Run the day, Glossary, Tournament Hub, Tournament
  Calculator, the Standard Tournament Master spec), and a sentence directly above a
  `---` rule rendered as a section heading (the Sync script configuration spec).
- Technical → Event attendance: *Pickle for Sight's attendance* is a section, not a
  second page title.

## [2.1.0] — 2026-10-08

Spec statuses brought in line with what is built.

### Changed

- [Usage guide and docs restructure](specs/implemented/docs-usage-guide-spec.md)
  moves from Not started to **In progress**: merged as 2.0.0, with the newcomer
  read-through and the site repo's checklist fixes left.
- [Site test suite](specs/not-started/site-test-suite-spec.md) stays Not started,
  with its status revised: the site engine built the `_tests/` runner, fixtures and
  unit tests it shares, and its page tests are not built.
- Nine implemented specs that had no status line carry one: Bracket Generator,
  Calculator dual-meet fixes, Calculator PWA, Dual Meet Schedule Generator, Event
  site templates, PNF × BUP dual meet, Scoresheet event picker, Runtime-fetched sync
  config and Sync script configuration.

## [2.0.0] — 2026-10-08

The Features & Usage tab splits in two: a **Usage** guide that trains a new
operator, and **Features** as a per-tool reference. Built from the
[usage guide spec](specs/implemented/docs-usage-guide-spec.md).

### Added

- **Usage** tab, first after Home: Start here, Roles, access and kit, Glossary,
  steps 1–9 (Plan it, Build the workbooks, Draw and fill rosters, Register and build
  the site, Connect the workbooks, Print, Rehearse, Run the day, When something's
  wrong), the scorer and desk handouts, and After the event.
- Features pages: [Schedule board](features/schedule-board.md),
  [Score entry](features/score-entry.md),
  [The scoring workbook](features/scoring-workbook.md) (every tab and the whole SAGE
  menu) and [Team workbook](features/team-workbook.md).
- A **Used in:** line at the top of every features page, linking the Usage steps
  where the tool comes in.
- This changelog, and the docs version in the footer.
- Checklists render as task lists.

### Changed

- The **Features & Usage** tab is now **Features**, a reference grouped as Public
  pages, Running the day, Scoring workbooks, and Planning and print tools.
- Control Center's sections follow the order of its tabs. *Entering a score* is on
  its own page, Score entry.
- The Dual Meet and Standard Tournament generator pages keep what each generator
  builds, its rules and its refusals. The SAGE menu moves to The scoring workbook,
  and the step-by-step to Usage step 2.
- Tournament Hub's schedule board section moves to its own page.
- The scorer page and event attendance pages are reference only. Their step-by-step
  is the scorer and desk handouts.
- [Adding a new event](technical/adding-a-new-event.md) is the admin's mechanics page
  for Usage steps 4–6, in the order register → site → workbooks, with the scorer
  page and the service-account share as steps of their own.
- Technical overview: Event attendance is listed under Backend.
- Home: four sections, Usage first.
- Usage, Features and Technical pages are written in the present tense. Their change
  history is recorded below.

### Removed

- `features/preparing-an-event.md`. Its content is in Usage steps 1–7.
- `features/running-an-event-day.md`. Its content is in Usage step 8 and After the
  event.
- The sync pipeline's *Baseline: the time-based trigger* section. Recorded below.

### Fixed

- Features overview: three kinds of event (standard, dual meet, team), not two.
- Adding a new event: both masters carry the sync script; only a hand-made workbook
  needs it pasted in.
- Technical overview: three Apps Script files live in `sage-tools-api/apps-script/`;
  event attendance is `src/attendance/`, part of the API.
- Home: `sage-tools-api` also runs attendance and score entry, and holds the live
  push Worker (on Cloudflare); there are five generator tools.

### History

- **Control Center** was first called **Match Control**. The file, the URL and every
  reference moved together; `tools/match-control.html` stays as a redirect stub. The
  [console](specs/implemented/match-control-console-spec.md) and
  [Awards tab](specs/implemented/awards-podium-tab-spec.md) specs predate the rename.
- **Pickle for Sight's attendance** is the earlier, per-workbook version: an
  `attendance.gs` web app in each workbook, one row per pair slot, no desk links and no
  Attendance tab. It was removed from `sage-tools-api`; its last version is
  `apps-script/attendance.gs` at commit `198f02c`. Every later event uses the API's
  `ATTENDANCE` tab, which the API creates in a workbook made before the generators
  added it.
- **The Bracket Generator** replaced four near-identical copies: two event-site
  templates and one live event's copy, which had drifted to a pre-S.A.G.E. palette.
  That event's copy became a redirect stub; archived events' copies are frozen. Adding
  keep-apart groups left a draw without groups byte-for-byte the same.
- **The generators** replaced duplicating the last event's workbook and
  find-replacing every category key, court number and team code by hand. The dual-meet
  generator's spec was written before the workbook was read closely, hence its §13;
  every bug found while building the generator was a block one row off, which is why it
  logs its layout.
- **The time-based sync trigger.** Before the lock-based sync, `sheets-sync.gs`
  scheduled a one-shot `runIfSettled` trigger from every edit. Measured on the
  Piggleball workbook on 1 October 2026, the delay from the last edit to the sync
  starting was 119, 70, 74, 22 and 108 s across five bursts: a median of about 74 s
  against the 3 s intended. Each `onEditInstallable` run took 1.3–3.3 s, mostly
  deleting and recreating triggers, and parallel edits raced on that and left stray
  triggers, so a workbook could sync twice. The lock-based sync replaced it; a
  non-holder run takes 0.6–2.2 s.
- **Live push** replaced polling GitHub Pages as the main delivery path. With polling
  alone, a published score took about 35–40 s to reach a viewer.
- **The PickleDrive workbook** was trimmed on 5 October 2026: the `StackCache` tab, a
  rewritten matchup family and 15 named functions removed, with every published value
  unchanged.
- **`completedAt`** is newer than the first published snapshots. A snapshot from
  before it uses the per-browser `syncedAt` fallback.
- **The team template.** PickleDrive Club One Year Celebration, the first team event,
  was hand-built as `events/pickledrive-anniversary-2026/` before the team template
  existed.
- **`sage-tools-api` 3.0.0** restructured the service. Before it, the service was a
  feature-sliced, layered monolith with hand-wired constructor injection: each service
  was coded against the concrete object it received, routes did their own auth and
  error mapping, and `Server` imported every feature. `/v1` was the partial REST
  surface of the 2.x releases.
- **Control Center's Match Finder refresh** used to re-run the search box's text, so
  pausing mid-word swapped the list for "Several pairs match" and the pinned search box
  lost its scroll. It redraws the search that was run.
- **The Tournament Calculator's legend** used to infer extra rounds from `plan.byes`,
  and said "no preliminary rounds needed" above a chart showing two.
- **The service-account share** inherited from `1. TOURNAMENTS` was confirmed on
  2026-10-08: Piggleball's workbook there lists the account as Editor.

## [1.0.0] — 2026-10-08

The docs as they stood when versioning began, at commit `cf8a4ae`: Home and the
Features & Usage, Technical and Specs tabs. Earlier changes are in the repo's git
history.
