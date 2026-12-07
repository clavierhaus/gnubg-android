# Changelog

All notable changes to GNU Backgammon for Android are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/) adapted for a
pre-1.0 app: while the major version is 0, the **minor** number rises for new
features and the **patch** number for fixes.

One rule underlies every entry: GNU Backgammon is the sole authority for game
logic and analysis. "Fixed" almost always means the app stopped disagreeing with
the engine, or stopped hiding what the engine already knew.

## [Unreleased]

### Fixed
- A checker entering from the bar now has its arrow start at the bar. It started
  one point to the right, in the column of points 6 and 19, both for GNU's move
  on the game board and for a move shown in Analyse Position (issues #15, #16).
- Analyse Position, Review Match and the coach's study board no longer draw a
  Roll button over the dice when the bottom player is on roll. Those boards
  cannot be rolled on, and the button hid the position's own dice (issue #16).

## [1.0.6] -- 2026-12-03

### Fixed
- Tutor mode no longer freezes a game when GNU doubles or resigns (issue #22).
  Tutor mode now works like gnubg's own tutor setting: it comments on your
  chequer play and changes nothing else. The cube is on the board and in play
  as in any match, the match keeps the length you chose, and the switch works
  at setup and in Settings → Analysis alike. Before, it hid the cube — even
  when switched on during a 7-point match whose cube gnubg was still playing —
  so a double from GNU could not be seen.
- While GNU's double or resignation waits for your answer, its buttons take the
  tutor's place in the side panel; before, the tutor pushed them out of sight
  while the clock kept running.

## [1.0.5] -- 2026-11-24

### Fixed
- Monte Carlo and Chocolate boards: the points are now coloured as in the
  reference images of issue #19, so points facing each other across the board,
  such as 12 and 13, differ, as on every other board. 1.0.4 drew every such
  pair in the same colour (issue #23).

## [1.0.4] -- 2026-11-09

### Added
- Two new board themes, Monte Carlo and Chocolate, in Settings under Board.
  Their field, frame, points, checkers, dice and cube come from the reference
  images in issue #19.
- Analyse Position: tap a ranked move to see gnubg's own win, gammon and
  backgammon chances for it and its arrow on the board. Tap it again to clear
  (issue #16).
- Analyse Position: when the ranked moves do not fit, the list pages, with its
  controls in the header row. Nothing scrolls (issue #18).
- Analyse Position: the last analysed ID stays in the box after leaving the
  screen or closing the app, ready to analyse again. It is not installed by
  itself, because installing an ID replaces the match the engine holds
  (issue #18).

### Fixed
- Analyse Position: an XGID is now drawn the way XG draws it, with XG's bottom
  player at the bottom in white. gnubg calls that player 1, and this app draws
  player 1 on top, so the position came out upside down with the colours
  exchanged. gnubg's analysis was always for the correct player (issue #14).
- Analyse Position: Swap, offered when an XGID has the top player on roll, now
  turns the board round. It used to exchange the scores and leave the board
  as it was.
- Review Match opens at the first position of the first game instead of the
  last position of the last one, and each position shows the roll about to be
  played, using gnubg's own "next rolled" and "previous rolled" (issue #21).

## [1.0.3] -- 2026-09-21

### Added
- GNU's move is shown, not just its result. After GNU replies, its move is
  traced on the board -- an arrow per leg, from where each checker left to
  where it landed, from gnubg's own move record (the last MOVE_NORMAL of
  the game record) -- and stays until the player makes the first sub-move
  of their turn. The board used to jump from before to after with nothing
  in between (issue #12).
- Analyse Position: an Edit button in the result view opens the position
  editor seeded with the analysed position, so a position can be varied
  and re-analysed. Before, the analysed board could only be left with Back,
  and Set up then started from an empty board -- the position read as
  locked (issue #11).

### Fixed
- Analyse Position and Review Match: when the opponent is on roll, the
  dice are drawn on the opponent's side and the point numbers count from
  the opponent's bear-off, the way gnubg numbers its board for the player
  on roll (drawboard.c, fRoll). The Analyse result did not pass the player
  on roll to the board at all, so every position was drawn as if the
  player were to move, and gnubg's move list named points the labels did
  not show (issue #13). The live game keeps the player's numbering.

## [1.0.2] -- 2026-09-11

### Changed
- The release build is reproducible across machines, and F-Droid verifies
  it. Four causes of drift found and fixed by comparing F-Droid's rebuild
  of this version with ours, byte by byte: glib compiled its install path
  into three libraries; meson's build-time RUNPATH was handled differently
  by different meson versions; the CMake toolchain file overrode the
  reproducibility flags on newer CMake; and the build stamp encoded a
  variable-length commit prefix and the tree's dirty state. The release
  script now runs exactly the build F-Droid's recipe runs, checks its
  unsigned bytes against a two-worktree proof, and signs only those.

### Changed
- Upstream sync with GNU Backgammon master at git.savannah.gnu.org,
  commit b1b2772c (2026-09-10). Thirty-one upstream commits since the
  previous vendoring (base 284efab7 / 7b2e857d, June 2026) are carried
  into engine-core, every one of them; two change what the app does:
  - The coach's ranked alternatives are ordered correctly when plays
    tie. gnubg's move comparators never returned "equal", so two tied
    plays could each sort before the other -- undefined in qsort, and
    Android's C library sorts differently from the desktop's, so the
    "1"/"2"/"3" alternatives could be ordered differently on the phone
    than in desktop gnubg for the same position (upstream 0faafabb).
  - Cube decisions at cube 128 and above no longer read a gammon price
    from outside its table; the lookup is clamped to the table's last
    level (upstream 9838b31c). Reachable: the app shows cube 64 in the
    field.
  Three more touch code the app runs and change nothing it shows:
  the deterministic-noise hash buffer typed unsigned (8b28f715 -- ARM's
  char is already unsigned, so the phone's numbers are identical);
  the player-name limit written as MAX_NAME_LEN - 1, still 31
  (a8a2df74); a tidied CopyName in the SGF writer (b1b2772c).
  The remaining twenty-six are carried for fidelity and are inert in
  this build, each for a named reason: GTK-only code moved to gtk/
  (c2d01067, 8e1ec559, 58898f6e, c2406c6b, da3ab833 -- USE_GTK is not
  defined); the multithreaded noise mutex (5cbe8e69 -- USE_MULTITHREAD
  is not defined, and every strength the app offers uses deterministic
  noise, the branch the mutex does not guard); bearoff and hypergammon
  database readers (1c3fd39d, 82223647, and the bearoff.c half of
  4ef92814 -- the app ships no .bd file, pbc1 is the heuristic); the
  BBS random generator and dice files (f502a8f6, a57117a1, a4ebc5f1,
  c0e31ecc, 499bbdb8 -- not selectable in the app); the rollout seed
  cast (rollout.c half of 4ef92814 -- the app's rollout pool in
  stubs.c already carried the unsigned cast); evaluation-cache resize
  (7a01271d, ba044027 -- EvalCacheResize is never called by the app;
  the cache is created once at the default size); the GLib floor
  raised to 2.32 (2673059b -- the app builds against GLib 2.88);
  resource leaks in export and SGF error paths (655022dc); the
  external player, temp files and analyser hygiene (9da45d4c,
  fd43960e, 522029b8, 9c392742, 1f922880, e98605cc, f1df4a73,
  e6efa104 -- code the app never enters, or a comment).
  The port's five documented seams (eval.c, eval.h, play.c,
  multithread.h, lib/neuralnetsse.c; PROVENANCE.md) were re-applied by
  three-way merge; multithread.h's condition-variable seam followed
  upstream in dropping its pre-2.32 GLib branch. Verified: the host
  rollout harness builds the port's exact engine subset and its
  same-seed rollouts are byte-identical before and after the sync.

### Fixed
- Rollouts are reproducible again: the same seed now gives the same
  numbers, every time, as the seed shown on screen has always promised.
  The rollout worker pool ran one trial per processor core through
  gnubg's single-thread evaluation path, which shares one position
  cache without locks; on a many-core device two runs of the same seed
  could differ in the third decimal, and occasionally more. Found on a
  12-core machine by the project's own determinism test; it had passed
  on the phone by chance. The pool now runs one worker. Rollouts take
  correspondingly longer; a parallel pool returns in 1.1, when gnubg's own
  locking evaluation path is built into the app and the same-seed test is
  green on a machine with as many cores as the pool uses.
- Every screen now fits every display without losing a control. Each
  screen is drawn for a reference size (the Pixel 8 Pro's landscape
  box) and, on a smaller or differently shaped display, is scaled as
  one picture -- type, buttons and spacing together -- instead of
  shedding whatever fell past the edge. The board itself is unaffected;
  it was already drawn relative to its own size. First reported from a
  2772x1272 device: the New game / Save match buttons after a finished
  game (issue #7), the hub's last menu entry, the career note over the
  tutor buttons, and a resignation offer whose Accept / Play on
  buttons were squeezed to nothing -- a blocking decision that could
  not be answered. Applied once, at the app root, for every screen.
- Analyse Position: the "Start pos" preset placed black's checkers under
  white's (black's pip count read 208, black seemed missing, erasing
  white uncovered it). Black now starts where black starts. Reported by
  mail with screenshots -- thank you.

## [1.0.1] -- 2026-08-15

### Fixed
- Analyse: the entry action buttons (Analyse / Roll out / Copy current /
  Set up) sit in fixed 2x2 slots and no longer clip off the screen edge
  on tall displays.
- Pip counts in Review Match and on the Analyse boards are computed
  from the position actually shown; an uncomputed count is no longer
  rendered as the starting 167.

(1.0.0 was tagged and published on GitHub but never reached F-Droid;
1.0.1 is the same major release with the two fixes above.)

## [1.0.0] -- upcoming release

### Added
- Competition match clock in tournament mode: Off or Competition -- the
  tournament regulation, a 12-second delay granted on every move in
  front of a 2-minutes-per-point reserve; reserve expiration loses the
  match. The clock's arithmetic is a self-contained C module
  (engine-core/timecontrol.c) written to upstream GNU Backgammon
  standards and offered to the gnubg project itself (docs/upstream/),
  with a host test harness that proves it to the millisecond -- its
  founding invariant: a 10-point match with every move completed inside
  the delay ends with the reserve bit-identical to its start. The
  display is one centered clock in your chequer colour, the running
  delay counting beside a fixed MM:SS bank. GNU shows no clock: at any
  strength its real thinking time never approaches the delay, and an
  instrument that could never move would carry no information.

### Fixed
- The match clock no longer drains the reserve while you play inside
  the delay, and no longer times a match out on wall time. The old
  clock discovered whose turn it was by sampling four times a second --
  but the engine's whole turn takes milliseconds, so the hand-over was
  never observed: one delay at the start of the match, then one side
  charged continuously. Hand-overs are now events fired by the turn
  transitions themselves, with a fresh delay on every real change of
  the side to move.
- The roll that ends a game or match now stays visible on the end screen (the engine's winning roll was never drawn at game over).

- Documentation: docs/G4_VALIDATION.md -- how to verify the app's match
  analysis field-for-field against desktop GNU Backgammon, using Save
  match and gnubg's own statistics window. We do not ask to be believed;
  we ask to be checked.

- New: all-time statistics, per difficulty level -- matches won and
  lost, rolls, doubles, and pips per roll, for you and GNU side by
  side, each rate shown with its sample size and expected value.
  Reached from the match-over panel; counting starts with this
  release, decided tournament matches only, Coach sessions excluded.
  (Requested on the issue tracker.)
- New: a centered "Crawford" indicator under the scoreboard whenever
  gnubg flags the game in progress as the Crawford game (cube dead for
  the game).

- Fix: with doubles, the long-tap target highlight lit a point one
  spent die beyond reach (e.g. 22 lighting 14 with three 2s left); the
  reach shown now matches the dice actually remaining. Display only --
  the phantom point was never playable.

## [0.22.6] -- 2026-07-22

- Fix (reproducible builds): the build stamp shown in About now derives
  from the commit time instead of the build clock, making builds
  byte-identical across machines. First release verified reproducible
  on F-Droid's own build hardware.


## [0.22.5] -- 2026-07-22

### Added & Changed
- Introduced the core engine foundation for "Your Personal Stats" (replacing 'PR').
- Match analysis now automatically runs and caches at the end of a match.
- Match reports now accurately carry total decision counts.
- Engine: implemented mobile match error logic under strict evaluation guardrails.

### Fixed
- Fixed an issue where the "New game" coach action would incorrectly continue the match instead of restarting it.
- Fixed board interaction: drag-and-drop releases now accurately resolve through the engine's move paths rather than manual coordinate calculation.
- Fixed a bug where the free edition was improperly running background match analysis.
- Fixed F-Droid reproducible build environment and native binary drift.

## [0.22.3] -- 2026-07-20

### Fixed

- The legal-move highlight now lights every point a tapped checker can reach
  along gnubg's own move paths, not just its first hop. On a doubles roll only
  the first target used to appear; a double 2 from the 24-point now correctly
  lights 22, 20, 18, and 16. Paths are followed as whole moves, so no
  unreachable point is ever lit, and dice already played are excluded because
  the legal set is regenerated against the partial board. (Regressed in the
  move-highlight rework that replaced a graph search with a first-sub-move
  reader.)
- A won game now announces the result and holds on the end screen until you
  start a new game, instead of silently resetting into a fresh position.
  gnubg auto-advances to the next game the instant one ends; the app now
  latches the game-over state so nothing overwrites it until you acknowledge
  it. Resignations and dropped cubes that end a game are covered by the same
  latch.
- The dice that ended a game are now shown on the end screen. A game-ending
  engine move went straight to game-over and the final roll -- the record of
  what just happened -- was dropped; it now stays visible.
- The resignation offer is answerable in coach mode. A game the engine
  resigned could not be finished because the coach panel never drew the
  Accept / Play-on buttons; both play surfaces now render blocking decisions
  (resignation and cube offers) from one shared component, so neither can omit
  one.
- When a match is decided, Resign and New game are greyed out instead of
  active -- there is no game to resign and no next game in a settled match.
  New match and Home remain available.

### Changed
- The companion edition is named CBG Pro (formerly CBG Plus); the
  folder dialog and the public design documents follow.

- Replaced the redundant Engine settings tab (playing strength is chosen in
  the Play and Coach setup screens) with a Tips & Tricks tab that surfaces the
  features players tend to miss: the tap-a-destination move, the multi-hop
  move highlight, and the coach panel's tappable ranked rows.
- Settings gained a dedicated About tab (identity, source, and a build stamp
  showing the exact commit and build time); the License tab is now the plain
  GPL text. The build stamp exists so it is always possible to tell, at a
  glance, which build a device is actually running.

### Internal

- The deploy script refuses an apk-only build when native sources changed
  since the last native build, preventing a mismatched Kotlin-over-stale-native
  binary.

## [0.21.1] -- 2026-07-13

### Distribution

- Added Fastlane-compatible F-Droid store metadata.
- Added upstream application screenshots and icon for F-Droid.
- Release builds without `keystore.properties` are now left unsigned instead of falling back to the Android debug key.
- Documented the F-Droid-compatible release process.

### Documentation

- Updated the README release status to 0.21.1.

## [0.22.4] -- 2026-07-21

## [0.22.1] -- 2026-07-18

## [0.22.0] -- 2026-07-17

### Changed
- The board editor (free-position setup in Analyse) is withheld from this
  edition; it ships in the forthcoming Plus edition. Pasted GNU BG ID / XGID
  import and analysis remain fully available here.
- The coach now presents gnubg's evaluations directly (verdict, equity, rank,
  and the top alternatives). The experimental phrase-insight layer has been
  withdrawn from this edition.

## [0.21.7] -- 2026-07-14

## [0.21.6] -- 2026-07-14

## [0.21.5] -- 2026-07-14

## [0.21.4] -- 2026-07-14

### Changed
- **Settings cleaned for release.** All 32 "Later" placeholder rows removed
  from Settings (recorded in docs/SETTINGS_BACKLOG.md; each returns when
  actually wired). Empty sections removed with them. The Expert tab is gone;
  in its place a **License tab** shows the About block and the complete GNU
  GPL v3 text (bundled COPYING asset) -- the license this app is proudly
  released under deserves the visibility.

## [0.21.2] -- 2026-07-13

### Fixed
- **"You win the match!" is no longer clipped to "You win the".** The result
  label allowed only one line in the narrow game rail, truncating any message
  that wrapped -- including the Gammon/Backgammon wins. It now uses up to two
  lines.

### Added
- **Report a problem.** A new Settings tab (second, after Tournament) with a
  single button: Generate bug report copies a paste-ready diagnostic to the
  clipboard -- app version, device, Android version, and the exact position
  as a GNU Backgammon ID plus the match state -- for pasting into a GitHub
  issue. Nothing is sent automatically; the report is only what the user
  pastes, and the diagnostic scratch is purged on tab entry so no clutter
  survives a restart.

## [0.21.0] -- 2026-07-13

### Added
- **The Coach explains itself.** The "Why" area now speaks: when gnubg flags
  a move, up to two short teaching phrases appear, each tagged Race / Board /
  Threat, matched against gnubg's own position-feature deltas between the
  played move and the best (the insight layer -- docs/COMPANION.md,
  CORPUS_HARVEST_PLAN). The corpus grew from ten to fourteen patterns during hardening, every
  signature measured against the engine and validated 63/63 on the
  construction corpus. Silence when nothing clears the gates -- the coach
  never reaches. Fourteen patterns ship, every phrase maintainer-authored
  (asset tier "authored", insights_v0.json).
- **XG-grade cube analysis in Analyse Position.** The cube verdict now shows
  the full winning-chance table for both sides (win / gammon / backgammon),
  gnubg's cubeless and cubeful equities, and the three action equities
  (No double, Double/take, Double/pass) each with its delta from gnubg's
  optimal -- the best action marked. A Rollout button runs gnubg's own
  cubeful, variance-reduced rollout (144 games) and reports win% and cubeful
  equity with standard deviations. The match equity table in use is named.
  Every value is the engine's; the app renders and subtracts, nothing more.
- **The Analyse result stands alone.** After Analyse, the entry controls
  (paste field, buttons) give way to the result; **Back** (bottom right)
  returns to entry. The screen title sits in the top-right corner, and the
  whole cube verdict fits the pane without scrolling on every supported
  aspect ratio.

### Security
- **Release APKs now ship a SHA256 checksum.** `release.sh` publishes an
  `app-debug.apk.sha256` sidecar with every release; verify a download with
  `sha256sum -c app-debug.apk.sha256`.
- **Release tags are signed, fire-and-forget.** `tools/setup_signing.sh`
  configures GPG (or `--ssh`) signing once; every subsequent release tag is
  signed automatically and verifiable with `git tag -v <tag>`. See
  docs/RELEASE_SIGNING.md. `tools/backfill_checksums.sh` attaches checksums
  to previously published releases.

### Fixed
- **"Cube not available" is honoured.** When gnubg classifies a position as
  having no cube decision for the roller (opponent-owned cube, Crawford,
  cube off), the action rows are not rendered — the panel no longer argues
  with the verdict one line above it.
- **Changing the match equity table recomputes a shown result.** The MET is
  applied to the engine immediately; a result on screen is re-derived under
  the new table, so the numbers always belong to the table named beside them.

## [0.20.1] — 2026-07-12

A cosmetic follow-up to 0.20.0. Two small user-visible changes, no engine
changes.

### Added
- **Publisher mark on the hub.** "clavierhaus.at" now reads in the top-right
  corner, symmetric with the settings gear on the top-left, in the same DejaVu
  Serif as the title and menu entries. "vie" is set in GNU orange — the Vienna
  pun the company name carries — the rest in the hub's off-white.

### Fixed
- **Coach move-list chip labels are now visible.** The "P" identifier on the
  player's move row and "1", "2", "3" on gnubg's better alternatives drew as
  coloured pills with no letters on every device since the coach shipped. The
  strings were in the source, but the 30dp chip slot squeezed the compact
  button's inner text constraint (30 − 19 − 19 dp of padding) to zero width, so
  the glyph measured to zero and never rasterised. Replaced with a fixed-size
  26dp circular identifier chip whose size makes that failure mode
  unrepresentable; matches the visual grammar of the score-tag badge.

## [0.20.0] — 2026-07-12

A milestone: **"Train with the Coach"** is now a complete, self-contained
fourth mode. You play a full game or match against gnubg and, after each of
your moves, gnubg judges it — showing whether it was best, what was better, and
by how much, all in gnubg's own values. Every number on screen is the engine's;
the app only renders it.

### Added
- **Train with the Coach**, the fourth hub mode. A setup screen chooses
  opponent strength (the same seven levels as tournament play) and match length
  before the board. One point keeps the cube dead — chequer play only; longer
  matches put the cube in play, and the Coach judges those decisions too.
- **Per-move verdicts.** After each move the Coach shows one of three honest
  tiers — the best move affirmed, a fine-but-not-best move with what beat it,
  or a flagged move with gnubg's severity and the equity it cost — anchored to
  the move by name. The verdict is computed before gnubg replies, so the
  position under discussion never shifts.
- **A before/after move explorer.** Each candidate (your move, then gnubg's
  better ones in rank order) is a two-state toggle: first tap shows the
  decision point — the position before the move, dice in full colour, no
  arrows, identical for every candidate; second tap shows the position that
  move produces, with green arrows to the destinations it occupies. Your move
  is marked P in red; the alternatives are numbered by rank.
- **Cube coaching** (match length > 1). When you double, take, or drop, the
  Coach judges the decision against gnubg's — correct or reasonable, or flagged
  with the equity cost and which decision it was — using only gnubg's own cube
  evaluation and skill bands.
- **On-board "GNU's turn."** The continuation button sits on the board's left
  half, mirroring the player's Roll on the right, aligned to the dice row. While
  you are studying an alternative it reads **Back** and returns you to the live
  position first, so continuing is always a clear two step: back to the game,
  then GNU's turn.
- **The match score** flanks the Coach title — GNU on the left, You on the
  right — in a match longer than one point.
- **A breathing cube.** When you offer a double, the cube softly pulses to show
  the offer is made but GNU has not answered yet; it settles to its new value
  once you continue and GNU responds.
- **GNU's doubles are coached too.** When gnubg turns the cube on you, the pane
  names the offer and presents Take/Drop — your response is judged and held
  like every other coached decision, then carried out on GNU's turn.

### Changed
- The gameplay state machine was rebuilt on a single principle: gnubg is the
  sole authority for match *state* as it already was for match *logic*. One
  projection reads the engine after every operation and derives the phase —
  no code path picks one by hand, and no second thread can contradict a
  settled turn. This closed, as one class, the frozen-panel and stale-verdict
  defects the first staging of this release was withdrawn for.
- The hub background now fills the screen rather than sitting letterboxed,
  which also removes the downscaling that pixelated the piano's fine lines.
- Hub entries lead with their verb — **Play**, **Train**, **Analyse**,
  **Review** — in the signature orange.
- The settings gear is now one size on every screen.

### Removed
- The unused **Profile** stub, whose every stated purpose was already served by
  Settings and the per-mode setup screens.

### Fixed
- A regression where cube coaching intercepted the ordinary roll and masked the
  chequer verdict — the ordinary roll is untouched again, and cube coaching
  triggers only on cube actions you initiate.
- The doubling window is now announced: at the start of your turn the Coach says
  you may roll or tap the cube to double, so the one moment a double is possible
  is no longer easy to miss.
- The cube verdict now reads in the present tense, about the decision you are
  about to commit, rather than as a completed, already-accepted transaction.
- A softlock when gnubg doubled in a coach match — the state was derived
  correctly but no control existed to answer; Take/Drop now do.

### Documentation
- A **Quick Start** guide covering all four modes and the non-obvious gestures —
  tap a destination to make a point, long-press to preview a checker's landings,
  the two-tap before/after explorer, and the held-cube two step.

## [0.11.4] — 2026-07-11

### Fixed
- **The cube row in the position editor was cut off** the bottom of the screen on
  taller phones, and couldn't be reached (issue #1). The editor now fits: "On
  roll" and "Dice" share one row, the redundant instruction line is gone, and the
  spacing is tighter — measured to clear the buttons with room to spare across the
  supported aspect-ratio range.

### Added
- **A "Start pos" button** in the position editor fills the standard opening
  position, so you don't have to place all 30 checkers by hand (issue #1).

## [0.11.3] — 2026-07-11

### Fixed
- **You can now leave a match that isn't finished.** Mid-match, "Home" ends the
  current match (after confirming) and returns to the home screen — where you can
  start a new match with different strength and length. Before, leaving mid-match
  dropped you back into the same game with no way to change parameters short of
  playing it out.

## [0.11.2] — 2026-07-11

Field-report fixes to the 0.11.0 release. (0.11.1 was a re-tag of identical code
during release setup; 0.11.2 is the first with these fixes.)

### Fixed
- **The review verdict could be cut off** the bottom of the screen — the move
  info and the verdict together overflowed past the navigation buttons on shorter
  phones. The info block is now bounded above the buttons, so the verdict is
  always on screen.
- **No obvious way out of Analyse.** After analysing a position there was no
  visible exit; you had to close the app. A Home button is now pinned to the
  Analyse pane in every state (paste, editor, result).
- **The engine's opening looked frozen.** When gnubg won the opening roll at a
  slow level, the board sat static for several seconds with no sign it was
  working. It now shows a thinking state and the opening roll as it lands, like
  every other engine turn.
- **The "Show equity" setting did nothing.** It now gates the equity line in the
  analysis panel. (Showing match-winning-chance instead of equity is still to
  come — it needs gnubg's own conversion, not an app-side one.)

## [0.11.0] — 2026-07-11

**The first real release** — the successor to the 0.9.1 preview. It makes the app
a comprehensive backgammon companion: play at gnubg strength, set up and analyse
any position, save matches, and review them. (Versions 0.10.0 and 0.10.1 were
internal steps and never shipped an APK; everything in them is included here.)

### Added
- **Set up any position and analyse it.** A board editor: tap points and the bar
  to place checkers, tap the bear-off tray to clear, then set dice, cube, score,
  match length, and who is on roll. Dice set → gnubg's ranked chequer plays; no
  dice → gnubg's cube decision (double/take/drop with equities). The GNU BG ID is
  shown and copyable, and IDs/XGIDs paste in.
- **Save the match to `.sgf`** at any point, through the Android file picker;
  opens in desktop gnubg.
- **Review a saved match**, stepping game by game and move by move on gnubg's own
  board — with **gnubg's verdict on every move**: what was played, what gnubg
  preferred, the equity difference, the rank among all legal plays, and gnubg's
  own classification (doubtful / bad / very bad) when the move deserves one.
- **Seven playing levels.** The original four (0-ply with descending noise) plus
  **Expert** (0-ply, no noise), **World class** (2-ply) and **Grandmaster**
  (3-ply), exposing gnubg's real strength.
- A settings gear on every screen, over a single settings overlay; consistent
  "Home" and "New match" throughout.
- **The engine's roll is visible while it thinks.** gnubg rolls before it
  searches; the board now shows those dice grayed the moment they land (with
  "Rolled 5-3. Thinking..." in the panel), so you can start reading the position
  during the wait -- exactly as desktop gnubg behaves.

### Fixed
- **Saved SGF names were swapped** — the human was labelled "gnubg", the engine
  "user". The port's player 0 is the human; the names now match ("You" / "GNU
  Backgammon").
- **The strongest level was not strong.** The old "Advanced" is a
  0-ply-with-noise preset and occasionally played a poor move (a 24/16 on an
  opening 5-3 was reported). The per-player move filter was also never
  initialised, which silently broke multi-ply evaluation; fixing it is what makes
  the new 2-ply and 3-ply levels correct.
- **Start Match could vanish** on short landscape phones, squeezed to zero height
  by a weighted layout. It is now pinned.
- **The Analyse screen could hide its own output** — the ranked plays, the
  editor's Analyse button, and long labels fell off short panes. Regions are
  pinned or bounded now; labels never wrap.
- **A fresh clone could not build** — engine headers the Android build compiles
  (`sound.h`, `export.h`, `movefilters.inc`, `boarddim.h`, `progress.h`,
  `openurl.h`) were hidden by `.gitignore`. All tracked now, guarded by
  `tools/check_buildable_clone.sh`.
- The release build is signed, so its APK installs.
- Engine-fidelity fixes: answer the resignation GNU offers (a won game could not
  be finished); read each die from gnubg's move list rather than guessing; repair
  `EVALSETUP_2PLY`/`GetEvalMoveFilter` (25 build warnings to zero); tap and
  highlight along gnubg's own legal-move list.

### Notes
- **Thinking time.** A Grandmaster (3-ply) move takes about 7-9 seconds on a
  current phone, a 2-ply move about 2. This is the honest single-core cost of a
  strong search: gnubg already prunes and runs its neural-net evaluation with ARM
  NEON SIMD, so any app at this strength on this hardware pays the same. It is not
  a defect. See `docs/THREADING.md` for why the move cannot be threaded (gnubg
  parallelises rollouts and analysis, not a single live search) and the
  conditions under which multi-core support arrives for those. The per-move
  review verdict runs at gnubg's 2-ply analysis setting, so each step is quick.

## [0.10.1] — 2026-07-11 (internal, never shipped)

A follow-up to 0.10.0 with the fixes from the first field reports. Everything in
0.10.0 that had not yet reached a device is folded in here.

### Added
- **Three stronger playing levels** — Expert (0-ply, no noise), World class
  (2-ply), Grandmaster (3-ply) — exposing gnubg's real strength. The four
  original levels are 0-ply with noise; the strongest of those still let an
  occasional weak move through.

### Fixed
- **Saved SGF names were swapped**: the human was written as "gnubg", the engine
  as "user". The port's player 0 is the human; the names now match.
- **The strongest level was not strong.** "Advanced" is a 0-ply-with-noise preset
  and occasionally played a poor move (a 24/16 on an opening 53 was reported).
  Underneath, the per-player move filter was never initialised, which silently
  broke multi-ply evaluation; fixing it is what makes the new levels correct.
- **Start Match could vanish** on short landscape phones, squeezed to zero height
  by a weighted layout. It is now pinned.
- **The Analyse screen could hide its own output** — the ranked plays, the
  editor's Analyse button, and long labels fell off short panes. Regions are now
  pinned or bounded; labels never wrap.
- **A fresh clone could not build**: engine headers the Android build compiles
  (`sound.h`, `export.h`, `movefilters.inc`, `boarddim.h`, `progress.h`,
  `openurl.h`) were hidden by `.gitignore`. All tracked now, with
  `tools/check_buildable_clone.sh` as a guard.
- The release build is signed, so its APK installs.

## [0.10.0] — 2026-07-11 (internal, never shipped)

The comprehensive-companion release: the three features players open other apps
for, plus the fixes from the first days of field reports.

### Added
- **Set up any position and analyse it.** A board editor: tap points and the bar
  to place checkers, tap the bear-off tray to clear, then set dice, cube, score,
  match length, and who is on roll. Dice set → gnubg's ranked chequer plays; no
  dice → gnubg's cube decision (double/take/drop with equities), gnubg's own
  edit-mode convention. The GNU BG ID is shown and copyable.
- **Paste a position.** A GNU BG ID or XGID from anywhere installs and evaluates
  through the same engine path a hand-built position takes.
- **Save the match to `.sgf`** at any point, through the Android file picker;
  opens in desktop gnubg.
- **Review a saved match**, stepping game by game and move by move on gnubg's own
  board (gnubg's `CommandNext`/`CommandPrevious`).
- **Three stronger playing levels** — Expert (0-ply, no noise), World class
  (2-ply), Grandmaster (3-ply) — exposing gnubg's real strength beyond the four
  noise-based levels.
- A settings gear on every screen, over a single settings overlay that returns to
  wherever it was opened.

### Fixed
- **Saved SGF names were swapped** — the human was labelled "gnubg" and the engine
  "user". The port's player 0 is the human; the default names now match.
- **The strongest level was not strong.** All four levels were 0-ply with noise,
  so "Advanced" occasionally played a poor move (a 24/16 on an opening 53 was
  reported). Root cause ran deeper: the per-player move filter was never
  initialised, which silently broke any multi-ply evaluation. Both fixed; the new
  levels depend on it.
- **The Start Match button vanished** on short landscape phones — it was squeezed
  to zero height by a weighted layout. It is now pinned so it cannot be.
- **The Analyse screen could hide its own output** — results, the editor's Analyse
  button, and long labels fell off the bottom on short panes, because nothing
  scrolls and two regions were unbounded. Controls are now pinned and results
  bounded; labels never wrap.
- **A fresh clone could not build.** Several engine headers the Android build
  compiles (`sound.h`, `export.h`, `movefilters.inc`, `boarddim.h`, `progress.h`,
  `openurl.h`) were hidden by `.gitignore`. All are tracked now, and a check
  (`tools/check_buildable_clone.sh`) fails the build if it ever recurs.
- Consistent navigation: "Home" leaves to the hub and "New match" restarts with
  the same parameters, on every screen and in both play modes.
- The release build is now signed, so its APK installs.
- Numerous engine-fidelity fixes: answer the resignation GNU offers (a won game
  could not be finished); read each die from gnubg's move list rather than
  guessing; repair `EVALSETUP_2PLY` and `GetEvalMoveFilter` (25 build warnings to
  zero); tap and highlight along gnubg's own legal-move list.

## [0.9.1-preview] — 2026-07-09

First public preview.

### Added
- Full matches against the gnubg engine, four strength levels.
- The doubling cube, decided by gnubg (offer, take, drop, redouble, resign).
- Tournament rules: Crawford, Jacoby, automatic doubles, beavers.
- A choice of match equity table (Kazaross-XG2, Woolsey, and others).
- Live tutor: gnubg's own equity evaluation as you play.
- A native touch board with three themes; persistent settings.

[Unreleased]: https://github.com/clavierhaus/gnubg-android/compare/v0.20.1...HEAD
[0.20.1]: https://github.com/clavierhaus/gnubg-android/compare/v0.20.0...v0.20.1
[0.20.0]: https://github.com/clavierhaus/gnubg-android/compare/v0.11.4...v0.20.0
[0.11.4]: https://github.com/clavierhaus/gnubg-android/compare/v0.11.3...v0.11.4
[0.11.3]: https://github.com/clavierhaus/gnubg-android/compare/v0.11.2...v0.11.3
[0.11.2]: https://github.com/clavierhaus/gnubg-android/compare/v0.11.0...v0.11.2
[0.11.0]: https://github.com/clavierhaus/gnubg-android/compare/v0.9.1-preview...v0.11.0
[0.10.0]: https://github.com/clavierhaus/gnubg-android/compare/v0.9.1-preview...v0.10.0
[0.9.1-preview]: https://github.com/clavierhaus/gnubg-android/releases/tag/v0.9.1-preview
