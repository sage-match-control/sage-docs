# Spec — Pampanga Pickleball Club Inter-Club Tournament, Year-End 2026

> **Status: not started.** Written 2026-11-29 from the organiser's pubmats and the owner's answers
> in chat that day (§7). It holds the event, its three divisions, their formats and rules, the
> workbook contract the site is built against (§4.1), the Day 1 workbook's first read (§4.2), the
> labels (§4.3), what the engine does not do yet (§5) and the build's phases (§6); §8 lists the
> questions still open. Each phase's edits, checks and fixture follow the
> [event spec template](../event-spec-template.md).
>
> **Deadline.** The event is on **Saturday 5 and Sunday 6 December 2026**. The site repo takes no
> merge within 3 days of an event, so **everything reaches the site's `main` by Tuesday
> 1 December**. After that, push only with the owner's explicit go-ahead. The engine changes in §5
> are the risk to that date.

Build the event pages for the **Pampanga Pickleball Club Inter-Club Tournament, Year-End 2026**,
a two-day **team** tournament organised by **Daily Rally** (Daily Rally Pickleball Club) and
presented by **Dr. Daily**, on **5–6 December 2026** at the **Pampanga Pickleball Center**, and
register the event so the live system knows it. It has three divisions: **Choice** on Day 1,
**Select** and **Prime** on Day 2.

It is a `"team"` event, the fourth after PickleDrive, the Millennium Invitational and Ladies'
Dink, and the first with more than one division, more than one day or a second round-robin
round.

**Words.** This spec uses the engine's terms, not the pubmat's:

| This spec | The pubmat | What it is |
| --- | --- | --- |
| **Matchup** | team match | Two teams meeting: all their matches against each other, sharing one `matchUp` value |
| **Match** | game, pair match | One doubles match within a matchup (MD, WD or XD): one row of `SCHEDULE` and `CSV` |
| **Bracket** | bracket | A round-robin group |
| **Match points** | match points | Prime's 3/2/1/0 per matchup result, used only to break ties. Not a count of matches won |

---

## 1. Event facts

From the pubmats and the owner.

| Fact | Value |
| --- | --- |
| Organiser | Daily Rally (Daily Rally Pickleball Club, est. 2025). Presented by Dr. Daily |
| Event name | Pampanga Pickleball Club Inter-Club Tournament, Year-End 2026 |
| Dates | Saturday 5 and Sunday 6 December 2026: two days |
| Venue | Pampanga Pickleball Center, **18 courts** |
| Workbooks | **One per day**, so each day is one facility in `events.json` |
| Day 1 | Choice Division |
| Day 2 | Select Division and Prime Division, in the same workbook, sharing the 18 courts |
| Start | **9:00 AM** both days, assumed until the organiser confirms. The slots, and how Select and Prime share the courts on Day 2, come from each workbook's `SCHEDULE`, as at every event |
| Event key | `pampanga-interclub-2026`; pages at `events/pampanga-interclub-2026/` |
| Day keys | `pampanga-interclub-day1` (Choice), `pampanga-interclub-day2` (Select and Prime) |
| Staff pages | Desk links for attendance and scorer links for score entry (Q20) |
| Short link | `tinyurl.com/SAGExInterclub2026`, to `https://sage-match-control.github.io/events/pampanga-interclub-2026/`. The owner creates it in TinyURL |
| Not on the site | The sponsors, side-out scoring, the time limits (none), the general conduct rules |

Rules for every division:

- **One player, one team, one division** for the whole tournament.
- **Only approved rostered players** may play. There are no substitutes.
- **Forfeit:** a team not on court 5 minutes after the third call loses that match **11–0**. The
  operator enters it as an ordinary score.

---

## 2. Choice and Select: the matchup

The two divisions share the same shape of team and matchup.

- **6 players per team**, in **fixed pairings** for the whole tournament: one MD pair, one WD
  pair and one XD pair.
- A matchup is **all three matches, MD + WD + XD**, whatever the first two results are. The team
  that wins 2 of 3 wins the matchup, so a matchup is never level.
