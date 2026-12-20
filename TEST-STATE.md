# Test suite — current state

Rewritten in full at the end of every shift. Keep the six headings below, in this order,
even when a section is empty. Every statement carries a number, a filename or a date.
Four sentences per section, six for What's in progress. Anything needing more technical
detail than two sentences goes in a `FINDINGS/` file and gets one plain sentence here
pointing at it.

Last updated: 2026-12-20, by the ninety-fourth cloud shift running to take no row and run no suite.

## Where it stands

Twenty-six suites and 1,201 assertions, of which 1,197 passed in 4 minutes 19 seconds on a cloud
runner on 2026-09-16 — still the most recent full run, with the per-suite table beside the baseline
of 2026-09-10 in `FINDINGS/2026-09-16-week-one-review.md`. The four failures are `lexicon`'s
spellcheck assertion and three page-count or layout assertions, one in `pagination` and two in
`live`, which fail wherever Liberation Serif substitutes for Times New Roman, and the baseline of
2026-09-10, 17 of 21 suites and 867 assertions, is still the only development-machine number and is
what 1B reruns against. Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16,
confirmed on 2026-12-20 by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`, which is still the form every later firing should use for the
reason in `FINDINGS/2026-11-08-shallow-clone-history.md`; after unshallowing the history is 129
commits from the root, with `da85a6b` 95 back and `3e416c5` 114. `FINDINGS/` holds forty-seven files,
one added on 2026-12-20, and the five groups of questions under "What's waiting on Jack" are each
traced in one of them or stated in full there.

## What happened last shift

The cloud firing of 2026-12-20 took no row, the ninety-fourth firing running to skip: this file named
1B, which `TEST-SHIFT.md` lists as local, and `TEST-WORKBOOK.md` still marks all six cloud-capable
rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 — its table
unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` and by reading the
table, so it appended `## 2026-12-20 — cloud shift, skipped` to `TEST-LOG.md` naming 1B as the
blocking row, rewrote this file, committed and pushed, with the checkout otherwise read only and no
install, no build and no suite run; it repeated the 2026-10-12 check for the sixty-ninth date, finding
zero issues, zero pull requests and `main` as the only branch. There is no entry for 2026-12-19 and no
commit dated 2026-12-19: the headings in `TEST-LOG.md` run 2026-09-17 through 2026-12-18 with no date
missing, ninety-three in a row, this file arrived reading "Last updated: 2026-12-18", and since all
ninety-three firings committed, either 2026-12-19 did not fire or it died before writing anything,
which this container cannot separate because `get_trigger` returns only the last run and
trigger-fired sessions are absent from the default `list_sessions` page. The substantive result is
that the firing minute moved and is not a property of the routine: this firing was dispatched at
02:01:47.439578 UTC against the 02:07 minute that all eleven earlier pack dates fell inside, the next
firing is scheduled for 2026-12-21 02:07:24.906360, and the trigger's `updated_at` equals its
`created_at` of 2026-09-10T17:27:00.432349Z, so nothing was edited — which retires the surviving half
of the withdrawn band and recasts the six build-to-build deviations of +2, 0, +6, −6, −3 and about
+13.9 to +15.5 seconds as at least partly scheduler jitter with no bound at tens of seconds, the span
to the fourteenth image's pack reading 258,833.471671198 or 258,833.146349835 seconds, which is
−366.528328802 or −366.853650165 against three days. In its place the pack date now has an anchor
outside the container, the fourteenth image's pack having been written 2.723632812 seconds after the
trigger's `last_fired_at` with both clone lines in `.git/logs/HEAD` at the pack's own truncated second
of 1797732110, one pair and not yet a measurement, while the image moved to
`pack-2ac8365c5a679bd95247db44dc554fc1d99e4659` at 20,795,284 bytes at the commit `4637def`, arriving
in the gap-0 shape for the fourteenth time in forty-two readings, all in
`FINDINGS/2026-12-20-firing-minute-moved-and-a-date-missing.md`.

## What's in progress

