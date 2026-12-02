# Test suite — current state

Rewritten in full at the end of every shift. Keep the six headings below, in this order,
even when a section is empty. Every statement carries a number, a filename or a date.
Four sentences per section, six for What's in progress. Anything needing more technical
detail than two sentences goes in a `FINDINGS/` file and gets one plain sentence here
pointing at it.

Last updated: 2026-12-02, by the seventy-seventh cloud shift running to take no row and run no suite.

## Where it stands

Twenty-six suites and 1,201 assertions, of which 1,197 passed in 4 minutes 19 seconds on a cloud
runner on 2026-09-16 — still the most recent full run, with the per-suite table beside the baseline
of 2026-09-10 in `FINDINGS/2026-09-16-week-one-review.md`. The four failures are `lexicon`'s
spellcheck assertion and three page-count or layout assertions, one in `pagination` and two in
`live`, which fail wherever Liberation Serif substitutes for Times New Roman, and the baseline of
2026-09-10, 17 of 21 suites and 867 assertions, is still the only development-machine number and is
what 1B reruns against. Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16,
confirmed on 2026-12-02 by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`, which is still the form every later firing should use for the
reason in `FINDINGS/2026-11-08-shallow-clone-history.md`; after unshallowing the history is 112
commits from the root, with `da85a6b` 78 back and `3e416c5` 97. `FINDINGS/` now holds thirty-one
files, one added on 2026-12-02: the seven of 2026-09-10 to 2026-09-16, one of 2026-11-06, two of
2026-11-07, and one each of 2026-11-08, 2026-11-09, 2026-11-10, 2026-11-12, 2026-11-13, 2026-11-14,
2026-11-15, 2026-11-17, 2026-11-18, 2026-11-19, 2026-11-22, 2026-11-23, 2026-11-24, 2026-11-25,
2026-11-26, 2026-11-27, 2026-11-28, 2026-11-29, 2026-11-30, 2026-12-01 and 2026-12-02.

## What happened last shift

The cloud firing of 2026-12-02 took no row, the seventy-seventh firing running to skip: this file
named 1B, which `TEST-SHIFT.md` lists as local, and `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 —
its table unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`, so it
appended `## 2026-12-02 — cloud shift, skipped` to `TEST-LOG.md` naming 1B as the blocking row, wrote
one findings file, rewrote this file, committed and pushed, with the checkout otherwise read only and
no install, no build and no suite run. It wrote `FINDINGS/2026-12-02-sixth-image-interval-eight.md`,
whose first reading is that the container image moved to a sixth: the pack read before unshallowing
is `pack-acd193b1…` at 20,632,188 bytes dated 2026-12-02 02:08:31 against the recorded
`pack-2f686ef4…` at 20,592,486 bytes dated 2026-11-24 02:08:57, so the fifth image's run closes at
eight firings and the fifth interval between moves is exactly eight days rather than the "at least
eight" of 2026-12-01, making the six intervals five, five, one, five and eight, the first longer than
five and the longest run any image has served, with all six build times falling between 02:08:22 and
02:09:07 and the fifth byte delta 39,702 over eight commits, or 4,963 each, the highest of the five.
Its second reading is that all six image moves arrived with a gap of 0 and all nineteen other
readings since 2026-11-08 found the image behind, which follows from the top-up mechanism of
`FINDINGS/2026-11-14-provisioning-top-up.md` rather than being a new rule — an image built at about
02:08 holds the tip the routine pushed at about 02:13 the day before — so a firing has a second
indicator for a move that has agreed with the pack signature twenty-five times out of twenty-five,
on the precondition that the routine's daily push is the only push to `main`. The arrival was the
attached shape for the first time since 2026-11-24, after seven detached arrivals running, so the
fetch, checkout and `--ff-only` merge were a no-op, zero loose objects were read at a gap of 0 as
`4n + 2k` requires, and this firing's provisioning wrote nothing inside `.git`. It sent no
notification, the thirteenth falling due on 2026-12-08, and repeated the 2026-10-12 check that the
repository holds zero issues and zero pull requests, the fifty-second date that check has been made
and still no answer arriving through the repository by any route.

## What's in progress