- **Ranking in a round-robin bracket:**
  1. Most matchups won.
  2. Two teams level: their head-to-head matchup. It always has a winner: the two met once, and a
     matchup of three matches is never level.
  3. Three teams level: their whole record in the bracket, **all** its matches, not only those
     among the tied teams: matchups won, then matches won, then point differential. Matchups won
     cannot separate teams already level on it, so in effect it is matches won, then point
     differential. When a step leaves two of them level, those two go to their head-to-head
     matchup.
  4. Three still level after point differential: a **tiebreaker match**, to **7**, win by 1. It
     is **not** laid out in the workbook in advance: the operators add it only when it is needed,
     so it is never greyed out, and once added it is a match left until it is played. The
     organiser decides on the day how three teams play it. Until it settles the order, the site
     shows the three as **Tied**.
- **Scoring:** every match is to 11, win by 1, except the **Gold and Bronze** matchups' matches:
  to 11, win by 2, capped at 15. The cap is the referee's; the site does not check it.

### 2.1 Choice Division (Day 1)

**Round 1, eliminations:** 58 teams in 14 brackets, **A–N**, each a single round robin. A and N
have 5 teams; B–M have 4 each. The **top 1** of each bracket advances: 14 teams.

**Round 2, championship round:** the 14 winners in 4 brackets, each a single round robin. The
**top 1** of each advances.

| Bracket | Winners of | Teams |
| --- | --- | --- |
| 1 | A, B, C | 3 |
| 2 | D, E, F, G | 4 |
| 3 | H, I, J, K | 4 |
| 4 | L, M, N | 3 |

**Semifinals:** SF1 is Bracket 1's winner v Bracket 2's; SF2 is Bracket 3's v Bracket 4's.
**Gold:** the semifinal winners (the loser takes silver). **Bronze:** the semifinal losers.

| Stage | Matchups | Matches |
| --- | --- | --- |
| Round 1 | 92 (10 in each 5-team bracket, 6 in each 4-team) | 276 |
| Round 2 | 18 | 54 |
| Semifinals, Bronze, Gold | 4 | 12 |
| **Day 1** | **114** | **342** |

On 18 courts that is about 19 full rounds of matches, before Round 2 and the playoffs wait on the
stage before them.

### 2.2 Select Division (Day 2)

**Round 1, eliminations:** 22 teams in 4 brackets, each a single round robin: **A 6, B 5, C 5,
D 6**. The **top 2** of each bracket advance: 8 teams.

**Quarterfinals**, fixed crossovers, #1 seeds v #2 seeds:

| QF | Matchup |
| --- | --- |
| 1 | A1 v D2 |
| 2 | B1 v C2 |
| 3 | C1 v B2 |
| 4 | D1 v A2 |

**Semifinals:** SF1 is the winners of QF1 v QF2; SF2 the winners of QF3 v QF4. **Gold** and
**Bronze** as in Choice.

| Stage | Matchups | Matches |
| --- | --- | --- |
| Round 1 | 50 (15, 10, 10, 15) | 150 |
| Quarterfinals, semifinals, Bronze, Gold | 8 | 24 |
| **Select** | **58** | **174** |

---

## 3. Prime Division (Day 2)

- **4 players per team: 2 men, 2 women.**
- A matchup is **MD + WD**. At **2–0** it is over. At **1–1** an **XD decider** is played: each
  team picks any 1 man and 1 woman from its four, a pair that may change from one matchup to the
  next. Both teams declare their pair before either is revealed; the desk handles that, and the
  site shows the pair as soon as it is in the workbook. The decider's players' names are recorded
  in the workbook like any other match's.

**Round 1, eliminations:** all 7 teams, **A–G**, in one bracket, a **partial round robin**:
each team plays **4 different opponents**, drawn at the Official Bracket Draw. That is 14
matchups, entered in the Day 2 workbook like any other. Teams are ranked first by matchups won;
the **top 4** advance.

**Semifinals:** SF1 is seed #1 v #4, SF2 #2 v #3. **Gold** and **Bronze** as in the other
divisions. Every playoff matchup is MD + WD with an XD decider at 1–1, as in Round 1.

**Match points**, used only to break ties:

| Matchup result | Match points |
| --- | --- |
| Won 2–0 | 3 |
| Won 2–1 | 2 |
| Lost 1–2 | 1 |
| Lost 0–2 | 0 |

