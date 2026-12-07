# HANDOVER -- current state for a fresh session (updated 2026-12-07)

## BOOTSTRAP -- paste this as the FIRST message of a new chat

```
Project gnubg-android (CBG Pro). Run exactly this, then continue from the handover:

git clone https://github.com/clavierhaus/gnubg-android /home/claude/repo
cd /home/claude/repo

Then read, in this order, before saying anything else:
1. CLAUDE.md          (the contract -- every order binds)
2. docs/HANDOVER.md   (this file: state, environment, next steps)
3. CHANGELOG.md       ([Unreleased] is what the next release ships)

My tree is /home/erweitert/gnubg-android. Give me only full pastable
command blocks. Never run release_fdroid.sh yourself.
To push, attach the repository to the session with write access
(docs/HANDOVER.md, Credentials). No PAT is needed.
```

## Credentials -- read this before asking for anything else
Pushes go through the sandbox's git proxy, which supplies GitHub's
credential only for repositories attached to the session. Verified
2026-11-24:

- A fresh session's first push answers "access denied by the git proxy:
  clavierhaus/gnubg-android is not in this session's authorized repository
  set ... To fix, add the repository to the session's sources." Do exactly
  that: attach the repository with write access (the session's
  add-repository tool, access "push"), clone it where that tool says
  (/home/claude/gnubg-android), and push from that clone. No token is
  involved. The maintainer has asked for this; do it without asking him.
  If the attach is refused, say so once, with the refusal's reason, and ask
  him to confirm; on 2026-11-24 the second request went through after he did.
- The PAT route below does NOT work today. The fine-grained token "Claude
  access for gnubg-android" (created 2026-11-09) has no repository access
  and no permissions, and GitHub lists it as never used. Sent as a header it
  reaches GitHub (a fake token is answered "Invalid username or token"),
  authenticates as clavierhaus, and is refused the write. The 2026-11-09
  push to main went out from a session that had attached the repository.
  Whether any earlier token ever carried a push cannot be proven from the
  record.