Shift 1B is still next and still local, deferred eighty-three times over 2026-09-11 to 2026-12-02 —
six firings that took a substitute cloud row and seventy-seven that skipped. Its brief is three parts
of work for the machine: rerun `polish` and `searchui` to sort timing from regression, two concurrent
`--no-prepare` runs to prove the dynamic port fix, and record a second `bookrender` duration against
the 420.3 seconds of 2026-09-10 — part 3, the structure suite's stale header, reduces to three
clauses named in `FINDINGS/2026-11-07-structure-header.md`, and part 5, the mangled-path folder, to
deleting the folder and quoting the target per `FINDINGS/2026-11-06-mangled-path-folder.md`. It
answers three questions rather than one, because 2026-09-16 returned `polish` 114 of 114, `searchui`
96 of 96 and `bookrender` at 4.0 seconds on a different machine. Seven rows are outstanding and all
seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with the flake half of 7A, so nothing in this
workbook is cloud-capable any more and every firing after 2026-12-02 skips the same way until the
local rows are run or week two is planned with cloud-capable rows in it. Week two is unplanned
seventy-seven days past the end of week one, and three of the four groups of questions below would
change what a test asserts, so they are worth answering before it is planned. The timing gap held for
the eighty-first shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against
17.0, and `bookrender` 4.0 against 420.3.

## What's waiting on Jack

Whether the daily cloud routine should keep firing, now that 2026-09-17 through 2026-12-02 have
each appended a skip entry and, on twenty-two dates out of seventy-seven, twenty-four findings files,
which is the only outcome available to it until week two is planned or the local rows are run; twelve
notifications have carried this question, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06,
2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10, 2026-11-17, 2026-11-24 and 2026-12-01,
all twelve went unanswered, no issue or pull request carries an answer either, and the
thirteenth falls due on 2026-12-08. Whether `documentImageStore.deleteImage` should ever be called,
since it is exported with no caller anywhere in `src/` and a manuscript image outlives both its
removal from the text and its document's deletion while the Story Bible side cleans up on all three
paths, traced in `FINDINGS/2026-09-15-reference-rot.md`; whether front matter should sit before or
after the table of contents in compiled plain text and Markdown, since PDF and docx put it before,
traced in `FINDINGS/2026-09-14-compile-structure.md`; whether `mentionStore` should extract a
document's text the way `searchIndex` does, since the difference makes a character named just after a
chapter heading invisible to detection, demonstrated in
`FINDINGS/2026-09-13-fixture-generator.md`; and whether `duplicateNode` and `deleteNode` should write
the binder on the other side of the document content they copy or remove, traced in
`FINDINGS/2026-09-12-binder-part-two.md` and compounded by 6B's finding that `binder:delete` cascades
into comments and mentions after the binder is already written. Whether the fifteen stores without
the `loadFailed` guard should refuse to write when their file cannot be read, listed store by store
in `FINDINGS/2026-09-11-filesystem-part-one.md`, whether the eight polish failures of 2026-09-10
should be fixed if 1B confirms them, which is a renderer change and needs visual confirmation,
whether `pagination` and `live` should hold page-count and layout assertions at all, since three of
them fail on any machine without Times New Roman and `TESTING-PLAN.md`'s font constraint says nothing
may assert them, and whether `scripts/make-demo-project.mjs` should reject a relative target outright,
a one-line main-process change that could carry a test beside it, raised in
`FINDINGS/2026-11-06-mangled-path-folder.md`. Nothing new was added to this list on 2026-12-02, which
is the twenty-seventh date running that nothing was: the two things the firing learned are a sixth
image closing the fifth interval at eight days and a gap-0 reading that every image move shares,
neither of which changes a test or needs a decision.

## What's been ruled out