**Point differential** is points for minus points against, from the **MD and WD matches of the
elimination round only**. XD matches never count towards it. The Standings table shows it.

**Ranking ties:**

- **Two teams level:**
  1. Their head-to-head matchup.
  2. If they did not meet: total match points, then point differential.
  3. Still level: a **tiebreaker match**, to **7**, win by 1. Which pair plays it is decided on
     the day. It is laid out in the workbook in advance; when it isn't needed, the site shows it
     greyed out, not as a match left (§5.2).
- **Three or more teams level:**
  1. Head-to-head matchups won, but only if every tied team met every other.
  2. Total match points.
  3. Point differential.
  4. A tie that comes down to two teams goes to the two-team rules.
  5. Three or more still level after point differential: the organiser decides. The site shows
     them as **Tied**, as the `"games"` ranker already does for a tie it can't break.

**Scoring:** elimination and semifinal matches to 11, win by 1. **Medal matches** (Gold and
Bronze) to 11, win by 2, capped at 15; the cap is the referee's.

| Stage | Matchups | Matches |
| --- | --- | --- |
| Round 1 | 14 | 28–42 |
| Semifinals, Bronze, Gold | 4 | 8–12 |
| **Prime** | **18** | **36–54** |

**Day 2** in all: 76 matchups and about 210–228 matches on 18 courts, about 12–13 full rounds.

---

## 4. Inputs

| Input | Status |
| --- | --- |
| Pubmat | The owner has it: the key visual, the team composition and schedule posters, and each division's mechanics. To be staged untracked in `events/<event-key>/assets/`. **Reference only: never committed** |
| Logo | The tournament's title graphic (paddle, ball and the stacked title) heads the Hub and the board; the Daily Rally badge goes elsewhere on the page, its spot chosen in the build. Neither image file is in yet: both are needed as files, not crops of the pubmat |
| QR image | Not yet in. The owner makes it from the short link, as `qr.png` |
| Day 1 workbook | Not yet made. Follows §4.1 (Q18) |
| Day 2 workbook | Not yet made. Follows §4.1, and holds Prime's drawn matchups and its tiebreaker matches (Q18) |
| Teams and rosters | Not yet in: 58 + 22 + 7 = 87 teams, about 508 players |

**Palette, to be sampled from the pubmat and measured (template §1.5):** cream background (about
`#F8E5C3`), charcoal, orange, mid grey, olive green, and the yellow-green of the ball. The display
lettering is a heavy, wide, slanted sans serif.

### 4.1 The workbook contract

The site is built **first**, against a fixture in this shape, and the two workbooks are made to
produce it. Whoever builds a workbook follows this section; the first copy of each is checked
against it on the day it can be read, before the dry run. Anything a workbook cannot do as written
here is raised then, not worked around on the site.

**The three tabs the sync reads**, with the columns of every past team workbook. Nothing is added
to `CSV` or `Teams` (an extra column the site doesn't use, such as Millennium's `lineupShown`, is
ignored); `STANDINGSCSV` gains two columns: `division`, which Day 2 needs and Day 1 may leave out
(every Day 1 team is Choice), and `club`.

