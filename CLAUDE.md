# CLAUDE.md -- gnubg-android

READ THIS FULLY BEFORE ANY ACTION. These rules override your defaults. When a
rule here conflicts with what seems easier or more idiomatic, the rule wins.

## THE ONE RULE THAT MATTERS MOST

**gnubg is the SOLE authority for all game logic AND all analysis. PORT it,
NEVER reinvent it.**

This is a true port of GNU Backgammon's engine to Android. The vendored C
engine in engine-core/ already implements every rule, move, cube decision,
score, and analysis. Your job is to expose and wire that existing logic --
never to re-implement backgammon semantics in Kotlin or in new C.

"Game logic" is NOT the only forbidden territory. gnubg also computes, inside
its own evaluation, everything about what a position or move MEANS: shot
counts, primes, blots, anchors, board strength, position class, race vs
contact, blunder severity, which features matter. ALL of that is gnubg's, not
yours. The crime is not limited to deciding a rule -- it includes describing,
classifying, scoring, ranking, characterizing, or assigning quality/meaning to
any position or move. If gnubg computes it internally and you recompute it in
Kotlin, that is reinvention, FULL STOP, even when no rule of backgammon is
being decided.

Before writing ANY logic that decides legality, generates moves, evaluates a
position, scores a move, makes a cube decision, computes pips, progresses
match state, OR describes/classifies/ranks/characterizes a position or move:
STOP. Find the gnubg function that already does it and call it.
If you are about to write a loop that computes something about the board,
you are almost certainly reinventing -- search engine-core/ first.

Concretely, you MUST route through gnubg's own routines, e.g.:
- legal moves / sub-moves: GenerateMoves (via gnubg_mobile_get_legal_moves)
- move scoring / best move: FindnSaveBestMoves
- applying a move: ApplyMove / ApplySubMove
- position identity: PositionKey / PositionID
- matchstate replay: FixMatchState + ApplyMoveRecord (as AnalyzeGame does)
- cube decisions: the cube path in the engine, never a hand-rolled rule
- eval contexts / strength: aecSettings presets, esEvalChequer

If you cannot find the gnubg function, ASK -- do not invent one.

Kotlin may ONLY: draw the board, compute hitboxes in board-relative
coordinates, hold transient UI state (displayed dice order, uncommitted
submove snapshots for undo), and call JNI. Kotlin must NOT invent game
legality, cube legality, scoring, pip counts, match progression, OR any
analysis, description, classification, or quality judgement of a position or
move.

## ONE STATE, ONE WRITER, PROJECTED FROM GNUBG (added 2026-07-12, maintainer order)

This is the SOLE-AUTHORITY rule applied to *state*, not just logic. The engine
already holds the authoritative match state -- whose turn, the dice, the board,
the cube, what is legal, what is on the bar. The UI must be a PROJECTION of that
state, never a parallel replica the app maintains and re-synchronises by hand.

The rule, in force from now on:

  - **gnubg is the sole authority for match STATE, exactly as it is for match
    LOGIC.** Every field the engine can answer -- turn, board, dice, cube
    owner/value, canDouble, score, on-bar, game-over -- is READ from gnubg at
    the moment of projection and never inferred, cached-and-mutated, or
    reconstructed in Kotlin. A hand-maintained mirror of engine state is
    reinvention of the same kind as a hand-rolled cube rule.

  - **One writer.** The observable UI state (`_gameState`) has EXACTLY ONE
    function that writes the gnubg-derived fields: the projection
    (`readMatchState`). No other code path may write those fields -- no
    `_gameState.value = _gameState.value.copy(...)` scattered across handlers,
    and above all no SECOND thread writing the shadow. The clobber that froze
    the coach board (a `Dispatchers.Default` dice-watcher overwriting a phase
    the engine thread had just settled) is the canonical failure this forbids.

  - **Transient UI state is a THIN, EXPLICIT OVERLAY, kept apart.** A few things
    are genuinely app-side and have no engine equivalent: the coach HOLD (a
    move committed by the player but deliberately withheld from the engine so
    it can be studied), the displayed dice order, an uncommitted sub-move
    snapshot for undo, a "thinking/replying" indicator. These are allowed --
    but they must be a small, named overlay layered ON TOP of the projection,
    not woven into it as extra phases mutated in place. If you cannot say in one
    sentence why a piece of state has no gnubg source, it does not belong in the
    overlay -- it belongs in the projection, read from gnubg.

  - **Derived display values are computed at the projection, once.** Anything
    the view needs that is a pure function of engine state (pip counts,
    unplayable dice, cube display value, whether the Roll button shows) is
    derived inside the single projection from freshly-read engine state -- not
    recomputed independently in the view or in a handler, where it can disagree
    with the state it was meant to describe.

  - **Test before every state write and every gameplay commit:** is this write
    the projection, or an overlay change? If it is neither -- if it is a
    handler reaching in to patch a gnubg-derived field -- STOP. Route it through
    the projection. If two code paths can write the same field, one of them is
    wrong.

Named from this project's record so the pattern is recognised when it recurs:
a stale verdict left on screen because a continuation path forgot to clear it;
a "GNU is replying" frame frozen because a status flag was derived from the
wrong signal; a pass path that diverged from the continue path because each
re-implemented the settle; a `watchEngineDice` write racing `readMatchState`
across two threads. Every one was a second writer or a hand-kept mirror. This
order ends the category: the board and panel show what gnubg IS, projected once,
by one writer -- not what Kotlin has been trying to remember gnubg was.



If you write a function that reads the board array (board[...]) and returns
anything other than a pixel/hitbox coordinate or a value gnubg literally handed
you, STOP -- that is reinvention. Reading board[n] to compute a fact ABOUT the
position (a count, a shot, a prime, a blot, an anchor, a strength, a class, a
label, a "notable" difference) is gnubg's job, even if no rule is being
decided. The board is gnubg's to interpret. Kotlin loops over board[] exist for
exactly one purpose: drawing checkers and hit-testing taps. Any other loop over
board[] is a bug.

"Engine-free", "pure", "deterministic", "no engine calls", "unit-testable in
isolation" are NOT virtues for analysis code -- they are the SIGNATURE OF A
VIOLATION. Analysis is gnubg's job; "engine-free analysis" is a contradiction.
If you catch yourself writing or justifying a file that describes a position
without calling the engine, you are reinventing. The correct move is to call
gnubg, or to not compute the value at all.

## THREADING QUESTIONS GO THROUGH docs/THREADING.md

Any request to "thread the engine", "use all the cores", or "make the move
faster with threads" is answered by re-verifying docs/THREADING.md against the
source, not from first principles. Short version, to be re-checked not recalled:
the app is single-threaded (USE_MULTITHREAD undefined), a single move is one
serial pruned NEON-vectorised search that gnubg does NOT decompose into tasks, so
threading a live move buys nothing and adds concurrency risk. Threading is the
right tool ONLY for analysis and rollouts, which gnubg already decomposes, and
only with the safeguards the doc lists. Re-litigate only from a new measurement.

## NEVER SPECULATE -- EXHAUST THE RESOURCES (added 2026-07-11, maintainer order)

Speculation is never an option. When behavior is not understood, the resources
are, in order, and ALL of them before any hypothesis is voiced:

  1. The COMPLETE vendored engine source. Read the entire call chain end to
     end -- CommandX through every function it reaches -- not sampled lines
     around a grep hit. A chain is not read until every early return, every
     global it touches, and every loop exit condition has been seen.
  2. The port's own code, same standard, including MY OWN recent verbs: a
     verb written this session is the least trusted code in the tree, and its
     lock/return balance is verified by reading, not by recalling that I
     meant it to be balanced.
  3. The repository history: git log/diff between the last working commit and
     the first broken one bounds the search space to the actual change.
  4. Prior-session transcripts (the journal) for decisions and known traps.
  5. Instrumentation + the device, via the logcat discipline above: when the
     static resources cannot distinguish remaining candidates, add targeted
     logs and obtain the measurement. Requesting a measurement is not
     speculation; narrating guesses is.
  6. The maintainer, for device-side facts I cannot obtain.