Windows Task Scheduler and headless `claude -p` as the scheduling mechanism, replaced by
Claude Code Routines, whose definition is now `TEST-ROUTINE.md`. Pixel-diff comparison for
compile output and any page-count or layout assertion outside Times New Roman on the development
machine, since that is the one unbundled font; relaxing or retuning the three assertions that
fail for that reason is ruled out with it. Committing the Scrivener corpus, which is git-ignored
apart from its README, and storing generated fixture projects, which the generator replaces;
substituting any older commit for `da85a6b` in the `src`/`tests` diff, since the shallow boundary
advances past every such commit in turn and the fix is `git fetch --unshallow origin main`
instead; and reconstructing `FINDINGS/2026-09-09-headless-viability.md`, which earlier entries
cite but which was never written. Predicting the arrival gap at all, whether by adding one per day,
by adding the previous firing's push count or by counting from the previous firing at all, since
the gap is the commits pushed since the container image was taken and the image's date moves
without notice — it was 0 on 2026-11-13, 1 on 2026-11-14, 2 on 2026-11-15, 3 on 2026-11-16, 4 on
2026-11-17, 0 on both 2026-11-18 and 2026-11-19 when the image moved each time, 1, 2, 3 and 4 on
2026-11-20 through 2026-11-23 as it held four times, 0 again on 2026-11-24 when it moved, 1
through 7 on 2026-11-25 through 2026-12-01 as it held seven times, and 0 again on 2026-12-02 when it
moved a sixth time, read with `git rev-list --count main..origin/main` after a fetch, per
`FINDINGS/2026-11-15-image-held.md` and
`FINDINGS/2026-11-19-image-moved-after-one-firing.md`; predicting when the image next moves is ruled
out with it, the five intervals between the six known moves being five, five, one, five and eight,
so a five-day rule must not be rediscovered from the first four and no upper bound may be taken from
them either, 2026-11-29 having been the first reading to contradict a five-day rule directly rather
than by an outlier and 2026-12-02 the date that closed the interval at eight, per
`FINDINGS/2026-11-29-sixth-firing-gap-five.md` and
`FINDINGS/2026-12-02-sixth-image-interval-eight.md`. Reading the pack's byte delta as a per-commit
cost is ruled out with that, the series neither falling nor holding across five readings — 4,461,
3,134, 3,402, 2,590 and now 4,963 bytes a commit, the fifth the highest of the five, in
`FINDINGS/2026-11-24-fifth-image.md` and `FINDINGS/2026-12-02-sixth-image-interval-eight.md`;
reading the firing-to-firing spacing of the provisioning write as fixed is ruled out with it, three
consecutive pairs differing by 86,400, 86,435 and 86,407 seconds, and a gap-0 date adds no value to
that series because provisioning writes nothing inside `.git` there. The second of the two readings
the 2026-11-19 file left open was ruled out on 2026-11-25, that provisioning clones the repository
afresh each session and every pack date is therefore a clone time: the depth-50 fetch line in
`.git/logs/refs/remotes/origin/main` was stamped at the pack's own second, 604,804 seconds before
the 2026-12-01 provisioning write, so the clone is the image build's and pack date is build time, in
`FINDINGS/2026-11-25-pack-predates-firing.md`. Expecting a firing's own writes inside `.git` to
reach the next one stays ruled out, every entry in all three files under `.git/logs` on every date
from 2026-11-08 to 2026-12-02 having come from either the image's build or that firing's own
provisioning. Also ruled out is reading six objects per commit as the top-up rule, and with it
reading the gap alone as the count: the objects are the closure of the commits pushed since the image
was taken and a commit's share is whatever that commit touched, which is four for a commit that
writes no findings file and none at all at a gap of 0, demonstrated in
`FINDINGS/2026-11-17-image-fifth-firing.md`, settled by arithmetic on 2026-11-21 at a gap of 2 where
ten were read, predicted ahead of the count on 2026-11-22 at a gap of 3 where the rule gave 14
against the 18 six-per-commit predicts, and shown to be independent of the gap by three readings at
a gap of 4 that all differ — 22 on 2026-11-17, 20 on 2026-11-23 and 24 on 2026-11-28, spanning the
full 16-to-24 range the rule allows there — in
`FINDINGS/2026-11-23-same-gap-different-count.md` and
`FINDINGS/2026-11-28-gap-four-third-count.md`. The gap alone is now beyond reach at four of the eight
gaps seen, the others being 0, which can only give zero, and 5, 6 and 7, read once each; the rule's
closed form for the two commit shapes the routine produces is `objects = 4n + 2k` for a gap `n` and
`k` commits adding a findings file, which fits all thirteen counts read to date and is a restatement
of the share rule rather than a new rule, holding only while every commit in the range touches that
same set of paths. Reading an agreement between the two rules as evidence for either is ruled out:
six-per-commit is the special case `k = n`, and all six agreements — 2026-11-26, 2026-11-27,
2026-11-28, 2026-11-29, 2026-11-30 and 2026-12-01, in
`FINDINGS/2026-11-26-gap-two-twelve-objects.md`,
`FINDINGS/2026-11-27-gap-three-eighteen-objects.md`,
`FINDINGS/2026-11-28-gap-four-third-count.md`,
`FINDINGS/2026-11-29-sixth-firing-gap-five.md`,
`FINDINGS/2026-11-30-gap-six-thirty-six-objects.md` and
`FINDINGS/2026-12-01-gap-seven-forty-two-objects.md` — fell on gaps whose commits were all of that
one shape, which is the case six-per-commit was built from, so only a gap holding commits of at least
two shapes can separate them, and a run of agreements follows from the routine producing one commit
shape a day rather than from the rules converging.

## What's next