Fallback only, with a token that has Contents: Read and write on
clavierhaus/gnubg-android. A fresh sandbox has NO credential: no token in
env, no /root/.git-credentials, no ssh key, no gh. (These are SANDBOX
paths -- the assistant's container runs as root -- never paths on the X1.)
Install a pasted PAT:

    git config --global credential.helper store
    printf 'https://clavierhaus:%s@github.com\n' '<PAT>' > /root/.git-credentials
    chmod 600 /root/.git-credentials
    git -C /home/claude/repo remote set-url origin https://github.com/clavierhaus/gnubg-android.git

The proxy ignores the credential store for an unattached repository, so
pass the PAT as a header on the push itself:

    TOKEN=$(sed -n 's#https://clavierhaus:\([^@]*\)@github.com#\1#p' /root/.git-credentials)
    git -C /home/claude/repo -c http.extraHeader="Authorization: Basic $(printf 'clavierhaus:%s' "$TOKEN" | base64 -w0)" push origin main

"Permission to clavierhaus/gnubg-android.git denied to clavierhaus" means
the token reached GitHub and lacks write access; the token's settings page
on GitHub says which. The token stays in the chat, never in a commit. Do not
propose patch files, base64 blocks or any other workaround -- that cost a
session in September.

## THE X1 -- where every path lives (read before writing any command for the maintainer)

The maintainer's shell user is `peter`; the tree's owner is `erweitert`.
`~` and `$HOME` therefore resolve to the WRONG home on his machine, and
every script default that leans on `$HOME` (release.sh and
release_fdroid.sh look for apksigner under `${ANDROID_HOME:-$HOME/Android/Sdk}`)
resolves to nothing. RULE: every path in every command block is absolute
and starts with `/home/erweitert/`. Never `~`, never `$HOME`, never a
relative path that assumes a cwd the block did not set.

| What                    | Absolute path on the X1                                   | Who needs it |
|-------------------------|-----------------------------------------------------------|--------------|
| repository              | /home/erweitert/gnubg-android                             | everything |
| fdroiddata fork clone   | /home/erweitert/fdroiddata (SIBLING of the repo; release_fdroid.sh defaults to `$(dirname "$ROOT")/fdroiddata`, or `FDROIDDATA=...`) | release_fdroid.sh step 4 |
| Android SDK             | /home/erweitert/android-sdk (must ALSO be exported as `ANDROID_HOME`, see below) | build_native_android.sh, build_glib_android.sh, release.sh (apksigner), release_fdroid.sh (apksigner) |
| NDK (pinned)            | /home/erweitert/android-sdk/ndk/28.2.13676358 (`NDK_VERSION` in build_native_android.sh == recipe `ndk:`) | native build |
| platform (compileSdk)   | /home/erweitert/android-sdk/platforms/android-36 (`compileSdk = 36` in gnubg-app/app/build.gradle.kts) | gradle |
| build-tools / apksigner | /home/erweitert/android-sdk/build-tools/<newest>/apksigner (found by `find "$ANDROID_HOME/build-tools" -name apksigner`) | release.sh, release_fdroid.sh |
| signing config          | /home/erweitert/gnubg-android/gnubg-app/keystore.properties (gitignored; `storeFile=` inside it names the .jks) | release.sh |
| release keystore        | /home/peter/.keys/gnubg-release.jks (the `storeFile=` line in keystore.properties, verified 2026-09-21; the ONE path legitimately under /home/peter -- it is the shell user's key, absolute, and must stay absolute) | release.sh |
| scratch                 | /home/erweitert/gnubg-android/tmp (never /tmp) | scripts |

`ANDROID_HOME` is the one thing the scripts do NOT default to
/home/erweitert: build_native_android.sh and build_glib_android.sh try
`/home/erweitert/android-sdk` as a last resort, but release.sh and
release_fdroid.sh find apksigner ONLY through `$ANDROID_HOME`
(or `$ANDROID_SDK_ROOT`). If it is unset in the shell that runs the
release, preflight dies with "apksigner not found under build-tools".
Every release block therefore begins by exporting it.

### The path check -- paste BEFORE any release, read every line

Expected values are printed from the pins in the tree, then the machine
is asked for what it has. Every `MISSING` or mismatch is a stop.

```
export ANDROID_HOME=/home/erweitert/android-sdk
export ANDROID_SDK_ROOT=/home/erweitert/android-sdk
cd /home/erweitert/gnubg-android
echo "== tree =="; pwd; git status --porcelain; git rev-parse --abbrev-ref HEAD; git log --oneline -1
echo "== pins (expected) =="
grep -n '^NDK_VERSION=' build_native_android.sh
grep -n 'compileSdk' gnubg-app/app/build.gradle.kts
grep -n 'GLIB_VERSION=\|PCRE2_VERSION=' build_glib_android.sh
grep distributionUrl gnubg-app/gradle/wrapper/gradle-wrapper.properties
grep -n 'ndk:' fdroid/com.clavierhaus.gnubg.yml
echo "== SDK on this machine (actual) =="
ls -d /home/erweitert/android-sdk                      || echo "MISSING: SDK"
ls /home/erweitert/android-sdk/ndk/                    || echo "MISSING: ndk/ (expect 28.2.13676358)"
ls /home/erweitert/android-sdk/platforms/              || echo "MISSING: platforms/ (expect android-36)"
find "$ANDROID_HOME/build-tools" -name apksigner | sort -V | tail -n1 || echo "MISSING: apksigner"
echo "== toolchain =="
javac -version; java -version 2>&1 | head -1
cmake --version | head -1; meson --version; ninja --version
nproc
echo "== signing =="
ls -l /home/erweitert/gnubg-android/gnubg-app/keystore.properties || echo "MISSING: keystore.properties"
KS="$(sed -n 's/^storeFile=//p' /home/erweitert/gnubg-android/gnubg-app/keystore.properties)"
echo "storeFile=$KS"; case "$KS" in ~*|\$HOME*) echo "STOP: storeFile uses ~ or \$HOME -- make it /home/erweitert/...";; esac
ls -l "$KS" || echo "MISSING: keystore file named by storeFile"
echo "== fdroiddata =="
ls -d /home/erweitert/fdroiddata/.git                  || echo "MISSING: /home/erweitert/fdroiddata clone"
git -C /home/erweitert/fdroiddata remote -v
git -C /home/erweitert/fdroiddata status --porcelain --untracked-files=no
echo "== auth =="
gh auth status
ssh -T git@gitlab.com 2>&1 | head -1
echo "== helpers =="
ls -l tools/syntax_check.sh tools/rollout_harness/run_tests.sh tools/verify_reproducible.sh tools/fdroid_recipe_append.py release.sh release_fdroid.sh
```

What a correct output looks like, line by line:
- tree: clean (`git status --porcelain` prints nothing), on `main`, at the
  head the assistant named in the pull box.
- ndk/ lists `28.2.13676358` and it equals both `NDK_VERSION=` and the
  recipe's `ndk:` line. platforms/ lists `android-36`.
- apksigner: one path printed under /home/erweitert/android-sdk/build-tools.
- javac and java both 21.x. meson must satisfy the pinned glib's
  `meson_version` (build_glib_android.sh's `meson setup` fails loudly at
  configure if it does not); cmake/ninja any current version (the bytes
  are pinned by us, see CLAUDE.md THE F-DROID BUILD CHECK).
- nproc >= `GNUBG_ROLLOUT_WORKERS` in jni-bridge/src/stubs.c (currently 1)
  or run_tests.sh refuses with exit 3.
- keystore.properties present; `storeFile` an absolute /home/erweitert path
  that `ls` finds. RELEASING.md's `~/gnubg-release.jks` is an example,
  not the truth -- the truth is the line in keystore.properties.
- fdroiddata: `.git` present; remotes `origin` (the gitlab.com fork,
  SSH) and `upstream` (https://gitlab.com/fdroid/fdroiddata.git --
  release_fdroid.sh adds it if absent); no tracked modifications beyond
  metadata/com.clavierhaus.gnubg.yml.
- `gh auth status` logged in as clavierhaus; the gitlab ssh line greets
  by name ("Welcome to GitLab, @...").

Only when every line reads right does the release start
(`./release_fdroid.sh --dry-run ...` first, then without `--dry-run`).
The maintainer runs it; the assistant never does.

Verified on the X1, 2026-09-21 (path check output): SDK at
/home/erweitert/android-sdk with ndk 27.0.12077973, 27.2.12479018,
28.2.13676358; platforms android-34..37.1; apksigner build-tools/36.0.0;
javac/java 21.0.7; cmake 4.3.0, meson 1.11.2, ninja 1.13.2; 12 cores;
fdroiddata origin git@gitlab.com:clavierhaus/gnubg-android.git + upstream;
gh logged in as clavierhaus (https); gitlab ssh OK.

## Environment (verified 2026-09-10)
- Maintainer: Fedora, 12 cores, gcc 15, Pixel 8 Pro (1344x2992 @ 480 dpi
  = 997x448 dp landscape, THE reference device), Android SDK at
  /home/erweitert/android-sdk, NDK 28.2.13676358 (pinned in
  build_native_android.sh; build_and_deploy.sh derives it from there).
- Assistant sandbox: ONE core (nproc = 1). Its rollout-harness runs prove
  the serial path only; never cite them as a determinism gate at N > 1.
- Kotlin gate (5 min to set up): openjdk-21-jdk (with javac), cmdline-tools
  at /opt/android-sdk, `yes | sdkmanager --licenses`,
  `echo sdk.dir=/opt/android-sdk > gnubg-app/local.properties` (delete
  before commit), then
  `cd gnubg-app && ANDROID_HOME=/opt/android-sdk ./gradlew --no-daemon :app:compileDebugKotlin`.
- C gates: `tools/syntax_check.sh` and `tools/rollout_harness/run_tests.sh`
  (needs libglib2.0-dev; compiles the port's engine subset in one gcc call).
- Upstream: git.savannah.gnu.org/git/gnubg.git ONLY (clone works
  anonymously; the GitLab URL does not). Vendoring base: b1b2772c
  (PROVENANCE.md). Next monthly check: 2026-10-01.

## State 2026-12-07 -- issue backlog in progress (CLAUDE.md, THE ISSUE LAW)
Released: 1.0.5 (2026-11-24, #23 point colours) and 1.0.6 (2026-12-03, #22
tutor freeze; tutor back to gnubg's semantics, a7d3eb7). #22 and #23 are
answered and closed.

On main, not yet built: b527df4 -- bar-entry arrows start at the bar (#15,
#16) and no Roll button on study boards (#16). The sandbox Kotlin gate did
not run; the maintainer's build is the first compile.

Scheduled task "gnubg-android: new issue alert" (hourly at :30, push to the
maintainer, report only) created 2026-12-03.

Open issues, as worked through on 2026-12-07 (replies drafted, none posted):
- #11: item 1 shipped in 1.0.3 (Edit after Analyse, c025a19); item 2
  (analysis history) deferred by the maintainer's own reply; item 3 is the
  arrow colours below. Reply drafted; close.
- #12: the posted reply (2026-09-21) promised a speed setting. Nothing is
  animated, so there is nothing to slow down: 1.0.3 shipped the move trace
  instead. Item 2 is the arrow colours below. Needs the maintainer's word on
  withdrawing the speed promise.
- #15: item 1 fixed in b527df4. Item 2 ("game locks when GNU gives up") was
  GNU's resignation offer hidden by the tutor panel -- the #22 mechanism,
  fixed in 1.0.6. Reply drafted; close once b527df4 ships.
- #16: items 3 and 5 fixed in b527df4. Item 2, arrows coloured by gnubg's
  skill bands, was promised in the #12 reply and is not built: the
  maintainer decides when, and how bands map to colours. Item 1 ("wrong
  placements from the third move") is not identifiable from the
  screenshots: ask the reporter for one ID and move number.
- #17: the app's default MET is already Kazaross XG2 (GameSettings
  metTable); "Zadeh (default)" in the list is gnubg's built-in fallback.
  OpenSage is another engine: outside a gnubg port. Which table upstream
  loads at startup is not in the vendored tree (gnubg.c is not vendored)
  and savannah was not reachable from the sandbox.
- #20: home board left or right. gnubg has a clockwise board layout of its
  own (boardpos.c, fClockwise); porting it is the maintainer's call.
- #21: item 2 shipped in 1.0.4. Item 1: Review reads gnubg's SGF only
  (CommandLoadMatch); the port has no import.c, so an XG file cannot open.
  Whether upstream imports XG's format is unverified (savannah unreachable).
- #8 (hypergammon, upstream): Valeriy sent his MET to Philippe (2026-12-06)
  and reported a formula error upstream; his 2026-11-10 request for the
  maintainer's help reaching the developers has no answer.

## State 2026-11-24 -- #23 fixed on main, not yet built
7623cd7 (issue #23): one triangle per point, odd points triangleB and even
points triangleA, which is what Ocean, Classic and Forest always rendered;
facingPointsOpposite removed; Monte Carlo and Chocolate have their two point
colours swapped, so every point matches the issue #19 reference images
(point 1 cream / orange). CHANGELOG [Unreleased] carries it. The sandbox
Kotlin gate did NOT run (Maven Central answered 429 on the dependency
download and the maintainer chose to build it himself), so his
`./build_and_deploy.sh --apk-only` is the first compile. No reply posted on
#23 yet.

## State 2026-11-09 -- 1.0.4 on main, release pending
main carries issues #14, #16, #18, #19, #21 and the facade verbs behind them.
CHANGELOG [Unreleased] is the 1.0.4 content and RELEASE_NOTES.md is already
written from it. The maintainer runs release_fdroid.sh; the assistant never does.

Maintainer rulings, 2026-11-09:
- 1.0.4 ships without a device pass and without tools/fidelity_gate, which
  CLAUDE.md requires of a release but which does not exist yet. Problems are
  left to surface in the tracker. The ruling was given for this release.
- XGIDs are drawn turned round to match XG; GNU BG IDs are left as they are.
- The System theme stays, although it draws the same as Ocean.

Still open: the monthly upstream checks of 2026-10-01 and 2026-11-01 have left
no trace; #15 and the main claim of #16 need the reporters' evidence; #21's
import needs its file type; tracker replies for #7, #11, #12 and #14 to #21.

## State at handover (2026-09-21)
main = see `git log --oneline -20`; everything below is merged and pushed.
Version in tree is 1.0.2 (code 102), released and verified reproducible
on F-Droid (recipe commit 0a28f12b6c51915636d0589f9509ca16891d8262).
[Unreleased] in CHANGELOG.md is the 1.0.3 content: issues #11, #12, #13.
release_fdroid.sh does the bump. The maintainer runs, on the X1, after
the path check above reads clean:

    export ANDROID_HOME=/home/erweitert/android-sdk
    export ANDROID_SDK_ROOT=/home/erweitert/android-sdk
    cd /home/erweitert/gnubg-android
    ./tools/syntax_check.sh
    ./tools/rollout_harness/run_tests.sh      # T1 at GNUBG_ROLLOUT_WORKERS; M1 informational
    ./build_and_deploy.sh --reconfigure       # C changed (new facade verb): full native rebuild
    ./release_fdroid.sh --dry-run --version 1.0.3 --summary "GNU's move traced on the board; Analyse: Edit the analysed position; opponent-on-roll boards drawn from the opponent's side"
    ./release_fdroid.sh --version 1.0.3 --summary "GNU's move traced on the board; Analyse: Edit the analysed position; opponent-on-roll boards drawn from the opponent's side"

Done 2026-09-21, three commits on main, C gate + compileDebugKotlin green:
- #12: gnubg_mobile_get_last_move (newest MOVE_NORMAL of plGame, anMove +
  fPlayer) -> Engine.getLastMove -> BoardState.engineLastMove, set at the
  projection only when the record is GNU's. Board.kt traces it in GNU's
  frame (display point 24-i, count board[i], bar = top half) until the
  player's first sub-move. There was never an animation; the trace is the
  answer to "the board jumped".
- #13: Analyse result now passes turn = onRoll (it passed none). Point
  numbers on STUDY boards (viewModel == null) count from the on-roll
  player's bear-off as gnubg's drawboard.c does by fRoll; dice were
  already on the on-roll side. Live board keeps the human's numbering.
- #11: Edit button in the Analyse result view -> beginEdit(), which seeds
  the editor from the result. The position was never locked; Back led to
  the paste view where Set up starts empty.

Done 2026-09-10/11 (1.0.2): ONE PICTURE (ScreenGrid.kt), upstream sync to
b1b2772c, serial rollout pool, reproducible release pipeline (release.sh
runs build_native_android.sh; two-worktree proof; apksigner
--alignment-preserved). Details in CHANGELOG 1.0.2 and git log.

## Open issues (tracker)
- #10: fixed in 1.0.2 -- reply drafted (close).
- #11, #12, #13: fixed on main, ship in 1.0.3. Replies drafted; the #12
  reply must say "GNU's move is traced on the board" -- NOT a speed
  setting (an earlier draft promised one; nothing of the kind was built).
- #8 hypergammon: upstream question (bug-gnubg thread 2026-09-10); tag
  `upstream`, stays open.
- #4 (undo after both dice): feature, queued.

## Opening book (BackgammonDB) -- state 2026-09-26
- Book: github.com/chalkstreamdev/bgdb-opening-book, data CC-BY-4.0, code
  GPL-3, gnubg 1.08.003 3-ply, 4.2M entries, per-context files (~9 KB at
  depth 1). Its reader gates on the `gnubg --version` string (reader.py:51).
- Delivery idea (maintainer): a separate data APK on F-Droid, no network in
  CBG. F-Droid policy has no rule against free data assets; `srclibs:` is
  the pinned-git route. Depth 1+2 subset is tens of MB.
- tools/book_conformance: host harness + check.py, the agreement gate.
  FINDING, PINPOINTED the same evening (README, "Pinpointed"): the
  divergence is gnubg's own SIMD sigmoid choosing the hardware reciprocal
  approximation under -ffast-math (neuralnetsse.c:204-226); upstream's
  configure always adds -ffast-math, our CMake build does not, so the
  device computes the exact division. Same source, one flag, two of
  gnubg's own branches; ~1e-4 in net outputs, up to ~3e-3 in n-ply
  cubeful after pruning flips. NEON has its own pair of branches that
  upstream admits do not match x86 (their TODO). RULING NEEDED: which
  branch the port ships (exact division = deterministic and identical
  across host/x86/ARM in our runs; rcp = what every desktop gnubg runs),
  and the fidelity gate's epsilon, which is the measured spread between
  upstream's own builds, not zero.
- The version-string gate is the wrong gate: Zadeh vs Kazaross moved every
  equity by 0.010 under the same string. Argument for a fingerprint /
  agreement gate, to be made to the author from strength, after our fix.

## Queued next, in order (maintainer ruling 2026-09-26, 23:07)
1. Phase 0 -- the add-on package on F-Droid, end to end, FIRST: it is the
   long pole (a new package, its own review, hurdles that take time), and
   the reddit reply is worth less with every day it precedes the thing it
   promises. Started 2026-09-26 23:10. (docs/OPENING_BOOK.md section 3):
   a. measure subset sizes (depth 1 all contexts; depth 2 to 15-away;
      depth 3 to 5-away + money) -> table for the maintainer's choice;
   b. repository clavierhaus/cbg-opening-book: minimal Android project
      com.clavierhaus.gnubg.book (About activity only, no permissions),
      subset SQLite in assets, tools/subset.py against the upstream
      release's SHA256SUMS, PROVENANCE.md, fastlane, CHANGELOG, fdroid/
      reference recipe, COPYING + DATA-LICENSE, docs/FDROID_SUBMISSION.md
      with the reviewer answers (data-only add-on precedent, rebuildable
      from a CC-BY release + GPL generator + gnubg, tracked data not a
      binary);
   c. reproducibility: verify_reproducible.sh unchanged; AllowedAPKSigningKeys
      = the release key; release.sh signs proven bytes only;
   d. release_fdroid.sh gains a --project parameter (repo root, app id,
      recipe path) -- parametrise, never rewrite (F-DROID BUILD CHECK);
   e. first-release path: recipe seeded from fdroid/, fork branch, CI,
      merge request with the reviewer notes; the maintainer runs it;
   f. acceptance: published on f-droid.org, F-Droid's build byte-identical
      to our proof, installs beside CBG Pro 1.0.3 on the Pixel with neither
      app noticing the other.
2. r/backgammon reply -- the maintainer posts it (draft in the claude.ai
   project, private) once the package is real. No link, no version, no
   "release".
3. tools/fidelity_gate per CLAUDE.md (reference = upstream autotools build,
   fast-math off, on the X1; seeded self-play sampler; device via adb).
   Engine work, independent of 2; not a blocker for 2, a blocker for 2.0.
4. 2.0.0 per docs/OPENING_BOOK.md phases: reader + Learn trainer, coach/
   analyse book rows + Verify, score table, reply drill, career opening
   stats, About honesty line. Then the follow-up post in his thread.
5. Tracker replies #10-#13 (drafted; #12 says "move trace", never "speed").
6. 2026-10-01: monthly upstream check against b1b2772c.
7. 1.1 WithLocking family (MULTICORE_ANALYSIS.md), issue #4 undo replay.

## Conventions that kept this working (see CLAUDE.md for the binding form)
- Read every file/symbol before asserting anything about it.
- Never speculate: reproduce, instrument, read the failing output. When the
  sandbox cannot reproduce (one core), say so and hand the maintainer a
  self-labelling measurement block; ask for its WHOLE output.
- `git status --porcelain` before any stash/checkout dance on his tree.
- A `grep -c` that finds nothing exits 1 and breaks an `&&` chain.
