# Schedule board

**Used in:** [4. Register and build the site](../usage/register-and-build-the-site.md) ·
[6. Print](../usage/printables.md) · [8. Run the day](../usage/run-the-day.md)

A wall display meant for a screen at the venue, not a phone: courts as columns,
time slots as rows, one card per match, colour-coded by category. Live matches
get a highlighted ring; finished ones dim and show their score. It updates on
its own, with no refreshing. The bar across the top carries the S.A.G.E. logo
and the event's name.

The board is unlisted. Nothing on [Tournament Hub](tournament-hub.md) links to
it. An operator launches it with **Open schedule** under **Pages and tools** in
[Control Center's Mission Control](control-center.md#mission-control) and puts it on
the venue's screen.

## Reading a card

Each card shows the two sides facing each other, the score in the middle, the
match number as a dark tab in the card's top-left corner (`#42`, as on Match
Finder's tickets; a small dark chip on a printed sheet and on the operator board's halves), and a small pill for the stage: `RR` for pool play, and a solid
pill for a playoff round (`R16`, `QF`, `SF`, `BRONZE`, `FINAL`). A card is in
one of three states:

- **Upcoming** shows `VS` between the sides.
- **Live** has a green ring and a `COURT n` pill. A match is live when its
  number is in the workbook's `Court Control` tab.
- **Completed** is dimmed and shows its score.

If two matches land in the same court and time slot, or a match has no usable
court, the board never drops one: the time cell shows a `+n` badge, and hovering
it lists the match numbers that did not fit.

## Venue picker and court split

When a day is played at more than one venue, a **Venue** row at the top (**All**
and one button per venue) narrows the board to that venue's matches and courts.
Each venue's screen then shows only its own. With one venue the row is hidden.

A row of court buttons splits the board by court, so a venue with two screens
can show courts 1–5 on one and 6–9 on the other. Court numbers run on across a
day's venues (Main 1–4, Annex 5–9), and a venue's view offers only its own
courts.

Both choices live in the page address (`?venue=` and `?courts=`), so
**bookmark each screen's page once** and it comes back the same after a restart,
with nobody touching the machine.

## Collapsing the header

A chevron at the top collapses the header to the essentials, for a screen that
needs every pixel. It hides the venue and court filters and the **PDF** button
and keeps the colour legend, since a viewer needs that to read the board. The
choice is carried in the address too (`?compact=1`).

## The operator board and the crowd wall

Two more ways to show the board, each set in the link, for a venue with more
courts than one ordinary screen holds (the Pampanga Inter-Club's 18). Both
follow the **slot in play**: the earliest time slot that still has a match being
played or not yet started. A spare row, a match that won't be played (an XD
decider at 2–0) or a tiebreaker match that isn't needed never holds it back, and
once every match is done it is the day's last slot. It moves when a slot's last
match ends, however early or late the day runs; it never goes by the clock.

**The operator board** (`?halves=1`, for the desk's screen) shows the courts in
two halves on one screen, the first half over the second (courts 1–9 over
10–18), each with the same time slots, so a row in the top half always matches
the row below. Each card is small: its match number, the pair, the two team
codes and the score, and under each code that side's two players (**Lineup TBD**
until the lineup is in), coloured by whether it is done, on court or still to come,
with a division's stripe. Scrolling either half moves both. The slot in play is
outlined in both halves and kept in view by itself. Scroll away and a **Back to
now** button appears; a minute after the last scroll the board goes back on its
own. With `&staff=1` (and Control Center signed in in the same browser), a red dot
marks a card with a player not checked in, and that player's name is red.

```
schedule.html?day=pampanga-interclub-day1&halves=1&staff=1
```

**The crowd wall** (`?wall=1`, for the big screens) shows the slot in play and
the next three only, in type sized from the screen, so nobody scrolls it. It
moves on by itself as the play does. A match on court shows in the event's live
colour; a finished one turns the event's finishing colour (olive at the Inter-Club)
and reads **Final**. Every screen opens the same link, and its header keeps the
**Courts** filter, so each screen picks its own courts there (courts 1–12 on one,
13–18 on the one beside it). The choice goes into the screen's address as
`?courts=`, so the screen comes back to it after a refresh or a restart; the
chevron then folds the header, filter and all, away (`?compact=1`), and the type
grows into the room it leaves.

At the Inter-Club the header looks like the Hub's bar on a computer, as the
Hub's own walls do: the S.A.G.E. logo, then the event's title graphic, on the
cream with an orange rule under it, then **Schedule** and the courts the screen
shows (**All courts**, **Courts 1–12**). Folding keeps the logo and the graphic
at their size. On the wall, at the right end of the header's first row,
**Organized by:** and Daily Rally's logo, as on the Hub's bar and walls; it
shows on a screen 1280 px wide or more (a TV at up to 150% scaling), where the
row has room for it, and never on the board itself. Its 49" 32:9 screen shows courts 1–12 and the 29" 21:9 beside it
13–18, both at 100% scaling: every matchup's courts stay on one screen, and the
type is the same size on both.