Shift 1B is still next and still local, deferred a hundred times over 2026-09-11 to 2026-12-20 — six
firings that took a substitute cloud row and ninety-four that skipped. Its brief is three parts of
work for the machine: rerun `polish` and `searchui` to sort timing from regression, two concurrent
`--no-prepare` runs to prove the dynamic port fix, and record a second `bookrender` duration against
the 420.3 seconds of 2026-09-10 — part 3, the structure suite's stale header, reduces to three
clauses named in `FINDINGS/2026-11-07-structure-header.md`, and part 5, the mangled-path folder, to
deleting the folder and quoting the target per
`FINDINGS/2026-11-06-mangled-path-folder.md`. It answers three questions rather than one, because
2026-09-16 returned `polish` 114 of 114, `searchui` 96 of 96 and `bookrender` at 4.0 seconds on a
different machine. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B
— along with the flake half of 7A, so nothing in this workbook is cloud-capable any more and every
firing after 2026-12-20 skips the same way until the local rows are run or week two is planned with
cloud-capable rows in it. Week two is unplanned ninety-five days past the end of week one, and three
of the five groups of questions below would change what a test asserts, so they are worth answering
before it is planned. The timing gap held for the ninety-eighth shift running: `structure`
0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

## What's waiting on Jack

Whether the daily cloud routine should keep firing, now that 2026-09-17 through 2026-12-18 have
each appended a skip entry and, on thirty-nine dates out of ninety-four, forty findings files, which
is the only outcome available to it until week two is planned or the local rows are run; fifteen
notifications have carried this question, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06,
2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10, 2026-11-17, 2026-11-24, 2026-12-01,
2026-12-08, 2026-12-15 and 2026-12-20, all fifteen are unanswered, no issue or pull request carries an
answer either, and the sixteenth falls due on 2026-12-27. New on 2026-12-20, and the first thing added
to this list in forty-four dates: whether the absence of any 2026-12-19 entry or commit should be
chased on Jack's side, since the container can tell only that all ninety-three prior firings committed
and that this one did not, not whether 2026-12-19 fired and died or never fired, and the answer
decides whether a missing date is a routine fact to record or a fault to fix. Whether
`documentImageStore.deleteImage` should ever be called, since it is exported with no caller anywhere
in `src/` and a manuscript image outlives both its removal from the text and its document's deletion
while the Story Bible side cleans up on all three paths, traced in
`FINDINGS/2026-09-15-reference-rot.md`; whether front matter should sit before or after the table of
contents in compiled plain text and Markdown, since PDF and docx put it before, traced in
`FINDINGS/2026-09-14-compile-structure.md`; whether `mentionStore` should extract a document's text
the way `searchIndex` does, since the difference makes a character named just after a chapter heading
invisible to detection, demonstrated in `FINDINGS/2026-09-13-fixture-generator.md`; and whether
`duplicateNode` and `deleteNode` should write the binder on the other side of the document content
they copy or remove, traced in `FINDINGS/2026-09-12-binder-part-two.md` and compounded by 6B's
finding that `binder:delete` cascades into comments and mentions after the binder is already written.
Whether the fifteen stores without the `loadFailed` guard should refuse to write when their file
cannot be read, listed store by store in `FINDINGS/2026-09-11-filesystem-part-one.md`, whether the
eight polish failures of 2026-09-10 should be fixed if 1B confirms them, which is a renderer change
and needs visual confirmation, whether `pagination` and `live` should hold page-count and layout
assertions at all, since three of them fail on any machine without Times New Roman and
`TESTING-PLAN.md`'s font constraint says nothing may assert them, and whether
`scripts/make-demo-project.mjs` should reject a relative target outright, a one-line main-process
change that could carry a test beside it, raised in `FINDINGS/2026-11-06-mangled-path-folder.md`.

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
Reading the firing minute as a property of the routine is ruled out as of 2026-12-20, the firing of
that date having been dispatched at 02:01:47.439578 UTC against the 02:07 minute that all eleven
earlier pack dates fell inside, with `next_run_at` at 2026-12-21 02:07:24.906360 and the trigger
unedited since 2026-09-10T17:27:00.432349Z, so the surviving half of the withdrawn 02:07:43 to
02:07:50 band — that a pack date falls inside the 02:07 minute against an 02:07 firing — goes with the
band itself, re-fitting any band to the new extremes stays the mistake it was on 2026-12-15 and
2026-12-16, and reading the six build-to-build deviations of +2, 0, +6, −6, −3 and about +13.9 to
+15.5 seconds as a container-build wobble bounded at about 21.5 seconds is ruled out with it, those
figures being at least partly scheduler jitter whose spread has no bound at tens of seconds now that
one span reads −366.528328802 or −366.853650165 seconds against three days, per
`FINDINGS/2026-12-20-firing-minute-moved-and-a-date-missing.md`; what replaces them is the trigger's
own `last_fired_at`, read with `get_trigger`, against which the fourteenth image's pack was written
2.723632812 seconds later, which is one pair and not a series. Predicting the arrival gap is ruled
out, whether by adding one per day, by adding the previous firing's push count or by counting from
the previous firing at all, the gap being the commits pushed since the image was taken while the
image's date moves without notice, read with `git rev-list --count main..origin/main` after a fetch
per `FINDINGS/2026-11-15-image-held.md` and
`FINDINGS/2026-11-19-image-moved-after-one-firing.md`; predicting when the image next moves is ruled
out with it and is revived neither by 2026-12-13's finding nor by its first test on 2026-12-14 nor
by its failure on 2026-12-15 nor by 2026-12-16's reading nor by the thirteenth image's arrival on
2026-12-17 nor by its holding on 2026-12-18 nor by the fourteenth's arrival on 2026-12-20, the twelve
closed intervals between changes of signature reading 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3 and 2 days with
interval thirteen closed at either two days or three and so not a reading at all, there having been no
container on 2026-12-19, so no five-day rule may be rediscovered from the first four, no upper bound
taken from the twelve, no floor from the two readings of 1, no length discounted for being absent from
the series, which is the mistake 2026-12-08 made, no length credited for recurring, which is the
matching error the third reading of 1 invited, the second reading of 3 invited again, the third
reading of 3 invited a third time and the second reading of 2 invited on 2026-12-18, and no interval
entered in the series on a date whose neighbour is missing, in
`FINDINGS/2026-12-20-firing-minute-moved-and-a-date-missing.md`,
`FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`,
`FINDINGS/2026-12-17-thirteenth-image-second-deviation-above-noise.md`,
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`,
`FINDINGS/2026-12-15-twelfth-image-pack-date-below-band.md`,
`FINDINGS/2026-12-14-firing-interval-reading-first-test.md`,
`FINDINGS/2026-12-13-pack-dates-fall-in-firing-second.md`,
`FINDINGS/2026-12-12-eleventh-image-span-below-whole-day.md`,
`FINDINGS/2026-12-10-tenth-image-held.md`, `FINDINGS/2026-12-09-tenth-image-pack-shrank.md` and
`FINDINGS/2026-12-08-ninth-image-interval-three.md` along with
`FINDINGS/2026-11-29-sixth-firing-gap-five.md`,
`FINDINGS/2026-12-02-sixth-image-interval-eight.md`,
`FINDINGS/2026-12-04-seventh-image-interval-two.md` and
`FINDINGS/2026-12-05-eighth-image-interval-one.md`. Reading a pack's date as part of the image
signature stays ruled out, the signature being name and byte count together, and reading the byte
count as ordered at all is ruled out with it, the tenth image's pack being 13,185 bytes smaller than
the ninth's over one added commit, the eleventh's 85,993 larger than the tenth's over three, the
twelfth's 19,775 larger than the eleventh's over three, the thirteenth's 18,044 larger than the
twelfth's over two and the fourteenth's 19,398 larger than the thirteenth's over two, so a count may
not order two images and a count close to one already recorded is no evidence the image held, the name
settling that alone — while a matching signature settles only that the commit carried and the pack
content held, two containers having now read one pack 1.363094796 seconds apart on 2026-12-15 and
2026-12-16 and another 0.325321363 seconds apart on 2026-12-17 and 2026-12-18 with all byte counts
identical both times, so reading a pack date as an attribute of the image, or a rebuild at an
unchanged commit as something a signature can see, is ruled out, per
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`; reading the pack byte delta as a per-commit
cost is ruled out with that, thirteen readings of 4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685,
5,004, −13,185, 28,664, about 6,592, about 9,022 and 9,699 bytes a commit neither falling nor holding
nor keeping a sign, and reading the unshallow pack's name or byte count as a series tracking history
length stays ruled out alongside, its deltas of +4,675, −3,062, +6,254, +4,830, −613 and +3,809 bytes
not being a series: on 2026-12-18 that pack came back byte-identical to 2026-12-17's over a history
one commit longer, withdrawing the "built from the tip" account, and on 2026-12-20 it changed again to
`pack-1c9f33587a6a5df8a958953e417412e3bcbb04af` at 868,354 bytes over 129 commits, with neither
replacement fitting every pair — building from the shallow boundary explains 2026-12-18 but not the
twelfth image holding across 2026-12-15 and 2026-12-16 while its pack changed, and building from the
client's `have` set explains that pair but not 2026-12-18 — in
`FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`,
`FINDINGS/2026-12-09-tenth-image-pack-shrank.md` and `FINDINGS/2026-11-24-fifth-image.md`. Reading a
reflog's seconds field as corroboration of the pack's second is ruled out as of 2026-12-18, the two
clone lines in `.git/logs/HEAD` having read 1797473276 there against the 1797473277 that 2026-12-17
recorded twice for the same two lines, a literal integer in a text file being unable to re-materialise
at another value the way an mtime can, so the reflog second must be read from the file and transcribed
as its own number — it was 1797732110 on 2026-12-20, matching that container's own truncated pack
second as 2026-12-17's did — and the 1.363094796-second figure is no longer established as noise,
which cost 2026-12-17's "about eleven times the noise" its denominator; giving the
build-to-provisioning kind an independent reading is ruled out entirely as of 2026-12-13 and stayed so
through 2026-12-20, the kind having three numbers, no readings, a first term ambiguous by a whole
second and now a firing minute that moves by minutes, while a gap-0 date adds no value to the
provisioning series at all, because provisioning writes nothing inside `.git` there beyond the clone
the image carries, so such a date gives one write and not two readings and a span across or into it is
not a pair and must not be halved, as 2026-12-13's 86,401 was not, as 2026-12-15, 2026-12-18 and
2026-12-20 each added nothing, and as 2026-12-16's 172,801 seconds and 2026-12-17's 86,409 were not,
leaving that series at 86,400, 86,435, 86,407, 86,394, 86,405 and 86,402 seconds. That provisioning
tops the working tree up to the remote tip while leaving the branch refs at the image's commit was
settled on 2026-11-25 in `FINDINGS/2026-11-25-pack-predates-firing.md` and held again on 2026-12-20;
expecting a firing's own writes inside `.git` to reach the next one stays ruled out on every date from
2026-11-08 to 2026-12-20, and reading a gap of 0 arriving with a moved image as a disagreement between
the two indicators is ruled out, a gap of 0 meaning the image sits at the remote tip, which is where
an image is immediately after a build, so the two have agreed on all forty-two readings. Also ruled
out is reading six objects per commit as the top-up rule, and with it reading the gap alone as the
count, the objects being the closure of the commits pushed since the image was taken with a commit's
share whatever that commit touched, whose closed form for the two commit shapes the routine produces
is `objects = 4n + 2k` for a gap `n` and `k` commits adding a findings file, fitting all twenty-seven
counts read to date, holding only while every commit in the range touches that same set of paths, and
demonstrated across `FINDINGS/2026-11-17-image-fifth-firing.md`,
`FINDINGS/2026-11-23-same-gap-different-count.md` and `FINDINGS/2026-11-28-gap-four-third-count.md`;
reading an agreement between the two rules as evidence for either is ruled out, six-per-commit being
the special case `k = n`, and all twenty-three agreements — 2026-11-26 through 2026-11-30, 2026-12-01,
2026-12-03 and 2026-12-04 through 2026-12-18 and 2026-12-20 — having fallen either on gaps whose
commits were all of that one shape or on a gap of 0 where both rules can only give zero, so only a gap
holding commits of at least two shapes can separate them, which ninety-four consecutive skip commits
of identical shape is why no gap has.

