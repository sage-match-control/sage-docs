# Spec — Team Tournament Master (the team workbook generator)

> **Status: not started.** Nothing here is built. Written 2026-10-05, after the
> first team event ran, from what is known of the PickleDrive workbook
> (**2026-10-03 PickleDrive Club One Year Celebration**) and of the two existing
> generators. **A proposal, not a settled brief:** §8 lists the questions the
> owner has to answer first, and the work is large enough that it should be
> phased (§6) the way the dual-meet generator was. §2.2 (later playoff rounds
> filled by formula) and §2.1's Pampanga Inter-Club items were added on 2026-12-06, after
> Pampanga Inter-Club Day 2, and later that day §2.3 (what the hand-built Pampanga workbooks got
> wrong), the per-division inputs in §4, the checks in §5 and the open questions Q6–Q8 in §8.
>
> Split out of [Team tournament](../implemented/pickledrive-club-anniversary-team-tournament-spec.md)
> §15 item 5 ("consider a *Team Tournament Master* sheet generator. This event's
> workbook was built by hand."). Its sibling,
> [Team tournament event-site template](../implemented/team-tournament-template-spec.md), is the
> website half and is separate.

Build the third generator: a **SAGE Team Tournament Master** workbook whose
`SAGE -> Generate event tabs` menu builds a team event's whole scoring workbook,
as [`dual-meet-generator.gs`](../implemented/dual-meet-sheet-generator-spec.md) does for
a dual meet and [`standard-tournament-generator.gs`](../implemented/standard-tournament-master-spec.md)
does for a standard tournament. Today the team workbook is built by hand and carries a formula load that made
Sheets API reads take up to 58 s on event day.

---

## 1. Why a generator, and why now

- The format has been run four times (PickleDrive, the Millennium Invitational, Ladies' Dink and the
  Pampanga Inter-Club), each workbook after PickleDrive's a copy of an earlier one changed by hand. The workbooks are the
  only specification of themselves, and a copy changed by hand carries the faults of §2.3.
- A hand-built workbook cannot carry the fixes in
  [Team workbook recalculation](../implemented/team-workbook-stack-cache-spec.md) (the hidden
  `StackCache` tab, the matchup family reading `MatchLookup`, the 15 unused named functions removed)
  unless every future workbook repeats them by hand. A generator builds them in once.

## 2. What the generator must produce

From the PickleDrive workbook, a team workbook has these parts (the names are the
ones `sage-tools-api` and the site depend on):

| Tab | Role | Read by |
| --- | --- | --- |
| `CSV` | one row per match: `matchNumber`, `matchUp`, `court`, `Schedule`, `CourtAssignment`, `teamCode1`, `team1Player1`, `team1Player2`, `team1Score`, `teamCode2`, … | the sync (`matchesSheetName`) |
| `STANDINGSCSV` | one row per team and per playoff slot: `teamCode`, `teamName`, `totalPoints`, `totalOpponentPoints`, `quotient`, `bracket` | the sync (`standingsSheetName`) |
| `Teams` | the roster: two players per pair, with level and gender (eight per team at PickleDrive, six in Pampanga's Choice and Select, four in its Prime). The row order sets who plays in which pair (§2.3) | the sync (`rosterSheetName`, default `Teams`) |
| `MatchUps` | the organiser's entry tab: team names, the group draw, and the playoff seeds (the workbook's entry **is** the decision about who advances) | formulas |
| `SCHEDULE` | the court-block grid scorers type scores into: 8-column court blocks, two rows per slot, the same geometry every other workbook has ([Control Center score entry](../implemented/control-center-score-entry-spec.md) §3) | scorers, score entry, `sheets-sync.gs` |
| `Court Control` | which match is on which court now | operators, the schedule board |
| `Standings`, `MatchLookup` | the workbook's own working tabs; the site ignores `Standings` | formulas |
| `StackCache` (hidden) | `SCHEDULE`'s stacked columns built once | the named functions |
| `ATTENDANCE` | empty, with the header `src/attendance/domain/attendanceTab.mjs` requires (both existing generators add it) | attendance |

plus the workbook-level **named functions** (`STACKBLOCKS`, the `GET…BYMATCH…`
and matchup families) that the formulas call.

### 2.1 What the team events after PickleDrive added

The Millennium Invitational, Ladies' Dink and the Pampanga Inter-Club changed their workbooks by
hand. A generated workbook carries these too:

- **Show lineup.** A tick box in `MatchUps` column Q on each matchup block's first row.
- **`lineupShown`.** A last column in `CSV`, filled from that box:
  `=ARRAYFORMULA(IF(B2:B="",,COUNTIFS(MatchUps!C:C,B2:B,MatchUps!Q:Q,TRUE)>0))`. An event with
  `lineupReveal: true` shows a match's players on its public pages only when this is `TRUE`.
- **Spare rows.** `CSV` may keep rows ready below the matches. A row whose first team code is `-`
  isn't a match: the site and `sage-tools-api` skip it.
- **Pairs per matchup other than four** (the Pampanga Inter-Club, set by `display.pairs`): three
  matches (WD, MD, XD), or two with a mixed doubles decider played only at 1–1.
- **Divisions.** `STANDINGSCSV` gains a `division` column (`Select`, `Prime`) when an event has
  them, and `bracket` may be a word (`Prime`). Team codes carry the division's letter (`SA1`, `PA`).
- **More stages.** A second round robin (`RR2-<slot>`) and tiebreaker matches between teams level
  in a bracket (`TB-<slot>_<pair>`), beside QF, SF, Br and Fi.
- **Named playoff slots.** Each playoff slot is one cell (the Pampanga workbook's `Standings`
  column N, with the stage prefix added beside it), and every matchup string, `MatchUps` row and
  `SCHEDULE` code reads that cell, so a slot is changed in one place. A slot holds a placeholder
  (`S1`, `P1`) until it is filled.

Tiebreaker rows (codes ending `_TB`) were left out, by the owner's decision of 7 November 2026.
That decision no longer fits the list above: a decider played only at 1–1 **is** a `_TB` row. Pampanga's
Prime decider is `PA_TB` v `PB_TB`, in the same `matchUp` as the MD and WD rows, and the site and
`sage-tools-api` skip it by the existing `_TB` rule once it isn't needed. A generator that makes the
two-match-and-decider format writes `_TB` rows. Whether it also writes Ladies' Dink's kind, a tiebreaker
game after a level matchup of an even count, is open (§8, Q6).

### 2.2 Later playoff rounds fill themselves

The organiser types only the teams that come out of the group stage: the first playoff round's
slots (the quarterfinal slots, or the semifinal seeds when there are no quarterfinals). Every later
slot is a formula in its slot cell, worked out from the scores. Decided by the owner on
6 December 2026, after Pampanga Inter-Club Day 2. On that day the four Select semifinal slots were
typed in the wrong order, so SF1 became the winners of QF2 and QF4 instead of QF1 and QF2.

- **What fills each slot.** A semifinal slot is the winner of its quarterfinal (`SF-S1` the winner
  of QF1, and so on). Gold's two slots are the semifinal winners, and Bronze's are the semifinal
  losers. The slot order comes from the generator, so the pairing in the
  event's spec cannot be typed wrong.
- **When a matchup is decided.** It is decided when the first side reaches **2 match wins**. That
  covers a three-match matchup (WD, MD, XD) and a two-match matchup with a decider at 1–1, where
  the decider counts. The slot fills as soon as one side has won, even while the matchup's last
  match is still on court. An event whose matchups have another count of matches, or whose winner
  is decided by total points (`teamScoring` `"points"`), needs its own rule written into its spec.
  Under the points rule, the slot fills only once every match is scored.
- **Before that.** The slot holds its placeholder (`SF-S1`, `Br-S1`, `Fi-S1`), the same value as
  before anyone typed. The site and `sage-tools-api` read it with no change: they cannot tell a
  slot filled by a formula from one typed by hand.
- **An override cell** sits beside each formula slot. A team code typed there takes the slot (for a
  walkover or a ruling), and clearing it gives the slot back to the formula. Nobody types over the
  formula itself.
- **Count match wins from the scores.** Use the matchup's pair-win columns directly, never a
  "Winner" column that compares them with a fixed games-per-matchup cell. On Pampanga Day 2,
  `Standings!K` compared them with `Games per match` = 2. It never named the winner of a
  three-match Select matchup, or of a Prime matchup that went to its decider.

Example, for a quarterfinal in `Standings` row 103 (first side's slot `N103`, second side's
`N104`, match wins in `E103` and `I103`), with its semifinal slot in `N117` and that slot's override cell in `M117`:

```
=IF(M117<>"", M117, IF(E103>=2, N103, IF(I103>=2, N104, "S1")))
```

### 2.3 What the hand-built Pampanga workbooks got wrong

The two Pampanga workbooks (58 teams and 342 matches on Day 1; two divisions and 228 matches on Day 2;
18 courts) were copies of an earlier event's, changed by hand. Each item below was found and fixed by
hand between 29 November and 4 December. A generated workbook must not have it, and the verify script
(§5) checks for each one.

- **Roster order.** The order of a team's rows in `Teams` sets its pairs: in Pampanga's workbooks rows
  1–2 are WD, 3–4 MD, 5 the XD woman and 6 the XD man (Prime: 1–2 WD, 3–4 MD). The organiser's list
  gives each team as 1–2 MD, 3–4 XD, 5–6 WD (Prime 1–2 MD, 3–4 WD). Pasted in its own order, it pairs
  players wrongly, and a dozen teams were re-paired on 1–2 December. The generator labels every
  `Teams` row with its pair, from the pair table, so a roster is entered pair by pair.
- **The lineup formula.** `MatchUps` column O ("Player") was filled down with the first matchup
  block's range, so every team showed the first team's players, in `CSV` too. Each block needs its
  own range. The pair codes in column N (1–6) were typed into every block by hand; the generator
  writes them, so a matchup names its players before anyone sets a lineup (at Ladies' Dink, unset
  codes left every match reading *Lineup not set*).
- **Sizes that didn't follow the event.** `StackCache` stacked courts 1–6 and four stale blocks,
  not all 18 courts. `CSV` and `MatchLookup` covered row ranges that missed most matches (Day 1's
  `CSV` found matches 1–6 only). The generator sizes `StackCache`, `CSV`, `MatchLookup` and
  `Timeline` from the courts and the match count.
- **Match numbers.** Day 2's `SCHEDULE` had no match numbers (every one `-`), and Day 1's had gaps
  where copied blocks were cleared. The generator numbers matches 1 to *n* in slot order, then court
  order.
- **Headers and codes.** `STANDINGSCSV`'s `bracket` header read `Acket`, then `Bracket` (the site
  needs `bracket`). Day 2's team codes were `S-A1` (the hyphen breaks a code) and `SCHEDULE` had
  `p-B`. The generator writes every header and code from one table of constants.
