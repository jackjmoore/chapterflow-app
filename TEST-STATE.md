# Test suite — current state

Rewritten in full at the end of every shift. Keep the six headings below, in this order,
even when a section is empty. Every statement carries a number, a filename or a date.
Four sentences per section, six for What's in progress. Anything needing more technical
detail than two sentences goes in a `FINDINGS/` file and gets one plain sentence here
pointing at it.

Last updated: 2026-12-18, by the ninety-third cloud shift running to take no row and run no suite.

## Where it stands

Twenty-six suites and 1,201 assertions, of which 1,197 passed in 4 minutes 19 seconds on a cloud
runner on 2026-09-16 — still the most recent full run, with the per-suite table beside the baseline
of 2026-09-10 in `FINDINGS/2026-09-16-week-one-review.md`. The four failures are `lexicon`'s
spellcheck assertion and three page-count or layout assertions, one in `pagination` and two in
`live`, which fail wherever Liberation Serif substitutes for Times New Roman, and the baseline of
2026-09-10, 17 of 21 suites and 867 assertions, is still the only development-machine number and is
what 1B reruns against. Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16,
confirmed on 2026-12-18 by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`, which is still the form every later firing should use for the
reason in `FINDINGS/2026-11-08-shallow-clone-history.md`; after unshallowing the history is 128
commits from the root, with `da85a6b` 94 back and `3e416c5` 113. `FINDINGS/` holds forty-six files,
one added on 2026-12-18, and the four groups of questions under "What's waiting on Jack" are each
traced in one of them.

## What happened last shift

The cloud firing of 2026-12-18 took no row, the ninety-third firing running to skip: this file named
1B, which `TEST-SHIFT.md` lists as local, and `TEST-WORKBOOK.md` still marks all six cloud-capable
rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 — its table
unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`, so it appended
`## 2026-12-18 — cloud shift, skipped` to `TEST-LOG.md` naming 1B as the blocking row, rewrote this
file, committed and pushed, with the checkout otherwise read only and no install, no build and no
suite run; it sent no notification, the fifteenth falling due on 2026-12-22, and repeated the
2026-10-12 check for the sixty-eighth date, finding zero issues, zero pull requests and `main` as the
only branch. The image held, the pack read before any fetch being
`pack-7815e19dd2a046cf25e355f0cd862d70b8349817` at 20,775,886 bytes with its `.idx` at 20,476 and its
`.rev` at 2,824, every number matching the thirteenth image and the commit still `9d1d983`, so
interval thirteen is open at two days or more. The substantive result is a disagreement in a number
that cannot disagree: the two clone lines in `.git/logs/HEAD` read 1797473276, where 2026-12-17 twice
recorded the same two lines at 1797473277, and a reflog seconds field is a literal integer in a text
file rather than an mtime, so the two readings cannot both be of one file — either one transcription
was derived from the pack's second rather than read, or two builds of the thirteenth image ran about
a third of a second apart straddling 02:07:57.0 and shared a signature, which is the blind spot
2026-12-16 named, and this container separates neither. Three things follow: the reflog second is
read from the file and never written as the pack's second, the 1.363094796-second figure is no longer
established as noise so 2026-12-17's "eleven times the noise" loses its denominator while keeping its
conclusion by the weaker route, and a build-to-provisioning span's first term is ambiguous by a whole
second. The pack itself read 02:07:56.691539721 against yesterday's 02:07:57.016861084 for the same
three files, a second pair of same-pack readings 0.325321363 seconds apart, which gives the
interval-twelve span four values from 172,813.856805783 to 172,815.545221942 seconds, one span spread
over 1.688416159 seconds and in every case two days plus thirteen to sixteen seconds. The arrival was
the image-behind shape, twenty-eighth in forty-one readings from 2026-11-08, with a gap of 1 and 6
loose objects against `4n + 2k` at `n = 1, k = 1`, and the unshallow pack came back byte-identical to
yesterday's over a history one commit longer, withdrawing the "built from the tip" account, all in
`FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`.

## What's in progress