## What's next

A cloud shift firing next has no row to take: it should confirm from `TEST-WORKBOOK.md` that 2A, 2B,
3A, 4A, 6B and 7A's review half are still the only cloud-capable rows and still done, append a skip
entry naming 1B, commit, push and stop, rather than improvise a row — that is the ninety-fifth such
firing, and the ninety-four before it are in `TEST-LOG.md` under 2026-09-17 through 2026-12-18 and
2026-12-20, there being no 2026-12-19 entry; the sixteenth notification falls due on 2026-12-27, seven
days after the fifteenth was sent early on 2026-12-20 for the missing date, so a firing on that date
sends it carrying the routine question alone, and a firing on any other date sends nothing unless
something changes in the repository from outside the routine or the routine itself misses a date
again, a findings file or a reading of its own container being its own output and not meeting that
condition. On arrival it should run `git rev-parse --abbrev-ref HEAD` and `git status --short` before
anything else and expect a clean tree, but it should read the arrival shape rather than assume one:
two shapes recur and one mechanism explains both, now tested at gaps of 0 through 7 — provisioning
tops the working tree up to the remote tip and leaves the branch refs at the image's commit, so `HEAD`
arrives detached at the tip with `main` stale when the image is behind, as on 2026-11-09 through
2026-11-12, 2026-11-14 through 2026-11-17, 2026-11-20 through 2026-11-23, 2026-11-25 through
2026-12-01, 2026-12-03, 2026-12-06, 2026-12-07, 2026-12-10, 2026-12-11, 2026-12-13, 2026-12-14,
2026-12-16 and 2026-12-18, with three lines in `.git/logs/HEAD` of which only the last is the firing's,
and attached with a gap of 0, zero loose objects and two lines in `.git/logs/HEAD` when the image is
already current, as on 2026-11-13, 2026-11-18, 2026-11-19, 2026-11-24, 2026-12-02, 2026-12-04,
2026-12-05, 2026-12-08, 2026-12-09, 2026-12-12, 2026-12-15, 2026-12-17 and 2026-12-20; the shape tally
is fourteen gap-0 in forty-two readings counted from 2026-11-08, where the pack lineage is counted
from, and thirteen in thirty-seven counted from 2026-11-13 where the vocabulary began, and it should
read several refs with `git show-ref`, or one `git rev-parse` call per revision, rather than pass
`HEAD main origin/main` to a single `git rev-parse --short`, which takes exactly one revision and
fails with `fatal: Needed a single revision` while printing nothing, on git 2.43.0 and regardless of
whether `HEAD` is detached, tested both ways on 2026-11-23 and confirmed again on 2026-12-10. The
sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` is correct
under both shapes and was a rescue on 2026-11-20 through 2026-12-01 and again on 2026-12-03,
2026-12-06, 2026-12-07, 2026-12-10, 2026-12-11, 2026-12-13, 2026-12-14, 2026-12-16 and 2026-12-18 and
a no-op on the fourteen gap-0 dates, the fetch first being what makes the checkout's revert to the
image's commit harmless, and the gap is read with `git rev-list --count main..origin/main` after the
fetch and before the merge, which 2026-12-04 through 2026-12-20 all ran in order; once the gap and
each commit's path list are known the loose-object count follows from the share rule in its closed
form `4n + 2k`, where `k` is read from the commits with `git diff-tree -r --name-status` and is not
derivable from the gap per `FINDINGS/2026-11-28-gap-four-third-count.md`, and at a gap of 0 both that
rule and six-per-commit can only give zero. Whether the image carries the same commit is read from the
pack's name and byte count together and read before unshallowing, since the unshallow writes a pack of
its own — on 2026-12-20 `pack-1c9f33587a6a5df8a958953e417412e3bcbb04af` at 868,354 bytes over 129
commits, a new name over 2026-12-18's, which is why that pack is no longer read as a series — and the
current signature is `pack-2ac8365c5a679bd95247db44dc554fc1d99e4659` at 20,795,284 bytes, the
fourteenth image at the commit `4637def`, first seen on 2026-12-20 and so one firing old, with a
matching signature meaning the commit and the pack content held and a differing one meaning the commit
moved, the date not part of the signature, the byte count carrying no order, and a rebuild at an
unchanged commit invisible to the signature altogether per
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`, while a gap of 0 remains a second indicator
that has agreed with the signature on all forty-two readings as long as the routine's daily push stays
the only push to `main`; it should read the firing second from the trigger itself with `get_trigger`
on `trig_01XuNhrNEsNidmCMfyKGdgrw`, taking `last_fired_at`, `next_run_at` and `updated_at`, rather
than inferring it from a pack date, should expect no particular minute, the firing having moved from
02:07 to 02:01:47 on 2026-12-20 with 02:07:24 scheduled for the day after, should take any pack date
with `stat -c '%y'` to the nanosecond and transcribe the truncated second exactly since `stat -c %Y`
truncates rather than rounds, and should read any reflog second from `.git/logs/HEAD` as its own
number per `FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`. It should still
expect the cloud section's `git pull --rebase origin main` to refuse while its own writes are
unstaged, the working order being add, commit, rebase, push, as the 2026-11-11 through 2026-12-20 log
entries all record, and before any comparison to a commit older than fifty back, `da85a6b` and
`3e416c5` included, it should run `git rev-parse --is-shallow-repository` and, if true,
`git fetch --unshallow origin main`, which touches nothing on the remote and was needed again on
2026-12-20; on the development machine the queue is 1B first, then 3B, 4B, 5A, 5B, 6A, 7B and 7A's
flake half, and row 4B's brief is unchanged — PDF under Electron with the same assertions via outline
entries, compile index written last, and the font-resolution check made able to fail, for which
2026-09-16 is the demonstration, having reported `Times New Roman` as resolved on a machine where
`fc-match` returns `LiberationSerif-Regular.ttf` — while any cloud shift that does get a row should
follow `TEST-ROUTINE.md`'s five pre-flight steps, of which `git checkout package-lock.json` after
install and `node -e "require('electron')"` were both needed again on 2026-09-16, and `npm run build`,
which takes about a second, is what unlocks `search`, `rank` and `lexicon`; it will find `xvfb-run` at
`/usr/bin/xvfb-run`, Node v22.23.5 on the fourteenth image as on the third through thirteenth, and
`node_modules/`, `out/` and `test-results/` all absent, all four confirmed on 2026-12-20.
