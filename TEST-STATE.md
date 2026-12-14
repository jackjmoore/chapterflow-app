# Test suite — current state

Rewritten in full at the end of every shift. Keep the six headings below, in this order,
even when a section is empty. Every statement carries a number, a filename or a date.
Four sentences per section, six for What's in progress. Anything needing more technical
detail than two sentences goes in a `FINDINGS/` file and gets one plain sentence here
pointing at it.

Last updated: 2026-12-14, by the eighty-ninth cloud shift running to take no row and run no suite.

## Where it stands

Twenty-six suites and 1,201 assertions, of which 1,197 passed in 4 minutes 19 seconds on a cloud
runner on 2026-09-16 — still the most recent full run, with the per-suite table beside the baseline
of 2026-09-10 in `FINDINGS/2026-09-16-week-one-review.md`. The four failures are `lexicon`'s
spellcheck assertion and three page-count or layout assertions, one in `pagination` and two in
`live`, which fail wherever Liberation Serif substitutes for Times New Roman, and the baseline of
2026-09-10, 17 of 21 suites and 867 assertions, is still the only development-machine number and is
what 1B reruns against. Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16,
confirmed on 2026-12-14 by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`, which is still the form every later firing should use for the
reason in `FINDINGS/2026-11-08-shallow-clone-history.md`; after unshallowing the history is 124
commits from the root, with `da85a6b` 90 back and `3e416c5` 109. `FINDINGS/` holds forty-two files,
one added on 2026-12-14, and the four groups of questions under "What's waiting on Jack" are each
traced in one of them.

## What happened last shift

The cloud firing of 2026-12-14 took no row, the eighty-ninth firing running to skip: this file named
1B, which `TEST-SHIFT.md` lists as local, and `TEST-WORKBOOK.md` still marks all six cloud-capable
rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 — its table
unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`, so it appended
`## 2026-12-14 — cloud shift, skipped` to `TEST-LOG.md` naming 1B as the blocking row, rewrote this
file, committed and pushed, with the checkout otherwise read only and no install, no build and no
suite run; it sent no notification, the fourteenth falling due on 2026-12-15, and repeated the
2026-10-12 check for the sixty-fourth date, finding zero issues, zero pull requests and `main` as the
only branch. The container image held, the pack signature matching the eleventh image's
`pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` and 20,738,067 bytes exactly, so that image is three
firings old and still at `f258ffc` and interval eleven is open at two days or more; the arrival was
the detached, image-behind shape — `HEAD` detached at the tip `1ab8548`, `main` and `origin/main`
both stale at `f258ffc`, a clean tree, three lines in `.git/logs/HEAD` of which only the last at
1797214067 was the firing's, a gap of 2 and twelve loose objects, which the share rule `4n + 2k`
gives at a `k` of 2 and six-per-commit gives too, the twenty-third count the rule fits, the
eighteenth agreement and the eighteenth to separate nothing. The one substantive result is that
2026-12-13's reading of all three timing kinds as one measurement of the firing interval got its
first test and held on three readings, in
`FINDINGS/2026-12-14-firing-interval-reading-first-test.md`: the eleventh image's pack date re-reads
as 1797041264 from a third container built from the same image, identical to the nanosecond, which
settles the 2026-12-12 reading of 1797041263 as a transcription slip rather than a disagreement of
equal weight; this firing's provisioning write at 02:07:47 UTC is the sixth reading inside the
02:07:43 to 02:07:50 band and the first taken after the band was stated, leaving its edges and width
unchanged; and because 2026-12-13 and 2026-12-14 both arrived image-behind their two writes are a
consecutive pair, giving the provisioning series a sixth reading of 86,402 seconds and leaving its
41-second spread unchanged. The build-to-provisioning kind took a third number and still has no
independent reading, 172,803 seconds being two firing intervals and three seconds from the
2026-12-12 build to this firing's write, and the unshallow's own pack shrank 3,062 bytes over a
history one commit longer, the second tip-built pack on record to shrink as history grows.

## What's in progress