- **Leftovers.** Earlier copies of tabs (`[INITIAL]`, `[V2]`), stale court blocks beside `SCHEDULE`,
  and Day 2 starting as a copy of Day 1 with Choice's teams in it. A master holds none.
- **Values that published badly.** `lineupShown` published `#REF!` on 250 Day 1 rows; `CSV`'s player
  columns showed `#N/A` and `#REF!` before they were wrapped in `IFERROR`; a name with an empty
  second part published with a trailing space.

## 3. The hard constraint: named functions

Named functions cannot be created, edited or deleted through the Sheets API or
Apps Script. So, as with the dual meet's `Named Function library`
([technical page](../../technical/named-function-library.md)), they live **in the
master workbook** and reach a generated workbook by copying the master, never by
the script writing them. That fixes the shape:

- The master is a normal Google Sheet carrying the optimised named functions, a
  pristine prototype of each rebuilt-in-place tab, `sheets-sync.gs` and
  `team-generator.gs`, and no event data.
- An event is made by copying the master (the calculator-style **/copy** handoff the
  other two masters use), running the generator, which fills the tabs.
- The master keeps the `SAGE … Master` name so `sheets-sync.gs`'s **Replace shared
  secret** offer works (`secretMenuItem_`).
- Changing a named function is a person in the Sheets UI, followed by a new master:
  document that in the generator's technical page, as the dual-meet one does.