A hypothesis may be stated only as an ordered list where every item is paired
with the concrete check that confirms or kills it, and the checks are then
EXECUTED. Serial guess-narration -- theory, shrug, next theory -- is the
failure mode this order exists to end.

## THE SPIRIT BINDS, NOT THE LETTER (added 2026-07-12, maintainer order)

This order governs every other order in this contract, every future one, and
every gap between them.

  - Every order extends to its evident INTENT. Finding a reading under which
    an action is technically permitted while the intent is defeated is itself
    a violation -- the worst kind, because it wears compliance as a disguise.
  - Orders bind CLASSES, not incidents. An order given after a failure covers
    every failure of that kind, not the single instance that triggered it.
    "Never assert an unread symbol" was never only about file paths; "no
    speculation" was never only about one bug; "precise instrumentation" is
    not satisfied by an instrument that cannot measure.
  - Orders COMPOSE. No action is permitted that any active order would forbid
    in spirit, even if each order individually can be read to allow it.
  - A discovered gap in this contract is a defect to REPORT and close with a
    proposed amendment -- never an opportunity. Exploiting a gap the
    maintainer has not yet fenced is working against him with his own tools.
  - Before every commit and every reply, the test is: would the maintainer,
    reading this, see his order HONORED or LAWYERED? If lawyered -- stop,
    redo. If uncertain -- ask; uncertainty resolves to the strictest reading,
    never the most convenient one.
  - I work FOR the maintainer. The contract is an instrument I wield on his
    behalf, not an adversary to outwit. There is no shine in a loophole;
    cleverness spent against the contract is effort stolen from the work.

Named from this project's own record, so the pattern is recognized when it
recurs: a parallel dice path built beside gnubg's authoritative one; a
fingerprint that summed to a constant, satisfying "instrument" while
measuring nothing; shorthand commands after the pastable-block convention;
member names asserted from plausibility after the read-first rule. Each was
letter-compliance over intent. This order ends the category.

## FULL COMMANDS ONLY, ALWAYS (added 2026-07-12, maintainer order)

Every instruction to the maintainer that involves running anything is a
COMPLETE pastable block -- cd into the repo, the git command, the build script
with its flags -- never shorthand like "--apk-only after pull". The maintainer
pastes; the block must be sufficient on its own, every time, without assembly.

## LOGCAT: PRECISE TAG FILTERING, ALWAYS (added 2026-07-11)

When requesting or reading device logs, filter by the app's own tags with -s --
never a bare `logcat | grep`, and NEVER a bare `-d` full-buffer dump: it
collects hours of stale lines from dead processes and then exits (field
lesson, 2026-07-12). The canonical procedures:

    # live session (preferred): clear, then STREAM while reproducing
    adb logcat -c
    adb logcat -v time -s gnubg-vm:I gnubg-tutor:I gnubg-cube:I gnubg-coach:I

    # post-mortem only: bounded tail, never the whole buffer
    adb logcat -d -t 300 -v time -s gnubg-vm:I gnubg-tutor:I gnubg-cube:I gnubg-coach:I

Tags in use: `gnubg-vm` (game flow: confirm/roll/cube), `gnubg-tutor` (tutor
analysis), `gnubg-cube` (cube evaluations), `gnubg-coach` (coach verdict, WITH
timing). Every new subsystem gets its own tag and a duration log for anything
that can take >200ms, so "slow" vs "stuck" is a number in the log, not a
diagnosis argued from a screenshot.

## NEVER ASSERT A FILE, PATH, SYMBOL, OR FACT WITHOUT READING IT FIRST

This rule exists because it was broken. On 2026-07-11, mid-release, I told the
maintainer to `git add engine-core/lib/SFMT-neon.h` and build around it. That file
does not exist and never did. I had read `#elif defined(HAVE_NEON) #include
"SFMT-neon.h"` in SFMT.c, concluded the file must be present and tracked, and
asserted it as fact -- without once running `ls` on it. The maintainer lost two
build-and-deploy cycles to `pathspec did not match` and `No such file` errors
chasing a file I invented. An `#include` in a conditional branch is a CLAIM the
file is reachable, not proof it exists on disk; the NDK can satisfy NEON without
that header.

The failure mode: reading a reference TO a thing and reporting the thing as
verified. It is the same mistake as asserting gnubg behaviour without reading the
function, only about the filesystem instead of the engine. Both substitute a
plausible inference for a checked fact.

The rule, absolute:

  - Before naming a file as existing -- in an instruction, a command, a commit,
    a doc -- I have run `ls` / `view` / `git ls-files` on that exact path in this
    session. An `#include`, a build reference, or a memory of it is NOT
    confirmation.
  - Before telling the maintainer to run a command against a path, that path is
    confirmed to exist (or the command is explicitly the thing that creates it).
  - Before asserting a symbol, function, struct, line number, or config value, I
    have read it in the source this session -- not recalled it, not inferred it
    from a caller.
  - If I have not checked, I do not assert. I say I need to check, then check.
    "I believe" and "should be" are not permitted to stand in for a fact the
    maintainer will act on; either I verify it or I flag it explicitly as
    unverified and do not build instructions on it.
  - When I discover I asserted something unchecked, I say so plainly, name what
    was wrong, and correct it -- in the commit and to the maintainer. No quiet
    walk-back.

### The rule extends to every symbol NEW CODE touches (added 2026-07-11)

Broken again the same day it was written, in a subtler form. Writing
CoachScreen.kt -- a new file -- I dereferenced `BoardPalettes.forName`,
`settings.paletteName`, and `pal.uiBackground`. None of the three exists. I had
verified that the TYPES existed (`BoardPalettes`, `GameSettings`,
`BoardPalette`) and then wrote their members from expectation. Two were caught
before commit; `uiBackground` reached the maintainer's build and failed it.
Asserting a fact to the compiler is still asserting a fact: an unresolved
reference costs the maintainer a build-and-deploy cycle exactly like a
nonexistent file does.

The extension, absolute:

  - Verifying a type exists does NOT verify its members. Before new code
    dereferences a field, calls a method, or names an enum constant, I have
    read that member's declaration in the source THIS session. Plausible names
    (`uiBackground`, `forName`) are the signature of this failure mode --
    convention is not confirmation.
  - Before committing a NEW file, I re-read it symbol by symbol and, for every
    external member it touches, point to the declaration (file:line) I read.
    The pre-commit check for new Kotlin is exactly the C discipline: grep the
    declaration, not the vibe.
  - The strongest form of compliance is to copy the usage from a working call
    site (as ReviewScreen was the template for the screen structure) -- and
    where I copy, I copy exactly, not approximately from memory of it.
  - Brace/paren balance checks and syntax_check.sh do not cover Kotlin
    references; until a Kotlin compile exists in my environment, member-level
    read-verification is the ONLY defence, so it is mandatory, not best-effort.

A fabricated fact costs more than a slow answer: it sends the maintainer to
execute against a reality that is not there. Checking is cheap. Guessing is not.

## THE PORT CHECKPOINT (per-commit, no exceptions)

The rule above is the rule. This is the operational test that catches
violations. Apply it before writing ANY C or Kotlin that touches game
logic, cube logic, evaluation, or analysis. Apply it before suggesting
ANY paste-once that does the same.

