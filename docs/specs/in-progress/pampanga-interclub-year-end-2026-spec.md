# Spec — Pampanga Pickleball Club Inter-Club Tournament Year-End 2026

> **Status: in progress.** Phases 1 to 12 (§7.3–§7.14) are built and were merged to `main` on
> 30 November, before the site's freeze, from the `pampanga-interclub-2026` branch of each repo:
> `sage-tools-api` first (3.10.0, deployed: the tiebreaker rule in the completion stamp and
> `GET`/`PUT /v3/days/{day}/walls`), then `event-data` (the event's registration, `teamRanking`,
> `display.teamLogos`), `sage-docs` and the site. That covers the event's registration, the print-ready schedule board for both days,
> the operator board and the crowd wall, divisions, the inter-club ranking, `pointMeasure`, Choice's
> Round 2, Prime, tiebreaker matches, the Hub with its Standings tabs, team summary card and crowd walls
> (`?wall=live`, `?wall=standings`, `&day=` to rehearse a day before its date), the desk and scorer
> pages, Control Center for the desk, the wall overrides and a logo per team code. The Hub's title is
> the title graphic (`assets/title.webp`, cropped from the pubmat until the organiser sends the file)
> and its logo tile, bar and walls carry the Daily Rally badge (`assets/daily-rally.webp`, **Organized by:** in
> the bar and on the walls); the footer carries Dr. Daily's alone; `qr.png` is not
> in yet, so the QR panel's image is missing until it is. **Left:** `qr.png`, the workbook items at the end of §4.2
> and §4.4, live sync (§7.2) and Phase 13, the dry run (§7.15). Written 2026-11-29 from the organiser's pubmats and the
> owner's answers in chat that day (§8). It holds the event, its three divisions, their formats and rules, the
> workbook contract the site is built against (§4.1), the two workbooks as checked on 30 Nov (§4.2,
> §4.4), the labels (§4.3), what the engine does not do yet (§5), the screens (§6) and the build's
> phases (§7); §9 lists the questions still open. Each phase's edits, checks and fixture follow the
> [event spec template](../event-spec-template.md).
>
> **Point differential, not quotient.** Wherever another event ranks or shows the quotient, this
> event uses point differential (points for minus points against): on every public page, in every
> ranking that compares points, and in every mockup. Control Center shows both (§5.4).
>
> **Deadline.** The event is on **Saturday 5 and Sunday 6 December 2026**. The site repo takes no
> merge within 3 days of an event, so **everything reaches the site's `main` by Tuesday
> 1 December**. After that, push only with the owner's explicit go-ahead. The engine changes in §5
> are the risk to that date.

Build the event pages for the **Pampanga Pickleball Club Inter-Club Tournament Year-End 2026**,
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
| Event name | Pampanga Pickleball Club Inter-Club Tournament Year-End 2026 |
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
- **Ranking in a round-robin bracket** (Choice; Select ranks by matches won first, §2.2):
  1. Most matchups won.
  2. Two teams level: their head-to-head matchup. It always has a winner: the two met once, and a
     matchup of three matches is never level. While the bracket is still being played two level
     teams may not have met yet: then their whole record in the bracket decides, matches won and
     then point differential, and two still level keep their sheet order. By the bracket's end
     every two teams have met, so this changes the order only while it is played.
  3. Three teams level: their whole record in the bracket, **all** its matches, not only those
     among the tied teams: matchups won, then matches won, then point differential. Matchups won
     cannot separate teams already level on it, so in effect it is matches won, then point
     differential. When a step leaves two of them level, those two go to step 2.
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

**Ranking in a Select bracket** (Q30), matches won first rather than Choice's matchups won:

1. Most matches won, across the whole bracket.
2. Two teams level: their head-to-head matchup. While the bracket is still being played two level
   teams may not have met yet: then point differential across the bracket, and two still level keep
   their sheet order.
3. Three or more level: matchups won, then point differential, both across the whole bracket. When
   a step leaves two of them level, those two go to step 2.
4. Three still level after point differential: the **tiebreaker match** of §2, and the site shows
   them as **Tied** until it settles the order.

**The organiser's entry wins.** Once a team is typed into a bracket's quarterfinal slot (or, in
Prime, its semifinal seed), every table, wall and team card puts that team in that slot's place,
whatever the steps above say; the other teams follow by the steps. The workbook writes the team in
place of the slot's name (`QF-1C v QF-2B` reads `QF-SC5 v QF-2B`), so the site reads the place from
where it sits: a quarterfinal's first side is a bracket's 1st, its second side the 2nd; Prime's first
semifinal is seed 1 v seed 4, its second seed 2 v seed 3. Mission Control's bracket row still
compares the slot with the steps, so a team typed in that the steps don't put there reads
**type … (it holds …)** for the desk to check.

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
| Day 1 workbook | Built, Google Sheet `1EBhCajYPS_UF0FnKv7es38gWLMlSrQiBPmAf6f1VpXc`. Follows §4.1; its state and what is left in §4.2 |
| Day 2 workbook | Built, Google Sheet `1Mpp6yGQqaKjziVE84SXvrWqhEA_ge5Pdm8q_MFFNYaA`. Follows §4.1; its state and what is left in §4.4 |
| Teams and rosters | In both workbooks, under the real team names: Day 1's 58 teams, six players each; Day 2's 22 Select teams, six players each, and 7 Prime teams, four each. 58 + 22 + 7 = 87 teams, about 508 players |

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
(every Day 1 team is Choice), and `club`, which the site does not read (the logos are keyed by team
code, §5.7) and either workbook may leave empty.

| Tab | Columns |
| --- | --- |
| `CSV` | `matchNumber`, `matchUp`, `court`, `Schedule`, `CourtAssignment`, `teamCode1`, `team1Player1`, `team1Player2`, `team1Score`, `teamCode2`, `team2Player1`, `team2Player2`, `team2Score` |
| `STANDINGSCSV` | `teamCode`, `teamName`, `totalPoints`, `totalOpponentPoints`, `quotient`, `bracket`, **`division`** (`Choice`, `Select` or `Prime`), **`club`** (optional: the site does not read it; §5.7) |
| `Teams` | A header row with `Team Code` and `Player` (`Level` and `Gender` optional), one row per player; published as `teamCode`, `player`, `level`, `gender` |

The site computes every ranking here from the `CSV` rows. It reads `STANDINGSCSV` for each team's
name, bracket and division, not for its totals. `STANDINGSCSV` has **one row per team** and no row for
a placeholder: a playoff or Round 2 side takes its name from the row of the team typed into it
(`teamNameOf` in `teams.js`). The site finds every column by its header, so the order does not matter
and an extra column is ignored: both workbooks also carry `pointDiff`, the organiser's own figure
(Day 2's counts Prime's decider, which the site's never does, §3).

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
two sides' placeholder or team codes: `A1 v A2`, `RR2-A v RR2-B`, `SF-1 v SF-2`, `SA1 v SA2`,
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
| Choice | Round 2, **new stage `RR2`** | `RR2-A` … `RR2-N` | The winner of Round 1 bracket A … N |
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

### 4.2 The Day 1 workbook, checked 30 Nov

**How both workbooks work.** Each is a copy of the Millennium Invitational's team workbook, changed
to produce §4.1, so the two share one layout:

- **`SCHEDULE`** is the grid the operators fill: 8-column court blocks from column D (Court *n*'s
  first team code in column `5 + 8(n−1)`, its match number beside it, its second code after that, its
  two scores three and four columns on), data from row 6, two rows a time slot (the codes, then the
  matchup title). The match number is typed. A spare cell reads `-`.
- **The readouts** follow `SCHEDULE`: `StackCache` stacks the 18 court blocks in court order (number,
  both codes, both scores, the slot's time), and the named functions (`GETMATCHNUMBERS`,
  `GETTEAM1CODEBYMATCH`, `MATCHCOURT`, `MATCHTIME` …) read it, so `CSV` and `MatchLookup` give one row
  per match number. A number no match carries reads `Not found` with `-` codes: a spare, which the sync
  and the site skip. `Timeline` counts each pair per slot from `StackCache`, a double booking showing
  as a 2. (A fresh copy of the Millennium workbook stacks only Courts 1–6 and four blocks beyond
  Court 18; both of this event's workbooks are changed to stack all 18.)
- **Who advances is typed** in the `Standings` tab's column N, one cell per slot, from a dropdown (the
  list in `Variables!S`); column O builds the side (`=B&N`, so `RR2-` and `A` give `RR2-A`, and typing
  `A3` there gives `RR2-A3`), and `SCHEDULE`'s playoff codes are formulas on column O, so typing a team
  in moves it into every match of that slot.
- **Who plays each pair is typed** in the `MatchUps` tab: each matchup is two 10-row blocks, one per
  team, its roster from `Teams` in columns F–I (a code `1` … `6`, or `1` … `4` in Prime, by each
  player) and one row per pair slot in columns K–O. Column N, **Code**, is the roster code of the
  player in that slot, and column O looks the name up in the block's own roster rows (with N blank it
  reads the pair code, `A1_1`). `CSV`'s player columns read column O. Typed in roster order, the codes
  give `Teams`' pairs (1–2 WD, 3–4 MD, 5–6 XD; in Prime 1–2 WD, 3–4 MD); a team fielding other pairs
  in a matchup has its codes changed there.
