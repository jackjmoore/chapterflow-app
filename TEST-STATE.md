# Test suite — current state

Rewritten in full at the end of every shift. Keep the six headings below, in this order,
even when a section is empty. Every statement carries a number, a filename or a date.
Four sentences per section, six for What's in progress. Anything needing more technical
detail than two sentences goes in a `FINDINGS/` file and gets one plain sentence here
pointing at it.

Last updated: 2026-12-12, by the eighty-seventh cloud shift running to take no row and run no suite.

## Where it stands

Twenty-six suites and 1,201 assertions, of which 1,197 passed in 4 minutes 19 seconds on a cloud
runner on 2026-09-16 — still the most recent full run, with the per-suite table beside the baseline
of 2026-09-10 in `FINDINGS/2026-09-16-week-one-review.md`. The four failures are `lexicon`'s
spellcheck assertion and three page-count or layout assertions, one in `pagination` and two in
`live`, which fail wherever Liberation Serif substitutes for Times New Roman, and the baseline of
2026-09-10, 17 of 21 suites and 867 assertions, is still the only development-machine number and is
what 1B reruns against. Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16,
confirmed on 2026-12-12 by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`, which is still the form every later firing should use for the
reason in `FINDINGS/2026-11-08-shallow-clone-history.md`; after unshallowing the history is 122
commits from the root, with `da85a6b` 88 back and `3e416c5` 107. `FINDINGS/` holds forty files,
one added on 2026-12-12, and the four groups of questions under "What's waiting on Jack" are each
traced in one of them.

## What happened last shift

The cloud firing of 2026-12-12 took no row, the eighty-seventh firing running to skip: this file
named 1B, which `TEST-SHIFT.md` lists as local, and `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 —
its table unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`, so it
appended `## 2026-12-12 — cloud shift, skipped` to `TEST-LOG.md` naming 1B as the blocking row,
rewrote this file, committed and pushed, with the checkout otherwise read only and no install, no
build and no suite run. The container image moved to an eleventh, the pack read before unshallowing
being `pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` at 20,738,067 bytes against the tenth's
`pack-193715c07f6f4a88d5810d60da9ba0e6b4519b9f` at 20,652,074, differing in name, which settles it
alone; the eleventh image sits at `f258ffc`, three commits past `9dba30b`, so interval ten closes at
three days and the ten closed intervals now read 5, 5, 1, 5, 8, 2, 1, 3, 1 and 3, with interval
eleven open at zero or more. The arrival was the attached, image-current shape — `HEAD` on `main`,
`main` and `origin/main` both at `f258ffc`, a clean tree, zero loose objects, two lines in
`.git/logs/HEAD`, a gap of 0 and the rescue sequence a no-op — the eleventh such reading in
thirty-five since 2026-11-08 against twenty-four detached, and at a gap of 0 the share rule `4n + 2k`
and six-per-commit both give the 0 that was read, the sixteenth agreement and the sixteenth to
separate nothing. The one new result is a build-to-build span below a whole number of days: the
eleventh image's pack date of 1797041263 less the tenth's 1796782070 is 259,193 seconds, 7 short of
3 × 86,400, so the four readings of that kind run 86,402, 259,200, 86,406 and 259,193 — two above a
whole day, one exact and one below — the earlier "exact or a few seconds above" was a property of
three readings and not of the kind, no floor at a multiple of 86,400 survives, and the exactness of
the 259,200 now reads as coincidence on four numbers and is provisional, in
`FINDINGS/2026-12-12-eleventh-image-span-below-whole-day.md`. Neither timing series gained a
reading: the provisioning series stays at five, 86,400, 86,435, 86,407, 86,394 and 86,405 seconds,
because a gap of 0 writes nothing inside `.git` beyond the clone, and the build-to-provisioning kind
stays at the one reading of 172,801 seconds even though the image moved, since at a gap of 0 the pack
date is both this firing's clone time and the image's build time and the span is 0 by construction —
correcting yesterday's wording, a change of image is necessary and not sufficient for that kind. It
sent no notification, the fourteenth falling due on 2026-12-15, and repeated the 2026-10-12 check for
the sixty-second date, finding zero issues, zero pull requests and `main` as the only branch.