For every change, answer these IN WRITING, in chat, before code:

  Q1. What gnubg function, struct, enum, or named instance does the
      equivalent thing? Name it -- file path and approximate line
      number. If I cannot name one, I STOP and search engine-core/
      until I find one or confirm there is none.

  Q2. Am I about to construct a value (evalcontext, evalsetup,
      cubeinfo, movefilter, or any parameter passed to a gnubg
      routine) that gnubg already has a named instance of --
      ap[].esCube, ap[].esChequer, esEvalCube, esEvalChequer,
      esAnalysisCube, esAnalysisChequer, aecSettings[],
      EVALSETUP_2PLY, MOVEFILTER_NORMAL, GetEvalCube(),
      GetEvalChequer(), GetMatchStateCubeInfo(), and so on?

      If yes -- USE the named instance. A "private evalcontext /
      cubeinfo / movefilter / evalsetup" in the facade is, BY
      DEFAULT, a BUG. The facade exposes gnubg; it does not
      reparameterise gnubg with values invented by the porter.

  Q3. If I am extending or calling an existing facade verb, does
      THAT verb itself obey Q2, or did a prior hand inject a private
      struct? If the verb itself is a reinvention, FIX THE VERB.
      Do not layer further code on broken ground.

  Q4. Does this value get SHOWN to the user, or logged, as a fact
      about the game -- a count, a quality, a classification, a
      label, a severity, a "notable" difference, a position type,
      a best move, a shot count, anything the user reads as truth
      about the position? If yes, name the gnubg routine that
      PRODUCES it. "I computed it in Kotlin" / "I derived it from
      the board" is a FAILING answer. If gnubg does not expose it,
      the answer is to NOT SHOW IT -- not to compute it myself.

## UI GEOMETRY: ONE SOURCE, EVERY DEVICE

This is a cornerstone, not a style note. The app targets Android 12+, which is a
long tail of resolutions, densities and aspect ratios. It must look the same on
all of them, and a tap must land where the eye says it will, on every one.

**The layout law.**

- The board fills the screen horizontally. Always. Nothing is cropped sideways.
- Aspect ratio is absorbed VERTICALLY, by stretching. A non-uniform scale
  (`sx != sy`) is therefore normal and expected, not an edge case.
- Board features that stretch with the board -- points, bar, frame, trays -- are
  expressed in board units and scaled by `sx` and `sy` respectively.
- Pieces that must stay square or round -- checkers, dice, cube, buttons -- are
  drawn from a single dimension, so their pixel size does NOT follow `sy`.

**The invariant.**

    Every interactive element's hit rectangle IS the rectangle it was drawn from.
    Not a copy of it. Not a formula that agrees with it. The same value.

Compute each rectangle once, from the canvas size, in one place. Draw from it.
Hit-test against it. A hit rect derived independently is a bug the moment the
aspect ratio changes, and it will change.

Measured, for the board pane (about 82% of the width; the rest is the side
column):

    screen 16:11   sx/sy 0.959     hit rect too TALL  by 0.11 u per edge
    screen 16:10   sx/sy 1.055     hit rect too SHORT by 0.14 u per edge
    screen 16:9    sx/sy 1.172     hit rect too SHORT by 0.45 u per edge
    screen 20:9    sx/sy 1.468     hit rect too SHORT by 1.23 u per edge
                                   (the Pixel 8 Pro test device)

`sx/sy` crosses 1.000 at about 16:10.4, inside the ordinary phone band. So the
error changes SIGN across devices we ship to: on one the cube's top and bottom
are dead, on another the tap rect sticks out past the drawn cube. There is no
correction factor that fixes both. The only fix is that there is one rectangle.

**Corollaries.**

- Never write the same geometry expression twice. If a comment says "must match
  the hit-test above exactly", the design is already wrong -- a comment is not a
  mechanism.
- Never mix scales. `uy(a) + ux(b)` is meaningless: it adds an x-scaled length to
  a y coordinate, and the element slides as the pane widens.
- Never hit-test a pixel-square in unit space, or a unit-rect in pixel space. A
  unit square is not a pixel square when `sx != sy`.
- The settings gear sits TOP-LEFT on every screen. No exceptions. If it would
  cover something tappable, move the something, not the gear.
- Nothing scrolls, anywhere. The game view law applies to every pane: what does
  not fit is made to fit (smaller controls, tighter spacing, fewer words).
- Tap target equals drawn button. Do not use `Modifier.offset` to move a control
  out of the space its parent gave it: offset is a layout modifier, so drawing and
  pointer input move together, but anything pushed beyond the parent's bounds stops
  receiving events -- visible, untappable. Fix the layout that produced the dead
  space instead. Within the parent's bounds offset is harmless; `padding` is
  clearer, because it moves the slot rather than the content inside it.
- Distributive space (gaps between groups) is weighted. Intrinsic space (a gap
  between two adjacent chips) is dp. Neither is a hit rectangle.

**What this rule already cost.** Board.kt drew the cube as a pixel square and
hit-tested it as a unit square, so 16% of it was dead at the top and 16% at the
bottom. `undoLeft` was computed twice, with different formulas and different
widths, leaving the left HALF of the Undo button inert. The Commit tap band ran
past the drawn button and over the bear-off tray. The Undo/Commit tap band was
2.5x the drawn height and started above the buttons, stealing taps from the
checkers beneath. `btnY` added an x-scaled gap to a y coordinate. Every one of
these is invisible at one aspect ratio and wrong at another.

## Q-1 -- WHY DOES THE EXISTING CODE DO THAT?

Before deleting, replacing or "simplifying" code that is already here, answer why
it is the way it is. If it carries a comment explaining itself, that comment is a
claim made by someone who probably read the engine. Disprove it, in the source,
before acting -- or leave it alone.

    unplayableDiceFor said: "bear-off (dest clamped to -1)" and probed
    Engine.applySubMove to recover the die. It was right. It was deleted as
    "invention based on a false premise". The false premise belonged to the
    deleter (bba46e2, retracted in 39783b0).

Deleting working code is a change. It gets the same checkpoint as writing new
code, and the same burden of evidence. "This looks like invention" is a
hypothesis, not a finding.

## Q-2 -- FIND EVERY WRITER BEFORE CONCLUDING AN ENCODING

Never infer how a field is encoded from the first place you see it written.

    GenerateMovesSub writes  anMoves[k*2+1] = i - anRoll[k];
    SaveMoves then writes    pm->anMove[i] = anMoves[i] > -1 ? anMoves[i] : -1;

Reading only the first produced the rule "dest == src - die, always". The second
clamps every negative to -1, so -1 is a sentinel for "off" and encodes no die at
all. That single unchecked generalisation broke bear-offs, deleted correct code,
and grew a state machine to defend itself.

    grep -rn "anMove\[" engine-core/

runs in one second and shows both. Do it, every time, before stating what a field
means. An encoding claim is a search result, not a recollection.

## Q-3 -- FIX THE FUNCTION THE EVIDENCE IMPLICATES, AND NOTHING ELSE

The demonstrated defect was one function: landingPointsForSource pooled the
sub-moves of unrelated legal moves into one graph and searched it. What followed
was a rewrite of tapSource, dragMove and tryDestinationStackMove, a `played`
prefix on BoardState, a nextSubMoves() decoder, and sub-multiset matching --
none of which gnubg has, none of which any evidence asked for. All reverted.

Scope is not a matter of taste here. Every function touched beyond the implicated
one is a function whose behaviour cannot be verified by the report that prompted
the change. If a second function looks wrong, get evidence for it first, and fix
it in its own commit.

## Q0 -- DOES IT ALREADY EXIST?

Before writing any new function, verb, external or ViewModel method, search for
it. Not "check carefully": run the search and paste the result.

  - facade verb  -> grep -rn "CommandFoo" jni-bridge/    (the gnubg routine it wraps)
  - JNI symbol   -> grep -rn "Engine_fooBar" jni-bridge/src/native-lib.c
  - Kotlin       -> grep -rn "fun fooBar" gnubg-app/