- **Team names** are `Variables!T`, beside each code in `Variables!S`; `STANDINGSCSV`'s `teamName`
  reads them.

**Day 1** ("2026-12-05 Pampanga Interclub Tournament", §4) holds Choice in §4.1's shape:

- **`Teams`:** all 58 teams, `A1`–`A5`, `B1`–`M4`, `N1`–`N5`, six players each, with the header the
  sync reads (`Team Code`, `Player`, `LEVEL`, `Gender`). The real team names are in `Variables!T`.
- **`SCHEDULE`:** all **114 matchups, 342 matches** on the 18 courts, from 9:00 AM to 7:50 PM in
  25-minute slots: Round 1's 92 matchups, Round 2's 18, the two semifinals, Bronze and Gold, each of
  three matches (`_1` WD, `_2` MD, `_3` XD). Every pairing appears once and no pair plays twice in a
  slot. The match numbers run **1 to 373 with gaps** (1–18, 22–39, …): the numbers between belonged
  to copies of matches that were removed. The gaps are harmless (those numbers are spares in `CSV`).
- **`CSV`:** rows for match numbers 1–400; all 342 matches resolve, with their time and court.
- **`STANDINGSCSV`:** the 58 teams, columns `teamCode`, `teamName`, `totalPoints`,
  `totalOpponentPoints`, `quotient`, `pointDiff`, `bracket` (`A` … `N`), `division` (`Choice`) and
  `club` (empty; the site does not need it, §5.7).
- **Round 2's placeholders** are `RR2-A` … `RR2-N` (`Standings` N102–N104, N108–N111, N114–N117,
  N120–N122, typed `A` … `N`), the semifinals' `SF-1` … `SF-4` (N134–N137, typed `1` … `4`), Bronze's
  `Br-1`, `Br-2` (N182–N183) and Gold's `Fi-1`, `Fi-2` (N186–N187).
- **`MatchUps`:** every matchup's codes typed `1` … `6` in roster order, so `CSV` names both sides'
  players in every Round 1 match.
- **No test data:** no score in `SCHEDULE`, no match in `Court Control`, and every Round 2 and playoff
  slot at its placeholder.

Left to do in the workbook: live sync set up (§7.2), the operators'.

Left as they are, since nothing reads them: `Standings` still lists three matchups with an empty
opponent in Round 2's three-team brackets 1 and 4 (`RR2-A v RR2-`); `SCHEDULE` never schedules them,
so they never reach `CSV`. Some headers outside `STANDINGSCSV` read `Acket`.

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

### 4.4 The Day 2 workbook, checked 30 Nov

**Day 2** ("2026-12-06 Pampanga Interclub Tournament 3 - Day 2 of 2", §4) works as §4.2 describes and
holds Select and Prime in §4.1's shape:

- **Teams:** Select's 22, `SA1`–`SA6`, `SB1`–`SB5`, `SC1`–`SC5`, `SD1`–`SD6`, and Prime's 7, `PA`–`PG`,
  in `Variables!S`, with their real names in `Variables!T` and their rosters in `Teams`.
- **`SCHEDULE`:** all **76 matchups, 228 matches** on the 18 courts, from 9:00 AM to 7:25 PM in
  25-minute slots, numbered **1 to 228** in order (slot by slot, Court 1 to 18 in each), no gaps.
  Every matchup has its three rows, every pairing appears once and no pair plays twice in a slot.
  - Select, 58 matchups and 174 matches (`_1` WD, `_2` MD, `_3` XD): the round robin from 9:00 to
    12:45 on all 18 courts (matches 1–150), the quarterfinals at 1:35 (Courts 1–6 and 13–18), the
    semifinals at 2:25 and Bronze and Gold at 3:15 (Courts 1–6).
  - Prime, 18 matchups and 54 matches: each matchup's WD (`_1`) and MD (`_2`) in one slot and its XD
    decider (`_TB`, same `matchUp`) in the next. The 14 drawn matchups from 1:10 to 4:55 PM on Courts
    1–9; the semifinals at 5:45 (deciders 6:10), Bronze and Gold at 7:00 (deciders 7:25).
- **The placeholders** are §4.1's, typed in `Standings` column N: Select's quarterfinal slots
  `QF-1A`, `QF-2D`, `QF-1B`, `QF-2C` (N103–N106) and `QF-1C`, `QF-2B`, `QF-1D`, `QF-2A` (N109–N112),
  its semifinal slots `SF-S1` … `SF-S4` (N117–N120), Bronze `Br-S1`, `Br-S2` (N125–N126) and Gold
  `Fi-S1`, `Fi-S2` (N129–N130); Prime's `SF-P1`, `SF-P4`, `SF-P2`, `SF-P3`, `Br-P1`, `Br-P2`,
  `Fi-P1`, `Fi-P2` (typed `P1` … `P4`) further down the same column.
- **`CSV`:** rows for match numbers 1–300; all 228 matches resolve, with their time and court.
- **`STANDINGSCSV`:** the 29 teams, columns `teamCode`, `teamName`, `totalPoints`,
  `totalOpponentPoints`, `quotient`, `bracket` (`A` … `D` for Select, `Prime`), `division` (`Select`
  or `Prime`), `club` (empty; not needed, §5.7) and `pointDiff`.
- **`MatchUps`:** every matchup's codes typed in roster order, `1` … `6` for Select and `1` … `4` on
  Prime's WD and MD rows, so `CSV` names both sides' players in every round-robin and drawn match.
  Prime's two XD decider rows per team are left blank: the decider's pair is chosen on the day, and
  until the desk types its two codes `CSV` reads the pair code (`PA_TB`).
- **No test data:** no score in `SCHEDULE` and no match in `Court Control`.

Left to do in the workbook, all the organiser's or the operators':

1. **Prime's tiebreaker match** (§3, §5.2) is not laid out yet: one matchup, `TB-P1_` v `TB-P2_`, in a
   slot and on a court the organiser chooses, so that the site can grey it out until it is needed.
2. Live sync set up (§7.2).

Some headers outside `STANDINGSCSV` read `Acket`; nothing reads them.

---

## 5. What the engine does not do yet

The team engine (`lib/v1/domain/teams.js`) knows **one group stage**, then the knockout stages
`QF`, `SF`, `Br` and `Fi`, with **one set of rules per event** (`teamScoring`,
`headToHeadQuotient`, `scoring`, `display.pairs`). This event needs more. Each item is an engine
change, built test-first as its own phase before the pages (template §1.2).

1. **A second round-robin round (Choice).** Round 2's four brackets are fed by Round 1's winners.
   The engine has no group stage after a group stage. §4.1 gives it codes (the `RR2` stage,
   placeholders `RR2-A` … `RR2-N`, the bracket map in `events.json`); the engine still needs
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
   - Select: matches won; head-to-head for two (not met yet: point differential); for three or more,
     point differential, two left level going to the two-team rule, three still level Tied (§2.2).
   - Choice: matchups won; head-to-head for two (two that have not met yet, mid-bracket:
     matches won then point differential); for three, matches won then **point
     differential**, both over the whole bracket, two left level going to the two-team rule, and three
     still level to a tiebreaker match. Today's `"games"` ranker ranks by matches won, and uses
     the overall **quotient** for three or more.
   - Prime: matchups won, **match points** (3/2/1/0), a point differential from **MD and WD
     only**, a two-team fallback for teams that never met, and a multi-team head-to-head step that
     applies only when every tied team met every other.
   - **Point differential or quotient is a new event setting** in `events.json`,
     `"pointMeasure": "differential" | "quotient"`. Without it an event keeps today's quotient, so
     every past event is unchanged; this event sets `"differential"`. It decides which of the two the
     public pages (the Hub, the board and the wall screens) show, and which the ranking uses where it
     compares points. It is the first step towards the not-started
     [Ranking rules](../not-started/ranking-rules-spec.md) spec, which waits for an organiser like this one:
     standings ordered by a list of named rules in `events.json` instead of another ranker in the
     engine.
   - The public Standings table keeps **PF and PA** and shows the event's measure beside them: for
     this event W–L for matchups, W–L for matches, PF, PA and PD.
   - **Control Center always shows both**, point differential and quotient, whatever the setting,
     so the operator can answer either question.
