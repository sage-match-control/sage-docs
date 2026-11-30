# In-progress specs

Specs where **part of the work is live and part is not**. The folder is a
filing decision; each spec's own status line is where you find out which half
you are reading.

A spec belongs here when a reader could otherwise be misled — a phased build
partway through, a feature shipped on one surface but not the other, or
something written and working locally but not committed or deployed. It does
not stay here: when the rest lands it moves to
[`../implemented/`](../implemented/README.md); if the work is abandoned, the
built parts get their own spec and the rest goes to
[`../archived/`](../archived/README.md).

Index and status-change procedure: [`../README.md`](../README.md).

| Spec | Built | Not yet |
| --- | --- | --- |
| [Double round robin, best-of-3 round robin and one-bracket finals](double-round-robin-and-finals-spec.md) | Built and live: the calculator's round-robin choice (single, double, best-of-3 meetings) and four one-bracket playoffs, Standard Tournament Generator 1.5.0 (`rr_legs`, `rr_best_of`, `final`, `final_bronze`, `CSV` scores by match number, a `bestOf` column, series W and L), `sage-tools-api` 3.7.0, the site engine's best-of-3 rule in two pushes, their tests and the docs. The Standard Tournament Master runs 1.5.0, and the UPAP workbook was generated from it | The owner's real-workbook checks (§9 step 2) and dry run (§9 step 5). The first event to use them is the UPAP 3rd Annual Tournament, 22 November 2026 |
| [UPAP 3rd Annual Tournament](upap-3rd-annual-tournament-spec.md) | The 22 November 2026 standard event's site, in three phases, each pushed to the site's `main`: the schedule board with the `events.json` entry (`b5ce561`, `event-data` `c1a02d4e`), the Tournament Hub (`03bb1e3`) and the desk page with the dry-run checklist (`c32ace0`). The standard template re-skinned from the pubmat, with the board's category colours chosen for the event. The workbook syncs `upap-day1` | The QR image for `tinyurl.com/SAGExUPAP2026` and the QR panel, the rest of the workbook checks, the dry run and the event. A fix for the Hub's QR panel covering the right end of the title between 900 and about 1120px wide, waiting on the owner |
| [Court Control from Control Center](control-center-court-control-spec.md) | Built and live: in Live Matches the court's own cell is a **✎ Set match** / **✎ Change** button for a signed-in operator, with a dialog that suggests the next match, warns, and saves; `PUT /v3/days/{day}/facilities/{facility}/courts/{court}/match` (`sage-tools-api` 3.8.0, `src/courts/`) finds the court's row in `Court Control` by the number in column B and publishes the day; the site's `courtCell` option, `domain/courts.js` and `views/court-dialog.js`, and the docs. On when `scoreEntry` is | The owner's checks K1–K6 on copies of the three master workbooks, then the move to `implemented/`. The score dialog's "put the next match on this court" prompt is a later phase, outlined only |
| [The Ultimate Generation Cup 2026](ultimate-generation-cup-2026-spec.md) | All four phases, on the site's `main`: the schedule board's **Day** picker (`98e2bfe`: `lib/v1/domain/board-day.js`, a container line in each board template, `?day=`), the event's board (`24c8511`) with its two-day `events.json` entry (`event-data` `bacea528`), the Hub (`1acfcaa`), and the desk page and checklist (`d5eb2e4`); `npm run verify` passes | The QR image for `tinyurl.com/SAGExGenCup` and the QR panel; both days' player names in the workbooks; live-sync setup for both days, the dry run by 26 November, and the event (28–29 November) |
| [Pampanga Pickleball Club Inter-Club Tournament Year-End 2026](pampanga-interclub-year-end-2026-spec.md) | Phases 1 and 2, on the branch `pampanga-interclub-2026` (pushed, not merged): the event in `events.json` with `pointMeasure`, `round2` and `divisions` (`event-data` `089c49f6`); the schedule board, print-ready for both days, with Round 2's brackets, the tiebreaker stage, each division's stripe and chip and the XD decider (site `403cc38`); the operator board in halves and the crowd wall, both following the slot in play (`500d0b1`); their tests and the docs | Phases 3 to 13: the engine (divisions and rankings, Round 2, Prime, tiebreaker matches), the Hub and staff pages, the Hub's Standings and Match Finder, the crowd walls on the Hub, Control Center, the wall overrides, club logos and the dry run; then the merge to each repo's `main` |
