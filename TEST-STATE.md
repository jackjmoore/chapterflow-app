# Test suite — current state

Rewritten in full at the end of every shift. Keep the six headings below, in this order,
even when a section is empty. Every statement carries a number, a filename or a date.
Four sentences per section, six for What's in progress. Anything needing more technical
detail than two sentences goes in a `FINDINGS/` file and gets one plain sentence here
pointing at it.

Last updated: 2026-12-16, by the ninety-first cloud shift running to take no row and run no suite.

## Where it stands

Twenty-six suites and 1,201 assertions, of which 1,197 passed in 4 minutes 19 seconds on a cloud
runner on 2026-09-16 — still the most recent full run, with the per-suite table beside the baseline
of 2026-09-10 in `FINDINGS/2026-09-16-week-one-review.md`. The four failures are `lexicon`'s
spellcheck assertion and three page-count or layout assertions, one in `pagination` and two in
`live`, which fail wherever Liberation Serif substitutes for Times New Roman, and the baseline of
2026-09-10, 17 of 21 suites and 867 assertions, is still the only development-machine number and is
what 1B reruns against. Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16,
confirmed on 2026-12-16 by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`, which is still the form every later firing should use for the
reason in `FINDINGS/2026-11-08-shallow-clone-history.md`; after unshallowing the history is 126
commits from the root, with `da85a6b` 92 back and `3e416c5` 111. `FINDINGS/` holds forty-four
files, one added on 2026-12-16, and the four groups of questions under "What's waiting on Jack" are
each traced in one of them.

## What happened last shift

The cloud firing of 2026-12-16 took no row, the ninety-first firing running to skip: this file named
1B, which `TEST-SHIFT.md` lists as local, and `TEST-WORKBOOK.md` still marks all six cloud-capable
rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 — its table
unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`, so it appended
`## 2026-12-16 — cloud shift, skipped` to `TEST-LOG.md` naming 1B as the blocking row, rewrote this
file, committed and pushed, with the checkout otherwise read only and no install, no build and no
suite run; it sent no notification, the fifteenth falling due on 2026-12-22, and repeated the
2026-10-12 check for the sixty-sixth date, finding zero issues, zero pull requests and `main` as the
only branch. The image held by its signature and did not hold by its date, which is the substantive
result: the pack read before any fetch is `pack-75204c9cef4921d28f98e93fa728f7f492b2f50a` at
20,757,842 bytes with its `.idx` at 20,364 and its `.rev` at 2,808, all four numbers matching the
twelfth image as 2026-12-15 recorded it, but all three files read 2026-12-15 02:07:42.834733938 here
against the 02:07:41.471639142 recorded yesterday, a difference of 1.363094796 seconds on a pack
whose name is a hash of its own contents — truncation excluded because both readings used
`stat -c '%y'` and `%Y` agreed with `%y` in each container, transcription excluded because the
2026-12-12 slip was a second-field digit written one low rather than an invented nine-digit fraction
carried across three rows, and freshening excluded because both readings were pre-fetch and a
freshening inside either container would have stamped that container's own date. At least one of two
banked claims is therefore false and nothing inside the container separates them — either a pack
inside an image is written once and keeps its mtime, in which case two builds both cloning `7aebe7d`
served the two containers and a signature identifies the commit carried rather than the build, or a
signature identifies one build, in which case a pack date is not a build time at all and the
build-to-build series goes entirely — and the first is carried forward as the smaller claim that
rearranges nothing else, which makes a matching signature a statement about the commit and leaves a
rebuild at an unchanged commit invisible to it, in
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`. The arrival was the image-behind shape,
twelve gap-0 now standing in thirty-nine readings counted from 2026-11-08 — `HEAD` detached at
`b9fa2eb` with both refs stale at `7aebe7d`, a clean tree, three lines in `.git/logs/HEAD` of which
the last is the firing's, six loose objects, and a gap of 1 whose single commit `b9fa2eb` adds a
findings file, so `n = 1` and `k = 1` and the share rule `4n + 2k` gives the six counted, the
twenty-fifth count it fits and the twentieth agreement with six-per-commit, which gives 6 as well
because `k = n` here — while the provisioning series took no reading, 2026-12-15 having been a gap-0
date so that the 172,801 seconds from 2026-12-14's write to this firing's 1797386868 spans two
firing intervals and is not a pair, and the unshallow's own pack grew 4,830 bytes over a history one
commit longer, a fourth tip-built reading after +4,675, −3,062 and +6,254.

## What's in progress

Shift 1B is still next and still local, deferred ninety-seven times over 2026-09-11 to 2026-12-16 —
six firings that took a substitute cloud row and ninety-one that skipped. Its brief is three parts
of work for the machine: rerun `polish` and `searchui` to sort timing from regression, two concurrent
`--no-prepare` runs to prove the dynamic port fix, and record a second `bookrender` duration against
the 420.3 seconds of 2026-09-10 — part 3, the structure suite's stale header, reduces to three
clauses named in `FINDINGS/2026-11-07-structure-header.md`, and part 5, the mangled-path folder, to
deleting the folder and quoting the target per
`FINDINGS/2026-11-06-mangled-path-folder.md`. It answers three questions rather than one, because
2026-09-16 returned `polish` 114 of 114, `searchui` 96 of 96 and `bookrender` at 4.0 seconds on a
different machine. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B
— along with the flake half of 7A, so nothing in this workbook is cloud-capable any more and every
firing after 2026-12-16 skips the same way until the local rows are run or week two is planned with
cloud-capable rows in it. Week two is unplanned ninety-one days past the end of week one, and three
of the four groups of questions below would change what a test asserts, so they are worth answering
before it is planned. The timing gap held for the ninety-fifth shift running: `structure`
0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

## What's waiting on Jack

Whether the daily cloud routine should keep firing, now that 2026-09-17 through 2026-12-16 have
each appended a skip entry and, on thirty-six dates out of ninety-one, thirty-seven findings
files, which is the only outcome available to it until week two is planned or the local rows are run;
fourteen notifications have carried this question, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06,
2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10, 2026-11-17, 2026-11-24, 2026-12-01,
2026-12-08 and 2026-12-15, all fourteen are unanswered, no issue or pull request carries an answer
either, and the fifteenth falls due on 2026-12-22. Whether `documentImageStore.deleteImage` should
ever be called, since it is exported with no caller anywhere in `src/` and a manuscript image
outlives both its removal from the text and its document's deletion while the Story Bible side
cleans up on all three paths, traced in `FINDINGS/2026-09-15-reference-rot.md`; whether front matter
should sit before or after the table of contents in compiled plain text and Markdown, since PDF and
docx put it before, traced in `FINDINGS/2026-09-14-compile-structure.md`; whether `mentionStore`
should extract a document's text the way `searchIndex` does, since the difference makes a character
named just after a chapter heading invisible to detection, demonstrated in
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
in `FINDINGS/2026-11-06-mangled-path-folder.md`. Nothing new was added to this list on 2026-12-16,
which is the forty-first date running that nothing was: everything the firing learned was a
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
out with it and is revived neither by 2026-12-13's finding nor by its first test on 2026-12-14 nor
by its failure on 2026-12-15 nor by 2026-12-16's reading, which bears on what a signature identifies
and not on which day anything is rebuilt, the eleven closed intervals between changes of signature
reading 5, 5, 1, 5, 8, 2, 1, 3, 1, 3 and 3 days with interval twelve open at one day or more, so no
five-day rule may be rediscovered from the first four, no upper bound taken from the eleven, no floor
from the two readings of 1, no length discounted for being absent from the series, which is the
mistake 2026-12-08 made, and no length credited for recurring, which is the matching error the third
reading of 1 invited, the second reading of 3 invited again and the third reading of 3 invited a
third time, two consecutive instances being the same error and not a pattern, in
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
twelfth's 19,775 larger than the eleventh's over three, and the unshallow pack of 2026-12-14 3,062
smaller than 2026-12-13's over a history one commit longer, so a count may not order two
images and a count close to one already recorded is no evidence the image held, the name settling
that alone — but as of 2026-12-16 a matching signature settles only that the commit carried and the
pack content held, since one pack read 02:07:41.471639142 on 2026-12-15 and 02:07:42.834733938 on
2026-12-16 with all four byte counts identical, so reading a pack date as an attribute of the image,
or a rebuild at an unchanged commit as something a signature can see, is ruled out, and so is
reading the build-to-build spans to the second, their firing-second differences of +2, 0, +6, −6 and
−3 being the size of that 1.363094796-second disagreement between two readings of one pack and so at
the noise of the measurement, in `FINDINGS/2026-12-16-one-signature-two-pack-dates.md`; reading the
pack byte delta as a per-commit cost is ruled out with that, eleven readings of 4,461, 3,134, 3,402,
2,590, 4,963, 5,187, 7,685, 5,004, −13,185, 28,664 and about 6,592 bytes a commit neither falling
nor holding nor keeping a sign, and the four consecutive unshallow readings of +4,675, −3,062,
+6,254 and +4,830 bytes over one added commit each adding nothing to it, in
`FINDINGS/2026-12-09-tenth-image-pack-shrank.md` and `FINDINGS/2026-11-24-fifth-image.md`; the
unshallow pack's own name changing while the image holds is expected, that pack being built from the
tip, as 2026-12-11 and 2026-12-13 through 2026-12-16 all read. Treating all three timing kinds as
one measurement of the firing interval is what 2026-12-13 settled, 2026-12-14 tested once and
2026-12-15 left standing, and what survives of it after 2026-12-16 is only that all nine readings
fall inside the 02:07 minute against a 02:07 UTC firing, so an image is built at a firing: the
02:07:43 to 02:07:50 band was withdrawn on 2026-12-15 as an envelope over five readings rather than
a bound, re-fitting its edges to 02:07:41 and 02:07:50 is ruled out as the same mistake one reading
later, 2026-12-14's reading of 02:07:47 as the band's first successful prediction is withdrawn with
it, the build-to-build spans of 86,402, 259,200, 86,406, 259,194 and 259,197 seconds are intervals
of 1, 3, 1, 3 and 3 days times 86,400 plus differences that may not be read as quantities, and the
provisioning series of 86,400, 86,435, 86,407, 86,394, 86,405 and 86,402 seconds is the same
interval read between consecutive firings — while reading that series' 41-second spread and the
withdrawn band's nine seconds as two views of one wobble stays doubtful on size, a 41-second spread
between consecutive differences implying a wander nearer twenty seconds either side than nine, so
the two agree in direction and not in magnitude, in
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`,
`FINDINGS/2026-12-15-twelfth-image-pack-date-below-band.md` and
`FINDINGS/2026-12-13-pack-dates-fall-in-firing-second.md`; reading the build-to-build span as
sitting at or above a whole number of days stays ruled out as it was on 2026-12-12, no floor at a
multiple of 86,400 survives, the exactness of the 259,200 stays coincidence, and the nearness of any
of these numbers to a multiple of 86,400 carries no information beyond the routine firing daily.
Giving the build-to-provisioning kind an independent reading is ruled out entirely as of 2026-12-13
and stayed so on 2026-12-14 through 2026-12-16, the kind having three numbers and no readings and
now a second reason besides: its first term is ambiguous by about a second, 2026-12-16's span from
pack date to reflog write reading 86,406 seconds from the date read that day and 86,407 from the one
read the day before, for the same pack; 2026-12-13's span of 86,401 seconds is one firing interval
from 02:07:44 to 02:07:45 a day later, the 172,801 seconds of 2026-12-11 and the 172,803 of
2026-12-14 are two firing intervals and a second or three on the same reading, their two-second
difference being the same wobble rather than a quantity of its own, and while every image is built at
a firing no arrival can separate the kind from the firing interval, so accumulating spans while an
image holds stays ruled out per `FINDINGS/2026-12-11-build-span-not-independent.md`, an image-behind
arrival is not sufficient either, and 2026-12-12's correction that a change of image is necessary and
not sufficient was itself too weak. A gap-0 date adds no value to the provisioning series, because
provisioning writes nothing inside `.git` there beyond the clone the image carries, so a span across
or into such a date is not a pair and must not be halved into one, as 2026-12-13's 86,401 was not,
as 2026-12-15 added nothing at all, and as 2026-12-16's 172,801 seconds from 2026-12-14 was not;
two consecutive image-behind dates do make a pair, which is how 2026-12-14 added the sixth reading.
That provisioning tops the working tree up to the remote tip while leaving the branch refs
at the image's commit was settled on 2026-11-25 in `FINDINGS/2026-11-25-pack-predates-firing.md` and
held again on 2026-12-16, where both stale refs sat at `7aebe7d` while `HEAD` was detached at the
tip; expecting a firing's own writes inside `.git` to reach the next one stays ruled out on every
date from 2026-11-08 to 2026-12-16, and reading a gap of 0 arriving with a moved image as a
disagreement between the two indicators is ruled out, a gap of 0 meaning the image sits at the remote
tip, which is where an image is immediately after a rebuild, so the two have agreed on all
thirty-nine readings and 2026-12-12 was the same pairing. Also ruled out is reading six objects per
commit as the top-up rule, and with it reading the gap alone as the count, the objects being the
closure of the commits pushed since the image was taken with a commit's share whatever that commit
touched, whose closed form for the two commit shapes the routine produces is `objects = 4n + 2k` for
a gap `n` and `k` commits adding a findings file, fitting all twenty-five counts read to date,
holding only while every commit in the range touches that same set of paths, and demonstrated across
`FINDINGS/2026-11-17-image-fifth-firing.md`, `FINDINGS/2026-11-23-same-gap-different-count.md` and
`FINDINGS/2026-11-28-gap-four-third-count.md`; reading an agreement between the two rules as
evidence for either is ruled out, six-per-commit being the special case `k = n`, and all twenty
agreements — 2026-11-26 through 2026-11-30, 2026-12-01, 2026-12-03 and 2026-12-04 through
2026-12-16 — having fallen either on gaps whose commits were all of that one shape or on a gap of 0
where both rules can only give zero, so only a gap holding commits of at least two shapes can
separate them, which ninety-one consecutive skip commits of identical shape is why no gap has.