5. **Scoring.** `events.json`'s `scoring` (`{ to: 11, winBy: 1, podiumWinBy: 2 }`) already covers
   win-by-1 and the podium's win-by-2. The cap at 15 is left to the referee, so nothing is added
   for it. In every division the win-by-2 matches are the Gold and Bronze matchups' only, which is
   what `podiumWinBy` already means. Every division's
   tiebreaker match (Choice and Select's for three teams, Prime's for two) is **to 7**, win by 1:
   the score dialog would warn on it as short of 11 unless it knows that match.
6. **The partial round robin (Prime)** should need nothing: the workbook lists the drawn matchups.
   Its standings, where not every team meets every other, are checked on a fixture.
7. **Club logos on a team event.** It is an inter-club event, and each team shows its club's
   logo. A dual meet's logos (`clubLogos` in the Hub's settings, `club-bar.js`, the ticket and the
   live table) are keyed by the club in a dual meet's team code; a team event's teams had only
   `display.teamColors` (`team-mark.js`). Built in Phase 12 (§7.14) as `display.teamLogos` in
   `events.json`, a logo per **team code**, since the organiser's files come one per team, named by
   code (Q29): a team's logo stands where its mark sits, so the workbooks' `club` column is not
   needed.

None of this waits for the workbooks: it is built against a fixture in §4.1's shape. There is no
team workbook generator yet ([Team Tournament Master](../not-started/team-tournament-master-spec.md) is not
started), so each workbook is copied from a past event's and changed to produce §4.1: a division
column, the Round 2 and `TB` stages, and Prime's decider rows.

---

## 6. The screens

Eighteen courts is more than any screen SAGE runs today was laid out for. This section is what each
screen shows on Day 1, decided with the owner on 29 Nov against mockups on the owner's Design canvas
("Inter-Club Day 1 wall screens"). Day 2 uses the same screens, with Day 2's day key in each link.
Everything marked **New** is built; everything else exists.

### 6.1 The screens and their links

Every link is under `https://sage-match-control.github.io/events/pampanga-interclub-2026/`, except
the two tools. Four pages, seven links, twelve open tabs.

| Screen | Scaling | Shows | Link |
| --- | --- | --- | --- |
| 49" ultrawide, 3840×1080 | 100% | Schedule, courts 1–12 (crowd) | `schedule.html?day=pampanga-interclub-day1&courts=1-12&wall=1` |
| 29" ultrawide, 2560×1080, beside it | 100% | Schedule, courts 13–18 (crowd) | `schedule.html?day=pampanga-interclub-day1&courts=13-18&wall=1` |
| 43" 4K TV #1 | 225% | Live matches (crowd) | `index.html?wall=live` |
| 43" 4K TV #2 | 200% | Standings: Round 1, Round 2, Playoffs (crowd) | `index.html?wall=standings` |
| 32" TV, 1920×1080, at the desk | 100% | The operator board | `schedule.html?day=pampanga-interclub-day1&halves=1&staff=1` |
| Laptop, 1920×1080 | 100% | Control Center, Live Matches | `/tools/control-center` |
| 24" monitor, 1920×1080, left 2/3 | 100% | Control Center, Mission Control | `/tools/control-center` (a second window) |
| 24" monitor, right 1/3, top | 100% | The clock | `/tools/clock?title=Pampanga%20Inter-Club%20Tournament` |
| 24" monitor, right 1/3, below | 100% | What the crowd sees | A small Chrome window, one tab for each of the four crowd links |

`?day=`, `?courts=`, `?staff=1` and the clock's `?title=` exist. `wall=`, `halves=`, `view=` and
`slot=` (§6.2) are **New**. `staff=1` shows the not-checked-in marks only in a browser with Control Center
open and signed in, so the 32" is best an extra display of the laptop. The Hub opens on today's day
by itself; its walls take `&day=` too (`index.html?day=pampanga-interclub-day2&wall=live`), so a dry
run shows Day 2 before 6 December, and Mission Control's Wall screens tile adds it for any day but today.

### 6.2 The crowd screens (New)

All four use the event's cream palette (§4) and size their text from the screen, so the scaling in
§6.1 need only be roughly right.

- **Schedule wall** (`schedule.html?wall=1`): the board with larger type, the **slot in play** and
  the next three only. Each cell: the pair (WD, MD, XD), the bracket, both teams with a club logo and
  their players underneath, and the live score; live in orange, finished in olive with **Final**. The
  29" sets its text about 18% larger, so the two ultrawides read the same size on the glass. Nobody
  scrolls it:
  - **It follows the play, not the clock.** The slot in play is the earliest time slot that still
    holds a match being played or not yet started. A spare row (`-`), a Prime decider that is not
    needed and a tiebreaker match that is not needed (both greyed, §5.2) never hold it back; once
    every match is finished it is the last slot. So the wall moves on when a slot's last match ends,
    however early or late the day runs.
  - **Control Center can move it** (the Schedule wall card, §6.5): one slot earlier or later, held,
    or back to following the play. Both ultrawides read the same setting, so they always show the
    same slots.
  - `&slot=1335` (the slot's start time, 24-hour) fixes the first slot shown, whatever the card
    says: the backup if the card is not ready.
- **Live matches wall** (`index.html?wall=live`): all 18 courts in two columns, courts 1–9 and
  10–18, always in court order. Each court is a face-off card: court number, pair and bracket on the
  left; the two teams facing each other, each with its logo and team name, and the score between
  them; under each team its **players, the most prominent text on the card** after the score, with
  "vs" between; the matchup score on the right. An idle court reads **No match playing**, as the Live
  Matches view does today.
- **Standings wall** (`index.html?wall=standings`), three views it moves through by itself:
  **Round 1** (all 14 brackets in rows of four, the last row's two brackets centred), **Round 2** (its
  four brackets in a 2×2 grid, each team with "Winner of A" under it) and **Playoffs** (a bracket
  tree). Every table shows Matchups and Matches (won–lost), PF, PA and the event's measure (PD,
  §5.4); the leader of each bracket is marked. The tree runs left to right: the four Round 2
  winners ("Winner of Bracket 1"), the semifinals, then Gold with Bronze below it. Each semifinal and
  medal box is a small table, a row per team and columns WD, MD, XD and **Won**, the live match in
  orange; a path still alive is a dark line, a team that is out fades, a slot not yet decided is
  dashed. It moves to Round 2 when Round 1's last matchup is played, and to the Playoffs when Round 2
  ends. `&view=round1|round2|playoffs` fixes one view: the backup if the override (§6.5) is not ready.
  Day 2's standings wall is two independent halves (§6.6).

### 6.3 The desk (New)

- **Operator board** (`schedule.html?halves=1`): courts 1–9 over courts 10–18 on one 1920×1080
  screen, each half its own grid of the same time slots, so a row in the top half always matches the
  row below. Each cell: match number, pair, the two team codes, the score, and a red dot when a
  player is not checked in (the staff view). Colour by state: done, in play, not started; the
  slot in play (§6.2) is outlined in both halves. The halves share one scroll position: scrolling
  either moves both. It keeps the slot in play in view by itself, by the same rule as the schedule
  wall but on its own: the Schedule wall card never moves it. After the operator scrolls away, a
  **Back to now** button shows, and it returns by itself after a minute.
- **Live Matches in two columns**: Control Center's Live Matches tab lays its court rows out in two
  columns, courts 1–9 and 10–18, on a wide screen (one on a narrow one), so all 18 fit 1920×1080
  without scrolling. Nothing else about the tab changes: the court cell still opens Court Control.