| Tab | Columns |
| --- | --- |
| `CSV` | `matchNumber`, `matchUp`, `court`, `Schedule`, `CourtAssignment`, `teamCode1`, `team1Player1`, `team1Player2`, `team1Score`, `teamCode2`, `team2Player1`, `team2Player2`, `team2Score` |
| `STANDINGSCSV` | `teamCode`, `teamName`, `totalPoints`, `totalOpponentPoints`, `quotient`, `bracket`, **`division`** (`Choice`, `Select` or `Prime`), **`club`** (the club's short code, the key of its logo; Q29) |
| `Teams` | A header row with `Team Code` and `Player` (`Level` and `Gender` optional), one row per player; published as `teamCode`, `player`, `level`, `gender` |

The site computes every ranking here from the `CSV` rows. It reads `STANDINGSCSV` for each team's
name, bracket and division, not for its totals.

**Team codes.** One per team, unique within the day, with no `-` or `_` in it:

| Division | Code | Example | `bracket` |
| --- | --- | --- | --- |
| Choice | Round 1 bracket letter + number | `A1`–`A5`, `B1`–`B4` … `N1`–`N5` | `A` … `N` |
| Select | `S` + bracket letter + number | `SA1`–`SA6`, `SB1`–`SB5`, `SC1`–`SC5`, `SD1`–`SD6` | `A` … `D` |
| Prime | `P` + team letter | `PA` … `PG` | `Prime` |

**Match codes** (`teamCode1`, `teamCode2`) are `<side>_<pair>`, as at every team event:

| Pair | Choice and Select | Prime |
| --- | --- | --- |
| `1` | WD | WD |
| `2` | MD | MD |
| `3` | XD | (none) |
| `TB` | (none) | The **XD decider**: `PA_TB` v `PC_TB`, in the same `matchUp` as the MD and WD rows |

Prime's decider uses the existing `_TB` rule unchanged: once MD and WD are both played and one side
has won both, the decider is not needed and is not a match left. That is already what the site and
`sage-tools-api` do for any matchup. What changes is Prime's ranking: the decider **counts** for
the matchup and its match points, and never for point differential (§5.2).

The pair numbers are the Day 1 workbook's (pair 1 is the two women, pair 2 the two men, pair 3
mixed); `display.pairs` in `events.json` labels them, so the order on the site is the event's.

**`matchUp`**: one value per matchup, unique within the day, written `<side> v <side>` from the
two sides' placeholder or team codes: `A1 v A2`, `RR2-BrA v RR2-BrB`, `SF-1 v SF-2`, `SA1 v SA2`,
`PA v PC`, `SF-P1 v SF-P4`. Every row of a matchup carries the same value, and it stays the same
when the organiser types a team into a slot.

**Playoff and Round 2 sides** are `<stage>-<slot>`. Until the organiser types the team in, the slot
is a **placeholder** that is never a team code; the organiser then replaces it with the team's code
(`SF-1` becomes `SF-B3`), as at every past team event. Who advances is what the organiser types:
the site's standings never move a team on their own. (Filling a slot by formula from the
standings, so nobody has to type it, would be better: it is a workbook improvement for later, and
the site needs no change for it, since it reads the same code either way.) Day 1 has one division, so its placeholders
are the Day 1 workbook's own; Day 2's carry a division letter, because Select and Prime both have
semifinals and medal matches.

| Division | Stage | Placeholder sides | Filled by |
| --- | --- | --- | --- |
| Choice | Round 2, **new stage `RR2`** | `RR2-BrA` … `RR2-BrN` | The winner of Round 1 bracket A … N |
| Choice | `SF` | `SF-1` … `SF-4` | The winner of Round 2 bracket 1 … 4. SF1 is `SF-1` v `SF-2`, SF2 `SF-3` v `SF-4` |
| Choice | `Fi`, `Br` | `Fi-1`, `Fi-2`; `Br-1`, `Br-2` | The winner, and the loser, of SF1 and SF2 |
| Select | `QF` | `QF-1A`, `QF-2D`, … (place, then bracket) | QF1 `QF-1A` v `QF-2D`, QF2 `QF-1B` v `QF-2C`, QF3 `QF-1C` v `QF-2B`, QF4 `QF-1D` v `QF-2A` |
| Select | `SF` | `SF-S1` … `SF-S4` | The winner of QF1 … QF4. SF1 is `SF-S1` v `SF-S2`, SF2 `SF-S3` v `SF-S4` |
| Select | `Fi`, `Br` | `Fi-S1`, `Fi-S2`; `Br-S1`, `Br-S2` | The winner, and the loser, of SF1 and SF2 |
| Prime | `SF` | `SF-P1` … `SF-P4` | Seed 1 … 4. SF1 is `SF-P1` v `SF-P4`, SF2 `SF-P2` v `SF-P3` |
| Prime | `Fi`, `Br` | `Fi-P1`, `Fi-P2`; `Br-P1`, `Br-P2` | The winner, and the loser, of SF1 and SF2 |

Choice's Round 2 brackets follow from the Round 1 bracket a team came from: 1 = A, B, C; 2 = D, E,
F, G; 3 = H, I, J, K; 4 = L, M, N. That map is in `events.json`, not the workbook. Every
placeholder's label before it fills ("Winner of A", "Seed 1") is `display.seedLabels` (Q21).

