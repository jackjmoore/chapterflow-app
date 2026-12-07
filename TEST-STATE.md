# Test suite — current state

Rewritten in full at the end of every shift. Keep the six headings below, in this order,
even when a section is empty. Every statement carries a number, a filename or a date.
Four sentences per section, six for What's in progress. Anything needing more technical
detail than two sentences goes in a `FINDINGS/` file and gets one plain sentence here
pointing at it.

Last updated: 2026-12-07, by the eighty-second cloud shift running to take no row and run no suite.

## Where it stands

Twenty-six suites and 1,201 assertions, of which 1,197 passed in 4 minutes 19 seconds on a cloud
runner on 2026-09-16 — still the most recent full run, with the per-suite table beside the baseline
of 2026-09-10 in `FINDINGS/2026-09-16-week-one-review.md`. The four failures are `lexicon`'s
spellcheck assertion and three page-count or layout assertions, one in `pagination` and two in
`live`, which fail wherever Liberation Serif substitutes for Times New Roman, and the baseline of
2026-09-10, 17 of 21 suites and 867 assertions, is still the only development-machine number and is
what 1B reruns against. Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16,
confirmed on 2026-12-07 by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`, which is still the form every later firing should use for the
reason in `FINDINGS/2026-11-08-shallow-clone-history.md`; after unshallowing the history is 117
commits from the root, with `da85a6b` 83 back and `3e416c5` 102. `FINDINGS/` holds thirty-five
files, one added on 2026-12-07: the seven of 2026-09-10 to 2026-09-16, one of 2026-11-06, two of
2026-11-07, and one each of 2026-11-08, 2026-11-09, 2026-11-10, 2026-11-12, 2026-11-13, 2026-11-14,
2026-11-15, 2026-11-17, 2026-11-18, 2026-11-19, 2026-11-22, 2026-11-23, 2026-11-24, 2026-11-25,
2026-11-26, 2026-11-27, 2026-11-28, 2026-11-29, 2026-11-30, 2026-12-01, 2026-12-02, 2026-12-04,
2026-12-05, 2026-12-06 and 2026-12-07.

## What happened last shift

The cloud firing of 2026-12-07 took no row, the eighty-second firing running to skip: this file named
1B, which `TEST-SHIFT.md` lists as local, and `TEST-WORKBOOK.md` still marks all six cloud-capable
rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 — its table
unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`, so it appended
`## 2026-12-07 — cloud shift, skipped` to `TEST-LOG.md` naming 1B as the blocking row, rewrote this
file, committed and pushed, with the checkout otherwise read only and no install, no build, no suite
run. The container image held a second time: the pack read before unshallowing is
`pack-c960150d879a597e6f102e2e756715e7e5b93de8` at 20,650,247 bytes, the eighth image's signature in
both name and byte count, so the eighth interval is open with the image held on two dates, and the
pack's date read 1796436464 for the second time running, agreeing with 2026-12-06 and leaving the
two-second disagreement with the 2026-12-05 record unsettled because both explanations predict that
reading, in `FINDINGS/2026-12-07-eighth-image-held-twice.md`. The provisioning spacing series gained
its first genuine fourth value since 2026-12-01, 86,394 seconds from 2026-12-06's write at 1796522869
to this firing's at 1796609263, which is below all three earlier pairs and settles that the first
pair's exact 86,400 was a coincidence rather than a floor, in the same file. The arrival was the
detached, image-behind shape, the twenty-second such reading in thirty since 2026-11-08, with `HEAD`
detached at the tip `2a9e94c`, both `main` and `origin/main` at the image's commit `83e570a`, a clean
tree, twelve loose objects counted before any fetch, three lines in `.git/logs/HEAD`, a gap of 2 read
between the fetch and the merge, and the rescue sequence fast-forwarding `main` rather than being a
no-op. It sent no notification, the thirteenth falling due on 2026-12-08, and repeated the 2026-10-12
check that the repository holds zero issues, zero pull requests and `main` as its only branch, the
fifty-seventh date that check has been made and still no answer arriving through the repository by
any route.

## What's in progress