- **What the crowd sees**: no build. A small Chrome window of four tabs, the crowd links, switched
  with Ctrl+1 to Ctrl+4. It shows what each link renders on the operator's own PC, not whether the TV
  itself is on: a check that a screen is up is for a later event, as it needs the live Worker.

### 6.4 The Hub on a phone

- **Match Finder, a team searched (New card):** the team name, then the roster (its WD, MD and XD
  pairs), then a summary card, then the matchup cards as today. The card is the team version of
  the standard events' pair summary (`views/pair-summary.js`): a dark block with **Playing now** and
  the courts, or **Next matchup** with its time and courts, the opponent and the matchup score; the
  division and the round and bracket; a status (Playing now, In Round 2, In the Semifinals,
  Champions, Did not advance); the rank ("#1 of 4 in Round 2 · Bracket 2"); Matchups, Matches, PF,
  PA and the event's measure; and **Progression**, a row per stage reached (Round 1, Round 2, the
  semifinal, the medal match) with where the team finished or what is next.
- **Match Finder, a player searched (New card):** the player's name and tags, then the team's roster
  with the player marked (as today), then **the same team summary card** as a team search (the owner's
  choice: it says more than a card of the player's own pair would), then the player's matches, as
  today.
- **Standings, round tabs and a bracket dropdown (New; Day 2's tabs are its divisions, §6.6):** three tabs, **Round 1 · Round 2 ·
  Playoffs**, opening on the round in play now. Under them a **Bracket** dropdown whose choices follow
  the open tab: on Round 1, **All brackets** then Bracket A to N; on Round 2, **All brackets** then
  Bracket 1 to 4. The Playoffs tab has no dropdown: its bracket tree shows the semifinals, Gold and
  Bronze together. A single bracket shows its table, where its winner goes, and its matchups. The tab
  and the bracket are remembered in the browser. There is no "your team" choice.
- **Standings and Match Finder link both ways (New for a team event):** a team's row in a Standings
  table opens that team in Match Finder, its summary card first, as a standard event's row opens its
  pair today (`views/standings.js`). On the summary card, the standing block (the rank, Matchups,
  Matches, PF, PA and the measure) is a link, "See Bracket 2 in Standings": it opens Standings on that
  round's tab with that bracket chosen, the team's row marked. Each **Progression** row is a link too:
  Round 1 to the Round 1 tab on the team's Round 1 bracket, Round 2 to the Round 2 tab on its Round 2
  bracket, a semifinal or medal match to the Playoffs tab.
- **Standings columns:** # · Team · Matchups (MU) · Matches (M) · PF · PA · the measure (PD), with a
  one-line key for the short labels.

### 6.5 Control Center (New)

- **Standings:** the same round tabs and bracket dropdown as the Hub (§6.4), and both measures, PD and quotient,
  whatever the event's `pointMeasure`.
- **Mission Control, Wall screens tile:** the four crowd links and the operator board's link for the
  selected day, to open on each screen's PC.
- **Mission Control, Standings TV card:** **Auto · Round 1 · Round 2 · Playoffs**, and what the
  standings wall shows now (on Day 2, a row per division: §6.6). A choice is saved by `sage-tools-api` (a new `/v3` route and setting,
  with its tests and a version bump) and reaches every open standings wall through the day's
  republish and the live Worker within a second or two, on any machine; **Auto** hands back to the
  automatic switching. The live Worker itself does not change.
- **Mission Control, Schedule wall card:** moves the two schedule walls (§6.2) from the desk, so
  nobody walks to their PCs. It shows what they show now, "10:40 AM – 11:55 AM · Auto, following
  play" or "10:40 AM – 11:55 AM · Held", and four buttons: **◀** and **▶** move the window one slot
  earlier or later and hold it there; **Hold** keeps the slots shown now; **Auto** hands back to
  following the play. The setting is the day's (`"auto"` or the held slot's start time), saved and
  delivered as the Standings TV card's is, by the same route (§7.13), so both walls move within a
  second or two, on any machine. It never moves the operator board.
- **On a phone** (the canvas's "Control Center on a phone" row): Control Center keeps its phone layout,
  the two-row bar and one column of cards. The day button shows the day's label up to its first
  " · " (`shortDay` in `views/hub-bar.js`), so §7.3's labels read **Dec 5** and **Dec 6**. In Mission
  Control the new cards sit after **Scorer links** and before **Pages and tools**, in this order:
  Schedule wall, Standings TV, Bracket progress (a bracket's status line under its bar); **Wall
  screens** is an item in Pages and tools. Live Matches stays one column. In Standings the last
  column is **PD · Q**: the point differential, with the quotient in small grey type under it, so
  the table fits 390px; the tabs and the Bracket dropdown sit above the bracket cards.
- **Mission Control, Bracket progress card:** a row per bracket of the round the standings wall
  shows (it follows the Standings TV card: Auto, Round 1, Round 2 or Playoffs, so the desk and the
  crowd see the same round). A bracket being played shows a progress bar and "6 of 10 matchups". A
  finished one shows who won and where it goes next: "Team B2 won · in RR2-B ✓" once its next
  slot holds the team's code; until then, in amber, "Team C2 won · type C2 into RR2-C" with
  **Done** to tick it off, the reminder for the typed slots (Q28). A tied bracket shows **Tied** and
  the teams level, in amber, for the organiser's tiebreaker match (Q25). On Round 2 the next slots are
  the semifinals' (`SF-1` …); on Playoffs the rows are the semifinals, Gold and Bronze.

### 6.6 Day 2: Select and Prime

Day 2 uses the same screens and links (§6.1) with Day 2's day key. What changes is that two
divisions share them. Decided with the owner on 29 Nov against the Day 2 mockups.

- **Each division has a colour:** Select slate blue (`#3E5C76`), Prime maroon (`#8E3B46`), on the
  pubmat's cream like the rest. Every match cell and card on every screen, crowd and desk, carries
  its division as a coloured stripe down its left edge and a chip ("Select · A", "Prime"); the two
  colours stay clear of the states' orange (live), olive (final) and yellow-green (leader).
- **Courts are mixed:** Select and Prime share the 18 courts wherever the Day 2 workbook's `SCHEDULE`
  puts them (for example, the first slot all Select, Prime from the second), and the screens follow
  it. Nothing about which courts a division uses is set on the site.
- **Prime's XD decider:** its row is laid out in the workbook, so its cell shows from the start,
  dashed, reading "Played only if it is 1–1"; once its matchup goes 1–1 it is an ordinary match
  (live, then final); once its matchup ends 2–0 it greys out as **Not needed** (§5.2).
- **The schedule walls and the live matches wall:** as on Day 1 (§6.2), plus the stripe and chip.
  A Prime card names its decider "XD decider" and shows the matchup score, 1–1 while the decider is
  on.
- **The standings wall is two independent halves:** Select on the left, Prime on the right. Each half
  moves through its own stages by itself: Select from its four groups (a 2×2 grid; the top 2 of each
  marked) to its playoffs tree (quarterfinals, semifinals, Gold and Bronze); Prime from its
  eliminations (one table of 7: Matchups, Match points, PF, PA, PD and Played, "3 of 4"; the top 4
  marked; a one-line key for match points and for PD counting MD and WD only) to its tree
  (semifinals #1 v #4 and #2 v #3, Gold and Bronze, with columns MD, WD, XD and Won, the XD a dot
  when not needed). One half can show its playoffs while the other is still in its round robin.
  The backup link fixes each half on its own: `&select=groups|playoffs&prime=eliminations|playoffs`.
- **The Standings TV card on Day 2** has a row per half: **Select: Auto · Groups · Playoffs** and
  **Prime: Auto · Eliminations · Playoffs**, each with what its half shows now. A choice in one row
  never moves the other half, so the setting `sage-tools-api` saves is one per division. The
  Bracket progress card follows each half: Select's brackets A to D (their finished rows name the
  quarterfinal slots to type, "type SA1 into QF-1A and SA3 into QF-2A") or its playoffs, and Prime's
  eliminations as one row, then its playoffs.
- **The Hub's Standings tab:** its tabs come from the day. Day 1 has one division in stages, so its
  tabs are the rounds (§6.4); Day 2 has two divisions, so its tabs are **Select · Prime**, and the
  dropdown under them picks the stage: Select: All brackets, Bracket A to D, Playoffs; Prime:
  Eliminations, Playoffs. Control Center's Standings does the same.
- **The Hub's division row** (decided with the owner on 30 Nov – 1 Dec against mockups): on the Hub
  those two tabs are a row at the bottom of the bar instead, **Select | Prime**, square, as wide as
  the screen, a line above it and one between the halves, the open one filled orange with dark text,
  the other white on a faint tint. It shows on Match Finder, Standings and Teams, and all three
  follow it (Match Finder's counts, team list and matchups; the Teams tab's rosters), sharing the
  one choice; a search still covers both divisions and opens the team's. Live Matches has no row: each
  of its rows starts with a division chip in the division's colour, and the Hub's matchup cards carry
  no chip. Wherever the public sees it (the Hub, its walls and the schedule boards, every one of
  which names the division beside the team) a team's name drops its own division ("Bangers Team 1
  (Prime)" reads "Bangers Team 1"); the staff's tools (Control Center, the scorer page, the attendance
  desk) keep the workbook's name.
- **The summary card for a Prime team** shows Match points beside Matchups, PF, PA and PD, a roster
  of its MD and WD pairs with a line for the decider ("any one man and one woman"), Progression
  rows for the eliminations, the semifinal and the medal match, and its matchup cards list MD, WD
  and the XD decider.

---

## 7. Phases

Everything in §5 and §6 is needed for the event (Q19): nothing is left out. The phases are ordered by
what depends on what and by the owner's priority: **the schedule board first**, because the operators
print each day's schedule to PDF from it (the board's own print sheets) well before the event; the
engine next, since every standings view stands on it; then the Hub, the crowd walls and Control
Center. Each phase is a brief that an implementer with no other context can build from this spec
alone (§7.1).