Shift 1B is still next and still local, deferred ninety-nine times over 2026-09-11 to 2026-12-18 —
six firings that took a substitute cloud row and ninety-three that skipped. Its brief is three parts
of work for the machine: rerun `polish` and `searchui` to sort timing from regression, two concurrent
`--no-prepare` runs to prove the dynamic port fix, and record a second `bookrender` duration against
the 420.3 seconds of 2026-09-10 — part 3, the structure suite's stale header, reduces to three
clauses named in `FINDINGS/2026-11-07-structure-header.md`, and part 5, the mangled-path folder, to
deleting the folder and quoting the target per
`FINDINGS/2026-11-06-mangled-path-folder.md`. It answers three questions rather than one, because
2026-09-16 returned `polish` 114 of 114, `searchui` 96 of 96 and `bookrender` at 4.0 seconds on a
different machine. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B
— along with the flake half of 7A, so nothing in this workbook is cloud-capable any more and every
firing after 2026-12-18 skips the same way until the local rows are run or week two is planned with
cloud-capable rows in it. Week two is unplanned ninety-three days past the end of week one, and three
of the four groups of questions below would change what a test asserts, so they are worth answering
before it is planned. The timing gap held for the ninety-seventh shift running: `structure`
0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

## What's waiting on Jack

Whether the daily cloud routine should keep firing, now that 2026-09-17 through 2026-12-18 have
each appended a skip entry and, on thirty-eight dates out of ninety-three, thirty-nine findings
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
in `FINDINGS/2026-11-06-mangled-path-folder.md`. Nothing new was added to this list on 2026-12-18,
which is the forty-third date running that nothing was: everything the firing learned was a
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
by its failure on 2026-12-15 nor by 2026-12-16's reading nor by the thirteenth image's arrival on
2026-12-17 nor by its holding on 2026-12-18, the twelve closed intervals between changes of signature
reading 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3 and 2 days with interval thirteen open at two days or more,
so no five-day rule may be rediscovered from the first four, no upper bound taken from the twelve, no
floor from the two readings of 1, no length discounted for being absent from the series, which is the
mistake 2026-12-08 made, and no length credited for recurring, which is the matching error the third
reading of 1 invited, the second reading of 3 invited again, the third reading of 3 invited a third
time and the second reading of 2 invites now, two consecutive instances being the same error and not a
pattern, in `FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`,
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
twelfth's 19,775 larger than the eleventh's over three and the thirteenth's 18,044 larger than the
twelfth's over two, so a count may not order two images and a count close to one already recorded is
no evidence the image held, the name settling that alone — while a matching signature settles only
that the commit carried and the pack content held, two containers having now read one pack
1.363094796 seconds apart on 2026-12-15 and 2026-12-16 and another 0.325321363 seconds apart on
2026-12-17 and 2026-12-18 with all byte counts identical both times, so reading a pack date as an
attribute of the image, or a rebuild at an unchanged commit as something a signature can see, is
ruled out, per `FINDINGS/2026-12-16-one-signature-two-pack-dates.md`; reading the pack byte delta as
a per-commit cost is ruled out with that, twelve readings of 4,461, 3,134, 3,402, 2,590, 4,963,
5,187, 7,685, 5,004, −13,185, 28,664, about 6,592 and about 9,022 bytes a commit neither falling nor
holding nor keeping a sign, and reading the unshallow pack's name or byte count as a series tracking
history length is now ruled out alongside, its five deltas of +4,675, −3,062, +6,254, +4,830 and
−613 bytes over one added commit each not being a series with a sixth term of 0: on 2026-12-18 the
unshallow pack came back as `pack-fbe0c6e82f09b5ef7a3118350d2c2041dddd2366` at 864,545 bytes over 128
commits, the same name and bytes as 2026-12-17's over 127, so the "built from the tip" account that
five consecutive changing readings rested on is withdrawn, and neither replacement fits both pairs —
building from the shallow boundary explains 2026-12-18, `ca5766d` having been local before the
unshallow, but not the twelfth image holding across 2026-12-15 and 2026-12-16 while its pack changed,
and building from the client's `have` set explains that pair but then 2026-12-18's should have
differed too — in `FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`,
`FINDINGS/2026-12-09-tenth-image-pack-shrank.md` and `FINDINGS/2026-11-24-fifth-image.md`. Reading a
reflog's seconds field as corroboration of the pack's second is ruled out as of 2026-12-18: the two
clone lines in `.git/logs/HEAD` read 1797473276 there against the 1797473277 that
2026-12-17 recorded twice for the same two lines, a literal integer in a text file cannot be
re-materialised at another value the way an mtime can, and each container was internally consistent —
reflog second and truncated pack second both 02:07:56 on one date and both 02:07:57 on the other — so
the correspondence holds within a container without fixing the second, the reflog second must be read
from the file and transcribed as its own number, and the 1.363094796-second figure is no longer
established as noise in the measurement, which costs 2026-12-17's "about eleven times the noise" its
denominator while leaving its conclusion standing by the weaker route that 15.5 seconds exceeds any
disagreement yet seen between two readings of one pack. Reading the build-to-build spans to the
second stays ruled out, the six deviations of +2, 0, +6, −6, −3 and somewhere in +13.9 to +15.5
seconds spanning about 21.5 seconds and bounding the wobble without being a quantity to accumulate or
predict from, that spread agreeing in magnitude with the provisioning series' 41 seconds once the
withdrawn band's nine seconds is dropped, the interval-twelve span alone having four values from
172,813.856805783 to 172,815.545221942 seconds across two readings of each image's pack, and the
whole reading staying conditional on the account that a pack inside an image is written once and
keeps its mtime — an account 2026-12-18's second candidate explanation would overturn, two builds a
third of a second apart being two writes and not one. Treating all three timing kinds as one
measurement of the firing interval is what 2026-12-13 settled, 2026-12-14 tested once and 2026-12-15
left standing, and what survives of it is only that all eleven readings fall inside the 02:07 minute
against a 02:07 UTC firing, so an image is built at a firing: the 02:07:43 to 02:07:50 band was
withdrawn on 2026-12-15 as an envelope over five readings rather than a bound, re-fitting its edges
to 02:07:41 and 02:07:50 was ruled out as the same mistake one reading later, re-fitting them now to
02:07:41 and 02:07:57 would be that mistake a third time, 2026-12-14's reading of 02:07:47 as the
band's first successful prediction is withdrawn with it, the build-to-build spans of 86,402, 259,200,
86,406, 259,194, 259,197 and about 172,814 seconds are intervals of 1, 3, 1, 3, 3 and 2 days times
86,400 plus deviations that bound the wobble and are not quantities, and the provisioning series of
86,400, 86,435, 86,407, 86,394, 86,405 and 86,402 seconds is the same interval read between
consecutive firings; reading the build-to-build span as sitting at or above a whole number of days
stays ruled out as it was on 2026-12-12, no floor at a multiple of 86,400 survives, the exactness of
the 259,200 stays coincidence, and the nearness of any of these numbers to a multiple of 86,400
carries no information beyond the routine firing daily. Giving the build-to-provisioning kind an
independent reading is ruled out entirely as of 2026-12-13 and stayed so on 2026-12-14 through
2026-12-18, the kind having three numbers and no readings and now a second reason besides: its first
term is ambiguous by about a second, 2026-12-16's span from pack date to reflog write reading 86,406
seconds from the date read that day and 86,407 from the one read the day before, and 2026-12-18's
reading 86,390 from its own reading of the pack and 86,389 from 2026-12-17's, which is a whole second
and not a fraction; 2026-12-13's span of 86,401 seconds is one firing interval from 02:07:44 to
02:07:45 a day later, the 172,801 seconds of 2026-12-11 and the 172,803 of 2026-12-14 are two firing
intervals and a second or three on the same reading, and while every image is built at a firing no
arrival can separate the kind from the firing interval, so accumulating spans while an image holds
stays ruled out per `FINDINGS/2026-12-11-build-span-not-independent.md`, an image-behind arrival is
not sufficient either, and 2026-12-12's correction that a change of image is necessary and not
sufficient was itself too weak. A gap-0 date adds no value to the provisioning series, because
provisioning writes nothing inside `.git` there beyond the clone the image carries, as 2026-12-17
read directly with both reflog lines at the pack's own second and as 2026-12-15 read at 1797300461,
so a gap-0 date gives one write and not two readings and a span across or into such a date is not a
pair and must not be halved into one, as 2026-12-13's 86,401 was not, as 2026-12-15 added nothing at
all, as 2026-12-16's 172,801 seconds from 2026-12-14 was not, as 2026-12-17's 86,409 seconds from
2026-12-16's provisioning write was not, and as 2026-12-18 added nothing either, 2026-12-17 having
been a gap-0 date so that 2026-12-16 and 2026-12-18 are not consecutive image-behind dates; two
consecutive image-behind dates do make a pair, which is how 2026-12-14 added the sixth reading. That
provisioning tops the working tree up to the remote tip while leaving the branch refs at the image's
commit was settled on 2026-11-25 in `FINDINGS/2026-11-25-pack-predates-firing.md` and held again on
2026-12-18; expecting a firing's own writes inside `.git` to reach the next one stays ruled out on
every date from 2026-11-08 to 2026-12-18, and reading a gap of 0 arriving with a moved image as a
disagreement between the two indicators is ruled out, a gap of 0 meaning the image sits at the remote
tip, which is where an image is immediately after a rebuild, so the two have agreed on all forty-one
readings. Also ruled out is reading six objects per commit as the top-up rule, and with it reading
the gap alone as the count, the objects being the closure of the commits pushed since the image was
taken with a commit's share whatever that commit touched, whose closed form for the two commit shapes
the routine produces is `objects = 4n + 2k` for a gap `n` and `k` commits adding a findings file,
fitting all twenty-seven counts read to date, holding only while every commit in the range touches
that same set of paths, and demonstrated across `FINDINGS/2026-11-17-image-fifth-firing.md`,
`FINDINGS/2026-11-23-same-gap-different-count.md` and `FINDINGS/2026-11-28-gap-four-third-count.md`;
reading an agreement between the two rules as evidence for either is ruled out, six-per-commit being
the special case `k = n`, and all twenty-two agreements — 2026-11-26 through 2026-11-30, 2026-12-01,
2026-12-03 and 2026-12-04 through 2026-12-18 — having fallen either on gaps whose commits were all of
that one shape or on a gap of 0 where both rules can only give zero, so only a gap holding commits of
at least two shapes can separate them, which ninety-three consecutive skip commits of identical shape
is why no gap has.