## What's in progress

Shift 1B is still next and still local, deferred ninety-three times over 2026-09-11 to 2026-12-12 —
six firings that took a substitute cloud row and eighty-seven that skipped. Its brief is three parts
of work for the machine: rerun `polish` and `searchui` to sort timing from regression, two concurrent
`--no-prepare` runs to prove the dynamic port fix, and record a second `bookrender` duration against
the 420.3 seconds of 2026-09-10 — part 3, the structure suite's stale header, reduces to three
clauses named in `FINDINGS/2026-11-07-structure-header.md`, and part 5, the mangled-path folder, to
deleting the folder and quoting the target per
`FINDINGS/2026-11-06-mangled-path-folder.md`. It answers three questions rather than one, because
2026-09-16 returned `polish` 114 of 114, `searchui` 96 of 96 and `bookrender` at 4.0 seconds on a
different machine. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B
— along with the flake half of 7A, so nothing in this workbook is cloud-capable any more and every
firing after 2026-12-12 skips the same way until the local rows are run or week two is planned with
cloud-capable rows in it. Week two is unplanned eighty-seven days past the end of week one, and three
of the four groups of questions below would change what a test asserts, so they are worth answering
before it is planned. The timing gap held for the ninety-first shift running: `structure`
0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

## What's waiting on Jack

Whether the daily cloud routine should keep firing, now that 2026-09-17 through 2026-12-12 have
each appended a skip entry and, on thirty-two dates out of eighty-seven, thirty-three findings files,
which is the only outcome available to it until week two is planned or the local rows are run;
thirteen notifications have carried this question, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06,
2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10, 2026-11-17, 2026-11-24, 2026-12-01 and
2026-12-08, all thirteen are unanswered, no issue or pull request carries an answer either, and the
fourteenth falls due on 2026-12-15. Whether `documentImageStore.deleteImage` should ever be called,
since it is exported with no caller anywhere in `src/` and a manuscript image outlives both its
removal from the text and its document's deletion while the Story Bible side cleans up on all three
paths, traced in `FINDINGS/2026-09-15-reference-rot.md`; whether front matter should sit before or
after the table of contents in compiled plain text and Markdown, since PDF and docx put it before,
traced in `FINDINGS/2026-09-14-compile-structure.md`; whether `mentionStore` should extract a
document's text the way `searchIndex` does, since the difference makes a character named just after
a chapter heading invisible to detection, demonstrated in
`FINDINGS/2026-09-13-fixture-generator.md`; and whether `duplicateNode` and `deleteNode` should
write the binder on the other side of the document content they copy or remove, traced in
`FINDINGS/2026-09-12-binder-part-two.md` and compounded by 6B's finding that `binder:delete`
cascades into comments and mentions after the binder is already written. Whether the fifteen stores
without the `loadFailed` guard should refuse to write when their file cannot be read, listed store
by store in `FINDINGS/2026-09-11-filesystem-part-one.md`, whether the eight polish failures of
2026-09-10 should be fixed if 1B confirms them, which is a renderer change and needs visual
confirmation, whether `pagination` and `live` should hold page-count and layout assertions at all,
since three of them fail on any machine without Times New Roman and `TESTING-PLAN.md`'s font
constraint says nothing may assert them, and whether `scripts/make-demo-project.mjs` should reject a
relative target outright, a one-line main-process change that could carry a test beside it, raised
in `FINDINGS/2026-11-06-mangled-path-folder.md`. Nothing new was added to this list on 2026-12-12,
which is the thirty-seventh date running that nothing was: everything the firing learned was a
reading of its own container, and none of it changes a test or needs a decision.

## What's been ruled out