## 4. Inputs

What the generator needs that a person decides. The standard and dual-meet generators
take a Tournament Calculator CSV; the calculator has no team format today, so either
it grows one ([Calculator team format](calculator-team-format-spec.md); §8, Q1) or the sidebar takes everything.

| Input | Notes |
| --- | --- |
| Event title, date, venue/facility | as the other generators; the workbook is renamed `<date> <title> - <FACILITY>` on success |
| Teams | a name each, and a group (bracket) |
| Rosters | two players per pair: name, level, gender, entered pair by pair against the labelled `Teams` rows (§2.3). Pasted from a sheet or CSV |
| Pairs per matchup | the pair table (MD, WD, XD, XD at PickleDrive; WD, MD, XD in Pampanga's Choice and Select; MD, WD and an XD decider in its Prime), and whether the last pair is a decider played only when level (a `_TB` row, §2.1). **Per division** when there are divisions |
| Divisions | optional: each group's division (`Select`, `Prime`), for the `division` column. Each division has its own pairs per matchup, courts, group stage and playoff: Pampanga's Day 2 workbook held Select (three matches, courts 7–18) and Prime (MD and WD and a decider, courts 1–6) side by side |
| Courts and slot length | the courts (10 at PickleDrive, 18 at Pampanga, split between divisions) and the slot length (25 minutes at both); how many of a matchup's matches share a slot (PickleDrive pairs 1–2 then 3–4; Pampanga's Select all three at once, its Prime MD and WD, then the decider) |
| Group stage | a round robin within each group (the matchup list and its order), a **partial round robin** whose matchups are drawn in the workbook (Pampanga's Prime: 7 teams, 4 matchups each), or a **second round robin** of the group winners (Pampanga's Choice: 14 winners in 4 groups, `RR2` codes) |
| Playoffs | stages (QF, SF, Bronze, Final) and how many advance, and the minutes left before each round (25 at Pampanga). The organiser types the group-stage qualifiers into the first playoff round's slots, and every later round fills by formula (§2.2) |
| Sync | the facility name and day key, set through **SAGE → Set up live sync** as in every workbook |