Shift 1B is still next and still local, deferred eighty-eight times over 2026-09-11 to 2026-12-07 —
six firings that took a substitute cloud row and eighty-two that skipped. Its brief is three parts of
work for the machine: rerun `polish` and `searchui` to sort timing from regression, two concurrent
`--no-prepare` runs to prove the dynamic port fix, and record a second `bookrender` duration against
the 420.3 seconds of 2026-09-10 — part 3, the structure suite's stale header, reduces to three
clauses named in `FINDINGS/2026-11-07-structure-header.md`, and part 5, the mangled-path folder, to
deleting the folder and quoting the target per
`FINDINGS/2026-11-06-mangled-path-folder.md`. It answers three questions rather than one, because
2026-09-16 returned `polish` 114 of 114, `searchui` 96 of 96 and `bookrender` at 4.0 seconds on a
different machine. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B
— along with the flake half of 7A, so nothing in this workbook is cloud-capable any more and every
firing after 2026-12-07 skips the same way until the local rows are run or week two is planned with
cloud-capable rows in it. Week two is unplanned eighty-two days past the end of week one, and three
of the four groups of questions below would change what a test asserts, so they are worth answering
before it is planned. The timing gap held for the eighty-sixth shift running: `structure`
0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

## What's waiting on Jack

Whether the daily cloud routine should keep firing, now that 2026-09-17 through 2026-12-07 have
each appended a skip entry and, on twenty-six dates out of eighty-two, twenty-eight findings files,
which is the only outcome available to it until week two is planned or the local rows are run; twelve
notifications have carried this question, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06,
2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10, 2026-11-17, 2026-11-24 and 2026-12-01,
all twelve went unanswered, no issue or pull request carries an answer either, and the thirteenth
falls due on 2026-12-08. Whether `documentImageStore.deleteImage` should ever be called,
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
in `FINDINGS/2026-11-06-mangled-path-folder.md`. Nothing new was added to this list on 2026-12-07,
which is the thirty-second date running that nothing was: the two things the firing learned are that
the image held a second time and that the provisioning pair series has a fourth value, neither of
which changes a test or needs a decision.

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
through 7 on 2026-11-25 through 2026-12-01 as it held seven times, 0 again on 2026-12-02 when it
moved a sixth time, 1 on 2026-12-03 as that image held once, 0 again on 2026-12-04 when it moved a
seventh time, 0 again on 2026-12-05 when it moved an eighth, and 1 and 2 on 2026-12-06 and
2026-12-07 as that image held twice — read with `git rev-list --count main..origin/main` after a
fetch, per `FINDINGS/2026-11-15-image-held.md` and
`FINDINGS/2026-11-19-image-moved-after-one-firing.md`; predicting when the image next moves is ruled
out with it, the seven closed intervals between the eight known moves being five, five, one, five,
eight, two and one, so a five-day rule must not be rediscovered from the first four, no upper bound
may be taken from the eight and no floor from either one, 2026-11-29 having been the first reading
to contradict a five-day rule directly rather than by an outlier, 2026-12-02 the date that closed
the fifth interval at eight, 2026-12-04 the date that closed the sixth at two and 2026-12-05 the
date that closed the seventh at one; two consecutive short intervals are not a trend toward shorter
ones, the holds of 2026-12-06 and 2026-12-07 are not a turn back toward longer ones, and the fact
that a close on 2026-12-08 would put the eighth interval at three — a length the series has not
shown — is a reason not to expect it rather than a reason to, per
`FINDINGS/2026-11-29-sixth-firing-gap-five.md`,
`FINDINGS/2026-12-02-sixth-image-interval-eight.md`,
`FINDINGS/2026-12-04-seventh-image-interval-two.md`,
`FINDINGS/2026-12-05-eighth-image-interval-one.md`,
`FINDINGS/2026-12-06-eighth-image-held-pack-date.md` and
`FINDINGS/2026-12-07-eighth-image-held-twice.md`. Reading a pack's date as part of the image
signature is ruled out, the eighth image's pack having read 02:07:46 and 1796436466 on 2026-12-05
and 02:07:44 and 1796436464 on both 2026-12-06 and 2026-12-07 at an identical name and byte count: a
two-second difference is not a move, the signature is name and byte count together, and the date is
not part of it. Settling which of a transcription slip in the 2026-12-05 entry or a rebuild with a
byte-identical pack produced that discrepancy is ruled out too, and a fourth reading will not settle
it either: both explanations predict 1796436464 today, the only copy of the 2026-12-05 reading is the
sentence reporting it, and the slip stays the plainer reading on simplicity alone rather than on
evidence, in `FINDINGS/2026-12-06-eighth-image-held-pack-date.md` and
`FINDINGS/2026-12-07-eighth-image-held-twice.md`. Reading the pack's byte delta
as a per-commit cost is ruled out with that, the series neither falling nor holding across seven
readings — 4,461, 3,134, 3,402, 2,590, 4,963, 5,187 and 7,685 bytes a commit, the seventh the highest
of the seven and the only single-commit reading of one shape, the sixth the only one averaged over a
range holding two commit shapes, in `FINDINGS/2026-11-24-fifth-image.md`,
`FINDINGS/2026-12-02-sixth-image-interval-eight.md`,
`FINDINGS/2026-12-04-seventh-image-interval-two.md` and
`FINDINGS/2026-12-05-eighth-image-interval-one.md`, with no eighth reading available on either
2026-12-06 or 2026-12-07 because a held image offers no new pack to difference;
reading the firing-to-firing spacing of the provisioning write as fixed is ruled out with it, four
pairs now reading 86,400, 86,435, 86,407 and 86,394 seconds — all four distinct, spanning 41 seconds
and bracketing 86,400 on both sides, so the first pair's exact value was a coincidence and not a
floor — and the four support no replacement rule either, being neither a drift nor a bound, in
`FINDINGS/2026-12-07-eighth-image-held-twice.md`. A gap-0 date adds no value to that series because
provisioning writes nothing inside `.git` there, which also means a span across or into such a date
— 172,776 seconds from 2026-12-01 to 2026-12-03, 86,347 seconds from 2026-12-03 to the seventh
image's build on 2026-12-04, and 86,405 seconds from the eighth image's build at 1796436464 to the
2026-12-06 provisioning write, which crosses two gap-0 dates — is not a pair and must not be halved
into one or read as one; the 86,402 seconds between the seventh image's build at 1796350064 and the
eighth's at 1796436466 is a build-to-build span, not a provisioning pair, and one reading of it
supports no rule either, quite apart from its second term now reading 1796436464 twice over. The
second of the two readings the 2026-11-19 file left open was ruled out
on 2026-11-25, that provisioning clones the repository afresh each session and every pack date is
therefore a clone time: the depth-50 fetch line in `.git/logs/refs/remotes/origin/main` was stamped
at the pack's own second, 604,804 seconds before the 2026-12-01 provisioning write, again at
1796177311 for the pack of 2026-12-02 02:08:31 read on 2026-12-03, again at 1796350064 for the pack
of 2026-12-04 02:07:44 read on 2026-12-04, and again at 1796436464 for the pack of 2026-12-05
02:07:44 read on 2026-12-05, 2026-12-06 and 2026-12-07, so the clone is the image build's and pack
date is build time at an image taken the same morning as at a seven-day-old one, in
`FINDINGS/2026-11-25-pack-predates-firing.md`. Expecting a firing's own writes inside `.git` to
reach the next one stays ruled out, every entry in all three files under `.git/logs` on every date
from 2026-11-08 to 2026-12-07 having come from either the image's build or that firing's own
provisioning. Also ruled out is reading six objects per commit as the top-up rule, and with it
reading the gap alone as the count: the objects are the closure of the commits pushed since the
image was taken and a commit's share is whatever that commit touched, which is four for a commit
that writes no findings file and none at all at a gap of 0, demonstrated in
`FINDINGS/2026-11-17-image-fifth-firing.md`, settled by arithmetic on 2026-11-21 at a gap of 2 where
ten were read, predicted ahead of the count on 2026-11-22 at a gap of 3 where the rule gave 14
against the 18 six-per-commit predicts, and shown to be independent of the gap by three readings at
a gap of 4 that all differ — 22 on 2026-11-17, 20 on 2026-11-23 and 24 on 2026-11-28, spanning the
full 16-to-24 range the rule allows there — in
`FINDINGS/2026-11-23-same-gap-different-count.md` and
`FINDINGS/2026-11-28-gap-four-third-count.md`. The gap alone is now beyond reach at four of the
eight gaps seen, the others being 0, which can only give zero, and 5, 6 and 7, read once each; the
rule's closed form for the two commit shapes the routine produces is `objects = 4n + 2k` for a gap
`n` and `k` commits adding a findings file, which fits all eighteen counts read to date and is a
restatement of the share rule rather than a new rule, holding only while every commit in the range
touches that same set of paths. Reading an agreement between the two rules as evidence for either is
ruled out: six-per-commit is the special case `k = n`, and all eleven agreements — 2026-11-26
through 2026-11-30, 2026-12-01, 2026-12-03, 2026-12-04, 2026-12-05, 2026-12-06 and 2026-12-07, in
`FINDINGS/2026-11-26-gap-two-twelve-objects.md`,
`FINDINGS/2026-11-27-gap-three-eighteen-objects.md`,
`FINDINGS/2026-11-28-gap-four-third-count.md`,
`FINDINGS/2026-11-29-sixth-firing-gap-five.md`,
`FINDINGS/2026-11-30-gap-six-thirty-six-objects.md`,
`FINDINGS/2026-12-01-gap-seven-forty-two-objects.md`, the 2026-12-03 log entry,
`FINDINGS/2026-12-04-seventh-image-interval-two.md`,
`FINDINGS/2026-12-05-eighth-image-interval-one.md`,
`FINDINGS/2026-12-06-eighth-image-held-pack-date.md` and
`FINDINGS/2026-12-07-eighth-image-held-twice.md` — fell either on gaps whose commits were all of
that one shape, which is the case six-per-commit was built from, or, on 2026-12-04 and 2026-12-05, on
a gap of 0 where both rules can only give zero, so only a gap holding commits of at least two shapes
can separate them, and a run of agreements follows from the routine producing one commit shape a day
rather than from the rules converging — eighty-two consecutive skip commits of identical shape being
why no separating gap has appeared.