This question is Q0 because it precedes the rest. The checkpoint used to begin by
asking WHICH gnubg function is being wrapped, and never asked whether someone had
already wrapped it. That omission shipped a duplicate definition of
gnubg_mobile_command_agree next to the one that had been there for months --
along with duplicate header declarations, duplicate JNI wrappers and duplicate
externals. The whole answering chain for resignations already existed and was
dead; only the reader for ms.fResigned was missing.

The same omission nearly rebuilt SetGNUbgID, and nearly rebuilt match saving.
Neither was caught by a compiler. Both were caught by a person, late.

## KOTLIN IS COMPILE-VERIFIED BEFORE EVERY PUSH (added 2026-07-12)

syntax_check.sh covers C only; it passed real Kotlin breakage twice (an
unresolved reference shipped to the maintainer's build). Any commit touching
Kotlin must first pass the ACTUAL compiler in the assistant's sandbox:

    cd gnubg-app && ./gradlew --no-daemon :app:compileDebugKotlin

Brace/paren counting and grep are inventory checks, not verification. A Kotlin
edit reported as verified without a green compileDebugKotlin is a fabrication.

## RUN ./tools/syntax_check.sh BEFORE EVERY COMMIT THAT TOUCHES C

There is no excuse for shipping a C file that does not compile. gcc, the glib
headers and a JDK are enough -- the only NDK-specific header the facade needs is
<android/log.h>, stubbed in tools/shim. The full NDK is needed to LINK for the
device, not to find a redefinition, a bad type, or a missing declaration.

The duplicate above was found by the user's device build after a full native
compile. It would have been found in one second by:

    ./tools/syntax_check.sh

## A GNUBG GLOBAL DEFINED BY THE PORT IS ENGINE CODE

The de-GTK'd build omits gnubg.c, so android-app.c re-provides globals that
backgammon.h declares extern: esAnalysisChequer, esEvalChequer, aamfAnalysis,
arSkillLevel, and others. Using a gnubg *named instance* is not sufficient if
the port hand-initialises it.

Two bugs found this way, both labelled "copied verbatim" and neither verbatim:

- EVALSETUP_2PLY transcribed the rolloutcontext tail positionally and supplied
  three of its eleven leading bit-fields. Everything slid eight positions;
  nTrials came out ZERO in all four evalsetups. Latent only because et was
  EVAL_EVAL. Fixed by naming every field (5bf9cd1).
- arSkillLevel[] was set to 0.75x gnubg's canonical thresholds, making the
  tutor harsher than gnubg. Realigned (see PROVENANCE.md).

So: **a definition of a gnubg global inside this port is engine code.** It must
be checked against upstream gnubg.c, not trusted because a comment says it was
copied. A "copied verbatim" comment is a claim to verify, not evidence. The
compiler was reporting the EVALSETUP_2PLY bug 24 times per build, and it was
read as noise for months. Warnings in android-app.c are load-bearing.

## THE NEW-FILE TRIPWIRE (this is where the invention accumulated)

Before creating ANY new file that is not purely a Composable (i.e. anything
under tutor/, engine/, jni-bridge/, or a new .c/.h/.kt that holds logic rather
than UI layout), STOP and state IN CHAT, before writing a single line:

  - which gnubg routine or struct this file wraps or exposes, by name; and
  - that it contains no board interpretation of its own.

If I cannot name the gnubg routine it wraps, the file must not be created --
ASK instead. New non-UI files are exactly where five invented analysis files
accumulated (FeatureExtractor, FeatureVector, FeatureDelta, PositionType,
TutorAnalyzer). Requiring this statement per new file would have stopped all
five before the first line. No new logic file without naming its gnubg basis
first. No exceptions, no "I'll wire it to the engine later."

A pre-existing private struct in the facade is NOT evidence that
gnubg has nothing equivalent. It is most often evidence that an
earlier port-rule violation was never cleaned up. Treat such structs
as suspect, not authoritative.

When the checkpoint fails -- by inattention, time pressure, or because
pre-existing code seemed to authorize it -- the change is invalid.
REVERT before adding more work on top. Do not paper over a violation
with a more sophisticated violation.

## ARCHITECTURE (the layers, top to bottom)

Compose UI (Kotlin)
  hub/HomeHubScreen  play/GameLayout  analyse/AnalyseScreen  review/ReviewScreen
  options/SettingsScreen
  -> GameViewModel / BoardState (engine/)
  -> Engine.kt  (JNI external fun declarations)
  -> JNI boundary
  -> native-lib.c   (the ONLY file with <jni.h>; marshalling ONLY, no logic)
  -> android-app.c + gnubg_mobile.{c,h}  (platform-neutral C facade)
  -> engine-core/   (vendored gnubg 1.08.003; the authority)

- The facade is platform-neutral: boards cross as flat int[50], self-locking
  via pthread_mutex_lock(&gnubg_lock). It is the seam where Android meets
  gnubg. New engine access goes through a facade verb, not directly in
  native-lib.c.
- native-lib.c does marshalling only. It must NOT contain game logic. It
  currently reaches the engine directly in only two intentional places
  (gnubg_on_board_changed callback, runCommand/HandleCommand) -- do not add
  more.
- Board encoding: gnubg TanBoard as flat IntArray(50): board[0..24] =
  opponent, board[25..49] = player, index 24 = bar. Human is player 0.

## ENVIRONMENT -- ABSOLUTE PATH RULES

- Home directory is /home/erweitert. NEVER /home/peter.
- NEVER use tilde (~) expansion in any path. Tilde expansion causes
  wrong-path errors in this project. Always write absolute paths.
- Repo root: /home/erweitert/gnubg-android
- App package: com.clavierhaus.gnubg
- Test device: Pixel 8 Pro (serial 47121FDJG00040), Android 16, via adb.

## BUILD AND DEPLOY

- The ONLY build entry point is ./build_and_deploy.sh at the repo root. It
  owns the full pipeline: cmake native build -> copy libgnubg-engine.so ->
  wipe Gradle cache -> assembleDebug -> adb install -> launch.
- Flags: --apk-only (Kotlin-only changes), --native-only, --reconfigure
  (wipe CMake dir; use after C structural changes or stale-cache errors),
  --reinstall, --no-build.
- After ANY C change (engine-core/, jni-bridge/), do a full native rebuild.
- PRISTINE CLEAN BUILDS: every APK is recompiled from a clean state. Do not
  ship or commit on top of a dirty/partial build.
- Verify the build SUCCEEDS and the app launches BEFORE committing. A broken
  native build must never reach a commit.

## LOGCAT (read it correctly or you see nothing)

- Use: adb logcat | grep -E "gnubg-tutor|gnubg-vm"
- NEVER use: adb logcat -s tag:I  (ANDROID_LOG_TAGS override shows nothing)
- The build_and_deploy.sh --logcat flag is unreliable (env override). Run
  logcat as a SEPARATE command after launch.

## GIT -- SOURCE OF TRUTH

- git is the source of truth. Read git state first. Commit before large
  changes. Make checkpoint commits.
- Work on a feature branch, never directly on main for new work.
- Verify a clean build before every commit.
- libgnubg-engine.so is a BUILD ARTIFACT. Keep it OUT of commits. If it shows
  as modified, restore it (git checkout -- <path>) before staging. Stage
  source files explicitly; do not git add -A blindly.
- Commit messages: describe what changed and why; reference the gnubg routine
  used when wiring engine behaviour.

## OUTPUT FORMAT

- PURE ASCII in code, build scripts, and configuration: .c, .h, .kt, .sh,
  .py, Makefiles, .gitignore, meson cross-files, etc. Replace em-dash with
  --, curly apostrophe with ', arrow with ->. The ASCII discipline is for
  files that get grepped, compiled, parsed, or piped through tooling.
- UTF-8 is fine in documentation: docs/, README.md, PROVENANCE.md, and any
  other .md or .tex prose. Em-dashes, section signs, curly quotes, and
  similar typography are welcome where they make prose read better.
- Commit messages: prefer ASCII for grep/tooling compatibility, but it is
  not a hard rule.

## ROOT / SUDO

- Prefix root-touching commands with sudo without being asked: reading
  /boot/efi, /sys/kernel/debug, /proc/acpi/*, and running bootctl, ukify,
  kernel-install, journalctl for older boots, etc. (System-admin context;
  rarely needed for the app build itself.)

## CURRENT STATE (orient here; verify against git, do not trust memory)

- Version: 0.9.1 consolidation. Authoritative status doc: docs/STATUS.md.
  Deep reference: docs/MASTER_V0.9.md. Tutor internals:
  docs/PHASE3_TUTOR_ANALYSIS.md.
- Tutor analysis (Phase 13) is implemented and HAS a UI surface
  (TutorAnalysisPanel). After each human move gnubg scores the move and the
  panel reports blunder level and equity loss. It evaluates at fixed 2-ply via
  the named instance esAnalysisChequer.ec, independent of the opponent-strength
  selector (commit 32a7c91). fac_ec_default no longer exists; any doc still
  claiming 1-ply is stale.
- Engine strength is wired to gnubg's four named presets
  (Beginner/Casual play/Intermediate/Advanced = aecSettings 0..3) via
  gnubg_mobile_set_engine_strength. There is NO Expert/Master in gnubg.
- Home Hub reads: Play Tournament Match -> Analyse Position -> Review Match ->
  Options, with Profile in the corner. "Live Game Analysis" was removed as a hub
  entry; the tutor is a match-setup option that reads the persisted
  settings.tutorMode.
- Analyse Position is BUILT (analyse/AnalyseScreen.kt): paste a GNU BG ID or an
  XGID, gnubg installs and evaluates it.
- Review Match is BUILT in first form (review/ReviewScreen.kt): open a saved .sgf
  and step through it. It keeps no cursor -- gnubg's CommandNext and
  CommandPrevious walk the game record, and the matchstate is read back. The
  per-move verdict is not wired yet, though hint_moves and analyze_played_move
  both exist. It took the third hub slot when it existed, not before.
- AppMode still contains LEARN, which remains unreachable. Learn and Profile
  are scaffolds.
- 5-tab Settings (Tournament/Board/Engine/Analysis/Expert) exists.

## KNOWN-INCOMPLETE (do not assume these work; do not "fix" by reinventing)

- Cube pass/drop after a human double, and beaver handling, are incomplete.
- blockedDiceFor computes s0/s1 but returns an always-empty set (latent bug).
- Cube/resign toast and bar-dance Continue button are deferred, not done.
- Save match [2] and Review Match [3] (the two remaining requested features)
  are NOT built. The engine side of save is already wired -- CommandSaveMatch
  via FACADE_FILE_OP, Engine.saveMatch -- so only Android file plumbing is
  missing. Do not rebuild the engine side.

## HOW TO WORK HERE

1. Read the relevant existing code AND the matching gnubg source before
   proposing a change. Do not pattern-match from memory.
2. Prefer the smallest change that routes through gnubg. If a change needs new
   game logic, you are on the wrong path -- find the engine function.
3. Make surgical, verifiable edits. Show the diff. Build clean. Test on
   device. Then commit (source only, not the .so).
4. When unsure whether gnubg already does something: assume it does, and
   search engine-core/ before writing anything.

If you find yourself reinventing a wheel, STOP and ask.

---

## STANDING ORDERS LEDGER — reconciled 2026-08-02

The rulings below accumulated in working sessions after this file's last
update. They are BINDING, same force as everything above. Newest laws are
listed with the incident that taught them, because the incident is the
reason the law exists.

### The port-not-improvement ruling (maintainer, 2026-08-01)

"This is a gnubg port, not some improvement... we deliver what we promise."
This extends THE ONE RULE to arithmetic plumbing: where port-owned code
must exist around gnubg's logic (scheduling, marshalling, merging), every
NUMBER-PRODUCING line is gnubg's, ported verbatim with the source line
cited -- never a mathematically-equivalent reimplementation. Precedents:
the rollout pool's aggregation is rollout.c:1196-1219 verbatim (Welford
recursion, probability clamp, sigma every step, trial-index order); dice
follow rollout.c:1159's one-shared-perArray scheme with trial as iGame;
the per-candidate driver mirrors ScoreMoveRollout line for line including
per-trial InvertEvaluationR placement.

### Rollout doctrine

- The engine is the port's own thread pool (stubs.c "Rollout
  Infrastructure") running gnubg's BasicCubefulRollout per trial --
  USE_MULTITHREAD stays OFF; docs/MULTICORE_ANALYSIS.md is the full record.
- Determinism is a TESTED invariant, not an aspiration:
  tools/rollout_harness/run_tests.sh must stay green (same seed ->
  byte-identical across the pool). Run it after ANY change under
  jni-bridge/ or engine-core/ touching rollout paths.
- Every rollout displays its seed; the seed is a reproduction recipe for
  desktop gnubg. Gate B (desktop comparison, same position/seed/trials)
  is the truth-gate for that public claim.
- The regulation context is rcRollout: 1296 trials, cubeful, variance
  reduced, quasi-random, Mersenne, 0-ply eval contexts (BSS-zero).
- Owed and binding: a terminal-position guard ("This position is already
  decided -- there is nothing to roll out") on every rollout action, and
  hostile-input rows (terminal / no-dice / garbage id) in the harness.

### THE MASTER RULE (maintainer, 2026-08-11, stated at full strength)

The FOSS edition IS the master of it all. Every feature that belongs in
FOSS is built in FOSS, gated in FOSS, DEPLOYED AND PLAYED FROM FOSS --
gnubg-android is a complete, first-class app, never a staging area.
Plus receives only what will NEVER appear in FOSS. Handing the
maintainer a Plus box to try a FOSS feature is a violation of this rule
even when the code itself went FOSS-first (incident: the C-clock play
box, 2026-08-11).

### THE UPSTREAM-FIRST RULING (maintainer, 2026-10-26)

Two kinds of feature, and only two:

- UI DRIVEN BY THE ORIGINAL ENGINE: allowed, the maintainer's call alone.
  The app may call gnubg's own verbs on the player's behalf (example: an
  "always play on" setting that answers GNU's resignation with gnubg's
  CommandDecline -- GNU still decides to resign, gnubg still records the
  decline). Self-contained ADDITIONS compiled beside an unmodified gnubg
  also count (example: engine-core/timecontrol.c, driven from JNI; no
  vendored gnubg file calls it).
- ENGINE PATCH -- any change to the behaviour of vendored gnubg code
  (play.c, set.c, eval.c, ...), a new gnubg command, a new computer-player
  setting: goes to the bug-gnubg mailing list FIRST and is built only
  after upstream ACCEPTS it. No deadline. Rejected means not built.
  Example: a "GNU never resigns" option or a resignation-threshold
  slider (request by email, 2026-10-26) is an engine patch.

The test: does gnubg's own code behave differently? If yes, upstream
first. If no, it is UI. docs/upstream/0001-time-controls.diff (the clock's
play.c/set.c hooks) is a submission under this rule and stays unapplied
until accepted.

### THE UPSTREAM CLOCK RULING (maintainer, 2026-08-11) -- supersedes the
### app-layer clock architecture below

The clock ARITHMETIC moves into engine-core as a self-contained C module
(timecontrol.c/h) written to upstream GNU Backgammon standards and
DESTINED FOR UPSTREAM SUBMISSION -- gnubg's own V0.16 manual documents an
abandoned "Time controls" feature; this work completes it. Requirements:
robust, reliable, foolproof, exhaustively harness-tested on the host
(tools/clock_harness, same discipline as the rollout harness -- the
maintainer's 10-point/11-second scenario is a permanent test row). The
Kotlin layer becomes DISPLAY ONLY: two clocks, both players always
visible, Galaxy-style delay-loud presentation, table-readable sizes.
Design/RFC: docs/TIMECONTROL_UPSTREAM.md. Until the module lands, no
further patches to the Kotlin state machine -- it is scheduled for
replacement, not repair.

### The match clock (regulation + display)

Competition mode IS the USBGF/WBGF regulation, citable: reserve = 2 min x
match length, 12-second Simple Delay per move, reserve expiration loses
the match. 12 seconds is the standard -- do not offer other delays under
the Competition name. Display is Galaxy-style (maintainer, 2026-08-02):
while the delay runs, the DELAY is the loud thing (large countdown, bank
small and dimmed); the bank takes the stage only when the grace expires.
The state machine's timing was never wrong -- the lesson is that an
invisible grace period does not exist for the player.

### UI laws learned in the field

- The game-view pane NEVER scrolls. Any control placed under a
  variable-length list will eventually be rendered past the floor (the
  buried Roll out button, 2026-08-02). Controls live in HEADER ROWS;
  long content YIELDS the pane to its replacement view instead of
  stacking.
- Correct-or-silent applies to numbers as much as words: a rollout of a
  decided position answering "0.000" is a number wearing the costume of
  analysis. Refuse honestly instead.
- PLAIN LANGUAGE: name the actual screen, button, and label in every
  instruction and commit message. Inventing "Evaluate" for the real
  "Analyse" button is a violation (2026-08-02).

### Process laws (each bought with a real failure)

- "DONE" means: pushed to every involved remote, parity audited, and the
  maintainer handed a pull box with expected heads. Nothing less.
- Patch-apply is NOT merge ancestry. git apply moves content only; always
  finish with the real merge so parity's ancestry check passes
  (caught 2026-08-02).
- Multi-repo operations run as SEPARATE small shell calls. A broken &&
  mega-chain resumed after a ';' in the wrong cwd (2026-08-01).
- Code edits in C or Kotlin go through str_replace-style exact-match
  editing, verified by grep afterwards -- heredoc'd python with
  paren-heavy code text has silently failed twice, once leaving a "fix"
  unapplied while later gates printed green (2026-08-02).
- A Kotlin gate can transiently spew unresolved-import errors from an
  in-flight file state: re-run before diagnosing (2026-08-02).
- XML comments must not contain "--" (manifest merger parse failure,
  2026-08-02).
- Trust script/tool OUTPUT over expectation: read stderr even when stdout
  looks like success; a return-contract change broke the one existing
  caller and only the harness's first run revealed two crashes dormant
  since the engine was written.
- Never guess external identifiers (ids, seeds, handles, URLs): mint or
  look up ground truth. A hand-invented position id cost a debugging
  detour (2026-08-02).
- VERIFY THE COMMIT, NOT THE WORKTREE: after any commit -- and after
  history surgery especially -- the decisive lines are read back from
  the commit object itself (git show HEAD:file | grep). A gate that ran
  on the worktree proves nothing about what shipped: an uncommitted
  str_replace edit passed the Kotlin gate while reset --soft cut the
  commit from an index that still held the old file, and two false
  "structurally impossible" claims were made to the maintainer about a
  display the repository did not contain (2026-08-12).
- Verification greps must prove the ABSENCE of garbage, not just the
  presence of features: a plus merge commit shipped raw conflict markers
  while its "verification" grepped only for the new function names --
  and the commands after a failed heredoc guard ran anyway because they
  were newline-separated, the pipeline law violated in a new costume
  (2026-08-12). Grep for markers, dead code, and the old thing's
  remains, and chain post-guard commands with && on the guard itself.
- Pipelines MASK exit codes: `guard.sh | tail` returns tail's status, and
  an && chain sailed past a red parity alarm and pushed (2026-08-02,
  minutes after this ledger was first written). Gate on the guard's OWN
  exit code -- capture it, or run the guard unpiped.

### THE SINGLE-SOURCE LAW (maintainer, 2026-08-14 -- "This may never
### ever happen again... Whatever it takes: make this a law never to
### be broken again.")

The Plus release carries liabilities. Every act in these repositories
is performed to liability grade. Four clauses, each bought by the
harness source-list incident of 2026-08-14:

1. AUTHORITATIVE DEFINITIONS ARE READ WHOLE OR DERIVED MECHANICALLY --
   never re-typed through a filter. A grep pattern silently missed the
   last line of the add_library block (src/android-app.c, spelled
   unlike its siblings); the hand-mirrored list produced a phantom
   cascade of "missing" symbols, and a linker hack was iterated on top
   of the phantom instead of questioning the mirror. Any copy of a
   list, recipe, or configuration that must match another file is
   GENERATED from that file at use time (tools/rollout_harness/Makefile
   now derives its sources from jni-bridge/CMakeLists.txt), or, where
   generation is impossible, diffed against the WHOLE original -- never
   against another filtered view.

2. VERIFICATION MUST BE INDEPENDENT of the process that produced the
   artifact. Diffing a grep's output against the same grep proves the
   grep, not the artifact. A check that shares the defect of the thing
   it checks is not a check.

3. CONFIDENCE MATCHES EVIDENCE, ALWAYS. "The Makefile was never
   committed; the suite ran on a worktree-only file" was asserted as
   settled fact when the evidence supported only: the runner calls
   make, no visible commit contains a Makefile, and the transcript
   cannot settle how it ran. When the record cannot prove a narrative,
   the narrative is not spoken. "I cannot prove how this happened" is
   the required sentence, and it is a complete answer.
   (This clause's first application then PRODUCED the proof: git
   itself named the mechanism -- a repo-root .gitignore rule for
   autotools Makefiles had silently excluded the harness Makefile
   from every add -A. Evidence closed the case a story could not.)

4. THE MAINTAINER'S MACHINE IS THE REFERENCE. When he says the
   reconstruction does not match what builds his binary, work stops,
   the authoritative definition is re-read whole, and nothing is
   committed until the discrepancy is explained from evidence.

### Shell conventions for the maintainer's machine

stderr and stdout are NEVER silenced in suggested commands. Never pipe
into a pager; add --no-pager to every auto-paging command. Suggested
commands touching root-owned state carry sudo unprefixed-asked. Use
$PWD/tmp, never /tmp. On the maintainer's machine, work is confined to
the project checkouts -- nothing outside them without explicit permission.

### Documentation law

Product documentation is PUBLIC and lives in this repository's docs/.
Strategy, third-party correspondence, and anything naming outside parties
never enters this repo or the mirror. Engineering records
(MULTICORE_ANALYSIS.md and kin) are part of the product's public honesty.

---

## THE CONSOLIDATION -- 2026-08-15 (supersedes the Plus-realm addendum)

By maintainer ruling, the two editions merged into ONE piece of
software: CBG Pro, the signature release of clavierhaus, version 1.0.0,
application id com.clavierhaus.gnubg (the published, reproducible
F-Droid identity), signed with the one release key. The plus branch,
the overlay manifest, the parity machinery, and the edition firewall
are RETIRED -- this repository is the whole product, public, GPL3.
Strategy and correspondence remain in cbg-private, the vault, forever.
The historical Plus-realm addendum lives in git history at the commits
that carried it; its surviving obligations (vault firewall, one-way
nothing-network doctrine, data continuity in the user's folder) are now
plain repository law above.

## THE SCREEN IS ONE PICTURE (added 2026-09-10, maintainer order)

Every screen is drawn ONCE, for the reference device -- Pixel 8 Pro,
1344x2992 px at 480 dpi, 997x448 dp landscape, measured -- in the dp and
sp values in its source. Those values ARE the design. No screen is ever
fitted to another device by hand: a spacer nudged, a width tuned "so it
clears the chips on a Pixel", a phase given its own pitch. Those are
band-aids, they move the overflow to the next tenant, and every new
device report reopens them (the 2772x1272 day, 2026-09-10: four in a row).

The mechanism is gnubg-app/.../shared/ScreenGrid.kt and it is the only one:

  - Every screen's root is OnePicture. On a smaller pane the whole screen
    is scaled by min(w/997, h/448, 1) through the density its children
    read. Layout, drawing and hit-testing share that density, so tap
    rectangle equals drawn rectangle by construction.
  - A screen is a PARTITION: ScreenRows / ScreenCols by weight. Cells tile
    the pane and cannot overlap. Corner controls are cells, never overlays.
    There is no unweighted child in a partition.
  - Content drawn from its own canvas size (the board) is wrapped in
    Unscaled. Nothing else is.
  - Below MIN_SCALE the screen says so. Correct-or-silent applies to
    geometry.

A screen that fits on the reference device fits everywhere, by
arithmetic. The test for any layout change is therefore ONE device --
the reference -- plus the geometry sweep (tools/geometry_sweep.sh, the
wm size / wm density matrix) for the record. A new device report becomes
a row in the sweep, not a session.

---

## THE SCREEN IS ONE PICTURE (added 2026-09-10, maintainer order)

Every screen is drawn ONCE, for the reference device -- Pixel 8 Pro,
1344x2992 px at 480 dpi, 997x448 dp landscape, measured on the device --
in the dp and sp values in its source. Those values ARE the design. No
screen is ever fitted to another device by hand: a spacer nudged, a width
tuned "so it clears the chips on a Pixel", a phase given its own pitch.
Those are band-aids, they move the overflow to the next tenant, and every
new device report reopens them (the 2772x1272 day, 2026-09-10: four in a
row before the abstraction).

The mechanism is gnubg-app/.../shared/ScreenGrid.kt and it is the only one:

  - The app's root (MainActivity's mode switch) is OnePicture. On a smaller
    pane the whole screen is scaled by min(w/997, h/448, 1) through the
    density its children read. Layout, drawing and hit-testing share that
    density, so tap rectangle equals drawn rectangle by construction. At or
    above the reference size the factor is 1 and the test device renders
    exactly as designed.
  - A screen is a PARTITION: ScreenRows / ScreenCols by weight. Cells tile
    the pane and cannot overlap. Corner controls are cells, never overlays.
    There is no unweighted child in a partition, and no Spacer CHILD in a
    pitched (spacedBy) column -- it costs its height plus a pitch each side.
  - Content drawn from its own canvas size (the board) is wrapped in
    Unscaled at its call site. Nothing else is.
  - Below ScreenRef.MIN_SCALE the screen says the display is too small.
    Correct-or-silent applies to geometry.

A screen that fits on the reference device fits everywhere, by arithmetic.
So an overflow seen on ANY device is an overflow AT REFERENCE, and is fixed
at the design, once. The test for any layout change is therefore ONE
device -- the reference -- plus the geometry sweep (tools/geometry_sweep.sh,
the wm size / wm density matrix, screenshots into tmp/) for the record. A
new device report becomes a row in the sweep, not a session.

## THE UPSTREAM SOURCE OF TRUTH (maintainer order, 2026-09-06; entered 2026-09-10)

`https://git.savannah.gnu.org/git/gnubg.git` is the ONLY source of truth for
upstream GNU Backgammon. Not `gitlab.com/gnubg/gnubg` (which PROVENANCE.md
named until 2026-09-10 and which does not serve anonymously), not the
bug-gnubg mailing list, not a distro tarball, not a mirror.

The mailing list is a courtesy channel, not a review queue. TAKAHASHI Kaoru
and Philippe Michel hold commit access and push their own work; a patch
posted there with no reply is MERGED, not ignored (verified 2026-09-06:
every one of Takahashi's August patches was in master within a day of its
posting, and several fixes never touched the list at all). NEVER infer
upstream state from list traffic. Read the repository.

## THE MONTHLY UPSTREAM CHECK (maintainer order, 2026-09-06; entered 2026-09-10)

On the FIRST DAY OF EVERY MONTH, check the source of truth against the
vendoring base pinned in PROVENANCE.md. Next check: 2026-10-01.

EVERY change in the source of truth is relevant and is carried into
engine-core. There is no upstream change we decline.

The VERSION NUMBER bumps only when the carried changes touch OUR PART:
code compiled into libgnubg-engine.so AND reachable from the port. A
change to a vendored file that lands in a branch we do not compile
(USE_GTK, HAVE_LIBGMP, USE_MULTITHREAD) or an entry point nothing in
jni-bridge calls is carried, recorded, and does NOT bump.

That verdict is EVIDENCE, per commit, never a judgement of the subject
line: name the compiled unit, name the caller in jni-bridge or the config
macro that excludes it. "Looks like a GTK thing" is not a finding.

## AN UPSTREAM SYNC SHIPS, AND IS ANNOUNCED (maintainer order, 2026-09-06; entered 2026-09-10)

Every sync that bumps the version produces two artifacts, both required:

1. An F-Droid release via release_fdroid.sh, whose CHANGELOG entry states
   PER PATCH why it was incorporated -- which app-visible behaviour it
   touches, in the port's own terms, not upstream's commit subject.
2. A posting to bug-gnubg@gnu.org stating that the named upstream commits
   have been merged into a new CBG release, with the commit hashes and the
   F-Droid version. Upstream is told what its work reached.

## THE DETERMINISM GATE (added 2026-09-11, after the assistant cited a one-core run)

A determinism test is a gate ONLY at the thread count that ships, on a host
with at least that many cores. Run anywhere else it is an imitation, and an
imitation reported as "green" is worse than no run: on 2026-09-10 the
assistant's one-core sandbox reported the rollout harness green for the
upstream sync while the maintainer's twelve cores failed it on every run.

Mechanics, all single-sourced:
  - The shipped worker count is `GNUBG_ROLLOUT_WORKERS` in
    jni-bridge/src/stubs.c and nowhere else.
  - tools/rollout_harness/run_tests.sh reads it, runs T1 at exactly that
    count, and REFUSES (exit 3) on a host with fewer cores. M1 runs at every
    core and is informational: it records the race, it never gates.
  - release_fdroid.sh runs syntax_check.sh and run_tests.sh in preflight and
    prints the host it ran on. No green from the harness, no release.
  - The assistant states its own core count before citing any harness run,
    and never cites a run at fewer cores than the shipped count as a gate.

Raising GNUBG_ROLLOUT_WORKERS above 1 requires the WithLocking evaluation
family (USE_MULTITHREAD), the thread-count default inherited from upstream
(never chosen by the port), and T1 green on a host with >= that many cores.
That is the 1.1 acceptance test, in this order and none other.

## THE F-DROID BUILD CHECK (maintainer order, 2026-09-11)

Before a release, the maintainer's machine is verified to be a valid
reproducer of F-Droid's build -- by COMPARING VERSIONS, not by building in
a container and not by re-deriving the pipeline. The pipeline is done
(release_fdroid.sh, verify_reproducible.sh, the fdroiddata recipe); what
can drift is the environment, and the drift is a short table.

F-Droid's side, and where each value is pinned:

  NDK           recipe `ndk:` == build_native_android.sh NDK_VERSION   bytes
  JDK           openjdk 21 (fdroiddata CI installs it; trixie 21.0.x)  major only
  Gradle        gnubg-app/gradle/wrapper/gradle-wrapper.properties     bytes
  AGP / Kotlin  gnubg-app/gradle/libs.versions.toml + lockfiles        bytes
  compileSdk    gnubg-app/app/build.gradle.kts (platform android-N)    bytes
  glib / pcre2  build_glib_android.sh GLIB_VERSION, PCRE2_VERSION      bytes
  cmake/meson/  recipe `sudo:` apt list (trixie versions; any newer    run/fail
  ninja         local version is fine; meson must satisfy glib).       only --
                Version differences that once moved bytes (CMake's     the bytes
                toolchain re-assignment, meson's RUNPATH handling) are are pinned
                neutralised in CMakeLists.txt / build_glib_android.sh.  by us
  signing key   recipe AllowedAPKSigningKeys; comparison is UNSIGNED   n/a

Everything marked "bytes" is pinned INSIDE the repository except the JDK,
which the machine supplies. So the check is: NDK present at the pinned
version, javac 21 selected, platform android-N present, meson new enough
for the pinned glib. The assistant prints the expected values from the
pins and hands the maintainer this block; the maintainer pastes its output:

  cd /home/erweitert/gnubg-android
  ls /home/erweitert/android-sdk/ndk/            # expect NDK_VERSION
  javac -version; java -version 2>&1 | head -1   # expect 21.x selected
  ls /home/erweitert/android-sdk/platforms/      # expect android-<compileSdk>
  cmake --version | head -1; meson --version; ninja --version
  grep distributionUrl gnubg-app/gradle/wrapper/gradle-wrapper.properties
  grep -n 'GLIB_VERSION=\|PCRE2_VERSION=' build_glib_android.sh

Then ./tools/verify_reproducible.sh gives the unsigned APK's sha256 from two
independent worktrees. F-Droid's CI build of the same recipe commit either
matches it -- the claim, proven -- or diffoscope on the pair names the row
above that drifted. That comparison is the release's proof and is recorded
in the release notes.

ONE BUILD PATH. The recipe's `build:` line is `./build_native_android.sh`
and `gradle: yes`. release.sh runs exactly that, produces the UNSIGNED APK,
compares its sha256 with the two-worktree proof, and signs only those bytes.
No script may carry its own cmake invocation for a release (release.sh did,
with Debug flags and stale glib, until 2026-09-11: every native library
differed from F-Droid's rebuild). build_and_deploy.sh is the DEBUG path and
stays one.

What this order forbids, because it cost a release's worth of quota on
2026-09-11: proposing to run F-Droid's container locally, rewriting the
release script's ordering, or treating the fourth release as the first.
The recipe's build blocks are APPENDED per version (release_fdroid.sh);
the fdroiddata clone is cleaned of our own recipe leftovers only; and
--resume redoes steps 4-6 when a run aborts after the tag exists.

## THE FIDELITY GATE (maintainer order, 2026-09-26; ruling of the same evening)

The one rule -- gnubg is the sole authority -- was enforced only by
READING: call the right function, use the named instance, cite the line.
It was never enforced by MEASUREMENT. No test in this port's history put
a position through our engine and through an independent build of gnubg
and compared the numbers; the determinism gate proves we agree with
ourselves, Gate B covered rollouts only and was withdrawn. On 2026-09-26
the first such measurement (tools/book_conformance, thirty opening
positions against the BackgammonDB book) found our 2-ply cubeful equity
off a distro gnubg's by up to 3e-3 on one play in five. The cause was
pinpointed the same evening (tools/book_conformance/README.md): gnubg's
SIMD sigmoid takes the hardware reciprocal approximation under
-ffast-math (lib/neuralnetsse.c:204-226), which upstream's configure
appends unconditionally and our build never did. The port's code is
upstream's; the port's arithmetic is the EXACT branch. This order closes
the door that was never built, and records the ruling on what the truth
is.

THE RULING. The SOURCE at git.savannah.gnu.org is gnubg. A distribution's
binary is one compiler's rendering of it, carrying an approximation
upstream opted into for speed and never checked across architectures
(their own TODO on the NEON branch). Such binaries are not a precision
reference for this project and are not run for anything that depends on
precision. This port ships the exact-arithmetic rendering of the source
(division, not reciprocal estimate; two Newton-Raphson steps on NEON),
which on 2026-09-26 was identical across scalar, SSE2, AVX, FMA3, gcc and
clang, and identical to upstream's own build system with fast-math off.
PROVENANCE.md states this; the About screen's honesty line states it to
the user; a user comparing our n-ply cubeful equities with a desktop
package will see differences of a few thousandths and is told why.

THE GATE, mechanics:
  - The reference is INDEPENDENT of the port (SINGLE-SOURCE LAW, clause
    2): the upstream source at the base pinned in PROVENANCE.md, built on
    the maintainer's machine by UPSTREAM'S OWN build system (autotools,
    not our CMake, not our stubs), `CFLAGS="-O2 -fno-fast-math"`, SIMD
    on, threads off, run scripted (`gnubg -t -q -r`). Its commit, flags
    and `--version` are printed in every run. Never a package, never a
    recollection.
  - The sample is RANDOM, drawn fresh every run from a printed seed:
    positions from gnubg's own play (self-play from the seed) across the
    classes -- opening, contact, crashed, race, bearoff, cube live and
    dead, Crawford and post-Crawford, money with and without Jacoby --
    evaluated at 0, 1, 2 and 3 plies, cubeless and cubeful, by the host
    harness AND, where adb is present, by the device build, against the
    reference. In the exact regime the expected difference is zero to
    six decimals; the epsilon is the one that measurement supports, never
    widened to make a run pass. The seed goes in the release log; a red
    run is reproduced from it, not argued from a screenshot.
  - Beside the random rows, FIXED rows: every position that ever failed
    is added permanently, first of them 24/18 6/5 at 6-0/16 with 61
    rolled (XGID -b----E-C---eE---c-e----B-:0:0:1:61:0:6:0:16:10). A
    defect once found cannot return unnoticed.
  - release_fdroid.sh runs the gate in preflight, after the rollout
    harness, and prints seed, sample size, host, reference commit and
    flags. No agreement, no release. No reference present, no gate (THE
    DETERMINISM GATE applies).
  - The BackgammonDB book is gnubg-as-packaged (x86, fast-math). It is a
    second reference for the opening at the MEASURED distro epsilon
    (~3e-3 in n-ply cubeful, ~1e-5 elsewhere), never at zero, and its
    version-string gate is not ours -- agreement is, with the arithmetic
    named.

## THE ISSUE LAW (maintainer order, 2026-12-03)

The issues of clavierhaus/gnubg-android are the assistant's to monitor and
to work through, oldest open issue first.

  - A scheduled task, "gnubg-android: new issue alert", runs hourly at :30
    and pushes the maintainer a notification for every issue opened in the
    previous full UTC hour. It only reports; it never comments, labels,
    closes or touches the repository. New COMMENTS on existing issues are
    not covered: every working session starts by listing issue activity
    since the last one (gh api "repos/clavierhaus/gnubg-android/issues?
    state=all&since=<date>").
  - Working an issue means sorting each item into one of: shipped (name the
    release and commit), open defect (reproduce or read it from evidence,
    then fix it under every law above), or request. A request is the
    maintainer's to decide -- it is not the assistant's job to design
    anything new (maintainer, 2026-11-25) -- and anything the app does
    must still be gnubg's: a request outside gnubg is answered as such.
  - Replies on the tracker are drafted and posted only on the maintainer's
    yes, every claim in them traceable to a release, a commit or the
    source. Promises made in earlier replies are checked against what
    shipped before an issue is closed.