### 7.1 Briefing: read this before any phase

**Where.** Three repos under `D:\Personal\SAGE` (Git Bash paths `/d/Personal/SAGE/...`):

- `sage-match-control.github.io`: the site. The engine is `lib/v1/` (`domain/` rules, `data/`,
  `views/`, `apps/`, `css/`); team events live in `lib/v1/domain/teams.js`, `deciders.js`,
  `lib/v1/views/teams.js`; the board is `lib/v1/apps/schedule-board.js` with
  `lib/v1/domain/schedule-grid.js`; Control Center is `tools/control-center.html`. Tests:
  `cd _tests && npm test` (unit, `node --test`), `npm run verify` (unit and the screenshot
  comparison harness).
- `event-data`: `config/events.json`, the registry every page reads.
- `sage-tools-api`: the Cloud Run API, deployed on push to `main`. Tests: `npm test`,
  `npm run verify`. `src/sync/domain/facilityCompletion.mjs` mirrors the site's played rules.

**Read first, every phase:** this spec's §2–§6 (the formats, the workbook contract §4.1, the screens
§6), the workspace `CLAUDE.md` (`D:\Personal\SAGE\CLAUDE.md`), `_templates/CLAUDE.md` in the site
(the event runbook and §8, the engine's versioning rule) and
`sage-docs/docs/technical/site-engine.md`. Nothing is in a chat log: what is not written here or in
those files is not decided, and is asked, not guessed.

**Rules.**

- `lib/v1/` changes are **compatible only**: add a module, an export, an option or a CSS class; never
  remove or rename one, never change an export's parameters or return shape for an existing caller.
  One module may only start using another's new export in a later push. Every past event must look
  and behave the same.
- **Tests first**: write the failing test, watch it fail, then make it pass. A test is never weakened
  to pass. A rule changed in the site's played or BYE rules changes `facilityCompletion.mjs` in the
  same phase, and `_tests/unit/parity-server.test.mjs` must pass.
- **Line endings:** read each file's with `git ls-files --eol <file>` before editing; never `sed -i`
  in the site checkout (it strips CR on this machine); a scripted edit is a Node script that keeps
  the file's line ending.
- **`sage-tools-api`:** every code change bumps `package.json`'s version and adds a README changelog
  entry with a **Tests:** line, and passes `npm run verify` before its push (workspace `CLAUDE.md`).
- **Docs:** a phase that changes what a page does updates its `sage-docs` pages (the features page
  and `technical/site-engine.md` or the API page) with a MINOR docs version (changelog entry and
  `mkdocs.yml`'s `copyright` line).
- **Branches and pushes:** the whole spec is built on one branch, `pampanga-interclub-2026`, in each
  repo it touches (the site, `event-data`, `sage-docs`, and `sage-tools-api` for Phases 6 and 11),
  Phases 1 and 2 included (the owner's decision, 30 Nov). Each phase is committed and pushed to that
  branch; `npm run verify` runs once at the end, before the merge (the owner's rule for a spec's
  build). Until the merge nothing is live: the `events.json` entry, the board and its PDFs are on the
  branch only, so live sync can't be set up and the PDFs are printed from a local copy. Every push and merge is the owner's yes in chat. Nothing reaches the
  site's `main` after **Tuesday 1 December** without the owner's explicit go-ahead.
- **Fixtures:** each phase checks its pages on fixtures shaped exactly like §4.1, written by a Node
  script kept **outside the repo** into `_fixtures/pampanga-interclub-2026/<state>.json` (`day1-pre`,
  `day1-mid`, `day2-pre`, `day2-mid`, and the states a phase names), with the event added to
  `_fixtures/config.json` as Phase 1 adds it to `events.json`; loaded on localhost with
  `?fixture=<state>`. A state is one day's snapshot, shaped like
  `_fixtures/pickledrive-anniversary-2026/pre.json`: `day`, `label`, `isLive`, `generatedAt` and one
  facility `{ name, matchesCsv, standingsCsv, rosterCsv, syncedAt }`, each CSV the text of that tab
  with §4.1's headers (`rosterCsv` is `teamCode,player,level,gender`). Its rows follow the real
  workbooks (§4.2, §4.4): Day 1's 114 matchups and Day 2's 76 with their codes, match numbers,
  slots and courts, and invented player and team names. The fixture and its
  `_fixtures/config.json` line are **never committed**: the harness reads that file, and an extra
  event changes its screenshots. Before a commit, `git checkout -- _fixtures/config.json` and
  `rm -rf _fixtures/pampanga-interclub-2026`, and `git status` shows nothing under `_fixtures/`. Each
  phase's unit tests carry their own small inline data instead.
- **Every phase ends in a report**: what changed, the test counts before and after, what was checked
  in a browser and at which widths, and what was not done.

**Dependencies at a glance.**

| Phase | Builds | Needs |
| --- | --- | --- |
| 1 | Register the event; the schedule board, print-ready, both days | §4.1 |
| 2 | The board's two new modes: the operator board in halves, the crowd schedule wall | 1 |
| 3 | Divisions, Choice and Select's ranking, `pointMeasure` | — |
| 4 | Choice's Round 2 | 3 |
| 5 | Prime: the counting decider, match points, its ranking | 3 |
| 6 | Tiebreaker matches (site and API) | 3 |
| 7 | The Hub page and the staff pages | 1, 3–5 |
| 8 | The Hub's Standings tabs, the team summary card, the links | 7 |
| 9 | The crowd walls on the Hub: live matches and standings | 4, 5, 7 |
| 10 | Control Center for the desk | 3–5, 9 |
| 11 | The wall overrides: the Standings TV and the Schedule wall cards | 2, 9, 10 |
| 12 | Club logos | 1, 7; the files (Q29) |
| 13 | The dry run, per day | all; the workbooks (§4.2, §4.4) |

Phases 3, 4, 5 and 6 can be built in that order or 4, 5 and 6 side by side once 3 is in. Phase 12
waits only for the logo files.

### 7.2 People's tasks, before and between phases

Not the implementer's: these are the operators' and the workbook builder's.

- **Both workbooks** already follow §4.1 and resolve every match (§4.2, §4.4). What is left in them
  is listed at the end of §4.2 and §4.4: Prime's tiebreaker match, and live sync in both. The team
  names, rosters and lineup codes are in, and neither workbook holds test data, so Phase 1's PDFs
  (which print whatever the workbook holds) can be printed.
- **The images:** the tournament title graphic and the Daily Rally logo (Q17), `qr.png` from the short
  link (Q16). The club logos are in (Q29, Phase 12).
- **Live sync** (the `events.json` entry is on `main`): share each workbook with the service account, then
  **SAGE → Set up live sync** with the day key and the facility name `Pampanga Pickleball Center`
  (`_templates/CLAUDE.md` §2, steps 8 and 13).

### 7.3 Phase 1: register the event and the schedule board

**Goal.** The event exists in `events.json`, and `events/pampanga-interclub-2026/schedule.html`
shows and prints both days correctly, so the operators can export each day's schedule to PDF.

**Build.**

1. **`events.json`** (`event-data`), added by a Node script that refuses to run unless the file is in
   `JSON.stringify(…, null, 2)` form and the key is absent (the runbook's rule): key
   `pampanga-interclub-2026`; `"type": "team"`; `"title": "Pampanga Pickleball Club Inter-Club Tournament Year-End 2026"`;
   `"attendance": "desks"`; `"scoreEntry": "links"`; `"scoring": { "to": 11, "winBy": 1,
   "podiumWinBy": 2 }`; `"pointMeasure": "differential"` (the pages read it from Phase 3); days
   `pampanga-interclub-day1` (`"date": "2026-12-05"`, `"label": "Dec 5 · Choice"`) and
   `pampanga-interclub-day2` (`"2026-12-06"`, `"Dec 6 · Select and Prime"`), each `"isLive": "auto"`
   with one facility `{ "name": "Pampanga Pickleball Center", "sheetId": … }` (Day 1
   `1EBhCajYPS_UF0FnKv7es38gWLMlSrQiBPmAf6f1VpXc`, Day 2 `1Mpp6yGQqaKjziVE84SXvrWqhEA_ge5Pdm8q_MFFNYaA`);
   `display.pairs` `{ "1": { "full": "Women's Doubles", "short": "WD" }, "2": { "full": "Men's
   Doubles", "short": "MD" }, "3": { "full": "Mixed Doubles", "short": "XD" } }` (the shape of the
   Millennium entry's); `display.seedLabels`, keyed by the placeholder side as Ladies' Dink's is, one
   key for every placeholder of §4.1 with §4.3's labels: `RR2-A` … `RR2-N` "Winner of A" … "Winner of
   N"; `SF-1` … `SF-4` "Winner of Bracket 1" … "Winner of Bracket 4"; `QF-1A` "1st of A", `QF-2D` "2nd
   of D", `QF-1B` "1st of B", `QF-2C` "2nd of C", `QF-1C` "1st of C", `QF-2B` "2nd of B", `QF-1D` "1st
   of D", `QF-2A` "2nd of A"; `SF-S1` … `SF-S4` "Winner of QF1" … "Winner of QF4"; `SF-P1` … `SF-P4`
   "Seed 1" … "Seed 4"; and for each division's medal slots (`Fi-1`, `Fi-2`, `Fi-S1`, `Fi-S2`,
   `Fi-P1`, `Fi-P2`) "Winner of SF1", "Winner of SF2", and (`Br-1`, `Br-2`, `Br-S1`, `Br-S2`, `Br-P1`,
   `Br-P2`) "Loser of SF1", "Loser of SF2". The tiebreaker slots (`TB-P1` …) get none: their cells are
   greyed until the teams are typed (Phase 6); `"round2": { "1": ["A","B","C"], "2":
   ["D","E","F","G"], "3": ["H","I","J","K"], "4": ["L","M","N"] }` (new, read from Phase 1 by the
   board and from Phase 4 by the standings); `"divisions": { "Select": "#3E5C76", "Prime": "#8E3B46" }`
   (new). `event-data/config/README.md` documents the three new keys in the same commit.
2. **The board page**: copy `_templates/team-tournament-template/schedule.html` to the event folder,
   fill its tokens (`_templates/CLAUDE.md` §2–3; `{{SCHEDULE_DAY_KEY}}` is
   `pampanga-interclub-day1`), re-skin its `THEME` block to the cream palette of §4 (cream ground,
   charcoal, orange) keeping the house-colours block, and add it to
   `_tests/unit/house-colours.test.mjs`. `CAT_META`: Choice's brackets `GA` … `GN`, Round 2's
   `R2-1` … `R2-4`, Select's `GA` … `GD` are told apart from Choice's by the day (each day has one
   board view), Prime's `GPrime`, and `PO` for every playoff. `bracketKeyOf` (`lib/v1/domain/brackets.js`) reads a number or one letter today: a bracket named `Prime` is checked first and, if refused, accepted compatibly in this phase.
3. **Engine, the board's categories** (`lib/v1/domain/schedule-grid.js`, compatible): a side whose
   stage is `RR2` takes the category `R2-<n>` from `round2` (the bracket its slot letter, or its
   typed team's Round 1 bracket, belongs to), not `PO`; a `TB` side takes `TB` (label
   "Tiebreaker"); a Prime match whose codes end `_TB` is labelled "XD decider".
4. **Engine, the division on the board** (Day 2): each cell reads its team's `division` from
   `STANDINGSCSV` (or a placeholder's from its slot, §5.3) and, when `events.json` has `divisions`,
   draws a stripe down its left edge and a chip ("Select · A", "Prime") in that colour, on screen and
   in print. A Prime decider cell that is not needed shows as **Not needed**, greyed, on screen and in
   print.

**Tests first.** In `_tests/unit/domain/`: the category of an `RR2` side by its slot and by a typed
team; a `TB` side; a decider's label; a cell's division from `STANDINGSCSV` and from a placeholder; a
past team event's categories unchanged (PickleDrive's fixture).

**Check.** On fixtures `day1-pre` and `day2-pre`, at 1440px: the board shows all 18 courts, Round 2
cells chipped "R2 1" … "R2 4", Day 2's cells striped and chipped by division; **Print** (Save as
PDF) gives landscape A4 sheets with the same chips and stripes, nothing cut off. `npm test` passes.

**Done when** the owner can open the board for each day and save its PDF. **Docs:** the board's
features page and `technical/site-engine.md` (the new categories, `round2`, `divisions`).

### 7.4 Phase 2: the board's two new modes

**Goal.** The operator board on the desk's 32" and the crowd schedule wall on the two ultrawides
(§6.2, §6.3), both on `schedule.html`, by setting in the link.

**Build** (`lib/v1/apps/schedule-board.js` and `lib/v1/css/schedule-board.css`, compatible; without
the new settings the board is unchanged):

- **The slot in play** (§6.2), a pure function in a new `lib/v1/domain/slot-window.js`: given the
  day's matches, the earliest time slot holding a match not yet played, counting only the matches
  Mission Control's progress counts as left (as `computeFacilityProgress` in `progress.js` does: no
  spare, no BYE, no unneeded series game, and no decider `unneededDeciders` in `deciders.js` names),
  so the tiebreaker rule Phase 6 adds there reaches it too; the last slot once every match is played.
  Never the clock.
- `?halves=1`: courts split into two halves stacked on one screen (the first half of the court list
  over the second), each its own grid of the same time slots, sharing one scroll position; each cell
  match number, pair chip, the two team codes, the score, the division stripe (Phase 1) and, with
  `?staff=1`, the not-checked-in dot; the slot in play outlined in both halves and kept in view;
  after a manual scroll a **Back to now** button, and a return to the slot in play after 60 s of no
  scrolling.
- `?wall=1`: larger type sized from the screen width, the slot in play and the next three only,
  moving on by itself as the slot in play moves; each cell pair, division, both teams with players
  underneath, score; live orange, final olive. Composes with `?courts=`. `&slot=HHMM` (24-hour start
  time, `1335` for 1:35 PM) fixes the first slot shown; a time that is no slot of the day is ignored.
  The wall reads one more setting, the day's `walls.schedule` in the snapshot, which Phase 11 adds:
  absent or `"auto"`, it follows the play; a slot's start time, it shows that slot first; `&slot=`
  wins over it. Never printed differently from the normal board.

**Tests first:** the slot in play (a slot part played; every slot before it finished early or late;
a slot whose only unplayed rows are spares or an unneeded decider is passed over; nothing played;
everything played), the window (the slot in play and the next three; fewer near the end; `&slot=`;
`walls.schedule` held, `"auto"` and absent; `&slot=` over `walls.schedule`), the halves' court split
(18 → 1–9 / 10–18; an odd count), the "back to now" timer as a pure function of the last scroll
time.

**Check:** the §6.1 links on fixtures at 1920×1080 (halves) and 3840×1080 and 2560×1080 (wall, 100%
scaling): nothing scrolls sideways, the two halves scroll together. **Docs:** the board's features
page (the two modes and their links).

### 7.5 Phase 3: divisions, the rankings and `pointMeasure`

**Goal.** The team engine knows each team's division and ranks Choice and Select by §2's rules;
`pointMeasure` picks point differential or quotient.

**Build** (`lib/v1/domain/teams.js`, new `lib/v1/domain/` modules as needed, compatible):

- `division` read from `STANDINGSCSV` (absent: one division for the day), carried on each team and
  matchup; a placeholder's from its slot (§5.3).
- A ranker for Choice and Select (§2, Q23–Q25): matchups won; two level, their head-to-head matchup;
  three or more level, over the whole bracket, matches won then point differential, two left level
  going to head-to-head; still level, **Tied** (the organiser decides, Q25). Chosen for this event by
  a new event setting (`"teamRanking": "inter-club"`), every other event keeping its ranker.
- `pointMeasure` (`"differential"` | `"quotient"`, default quotient): the public tables show the
  chosen measure beside PF and PA; Control Center's tables show both.
- The public Standings columns for this event: # · Team · Matchups (W–L) · Matches (W–L) · PF · PA ·
  PD (§6.4).

**Tests first:** each ranking rule on small brackets (a clear order; two level on head-to-head; three
in a circle broken by matches won; three broken by PD; two left after PD; three still level reading
Tied); `pointMeasure` absent, quotient, differential; PickleDrive's, Millennium's and Ladies'
Dink's rankings unchanged. **Docs:** `technical/site-engine.md`, the Hub's features page.

### 7.6 Phase 4: Choice's Round 2

**Goal.** Round 2's four brackets have their own standings, apart from Round 1's (§2.1, §5.1).

**Build:** the `RR2` stage as a second group stage in `teams.js`: its brackets from `round2`, its
standings computed from its matchups by Phase 3's ranker, its seats labelled from `seedLabels` until
typed; Round 1 and Round 2 kept apart in every view that lists brackets. The semifinal slots `SF-1` …
`SF-4` follow Round 2.

**Tests first:** a fixture-shaped day with Round 1 finished and Round 2 half played: Round 2's tables,
a typed and an untyped seat, Round 1's tables untouched. **Docs:** `technical/site-engine.md`.

### 7.7 Phase 5: Prime

**Goal.** Prime is played and ranked by §3.

**Build:** a Prime matchup is MD and WD plus its `_TB` decider (§4.1); the decider counts for the
matchup and its match points (3/2/1/0) and never for point differential (MD and WD only); Prime's
ranker (§3: two level, head-to-head, else match points then PD; three or more, head-to-head only if
all met, then match points, then PD, two left going to the two-team rules; still level, **Tied**,
Q27); the partial round robin (each team plays 4 of 6) needs no special case, but is tested. Check
on a fixture that `deciders.js`'s skip of an unneeded `_TB` holds at the group stage, site and
`sage-tools-api` both (§5.2); if it does not, change both, with the parity test.

**Tests first:** a 2–0 matchup skips its decider; a 1–1 matchup counts it; match points; PD without
XD; each tie rule; the partial round robin's table. **Docs:** `technical/site-engine.md`.

### 7.8 Phase 6: tiebreaker matches

**Goal.** The `TB` stage (§4.1): Prime's laid-out tiebreaker match greyed and not a match left while
its slots are placeholders; Choice and Select's added ones ordinary matches; every tiebreaker match
to 7 for the score dialog's warnings; none counting for any record.

**Build:** the site's played rule (`lib/v1/domain/`), the score dialog's rule
(`lib/v1/domain/scoring.js`: a `TB` match is to 7, win by 1), and **`sage-tools-api`**'s
`facilityCompletion.mjs` with the same rule, the parity test passing, a patch version, a changelog
entry and its own push (pushed **before** the site's branch merges).

**Tests first:** a `TB` match with placeholder slots is not a match left (site and API); with team
codes it is; a `TB` score 7–5 gives no warning; a `TB` match changes no W, L, PF, PA or match points.

### 7.9 Phase 7: the Hub page and the staff pages

**Goal.** `events/pampanga-interclub-2026/index.html` (the Hub), `attendance.html` (desk links) and
`scorer.html` (scorer links), from the templates, re-skinned, with the title graphic, the QR image
and the short link `tinyurl.com/<wbr>SAGExInterclub2026`.

**Build:** `_templates/CLAUDE.md` §2 steps 1–5, 11, 12 and 14 for the three pages; the Hub's theme
the cream palette of §4 with its house-colours block and its line in `house-colours.test.mjs` (and
`TEAM_HUBS`); the Daily Rally logo placed in the Hub's footer area (Q17); a missing image left as its
placeholder and named in the report.

**Check:** the Hub on fixtures at 375, 1024, 1280 and 1440px, both days by the day picker; the desk
and scorer pages open with a link issued from Control Center on localhost. **Docs:** none beyond the
spec's status.

### 7.10 Phase 8: the Hub's Standings and Match Finder

**Goal.** §6.4 and §6.6's phone Hub.

**Build** (`lib/v1/views/teams.js`, `lib/v1/apps/hub.js`, compatible):

- Standings: tabs from the day's structure (Day 1 Round 1 · Round 2 · Playoffs; Day 2 Select ·
  Prime), a dropdown under them whose choices follow the tab (§6.4, §6.6), remembered in
  `localStorage` (wrapped in try/catch); a single bracket shows its table, where its winner goes and
  its matchups; a team row opens the team in Match Finder.
- Match Finder: for a team, and for a player (that player's team), the roster first, then the team
  summary card (§6.4: next or live matchup, division and stage, status, rank, the stats with match
  points for Prime, **Progression**), then the matchup cards; the card's standing block and each
  Progression row link to that tab and bracket in Standings.

**Tests first:** the tabs for each day; the dropdown's choices per tab; the card's status for each
state (not started, playing, in Round 2, out, champions); Progression's rows. **Check:** on fixtures
at 375 and 1280px, both directions of the links.

### 7.11 Phase 9: the crowd walls on the Hub

**Goal.** `index.html?wall=live` and `?wall=standings` (§6.2, §6.6).

**Build:** `?wall=live`: 18 courts in two columns, face-off cards with players most prominent,
division stripe and chip on Day 2, **No match playing** for an idle court. `?wall=standings`: Day 1
moves Round 1 → Round 2 → Playoffs (the tree of §6.2) by itself; Day 2 is two independent halves,
Select (groups → tree) and Prime (eliminations → tree); `&view=` (Day 1) and `&select=` `&prime=`
(Day 2) fix a view. Text sizes from the screen width.

**Tests first:** the automatic stage for each half from a day's data; the fixing settings; the tree's
slots and lines for a part-played playoff. **Check:** at the §6.1 sizes (1707×960 and 1920×1080).

### 7.12 Phase 10: Control Center for the desk

**Goal.** §6.3 and §6.5 in `tools/control-center.html`.

**Build:** Live Matches in two columns on a wide screen; Standings with the Hub's tabs and dropdown
and both measures; Mission Control's **Wall screens** tile (the §6.1 links for the selected day) and
**Bracket progress** card (following the Standings TV's view, per half on Day 2, with the typing
prompts and **Done**, remembered per browser). On a phone, §6.5's "On a phone": the cards' order and
the **PD · Q** column.

**Check:** at 1920×1080 with all 18 courts in view; the prompts on a fixture with finished brackets;
at 390px, Mission Control's card order and Standings' table without sideways scrolling.

### 7.13 Phase 11: the wall overrides

**Goal.** From Control Center, on any machine: the Standings TV card (§6.5, §6.6) moves the
standings wall, and the Schedule wall card (§6.5) moves the two schedule walls.

**Build:**

- **`sage-tools-api`:** the day's wall settings, one object `walls` on the day in `events.json`,
  written and republished with the day as the Live/Hide switch's `isLive` is (`DayVisibilityService`
  is the pattern), so the snapshot carries `walls` beside `isLive`. Its keys, each optional and
  `"auto"` when absent: `standings` (Day 1: `auto` | `round1` | `round2` | `playoffs`),
  `standingsSelect` (`auto` | `groups` | `playoffs`) and `standingsPrime` (`auto` | `eliminations` |
  `playoffs`) on Day 2, and `schedule` (`auto` or a slot's start time `HHMM`, `0900` … `2359`). One
  `GET` and one `PUT` `/v3/days/{day}/walls` following `technical/api.md`'s conventions: the `PUT`
  body names only the keys it changes and the rest are kept; an unknown key or value is a `400`;
  operator token only. Its tests, a route manifest line, a minor version, the README changelog and
  its push.
- **The site:** the standings wall reads `walls.standings` (Day 1) or `walls.standingsSelect` and
  `walls.standingsPrime` (Day 2); the schedule wall already reads `walls.schedule` (Phase 2). In
  Mission Control, the **Standings TV** card and the **Schedule wall** card (§6.5): each shows what
  its wall shows now, worked out from the same snapshot and the same functions as the wall, and its
  buttons `PUT` the setting. **◀** and **▶** start from the slot shown now, the slot in play when on
  Auto, and hold the one before or after it; neither goes past the day's first or last slot.
- The backup links (`&view=`, `&select=`, `&prime=`, `&slot=`) keep winning over the settings.

**Tests first:** the API route's validation (each key's values, a partial `PUT` keeping the other
keys, `HHMM`'s range) and auth; the walls' view with each setting on Auto and fixed, per half; the
Schedule wall card's ◀ and ▶ from Auto and from a held slot, and at the first and last slots.

### 7.14 Phase 12: club logos

**Goal.** Each team's club logo where a team's mark sits (§5.7), on the board, the walls, the Hub and
Control Center. Built once the files are in (Q29); without them nothing shows and nothing breaks.

**Built** (30 Nov), differently from the first plan (the workbooks' `club` column and a map in the
shells' settings, as a dual meet's `clubLogos`): the organiser's files came one per team, named by
team code, so the map is per team code and lives in `events.json`, where Control Center reads it too.

- **Files:** `events/pampanga-interclub-2026/assets/teams/<code>.png`, all 87 teams (Choice `A1` …
  `N5`, Select `SA1` … `SD6`, Prime `PA` … `PG`), copied from the organiser's `CHOICE/`, `SELECT/`
  and `PRIME/` folders, whose file names are the code and the team's name.
- **`events.json`:** `display.teamLogos`, `{ "<team code>": "assets/teams/<code>.png" }`, each path
  relative to the event's folder; `eventConfigFrom` puts the folder in front (`EventConfig.teamLogos`,
  from the site's root) and drops anything not an image path on the site.
- **The engine:** `teamMarkOf(teamColors, code, teamLogos)` gives a mark with `logo`, and
  `teamMarkHTML` draws the logo in the mark's place, so every view that draws a mark shows it (the
  Hub's views, Control Center, the board); `views/hub-wall.js` adds it to the live wall's cards, the
  standings tables and the tree. A playoff side shows its team's logo once the team is typed in.
- **Tests:** `_tests/unit/views/team-mark.test.mjs`, `data/data-modules.test.mjs`,
  `views/teams.test.mjs`, `views/interclub-wall.test.mjs`.
- **Checked** on the fixtures: the live wall at 1920×1080, the standings wall, the 49" schedule wall at
  3840×1080, the Hub on a phone and Control Center (324 logos, none broken). On the 49" the logo
  takes room from the team's name, which the cell already clips with "…" when it is long: on the
  fixture's 20-letter names 26 of 96 clip (3 without logos). The players' names, the larger text, are
  untouched.

### 7.15 Phase 13: the dry run

Per day, on the real workbook (§4.2, §4.4) with live sync set up, with every screen of §6.1 open on
its own device: the dry-run checklist (`_templates/dry-run-checklist-template.md`, copied as the
runbook says), plus a Round 2 seat typed in, a Prime decider at 1–1 and at 2–0, the standings TV switched by its
override, and the schedule walls moved on by the play and by the Schedule wall card. Every score entered and every slot typed in a dry run is put back
afterwards: the scores and `Court Control`'s matches cleared and each slot typed back to its
placeholder (§4.2, §4.4).

**The risk is the date:** twelve build phases in two days, four of them new engine work. Phases 1 and
2 come first so the PDFs can be made early whatever happens to the rest. The whole spec is on one
branch, so its merge is the one that has to land by Tuesday 1 December; after that, it ships only
with the owner's go-ahead past the freeze.

---

## 8. Answered, 2026-11-29 and 30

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
| Q13 | Do match points and point differential show in Standings? | Point differential shows, beside PF and PA. A new event setting, `pointMeasure` (`"differential"` or `"quotient"`, default quotient), picks which the public pages show and rank by; this event uses `"differential"`. Control Center always shows both (§5.4) |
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
| Q19 | What can the event run without? | Nothing: every item of §5 is built (§7) |
| Q21 | The labels | As in §4.3 |
| Q22 | Team colours and lineup checks | No team colours: club logos instead (Q29). Lineup checks for each pair's kind only, as warnings in Control Center: WD two women, MD two men, XD and Prime's decider one of each. No fixed-pair check (the workbook builds each pair from the roster) and no one-division check (it spans two workbooks; the desk checks it) |
| Q28 | How a team reaches its Round 2, semifinal or medal slot | As at past team events: the organiser types the winner's code into the slot (`RR2-A` becomes `RR2-A3`). Filling it by formula from the standings would be better, and is a workbook improvement for later (§4.1) |
| Q18 (part) | Build the site before the workbooks are seen? | Yes: the site first, against the workbook contract (§4.1), which the workbooks follow |
| Q14 | How the workbooks mark divisions, and code Prime's decider and the tiebreaker matches | Our decision, written as the workbook contract (§4.1): a `division` column, division-lettered codes, `_TB` for Prime's decider, a `TB` stage for tiebreaker matches, an `RR2` stage for Choice's Round 2 (the Day 1 workbook's own codes) |
| Q15 | The event key and the day keys | `pampanga-interclub-2026`; `pampanga-interclub-day1` and `pampanga-interclub-day2` |
| Q17 | Which logo heads the Hub and the board | The tournament's title graphic; the Daily Rally badge goes elsewhere on the page |
| Q20 | Attendance and score entry | Both by links: `"attendance": "desks"` (the desk page, `attendance.html`) and `"scoreEntry": "links"` (the scorer page, `scorer.html`) |
| — | Day 2 | As in §6.6: division colours (Select slate blue, Prime maroon), courts mixed as the workbook schedules them, the standings wall in two independent halves with an override for each, the Hub's Standings tabs following the day (divisions on Day 2) |
| — | The screens | As in §6: the screen plan and links, the cream crowd screens with players prominent on the live wall, PF and PA on the standings wall, the playoffs as a tree, automatic switching with an override in Control Center, a Bracket progress card that follows it, the operator board in two halves, Live Matches in two columns, the roster above the new team summary card (on team and player searches, with **Progression**), round tabs and a bracket dropdown for Standings on the Hub and in Control Center |
| — | Unclear details | Left as open questions (§9), never guessed |
| Q18 | Who builds the two workbooks, and when can they be checked against §4.1? | Both are built, and were checked and brought to §4.1 on 30 Nov (§4.2, §4.4) |
| — | Hyphenated team codes (`S-A1`, `P-A`)? | No: a hyphen marks a stage (`QF-`, `SF-`), so a team code has none: `SA1`, `PA` (§4.1). Both workbooks use them |
| — | Day 2's Select playoff slots: change the workbook or the spec? | The workbook, to §4.1's names (`QF-1A`, `SF-S1`, `Br-S1`, `Fi-S1`) |
| — | Can Control Center move the schedule walls, so nobody scrolls them? | Yes. They follow the play (the slot in play, not the clock), and Mission Control's Schedule wall card moves both: ◀, ▶, Hold and Auto (§6.2, §6.5; Phases 2 and 11) |
| — | Quotient or point differential? | Point differential, everywhere the event ranks or shows points (the note at the top; §5.4) |
| Q29 | Club logos: each team's logo | One file per team, named by team code (the organiser's `CHOICE/`, `SELECT/` and `PRIME/` folders, 87 teams); keyed by team code in `display.teamLogos` (§5.7, §7.14), so no `club` column |
| Q30 | Select: matchups won or matches won first? | Matches won, then head-to-head for two (point differential while they have not met) and, for three or more, matchups won then point differential (§2.2). Choice keeps matchups won first (§2) |

---

## 9. Open questions

None.