## What's next

A cloud shift firing next has no row to take: it should confirm from `TEST-WORKBOOK.md` that 2A, 2B,
3A, 4A, 6B and 7A's review half are still the only cloud-capable rows and still done, append a skip
entry naming 1B, commit, push and stop, rather than improvise a row — that is the ninety-fourth
such firing, and the ninety-three before it are in `TEST-LOG.md` under 2026-09-17 through
2026-12-18; the fifteenth notification falls due on 2026-12-22 under the weekly condition the
2026-09-23 entry set, so a firing on that date sends it carrying the routine question alone, and a
firing on any other date sends nothing unless something changes in the repository from outside the
routine, a findings file or a reading of its own container being its own output and not meeting that
condition, which is the reasoning 2026-11-06 through 2026-12-18 all recorded. On arrival it should
run `git rev-parse --abbrev-ref HEAD` and `git status --short` before anything else and expect a
clean tree, but it should read the arrival shape rather than assume one: two shapes recur and one
mechanism explains both, now tested at gaps of 0 through 7 — provisioning tops the working tree up to
the remote tip and leaves the branch refs at the image's commit, so `HEAD` arrives detached at the
tip with `main` stale when the image is behind, as on 2026-11-09 through 2026-11-12, 2026-11-14
through 2026-11-17, 2026-11-20 through 2026-11-23, 2026-11-25 through 2026-12-01, 2026-12-03,
2026-12-06, 2026-12-07, 2026-12-10, 2026-12-11, 2026-12-13, 2026-12-14, 2026-12-16 and 2026-12-18,
with three lines in `.git/logs/HEAD` of which only the last is the firing's, and attached with a gap
of 0, zero loose objects and two lines in `.git/logs/HEAD` when the image is already current, as on
2026-11-13, 2026-11-18, 2026-11-19, 2026-11-24, 2026-12-02, 2026-12-04, 2026-12-05, 2026-12-08,
2026-12-09, 2026-12-12, 2026-12-15 and 2026-12-17; the shape tally is thirteen gap-0 in forty-one
readings counted from 2026-11-08, where the pack lineage is counted from, and twelve in thirty-six
counted from 2026-11-13 where the vocabulary began. It should read several refs with `git show-ref`,
or one `git rev-parse` call per revision, rather than pass `HEAD main origin/main` to a single
`git rev-parse --short`, which takes exactly one revision and fails with `fatal: Needed a single
revision` while printing nothing, on git 2.43.0 and regardless of whether `HEAD` is detached, tested
both ways on 2026-11-23 and confirmed again on 2026-12-10. The sequence `git fetch origin main`,
`git checkout main`, `git merge --ff-only origin/main` is correct under both shapes and was a rescue
on 2026-11-20 through 2026-12-01 and again on 2026-12-03, 2026-12-06, 2026-12-07, 2026-12-10,
2026-12-11, 2026-12-13, 2026-12-14, 2026-12-16 and 2026-12-18 and a no-op on the thirteen gap-0
dates, the fetch first being what makes the checkout's revert to the image's commit harmless, and the
gap is read with `git rev-list --count main..origin/main` after the fetch and before the merge, which
2026-12-04 through 2026-12-18 all ran in order. Once the gap and each commit's path list are known
the loose-object count follows from the share rule in its closed form `4n + 2k`, where `k` is read
from the commits with `git diff-tree -r --name-status` and is not derivable from the gap per
`FINDINGS/2026-11-28-gap-four-third-count.md`, and at a gap of 0 both that rule and six-per-commit
can only give zero while a gap of 1 from a single findings commit makes `k = n` and gives 6 either
way, so neither reading tests one rule against the other; whether the image carries the same commit
is read from the pack's name and byte count together and read before unshallowing, since the
unshallow writes a pack of its own — on 2026-12-18 `pack-fbe0c6e82f09b5ef7a3118350d2c2041dddd2366` at
864,545 bytes, the same name and bytes as 2026-12-17's over a history one commit shorter, which is
why that pack is no longer read as a series and no longer said to be built from the tip — and the
current signature is `pack-7815e19dd2a046cf25e355f0cd862d70b8349817` at 20,775,886 bytes, the
thirteenth image at the commit `9d1d983`, first seen on 2026-12-17 and so two firings old, with a
matching signature meaning the commit and the pack content held and a differing one meaning the
commit moved, the date not part of the signature, the byte count carrying no order, and a rebuild at
an unchanged commit invisible to the signature altogether per
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`, while a gap of 0 remains a second indicator
that has agreed with the signature on all forty-one readings as long as the routine's daily push
stays the only push to `main`. When it does read a pack date it should take it with `stat -c '%y'` to
the nanosecond and transcribe the truncated second exactly, since `stat -c %Y` truncates rather than
rounds and 2026-12-12 recorded a pack one second low, which 2026-12-13 corrected and 2026-12-14
confirmed from a third container; it should read any reflog second from `.git/logs/HEAD` and
transcribe it as its own number rather than as the pack's second, two containers having read the
thirteenth image's two clone lines as 1797473276 and 1797473277, which an mtime difference cannot
explain and which leaves the reflog no longer usable as corroboration per
`FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`. It should expect a pack date
or provisioning write inside the 02:07 minute against the 02:07 UTC firing and nothing narrower, and
should not re-fit the withdrawn 02:07:43 to 02:07:50 band to its new extremes, which would be the
third attempt at one mistake; it should not read a pack date as an attribute of the image, two pairs
of same-pack readings now standing 1.363094796 and 0.325321363 seconds apart with all byte counts
identical, while a difference of fourteen or fifteen seconds between two images' pack dates is larger
than either and is a reading, the six build-to-build deviations running −6 to about +15.5 seconds and
bounding the wobble at about 21.5 seconds without becoming a quantity. It should still expect the
cloud section's `git pull --rebase origin main` to refuse while its own writes are unstaged, the
working order being add, commit, rebase, push, as the 2026-11-11 through 2026-12-18 log entries all
record, and before any comparison to a commit older than fifty back, `da85a6b` and `3e416c5`
included, it should run `git rev-parse --is-shallow-repository` and, if true,
`git fetch --unshallow origin main`, which touches nothing on the remote and was needed again on
2026-12-18. On the development machine the queue is 1B first, then 3B, 4B, 5A, 5B, 6A, 7B and 7A's
flake half, and row 4B's brief is unchanged — PDF under Electron with the same assertions via
outline entries, compile index written last, and the font-resolution check made able to fail, for
which 2026-09-16 is the demonstration, having reported `Times New Roman` as resolved on a machine
where `fc-match` returns `LiberationSerif-Regular.ttf` — while any cloud shift that does get a row
should follow `TEST-ROUTINE.md`'s five pre-flight steps, of which `git checkout package-lock.json`
after install and `node -e "require('electron')"` were both needed again on 2026-09-16, and
`npm run build`, which takes about a second, is what unlocks `search`, `rank` and `lexicon`; it will
find `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.5 on the thirteenth image as on the third
through twelfth, and `node_modules/`, `out/` and `test-results/` all absent, all four confirmed on
2026-12-18.