```
schedule.html?day=pampanga-interclub-day1&wall=1
```

Mission Control's **Schedule wall** card moves every schedule wall from the desk: one slot earlier or later, held there, or
back to following the play (see [Control Center § The desk's wall cards](control-center.md#the-desks-wall-cards)).
Every schedule wall reads the same setting, so they always show the same slots; it never moves the operator board.

`&slot=1335` (a slot's start time, 24-hour) fixes the first slot the wall shows,
whatever else says, the card included: the backup if the card can't be used. A time that is
no slot of the day is ignored.

Printing from either mode gives the normal board's sheets.

## Staff view

For an event with [attendance](event-attendance.md), the board has a **staff view** that shows who has not
checked in yet. It is for the operator's own laptop, never a venue screen.

- **How to open it.** Sign in to [Control Center](control-center.md#mission-control), and under **Pages and
  tools** press **Open schedule (staff view)** (it shows only when you are signed in and the event has
  attendance). It opens the board with `?staff=1`.
- **What it shows.** A bold **Staff view · attendance** badge at the start of the header bar the whole time, a
  greyed name with a small hollow amber dot for each player who is on the attendance list, has not withdrawn and
  is not in at any venue, and an **N not in** tag in the top line of each match still to be played. A finished
  match, and a series game that will never be played, show nothing. A team event's board has no marks.
- **What it needs.** The board gets the sign-in from a Control Center tab that is open and signed in, in the
  same browser. It keeps it in memory only and never in the address, and it drops it when you sign out there,
  or when the sign-in expires. Closing the Control Center tab does not end the staff view until the sign-in
  does, but a board opened after every Control Center tab is closed has nothing to ask.
- **No sign-in, no change.** `?staff=1` on any other device or browser, or with no Control Center tab open, or when
  the attendance list cannot be read, shows the ordinary public board with nothing added: no notice, no badge.
  The badge appears when the first list has loaded.
- **Never printed.** The **PDF** button and printed sheets are exactly as they are without the staff view.
- **Not remembered.** The board without `?staff=1` is always the public board. Changing the court or venue filter
  keeps `?staff=1` in the address, so a refresh stays in the staff view.

## PDF and paper

The **PDF** button lays the board out one sheet per group of courts and opens the
browser's print dialog. **Save as PDF** gives a file; **Print** gives paper for
the desk, the noticeboard and each court. Each sheet is headed by the S.A.G.E.
logo and the event's name, with the venue, courts and page number on the right.
The category colours print. Finished matches print at full strength rather than
dimmed.

## Team events

At a team event each card names both teams above their players and carries the
pair label (`MD`, `WD`, `XD`). The players' names are larger than the team
names. A side whose lineup is not in yet reads **Lineup TBD** and keeps the room
the two names will take, so the board doesn't shift as lineups come in. Cards are coloured by bracket, not by category, with every playoff match
in its own colour. When the teams have colours, each card instead shades from one
team's colour to the other's, and each team name has a mark in front of it: the
team's colour on a shape of its own, so the teams can be told apart without
telling the colours apart. When the teams have logos, as at the Pampanga Inter-Club, each team
name has its logo in front of it instead. The card's left edge and chip still give the bracket.
A playoff matchup's tiebreaker game reads **TB**; once the matchup's other games
settle it, its card is greyed *Not needed*. So is the game 3 of a best-of-3
round-robin meeting once a pair has won the first two games.

An event with a second round of brackets (the Pampanga Inter-Club's Choice
Division) colours each Round 2 bracket on its own, with a chip reading **R2 1**,
**R2 2** and so on, from the first match: before anyone advances, the card names
its slot ("Winner of A · TBD"). A tiebreaker match added between teams level in a
bracket reads **Tiebreaker**. One laid out in advance (Prime's) is greyed **Not
needed** until the organiser types both teams into it, and doesn't hold back the
slot in play. An event with divisions sharing a day (Select and
Prime) gives each division a colour: every card carries it as a stripe down its
left edge and a chip with the division's name and bracket (**Select · A**,
**Prime**), on screen and on the printed sheets. Since the chip names the division,
a team's name drops the division the workbook writes after it (*Bangers Team 1
(Prime)* reads **Bangers Team 1**), as on the Tournament Hub. A Prime matchup's third match is
its **XD decider**, played only at 1–1; once the matchup ends 2–0 its card reads
**Not needed** and is greyed.

## What it needs

The board shows one day at a time. At an event with more than one day, a
**Day** picker in the bar switches between them, and on each event day the
board opens on that day by itself; on any other date it opens on the day its
page is set to. The colour key for the categories is set by hand from the
scoring workbook's own
colour coding. Both are part of
[Usage step 4](../usage/register-and-build-the-site.md). If the workbook is
recoloured, the board's colours are re-set by hand: nothing detects the change.

---
**Features:** [Tournament Hub](tournament-hub.md) · [Control Center](control-center.md)
**Technical:** [schedule board](../technical/schedule-board.md)