**Tiebreaker matches**, a **new stage `TB`**. Each is a matchup of its own, with codes
`TB-<slot>_<pair>` and a `matchUp` starting `TB`:

- **Prime** (two teams level, laid out in advance): placeholder sides `TB-P1` v `TB-P2` (and
  `TB-P3` v `TB-P4` for a second one), with no pair number (`TB-P1_`) until the pair is decided on
  the day. While either slot is still a placeholder the match **is not needed**: the site greys
  it out, and it is not a match left. When it is needed, the organiser types the two teams and the
  pair number (`TB-PB_2` v `TB-PE_2`).
- **Choice and Select** (three teams level, added when needed): the operators add the rows the
  organiser's format calls for, with the teams' codes typed in from the start (`TB-B2_1` v
  `TB-B4_1`). They are matches left until played.

A tiebreaker match counts for no team's record (W, L, point differential, match points). It
settles a tie, and the organiser shows the result the usual way, by typing who advances.

**A spare row** (a laid-out row that is never a match) has `-` as its first team code, as at every
past team event. A row with a team code and an empty opponent is not a spare: it reads as a match
left until it is played.

### 4.2 The Day 1 workbook, read 29 Nov

A work-in-progress copy of the Day 1 workbook ("2026-12-05 Pampanga Interclub Tournament", a copy
of the Millennium workbook: `MatchUps` with **Show lineup**, `lineupShown` in `CSV`) was read on
29 Nov. §4.1 follows it where it already had an answer: the pair numbers, the Round 2 and playoff
placeholders and the `matchUp` form.

What is already right:

- `Teams`: all **58 teams**, `A1`–`A5`, `B1`–`M4`, `N1`–`N5`, six players each, with the header
  the sync reads (`Team Code`, `Player`, `LEVEL`, `Gender`).
- `MatchUps`: Round 1 is complete, **92 matchups** (10 each in A and N, 6 in B to M), each of
  three matches, coded `<team>_<pair>`.
- `SCHEDULE`: being packed from 9:00 AM in 25-minute slots.

What has to change before it can be synced (each a workbook fix, not a site one):

1. **Round 2 brackets 2 and 3 have no fourth team.** They are laid out as `RR2-BrD`, `BrE`,
   `BrF` and `RR2-BrH`, `BrI`, `BrJ`, with an empty opponent where `RR2-BrG` and `RR2-BrK` belong.
   By the pubmat, bracket 2 is D, E, F, **G** and bracket 3 is H, I, J, **K**.
2. **Brackets 1 and 4 (three teams each) have three matchups with an empty opponent**
   (`RR2-BrC v`, `RR2-BrB v`, `RR2-BrA v`, and the same in 4). Each would read as a match left
   forever: they are removed, or made spares (`-`).
3. **`STANDINGSCSV` lists only brackets A to D** (16 of the 58 teams). Its Round 2 rows repeat
   (`RR2-BrA` twice, and so on), have no `bracket`, and leave out G and K.
4. **`CSV` is broken for now**: every row reads `#N/A` or `Not found`, and `team1Player2` and
   `team2Player2` read `#REF!`, a reference to a cell that no longer exists. It is read again once
   `SCHEDULE` is packed.

Team names read `Ch-A1` and so on, placeholders until the real names come.

### 4.3 Labels

What the site calls each thing (`display` in `events.json`; Q21):

| Thing | Label |
| --- | --- |
| Divisions | Choice Division, Select Division, Prime Division |
| Choice's rounds | Round 1, Round 2 |
| Brackets | Round 1: Bracket A … Bracket N (Select: Bracket A … D). Choice's Round 2: Bracket 1 … Bracket 4. Prime's one bracket: Prime |
| Pairs | WD Women's Doubles, MD Men's Doubles, XD Mixed Doubles; Prime's decider: XD Decider |
| Round 2 slots | Winner of A … Winner of N |
| Choice semifinal slots | Winner of Bracket 1 … Winner of Bracket 4 |
| Select quarterfinal slots | 1st of A, 2nd of D, and so on |
| Select semifinal slots | Winner of QF1 … Winner of QF4 |
| Prime semifinal slots | Seed 1 … Seed 4 |
| Gold and Bronze slots | Winner of SF1, Winner of SF2; Loser of SF1, Loser of SF2 |