Windows Task Scheduler and headless `claude -p` as the scheduling mechanism, replaced by
Claude Code Routines, whose definition is now `TEST-ROUTINE.md`; pixel-diff comparison for compile
output and any page-count or layout assertion outside Times New Roman on the development machine,
since that is the one unbundled font, with relaxing or retuning the three assertions that fail for
that reason ruled out alongside; committing the Scrivener corpus, which is git-ignored apart from
its README, and storing generated fixture projects, which the generator replaces; substituting any
older commit for `da85a6b` in the `src`/`tests` diff, since the shallow boundary advances past every
such commit in turn and the fix is `git fetch --unshallow origin main` instead; and reconstructing
`FINDINGS/2026-09-09-headless-viability.md`, which earlier entries cite but which was never written.
Predicting the arrival gap is ruled out, whether by adding one per day, by adding the previous
firing's push count or by counting from the previous firing at all, the gap being the commits pushed
since the image was taken while the image's date moves without notice, read with
`git rev-list --count main..origin/main` after a fetch per `FINDINGS/2026-11-15-image-held.md` and
`FINDINGS/2026-11-19-image-moved-after-one-firing.md`; predicting when the image next moves is ruled
out with it, the ten closed intervals between the eleven known images reading 5, 5, 1, 5, 8, 2, 1, 3,
1 and 3 with interval eleven open at zero days or more, so no five-day rule may be rediscovered from
the first four, no upper bound taken from the ten, no floor from the two readings of 1, no length
discounted for being absent from the series, which is the mistake 2026-12-08 made, and no length
credited for recurring, which is the matching error the third reading of 1 invited and the second
reading of 3 invites again, in `FINDINGS/2026-12-12-eleventh-image-span-below-whole-day.md`,
`FINDINGS/2026-12-10-tenth-image-held.md`, `FINDINGS/2026-12-09-tenth-image-pack-shrank.md` and
`FINDINGS/2026-12-08-ninth-image-interval-three.md` along with
`FINDINGS/2026-11-29-sixth-firing-gap-five.md`,
`FINDINGS/2026-12-02-sixth-image-interval-eight.md`,
`FINDINGS/2026-12-04-seventh-image-interval-two.md` and
`FINDINGS/2026-12-05-eighth-image-interval-one.md`. Reading a pack's date as part of the image
signature is ruled out, the signature being name and byte count together, and reading the byte count
as ordered at all is ruled out with it, the tenth image's pack being 13,185 bytes smaller than the
ninth's over one added commit and the eleventh's 85,993 larger than the tenth's over three, so a
count may not order two images and a count close to one already recorded is no evidence the image
held, the name settling that alone; reading the pack byte delta as a per-commit cost is ruled out
with that, ten readings of 4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685, 5,004, −13,185 and 28,664
bytes a commit neither falling nor holding nor keeping a sign, and the unshallow pack's own 845-byte
shrink over a history one commit longer on 2026-12-12 adding nothing to it, in
`FINDINGS/2026-12-09-tenth-image-pack-shrank.md` and `FINDINGS/2026-11-24-fifth-image.md`; the
unshallow pack's own name changing while the image holds is expected, that pack being built from the
tip, as 2026-12-11 read. Settling which of a transcription slip or a byte-identical rebuild produced
the eighth image's 1796436466 on 2026-12-05 against 1796436464 on 2026-12-06 and 2026-12-07 is beyond
reach entirely, that pack being gone from any container the routine sees, with the slip still the
plainer reading on simplicity alone, in
`FINDINGS/2026-12-06-eighth-image-held-pack-date.md`,
`FINDINGS/2026-12-07-eighth-image-held-twice.md` and
`FINDINGS/2026-12-08-ninth-image-interval-three.md`. Reading the firing-to-firing spacing of the
provisioning write as fixed is ruled out, five pairs reading 86,400, 86,435, 86,407, 86,394 and
86,405 seconds, all distinct, spanning 41 seconds and bracketing 86,400 on both sides, and supporting
no replacement rule either, in `FINDINGS/2026-12-07-eighth-image-held-twice.md` and
`FINDINGS/2026-12-11-build-span-not-independent.md`; a gap-0 date adds no value to that series
because provisioning writes nothing inside `.git` there, so a span across or into such a date is not
a pair and must not be halved into one. Reading the build-to-build span as sitting at or above a
whole number of days is ruled out as of 2026-12-12, the four readings being 86,402, 259,200, 86,406
and 259,193 seconds — two above, one exact and one 7 seconds below — so no floor at a multiple of
86,400 survives and the exactness of the 259,200 reads as coincidence rather than a scheduling grid,
provisionally on four numbers, in `FINDINGS/2026-12-12-eleventh-image-span-below-whole-day.md`.
Accumulating build-to-provisioning spans while an image holds is ruled out as a way to give that kind
a second reading: both endpoints share the image's build time, so the difference between two such
spans is the provisioning pair between them — 86,396 plus 86,405 equals the 172,801 read on
2026-12-11 — and a series of them is the provisioning series with one unmeasured constant added to
every term, in `FINDINGS/2026-12-11-build-span-not-independent.md`; a change of image is necessary
and not sufficient to give the kind a second reading, since at a gap of 0 the pack date is the clone
time and the build time at once and the span is 0 by construction, so the kind needs an image-behind
arrival and stayed at one reading on 2026-12-12 although the image moved. The nearness of 86,396 or
172,801 to a multiple of 86,400 is the nearness of that pair to 86,400 and is no evidence the two
kinds measure the same thing. That provisioning clones the repository afresh each session, every pack
date therefore being a clone time and an image's build time, was settled on 2026-11-25 in
`FINDINGS/2026-11-25-pack-predates-firing.md` and held again on 2026-12-12, where all three lines
across the three files under `.git/logs` carried the pack's own second of 1797041263, there being no
top-up line at a gap of 0; expecting a firing's own writes inside `.git` to reach the next one stays
ruled out on every date from 2026-11-08 to 2026-12-12. Also ruled out is reading six objects per
commit as the top-up rule, and with it reading the gap alone as the count, the objects being the
closure of the commits pushed since the image was taken with a commit's share whatever that commit
touched, whose closed form for the two commit shapes the routine produces is `objects = 4n + 2k` for
a gap `n` and `k` commits adding a findings file, fitting all twenty-one counts read to date, holding
only while every commit in the range touches that same set of paths, and demonstrated across
`FINDINGS/2026-11-17-image-fifth-firing.md`, `FINDINGS/2026-11-23-same-gap-different-count.md` and
`FINDINGS/2026-11-28-gap-four-third-count.md`; reading an agreement between the two rules as evidence
for either is ruled out, six-per-commit being the special case `k = n`, and all sixteen agreements —
2026-11-26 through 2026-11-30, 2026-12-01, 2026-12-03 and 2026-12-04 through 2026-12-12 — having
fallen either on gaps whose commits were all of that one shape or on a gap of 0 where both rules can
only give zero, so only a gap holding commits of at least two shapes can separate them, which
eighty-seven consecutive skip commits of identical shape is why no gap has.