A cloud shift firing next has no row to take: it should confirm from `TEST-WORKBOOK.md` that 2A, 2B,
3A, 4A, 6B and 7A's review half are still the only cloud-capable rows and still done, append a skip
entry naming 1B, commit, push and stop, rather than improvise a row — that is the seventy-eighth
such firing, and the seventy-seven before it are in `TEST-LOG.md` under 2026-09-17 through
2026-12-02. The thirteenth notification falls due on 2026-12-08, under the weekly condition the
2026-09-23 entry set, so a firing on that date sends it and it carries the routine question alone; a
firing on any other date sends nothing unless something changes in the repository from outside the
routine, and a findings file, a confirmation or a reading of its own container that the firing takes
itself is its own output and does not meet that condition, which is the reasoning 2026-11-06 through
2026-12-02 all recorded. On arrival it should run `git rev-parse --abbrev-ref HEAD` and
`git status --short` before anything else and expect a clean tree, but it should read the arrival
shape rather than assume one: two shapes recur and one mechanism explains both, now tested at gaps of
0 through 7 — provisioning tops the working tree up to the remote tip and leaves the branch refs at
the image's commit, so `HEAD` arrives detached at the tip with `main` stale when the image is behind,
as on 2026-11-09 through 2026-11-12 at `57dcd3f`, on 2026-11-14 through 2026-11-17 at `4245f99`, on
2026-11-20 through 2026-11-23 at `a2f1d46` and on 2026-11-25 through 2026-12-01 at `31b7095`, and
attached with a gap of 0, zero loose objects and two lines in `.git/logs/HEAD` when the image is
already current, as on 2026-11-13, 2026-11-18, 2026-11-19 and 2026-11-24 at `31b7095` and on
2026-12-02 at `198d8fe`, the shape tally being four gap-0 in twenty-four readings counted from
2026-11-13 where the vocabulary began and six in twenty-five counted from 2026-11-08, whose own log
entry records the attached shape, per `FINDINGS/2026-12-02-sixth-image-interval-eight.md`; it should
read several refs with `git show-ref`, or one `git rev-parse` call per revision, rather than pass
`HEAD main origin/main` to a single `git rev-parse --short`, which takes exactly one revision and
fails with `fatal: Needed a single revision` while printing nothing, on git 2.43.0 and regardless of
whether `HEAD` is detached, tested both ways on 2026-11-23. The sequence `git fetch origin main`,
`git checkout main`, `git merge --ff-only origin/main` is correct under both and was a no-op on
2026-12-02 as on the four earlier gap-0 dates and a rescue on 2026-11-20 through 2026-12-01, the
fetch first being what makes the checkout's revert to the image's commit harmless; the gap is read
with `git rev-list --count main..origin/main` after the fetch rather than predicted, and once the gap
and each commit's path list are known the loose-object count follows from the share rule in its
closed form `4n + 2k`, where `k` is read from the commits with `git diff-tree -r --name-status` and
is not derivable from the gap, per `FINDINGS/2026-11-28-gap-four-third-count.md`. Whether the image
has moved is read from the pack's name, byte count and date together and read before unshallowing,
since the unshallow writes a pack of its own — on 2026-12-02 `pack-2d9dd833…` at 798,926 bytes — and
the current image's signature is `pack-acd193b18ed577fd357cd67854506c46bfe0509d` at 20,632,188 bytes
dated 2026-12-02 02:08:31, the sixth image and one firing old; a pack whose name and byte count match
that signature means the image held and one that differs means it moved, with no further check
needed, a pack date being a build time per `FINDINGS/2026-11-25-pack-predates-firing.md`, and a gap
of 0 is a second indicator that has agreed with the signature on all twenty-five readings while the
routine's daily push stays the only push to `main`. It should still expect the cloud section's
`git pull --rebase origin main` to refuse while its own writes are unstaged, the working order being
add, commit, rebase, push, as the 2026-11-11 through 2026-12-02 log entries all record, and before
any comparison to a commit older than fifty back, `da85a6b` and `3e416c5` included, it should run
`git rev-parse --is-shallow-repository` and, if true, `git fetch --unshallow origin main`, which
touches nothing on the remote and was needed again on 2026-12-02. On the development machine the
queue is 1B first, then 3B, 4B, 5A, 5B, 6A, 7B and 7A's flake half, and row 4B's brief is unchanged
— PDF under Electron with the same assertions via outline entries, compile index written last, and
the font-resolution check made able to fail, for which 2026-09-16 is the demonstration, having
reported `Times New Roman` as resolved on a machine where `fc-match` returns
`LiberationSerif-Regular.ttf` — while any cloud shift that does get a row should follow
`TEST-ROUTINE.md`'s five pre-flight steps, of which `git checkout package-lock.json` after install
and `node -e "require('electron')"` were both needed again on 2026-09-16, and `npm run build`, which
takes about a second, is what unlocks `search`, `rank` and `lexicon`; it will find `xvfb-run` at
`/usr/bin/xvfb-run`, Node v22.23.5 on the sixth image as on the third, fourth and fifth, and
`node_modules/`, `out/` and `test-results/` all absent, as on 2026-12-02.