## What's next

A cloud shift firing next has no row to take: it should confirm from `TEST-WORKBOOK.md` that 2A, 2B,
3A, 4A, 6B and 7A's review half are still the only cloud-capable rows and still done, append a skip
entry naming 1B, commit, push and stop, rather than improvise a row — that is the ninety-second
such firing, and the ninety-one before it are in `TEST-LOG.md` under 2026-09-17 through
2026-12-16; the fifteenth notification falls due on 2026-12-22 under the weekly condition the
2026-09-23 entry set, so a firing on that date sends it carrying the routine question alone, and a
firing on any other date sends nothing unless something changes in the repository from outside the
routine, a findings file or a reading of its own container being its own output and not meeting that
condition, which is the reasoning 2026-11-06 through 2026-12-16 all recorded. On arrival it should
run `git rev-parse --abbrev-ref HEAD` and `git status --short` before anything else and expect a
clean tree, but it should read the arrival shape rather than assume one: two shapes recur and one
mechanism explains both, now tested at gaps of 0 through 7 — provisioning tops the working tree up to
the remote tip and leaves the branch refs at the image's commit, so `HEAD` arrives detached at the
tip with `main` stale when the image is behind, as on 2026-11-09 through 2026-11-12, 2026-11-14
through 2026-11-17, 2026-11-20 through 2026-11-23, 2026-11-25 through 2026-12-01, 2026-12-03,
2026-12-06, 2026-12-07, 2026-12-10, 2026-12-11, 2026-12-13, 2026-12-14 and 2026-12-16, with three
lines in `.git/logs/HEAD` of which only the last is the firing's, and attached with a gap of 0, zero
loose objects and two lines in `.git/logs/HEAD` when the image is already current, as on
2026-11-13, 2026-11-18, 2026-11-19, 2026-11-24, 2026-12-02, 2026-12-04, 2026-12-05, 2026-12-08,
2026-12-09, 2026-12-12 and 2026-12-15; the shape tally is twelve gap-0 in thirty-nine readings
counted from 2026-11-08, where the pack lineage is counted from, and eleven in thirty-four counted
from 2026-11-13 where the vocabulary began. It should read several refs with `git show-ref`, or one
`git rev-parse` call per revision, rather than pass `HEAD main origin/main` to a single
`git rev-parse --short`, which takes exactly one revision and fails with `fatal: Needed a single
revision` while printing nothing, on git 2.43.0 and regardless of whether `HEAD` is detached, tested
both ways on 2026-11-23 and confirmed again on 2026-12-10. The sequence `git fetch origin main`,
`git checkout main`, `git merge --ff-only origin/main` is correct under both shapes and was a rescue
on 2026-11-20 through 2026-12-01 and again on 2026-12-03, 2026-12-06, 2026-12-07, 2026-12-10,
2026-12-11, 2026-12-13, 2026-12-14 and 2026-12-16 and a no-op on the twelve gap-0 dates, the fetch
first being what makes the checkout's revert to the image's commit harmless, and the gap is read with
`git rev-list --count main..origin/main` after the fetch and before the merge, which 2026-12-04
through 2026-12-16 all ran in order. Once the gap and each commit's path list are known the
loose-object count follows from the share rule in its closed form `4n + 2k`, where `k` is read from
the commits with `git diff-tree -r --name-status` and is not derivable from the gap per
`FINDINGS/2026-11-28-gap-four-third-count.md`, and at a gap of 0 both that rule and six-per-commit
can only give zero while a gap of 1 from a single findings commit makes `k = n` and gives 6 either
way, so neither reading tests one rule against the other; whether the image carries the same commit
is read from the pack's name and byte count together and read before unshallowing, since the
unshallow writes a pack of its own — on 2026-12-16 `pack-f05ecde07dee8ba7b9cbe633f1c96c082c2bf63d`
at 865,158 bytes, built from the tip — and the current signature is
`pack-75204c9cef4921d28f98e93fa728f7f492b2f50a` at 20,757,842 bytes, the twelfth image at the commit
`7aebe7d`, first seen on 2026-12-15 and so two firings old, with a matching signature meaning the
commit and the pack content held and a differing one meaning the commit moved, the date not part of
the signature, the byte count carrying no order, and a rebuild at an unchanged commit invisible to
the signature altogether per `FINDINGS/2026-12-16-one-signature-two-pack-dates.md`, while a gap of 0
remains a second indicator that has agreed with the signature on all thirty-nine readings as long as
the routine's daily push stays the only push to `main`. When it does read a pack date it should take
it with `stat -c '%y'` to the nanosecond and transcribe the truncated second exactly, since
`stat -c %Y` truncates rather than rounds and 2026-12-12 recorded a pack one second low, which
2026-12-13 corrected and 2026-12-14 confirmed from a third container; it should expect a pack date
or provisioning write inside the 02:07 minute against the 02:07 UTC firing and nothing narrower,
should not re-fit the withdrawn 02:07:43 to 02:07:50 band to its new extremes, and should not read a
pack date as an attribute of the image or compute a span from one at all, since two containers read
this one pack 1.363094796 seconds apart with all four byte counts identical, so a difference of a
second or two between any two such readings is the noise of the reading and not a quantity, per
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`. It should still expect
the cloud section's `git pull --rebase origin main` to refuse while its own writes are unstaged, the
working order being add, commit, rebase, push, as the 2026-11-11 through 2026-12-16 log entries all
record, and before any comparison to a commit older than fifty back, `da85a6b` and `3e416c5`
included, it should run `git rev-parse --is-shallow-repository` and, if true,
`git fetch --unshallow origin main`, which touches nothing on the remote and was needed again on
2026-12-16. On the development machine the queue is 1B first, then 3B, 4B, 5A, 5B, 6A, 7B and 7A's
flake half, and row 4B's brief is unchanged — PDF under Electron with the same assertions via
outline entries, compile index written last, and the font-resolution check made able to fail, for
which 2026-09-16 is the demonstration, having reported `Times New Roman` as resolved on a machine
where `fc-match` returns `LiberationSerif-Regular.ttf` — while any cloud shift that does get a row
should follow `TEST-ROUTINE.md`'s five pre-flight steps, of which `git checkout package-lock.json`
after install and `node -e "require('electron')"` were both needed again on 2026-09-16, and
`npm run build`, which takes about a second, is what unlocks `search`, `rank` and `lexicon`; it will
find `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.5 on the twelfth image as on the third through
eleventh, and `node_modules/`, `out/` and `test-results/` all absent, all four confirmed on
2026-12-16.