## What's next

A cloud shift firing next has no row to take: it should confirm from `TEST-WORKBOOK.md` that 2A, 2B,
3A, 4A, 6B and 7A's review half are still the only cloud-capable rows and still done, append a skip
entry naming 1B, commit, push and stop, rather than improvise a row — that is the eighty-third
such firing, and the eighty-two before it are in `TEST-LOG.md` under 2026-09-17 through
2026-12-07. The thirteenth notification falls due on 2026-12-08, under the weekly condition the
2026-09-23 entry set, so a firing on that date sends it and it carries the routine question alone; a
firing on any other date sends nothing unless something changes in the repository from outside the
routine, and a findings file, a confirmation or a reading of its own container that the firing takes
itself is its own output and does not meet that condition, which is the reasoning 2026-11-06 through
2026-12-07 all recorded. On arrival it should run `git rev-parse --abbrev-ref HEAD` and
`git status --short` before anything else and expect a clean tree, but it should read the arrival
shape rather than assume one: two shapes recur and one mechanism explains both, now tested at gaps
of 0 through 7 — provisioning tops the working tree up to the remote tip and leaves the branch refs
at the image's commit, so `HEAD` arrives detached at the tip with `main` stale when the image is
behind, as on 2026-11-09 through 2026-11-12 at `57dcd3f`, on 2026-11-14 through 2026-11-17 at
`4245f99`, on 2026-11-20 through 2026-11-23 at `a2f1d46`, on 2026-11-25 through 2026-12-01 at
`31b7095`, on 2026-12-03 at `198d8fe` and on 2026-12-06 and 2026-12-07 at `83e570a` with the tips
`a323b46` and `2a9e94c`, and
attached with a gap of 0, zero loose objects and two lines in `.git/logs/HEAD` when the image is
already current, as on 2026-11-13, 2026-11-18, 2026-11-19 and 2026-11-24 at `31b7095`, on 2026-12-02
at `198d8fe`, on 2026-12-04 at `d80eab0` and on 2026-12-05 at `83e570a`; the shape tally is eight
gap-0 in thirty readings counted from 2026-11-08, where the pack lineage is counted from and
whose own log entry records the attached shape, and seven in twenty-five counted from 2026-11-13
where the vocabulary began. It should read
several refs with `git show-ref`, or one `git rev-parse` call per revision, rather than pass
`HEAD main origin/main` to a single `git rev-parse --short`, which takes exactly one revision and
fails with `fatal: Needed a single revision` while printing nothing, on git 2.43.0 and regardless of
whether `HEAD` is detached, tested both ways on 2026-11-23.
The sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` is
correct under both and was a rescue on 2026-11-20 through 2026-12-01 and again on 2026-12-03,
2026-12-06 and 2026-12-07 and a no-op on the seven gap-0 dates, the fetch first being what makes the
checkout's revert to the image's commit harmless; the gap is read with
`git rev-list --count main..origin/main` after the fetch and before the merge, which 2026-12-03 ran
out of order and 2026-12-04 through 2026-12-07 ran in order, printing 2 against a fast-forward on
2026-12-07. Once the gap and each commit's path list
are known the loose-object count follows from the share rule in its closed form `4n + 2k`, where `k`
is read from the commits with `git diff-tree -r --name-status` and is not derivable from the gap, per
`FINDINGS/2026-11-28-gap-four-third-count.md`; at a gap of 0 the count is 0 under that rule and
under six-per-commit alike, so it tests neither, and at the gap of 2 of 2026-12-07 both gave the 12
that was read. Whether the image has moved is read from the pack's name and byte count together and
read before unshallowing, since the unshallow writes a pack of its own — on 2026-12-07
`pack-e1259c57…` at 838,666 bytes — and the current image's signature is
`pack-c960150d879a597e6f102e2e756715e7e5b93de8` at 20,650,247 bytes, the eighth image at the commit
`83e570a` and three firings old; a pack whose name and byte count match that signature means the
image held and one that differs means it moved, with no further check needed, and the date is not
part of the signature, the same pack having read 1796436464 on 2026-12-06 and 2026-12-07 against the
1796436466 recorded on 2026-12-05 per `FINDINGS/2026-12-07-eighth-image-held-twice.md`, a pack date
otherwise being a build time per `FINDINGS/2026-11-25-pack-predates-firing.md`, while a gap of 0
remains a second indicator that has agreed with the signature on all thirty readings
while the routine's daily push stays the only push to `main`. It should still expect the cloud
section's `git pull --rebase origin main` to refuse
while its own writes are unstaged, the working order being add, commit, rebase, push, as the
2026-11-11 through 2026-12-07 log entries all record, and before any comparison to a commit older
than fifty back, `da85a6b` and `3e416c5` included, it should run
`git rev-parse --is-shallow-repository` and, if true, `git fetch --unshallow origin main`, which
touches nothing on the remote and was needed again on 2026-12-07. On the development machine the
queue is 1B first, then 3B, 4B, 5A, 5B, 6A, 7B and 7A's flake half, and row 4B's brief is unchanged
— PDF under Electron with the same assertions via outline entries, compile index written last, and
the font-resolution check made able to fail, for which 2026-09-16 is the demonstration, having
reported `Times New Roman` as resolved on a machine where `fc-match` returns
`LiberationSerif-Regular.ttf` — while any cloud shift that does get a row should follow
`TEST-ROUTINE.md`'s five pre-flight steps, of which `git checkout package-lock.json` after install
and `node -e "require('electron')"` were both needed again on 2026-09-16, and `npm run build`, which
takes about a second, is what unlocks `search`, `rank` and `lexicon`; it will find `xvfb-run` at
`/usr/bin/xvfb-run`, Node v22.23.5 on the eighth image as on the third through seventh, and
`node_modules/`, `out/` and `test-results/` all absent, as on 2026-12-07.