Lineup checks (Q22): each pair's kind only, as warnings in Control Center (`lineupRules`). No
`display.teamColors`: each team shows its club's logo instead (§5.7).

---

## 5. What the engine does not do yet

The team engine (`lib/v1/domain/teams.js`) knows **one group stage**, then the knockout stages
`QF`, `SF`, `Br` and `Fi`, with **one set of rules per event** (`teamScoring`,
`headToHeadQuotient`, `scoring`, `display.pairs`). This event needs more. Each item is an engine
change, built test-first as its own phase before the pages (template §1.2).

1. **A second round-robin round (Choice).** Round 2's four brackets are fed by Round 1's winners.
   The engine has no group stage after a group stage. §4.1 gives it codes (the `RR2` stage,
   placeholders `RR2-BrA` … `RR2-BrN`, the bracket map in `events.json`); the engine still needs
   separate Round 2 standings and a way to show Round 1 and Round 2 apart. The largest change.
2. **Prime's XD decider and tiebreaker match.** Both are rows the workbook lays out in advance
   that may not be played.
   - **The XD decider** belongs to its matchup and **counts**: it decides the matchup, and with it
     the match points (2–1 against 2–0). It never counts towards point differential. It is coded
     `_TB` in its matchup (§4.1). Today `deciders.js` already skips an unneeded `_TB` match by its
     `matchUp`, at any stage, and `teamMatchupResult` counts a played one, so "matches left" and
     the published `completedAt` need no change; this is checked on a fixture, site and
     `sage-tools-api` both. What changes is the ranking: a group-stage `_TB` match is today
     **ranking-only** (`teamGameRecords` and `teamRankBracket`, Ladies' Dink's group tiebreaker),
     and Prime's ranker counts it for the matchup instead.
   - **The tiebreaker match** is between two teams still level after every other step, to 7, win
     by 1, with the pair decided on the day. It is the new `TB` stage (§4.1): ranking-only, and
     **not needed** while either of its slots is still a placeholder, so the site greys it out and
     it is not a match left. That rule reads only the codes and `STANDINGSCSV`'s team codes, so
     `sage-tools-api`'s `facilityCompletion.mjs` can apply it too: the two halves of the played
     rule change together, with the parity test (the workspace `CLAUDE.md`, "Things that must be
     kept in sync by hand").
   - **Choice and Select's tiebreaker match** (three teams still level, to 7) is the same `TB`
     stage, but its rows are added only when needed, with the teams typed in, so it is an ordinary
     match left until played and is never greyed out. The organiser decides on the day how three
     teams play it, so the site cannot know how its result orders them: the standings show the
     three as **Tied**, and the organiser's decision reaches the site the usual way, as the team
     typed into the next round's slot.
3. **Rules per division on one day.** Select and Prime are in one workbook and one snapshot, with
   a different matchup (3 matches against 2 + decider) and different rankings. Settings per event
   cannot tell them apart, so the engine reads each team's division from `STANDINGSCSV`'s new
   `division` column (§4.1), and a placeholder's from its slot (Day 1 is all Choice; on Day 2, a
   `QF` slot or one starting `S` is Select, one starting `P` is Prime), and applies that
   division's rules.
4. **The rankings.**
   - Choice and Select: matchups won; head-to-head for two; for three, matches won then **point
     differential**, both over the whole bracket, two left level going to head-to-head, and three
     still level to a tiebreaker match. Today's `"games"` ranker ranks by matches won, and uses
     the overall **quotient** for three or more.
   - Prime: matchups won, **match points** (3/2/1/0), a point differential from **MD and WD
     only**, a two-team fallback for teams that never met, and a multi-team head-to-head step that
     applies only when every tied team met every other.
   - **Point differential or quotient** will be a setting the owner can switch (to be talked
     through later). It is the case the not-started [Ranking rules](ranking-rules-spec.md) spec
     waits for: standings ordered by a list of named rules in `events.json` instead of another
     ranker in the engine.
   - The Standings table shows point differential (Prime for certain; Choice and Select with the
     setting above).
