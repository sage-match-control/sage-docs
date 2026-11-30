# Specs

Design specs written before (or while) a feature was built — the reasoning
behind non-obvious decisions, worked examples, and the divergences section
each one keeps up to date when the built feature departs from what's written
here. These are reference material, not onboarding reading: start with the
[Usage guide](../usage/README.md), [Features](../features/README.md) or
[Technical](../technical/README.md) instead, and come here when you need the *why* behind a specific piece.

## How this folder is organised

By **build status**, one subfolder each:

| Folder | Means |
| --- | --- |
| [`implemented/`](implemented/README.md) | Built and in use. Read these to understand something that exists |
| [`in-progress/`](in-progress/README.md) | Partly built — some of it is running, some isn't. Read the spec's own status line for which |
| [`not-started/`](not-started/README.md) | Nothing built. These are proposals and plans |
| [`archived/`](archived/README.md) | Will not be built: superseded or dropped. Kept for their reasoning |

### Citing a spec

A spec's status folder is **not part of its identity.** Filenames are unique
across all four folders, and that is what lets a spec change status without
breaking every reference to it.

| Citing from | Write |
| --- | --- |
| Anywhere **outside** `sage-docs` — code comments, CLAUDE.md files, READMEs | `sage-docs/docs/specs/.../<name>-spec.md` |
| **Inside** `sage-docs` | The real path, e.g. `implemented/<name>-spec.md` — mkdocs has to resolve it |

The `...` stands in for whichever status folder the spec is in today. It keeps
the reference correct forever, still greps by filename, and avoids `*/`, which
would terminate the `/** */` block comments these references sit in.

### Moving a spec between folders

Because of the rule above, this is confined to `sage-docs`:

1. `git mv` it into the new folder.
2. Update its **own status line** — the folder is filing, the spec is the
   record.
3. Update this index, and the READMEs of both the folder it left and the one
   it joined.
4. Update `mkdocs.yml`'s nav.
5. Fix any real markdown link to it — `grep -rn "<name>-spec.md" docs/`. A link
   from another folder needs `../<folder>/`.