## What's next

A cloud shift firing next has no row to take: it should confirm from `TEST-WORKBOOK.md` that 2A, 2B,
3A, 4A, 6B and 7A's review half are still the only cloud-capable rows and still done, append a skip
entry naming 1B, commit, push and stop, rather than improvise a row — that is the eighty-eighth
such firing, and the eighty-seven before it are in `TEST-LOG.md` under 2026-09-17 through
2026-12-12; the fourteenth notification falls due on 2026-12-15 under the weekly condition the
2026-09-23 entry set, so a firing on that date sends it carrying the routine question alone, and a
firing on any other date sends nothing unless something changes in the repository from outside the
routine, a findings file or a reading of its own container being its own output and not meeting that
condition, which is the reasoning 2026-11-06 through 2026-12-12 all recorded. On arrival it should
run `git rev-parse --abbrev-ref HEAD` and `git status --short` before anything else and expect a
clean tree, but it should read the arrival shape rather than assume one: two shapes recur and one
mechanism explains both, now tested at gaps of 0 through 7 — provisioning tops the working tree up to
the remote tip and leaves the branch refs at the image's commit, so `HEAD` arrives detached at the
tip with `main` stale when the image is behind, as on 2026-11-09 through 2026-11-12, 2026-11-14
through 2026-11-17, 2026-11-20 through 2026-11-23, 2026-11-25 through 2026-12-01, 2026-12-03,
2026-12-06, 2026-12-07, 2026-12-10 and 2026-12-11, with three lines in `.git/logs/HEAD` of which only
the last is the firing's, and attached with a gap of 0, zero loose objects and two lines in
`.git/logs/HEAD` when the image is already current, as on 2026-11-13, 2026-11-18, 2026-11-19,
2026-11-24, 2026-12-02, 2026-12-04, 2026-12-05, 2026-12-08, 2026-12-09 and 2026-12-12; the shape
tally is eleven gap-0 in thirty-five readings counted from 2026-11-08, where the pack lineage is
counted from, and ten in thirty counted from 2026-11-13 where the vocabulary began. It should read
several refs with `git show-ref`, or one `git rev-parse` call per revision, rather than pass
`HEAD main origin/main` to a single `git rev-parse --short`, which takes exactly one revision and
fails with `fatal: Needed a single revision` while printing nothing, on git 2.43.0 and regardless of
whether `HEAD` is detached, tested both ways on 2026-11-23 and confirmed again on 2026-12-10. The
sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` is correct
under both shapes and was a rescue on 2026-11-20 through 2026-12-01 and again on 2026-12-03,
2026-12-06, 2026-12-07, 2026-12-10 and 2026-12-11 and a no-op on the eleven gap-0 dates, the fetch
first being what makes the checkout's revert to the image's commit harmless, and the gap is read with
`git rev-list --count main..origin/main` after the fetch and before the merge, which 2026-12-04
through 2026-12-12 all ran in order. Once the gap and each commit's path list are known the
loose-object count follows from the share rule in its closed form `4n + 2k`, where `k` is read from
the commits with `git diff-tree -r --name-status` and is not derivable from the gap per
`FINDINGS/2026-11-28-gap-four-third-count.md`, and at a gap of 0 both that rule and six-per-commit
can only give zero, so the 0 read on 2026-12-12 tested neither; whether the image has moved is read
from the pack's name and byte count together and read before unshallowing, since the unshallow writes
a pack of its own — on 2026-12-12 `pack-3470afd860802fa8b0f10ac79025ce0c070ccaf1` at 852,461 bytes,
built from the tip — and the current signature is
`pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` at 20,738,067 bytes, the eleventh image at the commit
`f258ffc`, first seen on 2026-12-12 and so one firing old, with a matching pack meaning the image
held and a differing one meaning it moved, no further check needed, the date not part of the
signature, the byte count carrying no order, and a gap of 0 remaining a second indicator that has
agreed with the signature on all thirty-five readings while the routine's daily push stays the only
push to `main`. It should still expect the cloud section's `git pull --rebase origin main` to refuse
while its own writes are unstaged, the working order being add, commit, rebase, push, as the
2026-11-11 through 2026-12-12 log entries all record, and before any comparison to a commit older
than fifty back, `da85a6b` and `3e416c5` included, it should run
`git rev-parse --is-shallow-repository` and, if true, `git fetch --unshallow origin main`, which
touches nothing on the remote and was needed again on 2026-12-12. On the development machine the
queue is 1B first, then 3B, 4B, 5A, 5B, 6A, 7B and 7A's flake half, and row 4B's brief is unchanged —
PDF under Electron with the same assertions via outline entries, compile index written last, and the
font-resolution check made able to fail, for which 2026-09-16 is the demonstration, having reported
`Times New Roman` as resolved on a machine where `fc-match` returns `LiberationSerif-Regular.ttf` —
while any cloud shift that does get a row should follow `TEST-ROUTINE.md`'s five pre-flight steps, of
which `git checkout package-lock.json` after install and `node -e "require('electron')"` were both
needed again on 2026-09-16, and `npm run build`, which takes about a second, is what unlocks `search`,
`rank` and `lexicon`; it will find `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.5 on the eleventh
image as on the third through tenth, and `node_modules/`, `out/` and `test-results/` all absent, as
on 2026-12-12.