Shift 1B is still next and still local, deferred ninety-five times over 2026-09-11 to 2026-12-14 —
six firings that took a substitute cloud row and eighty-nine that skipped. Its brief is three parts
of work for the machine: rerun `polish` and `searchui` to sort timing from regression, two concurrent
`--no-prepare` runs to prove the dynamic port fix, and record a second `bookrender` duration against
the 420.3 seconds of 2026-09-10 — part 3, the structure suite's stale header, reduces to three
clauses named in `FINDINGS/2026-11-07-structure-header.md`, and part 5, the mangled-path folder, to
deleting the folder and quoting the target per
`FINDINGS/2026-11-06-mangled-path-folder.md`. It answers three questions rather than one, because
2026-09-16 returned `polish` 114 of 114, `searchui` 96 of 96 and `bookrender` at 4.0 seconds on a
different machine. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B
— along with the flake half of 7A, so nothing in this workbook is cloud-capable any more and every
firing after 2026-12-14 skips the same way until the local rows are run or week two is planned with
cloud-capable rows in it. Week two is unplanned eighty-nine days past the end of week one, and three
of the four groups of questions below would change what a test asserts, so they are worth answering
before it is planned. The timing gap held for the ninety-third shift running: `structure`
0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

## What's waiting on Jack

Whether the daily cloud routine should keep firing, now that 2026-09-17 through 2026-12-14 have
each appended a skip entry and, on thirty-four dates out of eighty-nine, thirty-five findings
files, which is the only outcome available to it until week two is planned or the local rows are run;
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
in `FINDINGS/2026-11-06-mangled-path-folder.md`. Nothing new was added to this list on 2026-12-14,
which is the thirty-ninth date running that nothing was: everything the firing learned was a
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
out with it and is revived neither by 2026-12-13's finding nor by 2026-12-14's first test of it,
both saying where in the day a rebuild lands and not which day, the ten closed intervals between the
eleven known images reading 5, 5, 1, 5, 8, 2, 1, 3, 1 and 3 with interval eleven open at two days or
more, so no five-day rule may be rediscovered from the first four, no upper bound taken from the ten,
no floor from the two readings of 1, no length discounted for being absent from the series, which is
the mistake 2026-12-08 made, and no length credited for recurring, which is the matching error the
third reading of 1 invited and the second reading of 3 invites again, in
`FINDINGS/2026-12-14-firing-interval-reading-first-test.md`,
`FINDINGS/2026-12-13-pack-dates-fall-in-firing-second.md`,
`FINDINGS/2026-12-12-eleventh-image-span-below-whole-day.md`,
`FINDINGS/2026-12-10-tenth-image-held.md`, `FINDINGS/2026-12-09-tenth-image-pack-shrank.md` and
`FINDINGS/2026-12-08-ninth-image-interval-three.md` along with
`FINDINGS/2026-11-29-sixth-firing-gap-five.md`,
`FINDINGS/2026-12-02-sixth-image-interval-eight.md`,
`FINDINGS/2026-12-04-seventh-image-interval-two.md` and
`FINDINGS/2026-12-05-eighth-image-interval-one.md`. Reading a pack's date as part of the image
signature is ruled out, the signature being name and byte count together, and reading the byte count
as ordered at all is ruled out with it, the tenth image's pack being 13,185 bytes smaller than the
ninth's over one added commit, the eleventh's 85,993 larger than the tenth's over three, and the
unshallow pack of 2026-12-14 3,062 smaller than 2026-12-13's over a history one commit longer, which
is the second tip-built pack on record to shrink as history grows, so a count may not order two
images and a count close to one already recorded is no evidence the image held, the name settling
that alone; reading the pack byte delta as a per-commit cost is ruled out with that, ten readings of
4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685, 5,004, −13,185 and 28,664 bytes a commit neither
falling nor holding nor keeping a sign, and neither the unshallow pack's 4,675-byte growth on
2026-12-13 nor its 3,062-byte shrinkage on 2026-12-14 adding anything to it, in
`FINDINGS/2026-12-09-tenth-image-pack-shrank.md` and `FINDINGS/2026-11-24-fifth-image.md`; the
unshallow pack's own name changing while the image holds is expected, that pack being built from the
tip, as 2026-12-11, 2026-12-13 and 2026-12-14 all read. Treating all three timing kinds as one
measurement of the firing interval is what 2026-12-13 settled and what 2026-12-14 tested once and
found holding, now on four pack dates and seven spans: every pack date on record and the
provisioning writes of 2026-12-13 and 2026-12-14 fall in a seven-second band from 02:07:43 to
02:07:50 against a 02:07 UTC firing, the 02:07:47 of 2026-12-14 being the first reading taken after
the band was stated and interior to it, so an image is built at a firing, the build-to-build spans of
86,402, 259,200, 86,406 and 259,194 seconds are intervals of 1, 3, 1 and 3 days times 86,400 plus
firing-second differences of +2, 0, +6 and −6, and the provisioning series of 86,400, 86,435, 86,407,
86,394, 86,405 and 86,402 seconds is the same interval read between consecutive firings, its
41-second spread and the band's seven seconds being two views of one wobble — so reading the
build-to-build span as sitting at or above a whole number of days stays ruled out as it was on
2026-12-12, no floor at a multiple of 86,400 survives, the exactness of the 259,200 stays
coincidence, and the nearness of any of these numbers to a multiple of 86,400 carries no information
beyond the routine firing daily, in `FINDINGS/2026-12-13-pack-dates-fall-in-firing-second.md` and
`FINDINGS/2026-12-14-firing-interval-reading-first-test.md`. Giving the build-to-provisioning kind an
independent reading is ruled out entirely as of 2026-12-13 and stayed so on 2026-12-14, the kind
having three numbers and no readings: 2026-12-13's span of 86,401 seconds is one firing interval
from 02:07:44 to 02:07:45 a day later, the 172,801 seconds of 2026-12-11 and the 172,803 of
2026-12-14 are two firing intervals and a second or three on the same reading, their two-second
difference being the same wobble rather than a quantity of its own, and while every image is built at
a firing no arrival can separate the kind from the firing interval, so accumulating spans while an
image holds stays ruled out per `FINDINGS/2026-12-11-build-span-not-independent.md`, an image-behind
arrival is not sufficient either, and 2026-12-12's correction that a change of image is necessary and
not sufficient was itself too weak. A gap-0 date adds no value to the provisioning series, because
provisioning writes nothing inside `.git` there beyond the clone the image carries, so a span across
or into such a date is not a pair and must not be halved into one, as 2026-12-13's 86,401 was not;
two consecutive image-behind dates do make a pair, which is how 2026-12-14 added the sixth reading.
That provisioning tops the working tree up to the remote tip while leaving the branch refs at
the image's commit, every pack date therefore being an image's build time, was settled on 2026-11-25
in `FINDINGS/2026-11-25-pack-predates-firing.md` and held again on 2026-12-14, where the two
image-written lines under `.git/logs` carried the pack's own second of 1797041264 and only the third
line, at 1797214067, was the firing's; expecting a firing's own writes inside `.git` to reach the next
one stays ruled out on every date from 2026-11-08 to 2026-12-14. Also ruled out is reading six
objects per commit as the top-up rule, and with it reading the gap alone as the count, the objects
being the closure of the commits pushed since the image was taken with a commit's share whatever that
commit touched, whose closed form for the two commit shapes the routine produces is
`objects = 4n + 2k` for a gap `n` and `k` commits adding a findings file, fitting all twenty-three
counts read to date, holding only while every commit in the range touches that same set of paths, and
demonstrated across `FINDINGS/2026-11-17-image-fifth-firing.md`,
`FINDINGS/2026-11-23-same-gap-different-count.md` and `FINDINGS/2026-11-28-gap-four-third-count.md`;
reading an agreement between the two rules as evidence for either is ruled out, six-per-commit being
the special case `k = n`, and all eighteen agreements — 2026-11-26 through 2026-11-30, 2026-12-01,
2026-12-03 and 2026-12-04 through 2026-12-14 — having fallen either on gaps whose commits were all of
that one shape or on a gap of 0 where both rules can only give zero, so only a gap holding commits of
at least two shapes can separate them, which eighty-nine consecutive skip commits of identical shape
is why no gap has.