6. Add a MINOR entry to the [changelog](../changelog.md#releasing-a-version) and bump
   the version in `mkdocs.yml`.

Nothing outside `sage-docs` should need touching. If a grep of the other three
repos turns up a folder-qualified path, that reference is the bug — rewrite it
to the `...` form rather than repointing it.

### Writing an event spec

Every new event's spec starts from the **[event spec template](event-spec-template.md)**, one
for all three event types. Its Part 1 says how to write one: what to gather first (the workbook
through the Sheets API, the pubmat, the owner's answers), how to split the build into phases,
how to write edits that can't be misapplied, which browser widths to check, and how to dry-run
the spec in a detached worktree before handing it over, and what changes for several facilities
or several days. Its Part 2 is the skeleton to copy, with **Standard**, **Team** and **Dual
meet** blocks where the types differ, and its Part 3 the engine phase to insert when the event
needs an engine change first. The template sits at the root of this folder because it has no
build status.

---

## Implemented

### The site

- **[Site engine](implemented/site-engine-spec.md)** — the code the site's
  pages copied by hand (the live channel, the score and attendance clients, the
  rules, and the second Tournament Hub inside Control Center) is now shared ES
  modules at `/lib/v1/`, with no build step and no framework. Event pages are thin
  shells that read their settings from `events.json`, the rules have unit tests,
  and a harness proves nothing visible changed except the differences the owner
  approved. Merged 2026-10-06. Phase 8 of the architecture spec.

- **[Hub player experience](implemented/hub-player-experience-spec.md)** — nine
  changes that make *where and when do I play next?* and *where do we stand?* quicker on
  a phone. A search scrolls to its results and the pair summary card opens with the
  pair's next match. The banner folds into a slim bar with a menu once it scrolls away.
  Each round-robin table carries an *In progress · 6/10* or *Final* pill and tied pairs
  say how the tie was broken; a Standings row opens its pair in Match Finder; a finished
  category shows its podium. For a dual meet, Match Finder opens with the club score and
  counts *Pairs*, and Standings on a phone have chips that jump to a category. Merged
  2026-11-23.

### Sync & live data

- **[Runtime-fetched sync config](implemented/sync-config-runtime-spec.md)** —
  why `event-data/config/events.json` is fetched at runtime instead of
  committed to `sage-tools-api`.
- **[Sync script configuration](implemented/sync-script-configuration-spec.md)**
  — why `sheets-sync.gs` keeps its per-workbook config in Script Properties,
  and the validation the setup dialog runs before saving it.
- **[sage-tools-api test suite](implemented/sage-tools-api-test-suite-spec.md)** —
  unit and integration tests (and an opt-in PDF end-to-end) that pin what the
  service does today, against an in-memory fake of GitHub, Google Sheets and the
  live Worker, built with no production change. Kept current: every API change
  updates its tests in the same commit, enforced by guard tests and a pre-push
  hook. The gate for the architecture spec, which is now open.
- **[sage-tools-api architecture hardening](implemented/sage-tools-api-architecture-spec.md)** —
  revised against 2.8.0. Phases 1–5 are merged and deployed as 3.0.0 (the `/v3` API), Phase 6's code
  is merged and the masters carry it, and Phases 7 and 8 are done. Its fresh-master check,
  production acceptance and Cloud Build filter were not run.
  The service moves to ports-and-adapters, checked
  against SOLID. The conflict retry is written once, behind two delivery
  strategies and a `SnapshotPublisher` selector. There is one error handler, one auth-middleware module,
  and a validated config with a composition root that the tests share.
  Outbound clients and the event registry get their own folders. Release
  3.0.0 adds one REST surface, `/v3`, with a twin of every route (legacy and
  `/v1`), and every client moves onto it. Every existing URL is kept, frozen.
  `/ping` is unchanged.
- **[Immediate sync](implemented/immediate-sync-spec.md)** — every sync
  measured from the edit, a sync that loses a GitHub commit race re-read and
  retried instead of dropped, and Apps Script syncing straight from the edit
  under a document lock instead of a delayed trigger. Both delivery specs
  build on it.
- **[Live push delivery](implemented/durable-object-push-spec.md)** — a
  Cloudflare Durable Object that pushes each snapshot to open pages over
  WebSockets, with GitHub kept as archive and fallback. In use since the two
  events of 3 October 2026.
  - **[Plain-language explainer](implemented/durable-object-push-explainer.md)**
    — the same, without the implementation detail.
- **[Code and access protection](implemented/code-and-access-protection-spec.md)** —
  facility workbooks closed to link access (the server reads and writes as its service
  account, the desk page and Control Center read the roster through the API), two small
  fixes to the played/series rules' server copy, and `LICENSE` files. First run with a
  Restricted workbook at the Angeles City Employees Sportsfest, 13 November 2026. Also a
  free to-do list (Viewer-only sharing of the masters, GitHub org settings within the free
  plan, least-privilege credentials, where the docs are hosted) whose owner's settings are
  still open. Records why the site is not obfuscated and the draw stays in the browser.

### Control Center

- **[Match Control console](implemented/match-control-console-spec.md)** — the
  central operator console (written before it was renamed Control Center).
- **[Awards tab](implemented/awards-podium-tab-spec.md)** — podium finishers
  and image export.
- **[Schedule screen](implemented/schedule-screen-spec.md)** — the venue wall
  display.
- **[Facility progress](implemented/facility-progress-spec.md)** — matches
  done, matches left and estimated finish per facility, on Live Matches and
  in Mission Control.
- **[Score entry and scorer links](implemented/control-center-score-entry-spec.md)**
  — click a match in Match Finder, enter the scores, review (the winner named in large
  text), save. The API writes the match's two `SCHEDULE` score cells, refuses if the
  sheet changed meanwhile, and publishes at once. Scorer staff use the same dialog on a
  per-event scorer page, through 24-hour links that a Mission Control switch can stop.
- **[Link attribution](implemented/link-attribution-spec.md)** — desk and scorer
  links say who they were issued to, with a note, and the workbook records it: a
  `markedBy` column in `ATTENDANCE`, and a note on each edited score cell listing
  its last five edits.
- **[Mission Control layout, shared sign-in and attendance marks](implemented/mission-control-layout-spec.md)**
  — Mission Control as cards that use a desktop's width, with Pages and tools (the Scoresheet Generator a
  click away) and Troubleshooting; the sign-in shared between a browser's open Control Center tabs; a mark on
  every player not checked in yet in Match Finder, Live Matches and Standings, with counts per match and per
  venue; and the schedule board's staff view, only for a browser with a signed-in Control Center tab.

### Scoresheet Generator

- **[Event picker](implemented/scoresheet-event-picker-spec.md)** — sourcing
  the matches CSV from a published `event-data` snapshot instead of a file
  upload.
- **[Team names on scoresheets](implemented/scoresheet-team-names-spec.md)** — a team
  event's scoresheets print each team's name beside its pair code, on all four layouts,
  and every other event's sheets stay byte-for-byte the same. `sage-tools-api` 3.6.0 and
  3.6.1; first used at Ladies' Dink, 7 November 2026.

### Tournament Calculator

- **[Dual-meet fixes](implemented/calculator-dual-meet-spec.md)** — the
  calculator's dual-meet-specific timing math.
- **[PWA](implemented/calculator-pwa-spec.md)** — installable, offline setup.
- **[Share the estimate, more presets](implemented/calculator-share-estimate-spec.md)** —
  a **Share the estimate** box in the calculator: **Save image** draws the finish, its verdict
  and the category breakdown as a PNG (the share sheet on a phone, a download on a computer),
  and **Copy text** puts the same figures on the clipboard as a plain message for any chat app.
  Also Beginner and Open Women's and Mixed Doubles presets. Built and live on the site's
  `main`, with the two Paddle Aces day plans as its worked examples.

### Bracket Generator

- **[Bracket Generator](implemented/bracket-generator-spec.md)** — promoting
  the per-event bracket draw page into one evergreen tool, with an optional
  event name.
- **[Verifiable draw](implemented/bracket-generator-verifiable-draw-spec.md)**
  — proving a draw wasn't rigged: a seed, a hash sort anyone can re-check on
  any SHA-256 site, and a plain-language *How it works* dialog.
- **[Bracket draw name import](implemented/bracket-draw-name-import-spec.md)**
  — uploading the tool's text exports into a generated workbook, so each
  category's rosters and its `STEP 3` codes come from the verifiable draw
  instead of being typed and hand-shuffled. Also carries the workbook's menu
  route into the tool (§11) and a dual meet's in-sheet roster shuffle (§12).
  Replaces the retired Bracket Generator workbook handoff spec.
- **[Keep-apart groups](implemented/bracket-generator-keep-apart-spec.md)** —
  keeping chosen pairs out of the same bracket while the draw stays checkable
  from the seed.

### Prize draw

- **[Prize draw (Lucky Dink)](implemented/prize-draw-spec.md)** — a raffle and door-prize draw for
  the big screen at an event, from a pasted list, the day's players, who has checked in, or ticket
  numbers, shown as a Reel or a Pickle Jar, on the operator's screen or in a display window for the TV.
  Prizes have quantities and can be reordered at any time, and a winner who isn't there is drawn again.
  Every winner is fixed by a random draw code, so anyone can check a draw. Phase 2 records each winner
  to a `DRAWS` tab in the event's workbook. Opens from Mission Control.

### Dual Meet Sheet Generator

- **[Sheet generator](implemented/dual-meet-sheet-generator-spec.md)** —
  Phase 1: category tabs, `Variables`, `Title`, `Reference for Players`.
- **[Schedule generator](implemented/dual-meet-schedule-generator-spec.md)** —
  Phase 2: the `SCHEDULE` tab.
- **[Readouts generator](implemented/dual-meet-readouts-generator-spec.md)** —
  Phase 3: `Court Control`, `Timeline`, `CSV`, `STANDINGSCSV`.

### Standard Tournament Generator

- **[Standard Tournament Master](implemented/standard-tournament-master-spec.md)**
  — the dual-meet generator's counterpart for open-entry tournaments: one
  workbook per facility per day, uneven round-robin brackets, and a
  forward-propagating single-elimination ladder.
- **[Playoff bracket chart](implemented/standings-bracket-chart-spec.md)** —
  each standard category's playoffs as a bracket chart on the Hub and in Control
  Center: rounds side by side with lines, a sideways-scrolling window on a phone, and
  a zoomable Full tree. The workbook gives the ladder's shape and labels its empty
  seats (`STANDINGSCSV`'s `match`, `from` and `seat`, Standard Tournament Generator
  1.4.0, and **SAGE → Add bracket links** for an older workbook), the event may label
  them too, and the site tags each qualifier with its bracket and finish once the
  sheet names it.

### Events & templates

- **[Event site templates](implemented/event-templates-spec.md)** — the
  dual-meet and standard-tournament templates new events are instantiated
  from.
- **[Team tournament event-site template](implemented/team-tournament-template-spec.md)**
  — `_templates/team-tournament-template/`, with everything the other two templates give an
  event: a Hub and a schedule board as shells on the site engine, the scorer and desk pages
  working on team data, and the team checks in the dry-run runbook. S.A.G.E.-themed, with
  pair labels per event from `events.json` (`display.pairs`).
- **[Pickle & Friends × 1Bataan United Picklers dual meet](implemented/pnf-x-bup-dual-meet-spec.md)**
  — the event that drove the dual-meet template's first real run.
- **[Event attendance](implemented/event-attendance-spec.md)** — a
  staff check-in page writing each player's arrival into the venue
  workbook through an Apps Script web app; Pickle for Sight first.
- **[Attendance for every event](implemented/multi-event-attendance-spec.md)** —
  staff check-in for any event, marked in Control Center or on a desk page, one
  check-in per person. `sage-tools-api` writes each workbook's `ATTENDANCE` tab
  as a service account and keeps the roster current after every sync. In use at
  Piggleball and PickleDrive.
- **[Push for attendance](implemented/attendance-push-spec.md)** — a check-in on one
  device reaches the other desks and Control Center within a second or two. The live
  Worker relays a data-free nudge (*this facility's list changed*) on its own object per
  day, and each page re-reads the list from the API with its own token. Nothing polls.
  `sage-tools-api` 3.4.0; the Worker deployed 2026-10-18. The owner's checks P1–P7 were not
  run.
- **[Team tournament](implemented/pickledrive-club-anniversary-team-tournament-spec.md)** —
  a third event type for team events: named teams, four-match matchups, group
  stage then playoffs. PickleDrive Club One Year Celebration ran on 3 October 2026 on
  the hand-built prototype. The [template](implemented/team-tournament-template-spec.md) has its
  own spec, and the [workbook generator](not-started/team-tournament-master-spec.md) is not started.
- **[Team workbook recalculation](implemented/team-workbook-stack-cache-spec.md)**
  — why PickleDrive's workbook took 10–58 s to read on event day, and the
  by-hand fix applied on 2026-10-05: a hidden, non-volatile `StackCache` tab the
  named functions read instead of rebuilding `SCHEDULE`'s stacks thousands of
  times per edit, a matchup family that reads `MatchLookup`'s rows, and the
  unused functions removed.
- **[CLSO Pickle for Sight](implemented/pickle-for-sight-spec.md)** — the
  first standard-template event site: one day across two venues (PCPH Main
  and Annex), three divisions × three events. Ran 27 September 2026.
- **[Piggleball Chairman's Cup](implemented/piggleball-chairmans-cup-spec.md)**
  — the event site for NATFED's 1st Piggleball Chairman's Cup, part of the
  Pig Sports Festival: one venue (Centro Atletico, 3 courts), Novice
  Open Doubles plus Intermediate Men's and Mixed Doubles. Standard
  template, re-skinned from the pubmat. Ran 3 October 2026.
- **[Millennium Invitational](implemented/millennium-invitational-spec.md)** —
  the site for Millennium Pickleball Club's charity team tournament: eight colour
  teams in one round robin, then a Bronze and a Final, at Plus 63 Pickleball Club.
  Its teams score games won, so it adds an opt-in `teamScoring: "games"` to the
  engine's team rules, then instantiates the team template with the club's colours.
  Ran 24 October 2026.
- **[Ladies' Dink 1st Club Tournament](implemented/ladies-dink-club-tournament-spec.md)** —
  the site for a 16-team women's team event at the Pampanga Pickleball Center: four lettered
  brackets of 2-game matchups, ranked by games won, then QF to Final. It adds a tiebreaker game
  played only when needed, brackets lettered A–D, a Tied pill that names no point target, and two
  teams at 1–1 going straight to a playoff (`headToHeadQuotient: false`). Ran 7 November 2026.
- **[Angeles City Employees Sportsfest](implemented/acso-employees-sportsfest-spec.md)** —
  the site for the Angeles City Sports Office's employees' pickleball tournament: Men's,
  Women's and Mixed Doubles on 8 courts at Pickle Place. The standard template in the house
  theme (no pubmat), with team codes that have no division (`"divisions": { "": "" }`).
  Ran 13 November 2026.

### The docs

- **[Usage guide and docs restructure](implemented/docs-usage-guide-spec.md)** —
  Features & Usage split in two: a Usage tab that trains a new operator from
  planning to the day of, and Features as a per-tool reference. Merged as docs
  2.0.0, with the site repo's checklist fixes. The newcomer read-through was not done.

---

## In progress

- **[Double round robin, best-of-3 round robin and one-bracket finals](in-progress/double-round-robin-and-finals-spec.md)**
  — a double round robin for a one-bracket standard category, best-of-3 round-robin meetings
  in any standard category (W and L count meetings), and two more one-bracket playoffs: a
  one-game Final with a played 3 v 4 Bronze, and a one-game Final with RR #3 taking bronze.
  Built and live (the calculator, Standard Tournament Generator 1.5.0, `sage-tools-api` 3.7.0,
  the site's `lib/v1/domain/` in two pushes, and the docs), and the Standard Tournament Master
  runs 1.5.0. The owner's real-workbook checks and the dry run are left.

- **[UPAP 3rd Annual Tournament](in-progress/upap-3rd-annual-tournament-spec.md)** — the
  site for the UP Alumni Pickleball Community's tournament on 22 November 2026 at The Foundry,
  Cainta: eight one-bracket categories by age group and DUPR level on 4 courts. The standard
  template re-skinned from the pubmat, built in three phases (the board with the event's
  registration, the Hub, the rest), with the first double round robins and one-game Finals
  on the site. All three phases are live and the workbook syncs; the QR image, the workbook
  checks, the dry run and a fix for the QR panel covering the title at 900–1120px are left.

- **[Court Control from Control Center](in-progress/control-center-court-control-spec.md)**
  — an operator puts a match on a court, replaces it, or clears it, from Live Matches, through
  the same write-then-publish path as score entry. Built and live (`sage-tools-api` 3.8.0, the
  site and the docs); the owner's checks on workbook copies are left.

- **[The Ultimate Generation Cup 2026](in-progress/ultimate-generation-cup-2026-spec.md)** — the
  Pampanga Paddle Aces' two-day event at Kingcourts (28 November Next Gen, 29 November Gen X),
  re-skinned from its pubmat, in four phases on one site branch, `gencup`. Phase 1, a **Day**
  picker on every template-made schedule board (an engine change, so nothing is pushed during
  the event), then the board with both days in `events.json`, the Hub and the desk page. All
  four are built and on the site's `main`; the QR image, the player names, live-sync setup and
  the dry run are left.

- **[Pampanga Pickleball Club Inter-Club Tournament Year-End 2026](in-progress/pampanga-interclub-year-end-2026-spec.md)**
  — Daily Rally's two-day team event on 5–6 December 2026: its three divisions' formats and
  rules, the workbook contract the site is built against, the engine changes they need, the
  screens and thirteen build phases, all on one branch, `pampanga-interclub-2026`, in each repo.
  Phases 1 and 2 (the event's registration, the print-ready schedule board, the operator board
  and the crowd wall) are built and pushed to that branch, not merged; Phases 3 to 13 are left.

---

## Not started

- **[Site test suite](not-started/site-test-suite-spec.md)** — Control
  Center, the current event pages and the attendance desk pages tested in a
  real browser on fixture data. No page changes. It provides the dry run's
  rendering layer. To be revised first: the site engine built its `_tests/`
  runner, fixtures and unit tests.
- **[Calculator team format](not-started/calculator-team-format-spec.md)** — a third Format option
  in the Tournament Calculator: one team competition planned in matchups, with the group stage,
  playoffs from a Round of 16 to the Bronze and Final, an optional tiebreaker game, and slots and finish time worked out from
  teams, groups and courts.
- **[Team Tournament Master](not-started/team-tournament-master-spec.md)** — the
  workbook generator for team events, phased, starting from the optimised workbook.
- **[Automated dry run](not-started/automated-dry-run-spec.md)** — idea
  only: run the Control Center runbook's rehearsal with one command,
  including Puppeteer editing the real facility sheet so the onEdit trigger
  is tested too. Its rendering checks come from the site test suite.
- **[Lean deploy image](not-started/lean-deploy-image-spec.md)** — the build trigger
  runs a `cloudbuild.yaml` kept in `sage-tools-api` with Docker's layer cache on (it
  runs `--no-cache` today), and the `Dockerfile` clears npm's cache. Each deploy then
  reuses the last one's Node and Chromium layers and stores about 16 MB instead of
  382 MB. Two deploys are kept for console rollback, inside the free 0.5 GB, and
  deploys run about 80 s faster. Tested with two throwaway builds; written as a
  step-by-step runbook. Built when the owner says so.
- **[Ranking rules](not-started/ranking-rules-spec.md)** — an event's standings ordered by a list
  of named rules in `events.json`, so a new organiser's tiebreakers are config rather than an
  engine change. Today's three rankers become presets that every existing event keeps. No build
  date: it waits for an organiser who needs it.

---

## Archived

- **[Fast data delivery](archived/fast-data-delivery-spec.md)** — replacing
  the GitHub Pages build step in the live data path with Cloudflare R2, and
  full-payload polling with pointer polling. **Superseded** by Live push
  delivery, which was built instead; it will not be built.
  - **[Plain-language explainer](archived/fast-data-delivery-explainer.md)**
    — the same, without the implementation detail.