## 5. Design principles (taken from the two existing generators)

- **Rebuild in place, refuse a rerun.** Like the dual-meet generator, a run that dies
  halfway cannot be retried, so a refusing-to-run check on the master's pristine
  prototype shapes comes first, and a verify script exercises the whole run.
- **A verify script against a mocked Sheets API** (`apps-script/verify-team-generator.mjs`,
  on the same `mock-apps-script.mjs`), checked against the PickleDrive workbook's
  published numbers: 152 matches, 38 matchups, QF/SF/Bronze/Final numbering. It also scores the
  playoffs to check §2.2: every later slot holds its placeholder until its matchup is decided, then
  takes the winner (or, for Bronze, the loser) at 2 match wins, and a team in the override cell
  takes the slot. A second scenario runs at Pampanga's size and shape: Day 1 (58 teams in 14
  groups, a second round robin, 342 matches on 18 courts) and Day 2 (Select and Prime in one
  workbook, 228 matches, Prime's `_TB` deciders). Both check every item of §2.3: each `Teams` row's
  pair label, each team's own players in `CSV`, every court in `StackCache`, every match found in
  `CSV`, match numbers 1 to *n* with no gap, the exact headers and codes, no tab beyond the
  master's, and no error value or trailing space in `CSV` or `STANDINGSCSV`.
  `verify-attendance.mjs` also gets a check that no top-level name collides with the
  other `.gs` files, which share one script project per workbook.
- **Pinned tab GIDs.** `SCHEDULE` and `Court Control` GIDs are pinned in
  `sheets-sync.gs`; the master must keep them.
- **The template's data contract.** The generated `CSV` and `STANDINGSCSV` columns are
  exactly what [the site template](../implemented/team-tournament-template-spec.md) and Control
  Center's `team` type read; the generator ships with a fixture snapshot of its own
  output so both can be tested without Google.
- **A light formula load.** The Pampanga audit of 4 December counted 61,083 formulas in Day 1 and
  54,516 in Day 2; deleting leftovers and unread columns brought them to 48,609 and 40,933. The
  master starts from the lighter shape and builds in the rewrites the audit proposed but nobody
  applied: a helper key column for the player-name lookup (`GETPLAYERNAMESBYTEAMCODE`), `CSV`
  reusing `MatchLookup` with array lookups, `Standings`' totals by `SUMIFS` over a helper winner
  column, and `Timeline` as one `COUNTIFS` grid. It carries only the live conditional-format rules
  (`SCHEDULE`'s bracket colours) and none of the dead ones the audit found.
- **Written as phases**, like the dual-meet generator's three.

## 6. Phases (proposed)

| Phase | Builds | Done when |
| --- | --- | --- |
| 1 | The master workbook (optimised named functions, `StackCache`, prototype tabs) built by hand from the PickleDrive workbook (or Pampanga's Day 2, Q7), with `team-workbook-stack-cache-spec` applied. No script yet | A copy of the master, filled by hand, syncs in under 6 s |
| 2 | `team-generator.gs`: `Teams`, `MatchUps`, `Standings`, `MatchLookup`, `STANDINGSCSV` and `ATTENDANCE` from the sidebar inputs | The verify script reproduces PickleDrive's team rows and standings columns, and Pampanga's pair-labelled `Teams` rows and divisions (§2.3) |
| 3 | The schedule: `SCHEDULE`, `Court Control`, `CSV`, with playoffs | The verify script reproduces PickleDrive's 152 matches, slots and playoff seeds and Pampanga's 342 and 228, with every §2.3 check passing, and the later playoff slots fill by formula (§2.2) |
| 4 | The calculator's team format and **/copy** handoff, if Q1 is yes | A plan from the calculator opens the master ready to run |

## 7. Documentation and runbook

Feature and technical pages like the other generators have
(`features/team-tournament-generator.md`, `technical/team-tournament-generator.md`),
the specs index, `sage-tools-api`'s `README.md` and `CLAUDE.md` script notes, and
`_templates/CLAUDE.md` §2 step 8 (the workbook step) for team events. A change to the
generator is not a deploy and does not bump `package.json`.

## 8. Decisions for the owner

| # | Question | Leaning |
| --- | --- | --- |
| Q1 | Does the Tournament Calculator get a team format, or does the sidebar take every input? | Sidebar only at first (phases 1–3); the calculator after |
| Q2 | Is the format fixed (4 pairs, 8 players, round-robin groups, then playoffs) or configurable? | Configurable pairs and group sizes; fixed playoff shape QF/SF/Bronze/Final. **To revisit:** Pampanga played a second round robin before its semifinals (Choice), a partial round robin and a playoff from the semifinals (Prime), and two divisions of different shapes in one workbook (§4) |
| Q3 | Who draws the groups and seeds the playoffs: the generator, or the organiser (as today)? | **Answered 6 Dec 2026:** the organiser draws the groups and types the group-stage qualifiers. Every later playoff round fills by formula at 2 match wins, with an override cell for each slot (§2.2). The site never computes who advances |
| Q4 | Do rosters come in through the sidebar or are they typed into `Teams` afterwards? | Typed or pasted into `Teams`, since captains change them through the day. Pampanga bears it out: its rosters kept changing until 2 December, three days before the event, and every change was a write to `Teams` |
| Q5 | Must it work before [Team workbook recalculation](../implemented/team-workbook-stack-cache-spec.md) is applied? | No longer open: it is applied to the PickleDrive workbook, the generator's starting point |
| Q6 | Besides deciders (`_TB` rows the format needs, §2.1), does the generator write Ladies' Dink's tiebreaker game after a level matchup of an even count, which the 7 November decision left out? | Open |
| Q7 | Is the master built from the PickleDrive workbook, or from Pampanga's Day 2, which already has divisions, `lineupShown`, named playoff slots, a decider format and the audit's cleanup? | Open. Pampanga's Day 2 is the nearer shape; PickleDrive's is the one §5's first verify scenario reproduces |
| Q8 | Does the generator pack `SCHEDULE`, or leave it empty for the operator to pack, as the standard generator does? Pampanga's Day 2 was repacked by hand on 1 December (Select in three-court lanes with two matchups interlocked, Prime beside it) | Open |

## 9. Blocked on

- Nothing hard. [Team workbook recalculation](../implemented/team-workbook-stack-cache-spec.md) is applied to the PickleDrive
  workbook, which is the generator's starting point; the master is built from it by hand in the Sheets UI.
- Nothing from the website: the [template](../implemented/team-tournament-template-spec.md) reads
  the published tabs and can be built first or in parallel.

## 10. Out of scope

- The site template, Control Center and `sage-tools-api` (the sync, score entry and
  attendance already work on a team workbook).
- Bracket drawing and the Bracket Generator's name import, which are per-category.
- Scoresheets for team codes.