## What's next

A cloud shift firing next has no row to take: it should confirm from `TEST-WORKBOOK.md` that 2A, 2B,
3A, 4A, 6B and 7A's review half are still the only cloud-capable rows and still done, append a skip
entry naming 1B, commit, push and stop, rather than improvise a row — that is the ninetieth
such firing, and the eighty-nine before it are in `TEST-LOG.md` under 2026-09-17 through
2026-12-14; the fourteenth notification falls due on 2026-12-15 under the weekly condition the
2026-09-23 entry set, so a firing on that date sends it carrying the routine question alone, and a
firing on any other date sends nothing unless something changes in the repository from outside the
routine, a findings file or a reading of its own container being its own output and not meeting that
condition, which is the reasoning 2026-11-06 through 2026-12-14 all recorded. On arrival it should
run `git rev-parse --abbrev-ref HEAD` and `git status --short` before anything else and expect a
clean tree, but it should read the arrival shape rather than assume one: two shapes recur and one
mechanism explains both, now tested at gaps of 0 through 7 — provisioning tops the working tree up to
the remote tip and leaves the branch refs at the image's commit, so `HEAD` arrives detached at the
tip with `main` stale when the image is behind, as on 2026-11-09 through 2026-11-12, 2026-11-14
through 2026-11-17, 2026-11-20 through 2026-11-23, 2026-11-25 through 2026-12-01, 2026-12-03,
2026-12-06, 2026-12-07, 2026-12-10, 2026-12-11, 2026-12-13 and 2026-12-14, with three lines in
`.git/logs/HEAD` of which only the last is the firing's, and attached with a gap of 0, zero loose
objects and two lines in `.git/logs/HEAD` when the image is already current, as on 2026-11-13,
2026-11-18, 2026-11-19, 2026-11-24, 2026-12-02, 2026-12-04, 2026-12-05, 2026-12-08, 2026-12-09 and
2026-12-12; the shape tally is eleven gap-0 in thirty-seven readings counted from 2026-11-08, where
the pack lineage is counted from, and ten in thirty-two counted from 2026-11-13 where the vocabulary
began. It should read several refs with `git show-ref`, or one `git rev-parse` call per revision,
rather than pass `HEAD main origin/main` to a single `git rev-parse --short`, which takes exactly one
revision and fails with `fatal: Needed a single revision` while printing nothing, on git 2.43.0 and
regardless of whether `HEAD` is detached, tested both ways on 2026-11-23 and confirmed again on
2026-12-10. The sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only
origin/main` is correct under both shapes and was a rescue on 2026-11-20 through 2026-12-01 and again
on 2026-12-03, 2026-12-06, 2026-12-07, 2026-12-10, 2026-12-11, 2026-12-13 and 2026-12-14 and a no-op
on the eleven gap-0 dates, the fetch first being what makes the checkout's revert to the image's
commit harmless, and the gap is read with `git rev-list --count main..origin/main` after the fetch
and before the merge, which 2026-12-04 through 2026-12-14 all ran in order. Once the gap and each
commit's path list are known the loose-object count follows from the share rule in its closed form
`4n + 2k`, where `k` is read from the commits with `git diff-tree -r --name-status` and is not
derivable from the gap per `FINDINGS/2026-11-28-gap-four-third-count.md`, and at a gap of 0 both that
rule and six-per-commit can only give zero, so a 0 reading tests neither; whether the image has moved
is read from the pack's name and byte count together and read before unshallowing, since the
unshallow writes a pack of its own — on 2026-12-14 `pack-68dfd727c18263d19ccb0bfd60b0acb500dde073`
at 854,074 bytes, built from the tip — and the current signature is
`pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` at 20,738,067 bytes, the eleventh image at the commit
`f258ffc`, first seen on 2026-12-12 and so three firings old, with a matching pack meaning the image
held and a differing one meaning it moved, no further check needed, the date not part of the
signature, the byte count carrying no order, and a gap of 0 remaining a second indicator that has
agreed with the signature on all thirty-seven readings while the routine's daily push stays the only
push to `main`. When it does read a pack date it should take it with `stat -c '%y'` to the nanosecond
and transcribe the truncated second exactly, since `stat -c %Y` truncates rather than rounds and
2026-12-12 recorded this pack one second low, which 2026-12-13 corrected from the pack itself and
2026-12-14 confirmed by re-reading 1797041264 from a third container; it should expect every pack
date and every provisioning write to fall in the 02:07:43 to 02:07:50 band that
`FINDINGS/2026-12-13-pack-dates-fall-in-firing-second.md` records and
`FINDINGS/2026-12-14-firing-interval-reading-first-test.md` tested once, treat one outside that band
as news, and not read a span between two of them, or between one and its own provisioning write, as
measuring anything but the firing interval. It should still expect the cloud section's
`git pull --rebase origin main` to refuse while its own writes are unstaged, the working order being
add, commit, rebase, push, as the 2026-11-11 through 2026-12-14 log entries all record, and before
any comparison to a commit older than fifty back, `da85a6b` and `3e416c5` included, it should run
`git rev-parse --is-shallow-repository` and, if true, `git fetch --unshallow origin main`, which
touches nothing on the remote and was needed again on 2026-12-14. On the development machine the
queue is 1B first, then 3B, 4B, 5A, 5B, 6A, 7B and 7A's flake half, and row 4B's brief is unchanged —
PDF under Electron with the same assertions via outline entries, compile index written last, and the
font-resolution check made able to fail, for which 2026-09-16 is the demonstration, having reported
`Times New Roman` as resolved on a machine where `fc-match` returns `LiberationSerif-Regular.ttf` —
while any cloud shift that does get a row should follow `TEST-ROUTINE.md`'s five pre-flight steps, of
which `git checkout package-lock.json` after install and `node -e "require('electron')"` were both
needed again on 2026-09-16, and `npm run build`, which takes about a second, is what unlocks `search`,
`rank` and `lexicon`; it will find `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.5 on the eleventh
image as on the third through tenth, and `node_modules/`, `out/` and `test-results/` all absent, as
on 2026-12-14.