5. **Scoring.** `events.json`'s `scoring` (`{ to: 11, winBy: 1, podiumWinBy: 2 }`) already covers
   win-by-1 and the podium's win-by-2. The cap at 15 is left to the referee, so nothing is added
   for it. In every division the win-by-2 matches are the Gold and Bronze matchups' only, which is
   what `podiumWinBy` already means. Every division's
   tiebreaker match (Choice and Select's for three teams, Prime's for two) is **to 7**, win by 1:
   the score dialog would warn on it as short of 11 unless it knows that match.
6. **The partial round robin (Prime)** should need nothing: the workbook lists the drawn matchups.
   Its standings, where not every team meets every other, are checked on a fixture.
7. **Club logos on a team event.** It is an inter-club event, and each team shows its club's
   logo, as a dual meet's teams do (`clubLogos` in the Hub's settings, `club-bar.js`, the ticket
   and the live table). Today that is dual-meet only, and keyed by the club in a dual meet's team
   code; a team event's teams have only `display.teamColors` (`team-mark.js`). The engine needs a
   team's club (§4.1's `club` column) and the team views to show its logo where the mark sits
   (Q29).

None of this waits for the workbooks: it is built against a fixture in §4.1's shape. There is no
team workbook generator yet ([Team Tournament Master](team-tournament-master-spec.md) is not
started), so each workbook is copied from a past event's and changed to produce §4.1: a division
column, the Round 2 and `TB` stages, and Prime's decider rows.

---

## 6. Phases

**Everything in §5 is needed for the event (Q19): nothing is left out.** The phases are ordered so
that each builds on the one before and Day 1's needs come before Day 2's. Each engine phase is
test-first, on fixtures in §4.1's shape (template §1.2), and lands on one branch per the owner's
rule; the harness runs once at the end, before the merge. All of it reaches the site's `main` by
**Tuesday 1 December**.

| Phase | What | Repos | Needs |
| --- | --- | --- | --- |
| 1 | **Divisions and the rankings.** Each team's division from `STANDINGSCSV` (one division when the column is absent); Choice and Select's ranking (matchups won, head-to-head, matches won, point differential, **Tied**); point differential in Standings | site | §4.1 |
| 2 | **Choice's Round 2.** The `RR2` stage, its four brackets from the map in `events.json`, Round 2 standings shown apart from Round 1 | site | 1 |
| 3 | **Prime.** The XD decider counting for the matchup and its match points, never for point differential; Prime's ranking; the partial round robin checked | site; `sage-tools-api` only if the fixture shows the decider skip differs | 1 |
| 4 | **Tiebreaker matches.** The `TB` stage, greyed out while its slots are placeholders and not a match left; the score dialog knowing it is to 7 | site **and** `sage-tools-api` (`facilityCompletion.mjs`, with the parity test, a patch version and its own deploy) | 1 |
| 5 | **Club logos.** A team's club from `STANDINGSCSV`'s `club`, its logo where a team's mark sits, on the Hub, the board and Control Center | site | 1; the logo files (Q29) can come last |
| 6 | **The event.** The `events.json` entry (both days, `scoring`, `display`, `lineupRules`, `attendance: "desks"`, `scoreEntry: "links"`), the two boards, the Hub, the desk and scorer pages, the logo and QR | site, `event-data` | 1–5 |
| 7 | **The dry run**, per day, on each workbook once it passes §4.1 | — | Q18 |

Phases 2, 3 and 4 depend only on 1, and 5 and 6 can start beside them. The workbooks (Q18) gate
only phase 7 and the sync setup. The risk is the date: seven phases in two days, three of them new
engine work. If one slips past Tuesday, it ships only with the owner's go-ahead past the freeze.

---

## 7. Answered, 2026-11-29

