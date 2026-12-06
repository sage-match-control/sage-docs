# Team workbook

**Used in:** [2. Build the workbooks](../usage/build-the-workbooks.md) ·
[3. Draw and fill rosters](../usage/draw-and-rosters.md) ·
[8. Run the day](../usage/run-the-day.md)

The scoring workbook for a **team event**: named teams meet in **matchups** of
several matches. PickleDrive's had four (men's doubles, women's doubles and two
mixed doubles). Other events set their own pairs in their registration
(`display.pairs`), such as three, or two with a mixed doubles decider at 1–1.
A group stage is followed by playoffs: Quarterfinals, Semifinals, Bronze and Final.

> **There is no Team Tournament Master yet.** Its
> [spec](../specs/not-started/team-tournament-master-spec.md) is separate work. A
> team event's workbook is made today by copying a past event's. An event of
> PickleDrive's shape (15 teams `A`–`O` in three brackets of five, four pairs per
> matchup, 152 matches, one venue and 10 courts) copies PickleDrive's workbook and
> clears its inputs. Any other shape copies the nearest past event's workbook and is
> adapted by hand, as the Millennium Invitational, Ladies' Dink and the Pampanga
> Inter-Club were. The steps are in [Usage step 2](../usage/build-the-workbooks.md#team-the-pickledrive-copy).

It is one workbook for the whole event, and it carries the same
[tabs and SAGE menu](scoring-workbook.md) as the others, with the differences
below.

## The tabs a person types in

| Tab | What goes in it |
| --- | --- |
| **`Title`** | The event's title and date. |
| **`Teams`** | The roster: each team's name, and its players with their level and gender. The site's Teams tab, and the roster on Match Finder, read it. Captains can change it through the day. |
| **`MatchUps`** | The entry tab, with two kinds of input: each matchup's **lineup** (the players for each pair) and the **playoff seed cells**. |
| **`SCHEDULE`** | Scores, as in every workbook. |
| **`Court Control`** | The match number on each court, as in every workbook. |

Every other tab is computed. `Standings`, `FINAL RANK`, `Awards`, `CSV`,
`STANDINGSCSV`, `MatchLookup` and the hidden `StackCache` are formulas. Leave them
alone. `StackCache` is why the workbook answers in seconds rather than a minute.
`Raffle` is an input tab that is cleared for a new event. `Brackets` is not used;
ignore it.

### Lineups

A team captain gives an operator each matchup's players before it is played.
The operator types them into `MatchUps`. Until a matchup's lineup is in, its
match rows read **Lineup not set** on the site (the schedule board says **Lineup
TBD**). A player can still be found by name from `Teams`. The same player may
play a different pair in each matchup. A match with no lineup can still be scored
in the score dialog, with a warning.

### Playoff seed cells

The site never works out who advances. An operator types it.

Each playoff slot has a **seed cell** in `MatchUps` that starts as a seed number.
When the group stage ends an operator types the team's letter (`A`–`O`) over the
seed number. The site then shows that team in the slot and marks the team
**Advances**. Until a seed is filled in, its card reads *Seed 3 · TBD*.

| Slot | Seeds | Cells |
| --- | --- | --- |
| Quarterfinal seeds | 3, 6, 1, 8, 2, 7, 4, 5 | `D604`, `D614`, `D624`, `D634`, `D644`, `D654`, `D664`, `D674` |
| Semifinal seeds | 1–4 | `D684`, `D694`, `D704`, `D714` |
| Bronze | 1–2 | `D724`, `D734` |
| Final | 1–2 | `D744`, `D754` |

Eight teams reach the quarterfinals, seeded 1–8 and paired 3 v 6, 1 v 8, 2 v 7
and 4 v 5. After each playoff round an operator types the next round's teams
the same way. When rehearsing, put each seed cell back to its seed number
afterwards.

The cells above are PickleDrive's. A workbook adapted for another shape has
its own slot cells, listed in that event's spec. The Pampanga Inter-Club's are
in `Standings` column N, with named slots (`QF-1A` "1st of A", `SF-S1` "Winner
of QF1") in place of seed numbers.

What typing a slot does on the pages:

- **The Hub waits for it.** A bracket stays in the workbook's order on the Hub,
  its standings wall and Match Finder's cards, with no rank and no **Tied**,
  until every slot it feeds is typed (or, if it feeds none, until its matches
  are all played). Control Center ranks it live, so type the slots as soon as
  the bracket ends.
- **The typed team wins.** At an inter-club event, a team typed into a slot
  takes that slot's place on every public table, even when the ranking rules
  say otherwise. Mission Control's **Bracket progress** card still checks it
  against the rules, and names the team the rules expect.
- **Each later slot belongs to one matchup.** Semifinal slot *n* is the winner
  of quarterfinal *n*, Gold's slots the semifinal winners and Bronze's the
  losers. Read each from its own matchup's result. At the Pampanga Inter-Club's
  Day 2 the Select semifinal slots were typed in another order, and the wrong
  teams met. The Team Tournament Master fills these later slots by formula
  ([spec](../specs/not-started/team-tournament-master-spec.md) §2.2).

## Why a matchup is won on points

The team with more **total points** across the four matches wins the matchup,
not the team that wins more matches. A team can win three matches 11–9 and lose
the fourth 0–11, and still lose the matchup 33–38. The pair count (for example
*pairs 3–1*) is secondary. If both teams finish on the same total, the matchup
is a tie. See [Tournament Hub § Team events](tournament-hub.md#team-events) for
how a matchup card reads, and the standings tiebreakers.

An event whose `events.json` entry sets `teamScoring: "games"` is the exception:
the team that wins more of the four matches wins the matchup, and total points
decide it only when each wins the same number.

## Team codes

A team code is `<SIDE>_<PAIR>`: `A_3`, `QF-3_4`, `SF-A_2`, `Fi-J_1`. `PAIR` is the
pair number in the matchup. `SIDE` is a team code in the group stage (letters and
digits, never a hyphen: `A`, `A1`, `SA1`) and `<stage>-<slot>` after it, where the
stage is `QF`, `SF`, `Br` or `Fi` (a playoff), `RR2` (a second round robin) or `TB`
(a tiebreaker match), and the slot is a seed number or a slot name (`1A`, `S1`)
until an operator types a team code over it.

A playoff matchup that can end level may carry a **tiebreaker row**, coded
`<SIDE>_TB` on both sides (`QF-1_TB` v `QF-2_TB`) and sharing the matchup's
`matchUp` value. Its player cells are typed on the day, once the teams have
nominated their pair. It isn't played when the matchup's other games settle it.

A **tiebreaker for teams level in a bracket** is a row an operator adds to `SCHEDULE` once the
tie is known, coded the same way (`A2_TB` v `A4_TB`), with a new match number. The site ranks
the level teams by these games and counts them for nothing else: not W, L, PF, PA or the
quotient. Check that the row reaches the `CSV` tab, which is what the site reads. A spare row
in `CSV` whose first team code is `-` isn't a match: the site leaves it off the schedule, the
match count and the estimated finish, and it doesn't keep the day from finishing.

`STANDINGSCSV`'s `bracket` column is a number (`1`), one letter (`A`) or a word
(`Prime`). An event with divisions adds a `division` column (`Select`, `Prime`).

---
**Features:** [The scoring workbook](scoring-workbook.md) · [Tournament Hub § Team events](tournament-hub.md#team-events)
**Technical:** [Control Center § The team type](../technical/control-center.md#the-team-type) ·
[team tournament spec](../specs/implemented/pickledrive-club-anniversary-team-tournament-spec.md) ·
[Team Tournament Master spec](../specs/not-started/team-tournament-master-spec.md)