| # | Question | Answer |
| --- | --- | --- |
| — | Courts | 18, at the Pampanga Pickleball Center |
| Q6 | One workbook for Day 2, or one per division? | One per day: Day 1 Choice; Day 2 Select and Prime together |
| Q1 | Choice and Select's "matches won" and "games won" | "Matches won" is **matchups** won; "games won" is **matches** won |
| Q3 | Does the score dialog check the cap at 15? | No: it is left to the referee |
| Q8 | Where do Prime's drawn matchups come from? | The Day 2 workbook |
| Q9 | Prime's tiebreaker match | Laid out in the workbook; greyed out on the site when it isn't needed |
| Q10 | Is the XD decider's pair hidden until both teams declare? | No: the desk handles it. No `lineupReveal` |
| Q11 | How is the XD decider's pair recorded? | By its players' names, as for any other match |
| Q13 | Do match points and point differential show in Standings? | Point differential shows. A switch between point differential and quotient comes later, to be talked through |
| Q23 | Choice and Select, three teams level: are matchups won, matches won and point differential counted among the tied teams, or over the whole bracket? | The whole bracket: all its matches. The two-team head-to-head can't be level (§2) |
| Q24 | Choice and Select, three teams level: when a step leaves two of them level, what then? | Their head-to-head matchup |
| Q5 | Choice and Select: three teams still level after point differential | A tiebreaker match, to 7, win by 1 |
| Q25 | Choice and Select's tiebreaker match for three teams still level: laid out in advance, and how is it played? | Not laid out: it is added only when needed. The organiser decides on the day how three teams play it; the site shows them as Tied |
| Q26 | Prime's tiebreaker match (two teams still level): scoring, and which pair plays | To 7, win by 1; the pair is decided on the day |
| Q2 | Which matches are to 11, win by 2, cap 15? | The Gold and Bronze matchups' only, in every division |
| Q12 | Are Prime's semifinals and medal matches also MD + WD with an XD decider at 1–1? | Yes |
| Q27 | Prime: three or more teams still level after point differential | The organiser decides; the site shows them as Tied |
| Q16 | The short link and the QR image | `tinyurl.com/SAGExInterclub2026`; the owner makes the QR image from it |
| Q4, Q7 | Each day's times, and how Select and Prime share the 18 courts | Assume a 9:00 AM start both days; the slots and the court sharing come from each workbook's `SCHEDULE`, as usual |
| Q19 | What can the event run without? | Nothing: every item of §5 is built (§6) |
| Q21 | The labels | As in §4.3 |
| Q22 | Team colours and lineup checks | No team colours: club logos instead (Q29). Lineup checks for each pair's kind only, as warnings in Control Center: WD two women, MD two men, XD and Prime's decider one of each. No fixed-pair check (the workbook builds each pair from the roster) and no one-division check (it spans two workbooks; the desk checks it) |
| Q28 | How a team reaches its Round 2, semifinal or medal slot | As at past team events: the organiser types the winner's code into the slot (`RR2-BrA` becomes `RR2-A3`). Filling it by formula from the standings would be better, and is a workbook improvement for later (§4.1) |
| Q18 (part) | Build the site before the workbooks are seen? | Yes: the site first, against the workbook contract (§4.1), which the workbooks follow |
| Q14 | How the workbooks mark divisions, and code Prime's decider and the tiebreaker matches | Our decision, written as the workbook contract (§4.1): a `division` column, division-lettered codes, `_TB` for Prime's decider, a `TB` stage for tiebreaker matches, an `RR2` stage for Choice's Round 2 (the Day 1 workbook's own codes) |
| Q15 | The event key and the day keys | `pampanga-interclub-2026`; `pampanga-interclub-day1` and `pampanga-interclub-day2` |
| Q17 | Which logo heads the Hub and the board | The tournament's title graphic; the Daily Rally badge goes elsewhere on the page |
| Q20 | Attendance and score entry | Both by links: `"attendance": "desks"` (the desk page, `attendance.html`) and `"scoreEntry": "links"` (the scorer page, `scorer.html`) |
| — | Unclear details | Left as open questions (§8), never guessed |

---

## 8. Open questions

| # | Question | Why it matters |
| --- | --- | --- |
| Q18 | Who builds the two workbooks, and when can the first copy of each be read and checked against §4.1? (Day 1's work-in-progress copy was read 29 Nov, §4.2; Day 2's not yet.) To follow from the owner | The check before the dry run |
| Q29 | Club logos: the list of clubs, each team's club, and a logo file per club | §5.7, the `club` column (§4.1) |
