# Test suite — current state

Rewritten in full at the end of every shift. Keep the six headings below, in this order,
even when a section is empty. Every statement carries a number, a filename or a date.
Four sentences per section, six for What's in progress. Anything needing more technical
detail than two sentences goes in a `FINDINGS/` file and gets one plain sentence here
pointing at it.

Last updated: 2026-12-23, by the ninety-seventh cloud shift running to take no row and run no suite.

## Where it stands

Twenty-six suites and 1,201 assertions, of which 1,197 passed in 4 minutes 19 seconds on a cloud
runner on 2026-09-16 — still the most recent full run, with the per-suite table beside the baseline
of 2026-09-10 in `FINDINGS/2026-09-16-week-one-review.md`. The four failures are `lexicon`'s
spellcheck assertion and three page-count or layout assertions, one in `pagination` and two in
`live`, which fail wherever Liberation Serif substitutes for Times New Roman, and the baseline of
2026-09-10, 17 of 21 suites and 867 assertions, is still the only development-machine number and is
what 1B reruns against. Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16,
confirmed on 2026-12-23 by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`, which is still the form every later firing should use for the
reason in `FINDINGS/2026-11-08-shallow-clone-history.md`; after unshallowing the history is 132
commits from the root, with `da85a6b` 98 back and `3e416c5` 117. `FINDINGS/` holds fifty files, one
added on 2026-12-23, and the five groups of questions under "What's waiting on Jack" are each traced
in one of them or stated in full there.

## What happened last shift

The cloud firing of 2026-12-23 took no row, the ninety-seventh firing running to skip: this file
named 1B, which `TEST-SHIFT.md` lists as local, and `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 —
its table unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` and by
reading the table, so it appended `## 2026-12-23 — cloud shift, skipped` to `TEST-LOG.md` naming 1B
as the blocking row, rewrote this file, committed and pushed, with the checkout otherwise read only
and no install, no build and no suite run; it repeated the 2026-10-12 check for the seventy-second
date, finding zero issues, zero pull requests and `main` as the only branch, and the daily series is
unbroken since 2026-12-20, so 2026-12-19 stays the only missing date since 2026-09-17. The
substantive result is that a reading taken the day before did not reproduce on an image that held:
the fifteenth image's signature `pack-b3489c060729ed2fc00ed18d11e251907c1a7081` at 20,812,145 bytes
at the commit `63bfe91` is unchanged, leaving interval fifteen open at one day and the thirteen
closed readings still 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2 and 2, yet the two reflog lines the image
carries both read 1797905272 where 2026-12-22 recorded them as 1797905272 and 1797905273, which is
the second instance of the 2026-12-18 kind and reinforces its ruling rather than opening anything.
The same pack's sub-second also differs, 1797905272.500188302 today against 1797905272.826562882
yesterday, a fourth same-image pair at −0.326374580 seconds beside +1.363094796, −0.325321363 and
+0.292076199, and although the two reflog disagreements fall on the two negative differences, whose
magnitudes are 0.001053217 apart, reading that two-and-two split as a rule is declined. The firing
was dispatched at 02:07:46.769907 UTC by `last_fired_at` and 02:07:46.721752 by `last_run.fired_at`,
a 0.048155-second difference against 0.039161 and 0.039455, and `next_run_at` read 02:07:24.906360
for a fourth consecutive date with only the date advancing, so the four figures against that planned
instant are about −337.466782 reconstructed for 2026-12-20, +16.626306 for 2026-12-21, +24.566992
for 2026-12-22 and +21.863547 for today, the third late reading being smaller than the second and so
no direction, while the firing-to-firing span read 86,397.296555 seconds, short of a whole day where
the previous two ran long, and `updated_at` still equals `created_at` of
2026-09-10T17:27:00.432349Z. The arrival was the image-behind shape for the thirtieth time in
forty-five readings, with a gap of 1, six loose objects matching `4n + 2k` at `n = 1` and `k = 1`,
three reflog lines and provisioning's first loose object written 2.455199059 seconds after the
firing, the second reading of that kind, all in
`FINDINGS/2026-12-23-fifteenth-image-held-reflog-disagrees-again.md`.

## What's in progress

Shift 1B is still next and still local, deferred a hundred and three times over 2026-09-11 to
2026-12-23 — six firings that took a substitute cloud row and ninety-seven that skipped. Its brief is
three parts of work for the machine: rerun `polish` and `searchui` to sort timing from regression, two
concurrent `--no-prepare` runs to prove the dynamic port fix, and record a second `bookrender`
duration against the 420.3 seconds of 2026-09-10 — part 3, the structure suite's stale header,
reduces to three clauses named in `FINDINGS/2026-11-07-structure-header.md`, and part 5, the
mangled-path folder, to deleting the folder and quoting the target per
`FINDINGS/2026-11-06-mangled-path-folder.md`. It answers three questions rather than one, because
2026-09-16 returned `polish` 114 of 114, `searchui` 96 of 96 and `bookrender` at 4.0 seconds on a
different machine. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B
— along with the flake half of 7A, so nothing in this workbook is cloud-capable any more and every
firing after 2026-12-23 skips the same way until the local rows are run or week two is planned with
cloud-capable rows in it. Week two is unplanned ninety-eight days past the end of week one, and three
of the five groups of questions below would change what a test asserts, so they are worth answering
before it is planned. The timing gap held for the hundred-and-first shift running: `structure`
0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

## What's waiting on Jack

Whether the daily cloud routine should keep firing, now that 2026-09-17 through 2026-12-23 have
each appended a skip entry and, on forty-two dates out of ninety-seven, forty-three findings files,
which is the only outcome available to it until week two is planned or the local rows are run;
fifteen notifications have carried this question, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06,
2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10, 2026-11-17, 2026-11-24, 2026-12-01,
2026-12-08, 2026-12-15 and 2026-12-20, all fifteen are unanswered, no issue or pull request carries an
answer either, and the sixteenth falls due on 2026-12-27. Raised on 2026-12-20 and still open:
whether the absence of any 2026-12-19 entry or commit should be chased on Jack's side, since the
container can tell only that all ninety-five firings before it committed and that one did not, not
whether 2026-12-19 fired and died or never fired, and the answer decides whether a missing date is a
routine fact to record or a fault to fix — 2026-12-21, 2026-12-22 and 2026-12-23 all fired and
committed, so the break is one date and not a stoppage. Whether `documentImageStore.deleteImage`
should ever be called, since it is exported with no caller anywhere in `src/` and a manuscript image
outlives both its removal from the text and its document's deletion while the Story Bible side cleans
up on all three paths, traced in `FINDINGS/2026-09-15-reference-rot.md`; whether front matter should
sit before or after the table of contents in compiled plain text and Markdown, since PDF and docx put
it before, traced in `FINDINGS/2026-09-14-compile-structure.md`; whether `mentionStore` should
extract a document's text the way `searchIndex` does, since the difference makes a character named
just after a chapter heading invisible to detection, demonstrated in
`FINDINGS/2026-09-13-fixture-generator.md`; and whether `duplicateNode` and `deleteNode` should write
the binder on the other side of the document content they copy or remove, traced in
`FINDINGS/2026-09-12-binder-part-two.md` and compounded by 6B's finding that `binder:delete` cascades
into comments and mentions after the binder is already written. Whether the fifteen stores without the
`loadFailed` guard should refuse to write when their file cannot be read, listed store by store in
`FINDINGS/2026-09-11-filesystem-part-one.md`, whether the eight polish failures of 2026-09-10 should
be fixed if 1B confirms them, which is a renderer change and needs visual confirmation, whether
`pagination` and `live` should hold page-count and layout assertions at all, since three of them fail
on any machine without Times New Roman and `TESTING-PLAN.md`'s font constraint says nothing may assert
them, and whether `scripts/make-demo-project.mjs` should reject a relative target outright, a one-line
main-process change that could carry a test beside it, raised in
`FINDINGS/2026-11-06-mangled-path-folder.md`.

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
Reading the firing minute as a property of the routine is ruled out as of 2026-12-20 and has held so
through 2026-12-23, the firing having been dispatched at 02:01:47.439578 UTC on the first date,
02:07:41.532666 on the second, 02:07:49.473352 on the third and 02:07:46.769907 on the fourth, so the
minute moves in both directions and a reading inside 02:07 is evidence of nothing; the withdrawn
02:07:43 to 02:07:50 band and its surviving half go with it, re-fitting any band to the new extremes
stays the mistake it was on 2026-12-15 and 2026-12-16 and is revived neither by 2026-12-22's firing
landing inside the withdrawn band nor by 2026-12-23's landing just below it, and reading the six
build-to-build deviations of +2, 0, +6, −6, −3 and about +13.9 to +15.5 seconds as a container-build
wobble bounded at about 21.5 seconds is ruled out with it, those figures being at least partly
scheduler jitter whose spread has no bound at tens of seconds. Reading either the stored
`cron_expression` of `0 2 * * *` or `next_run_at` as predicting the firing second is ruled out as of
2026-12-21 and reinforced on 2026-12-22 and 2026-12-23, the cron naming 02:00, `next_run_at` carrying
02:07:24.906360 for the 2026-12-21 through 2026-12-24 targets alike with only the date advancing, and
the four firings landing about 337.466782 seconds before that instant, 16.626306 after, 24.566992
after and 21.863547 after, so four quantities are in hand with no two in agreement, three consecutive
late readings whose third is smaller than its second are not a direction and nothing may be fitted
across them, while the 337.466782 figure is reconstructed from a sub-second no container read for
that date, the 0.039161, 0.039455 and 0.048155 second differences between `last_fired_at` and
`last_run.fired_at` are three readings and not a constant, and the firing-to-firing spans of
86,754.093088, 86,407.940686 and 86,397.296555 seconds are the minute wandering and not a quantity to
accumulate, the third having changed sign, per
`FINDINGS/2026-12-23-fifteenth-image-held-reflog-disagrees-again.md` and
`FINDINGS/2026-12-21-firing-second-against-its-schedule.md`. What replaces them is the trigger's own
`last_fired_at`, read with `get_trigger`, against which the fourteenth image's pack was written
2.723632812 seconds later on 2026-12-20, the fifteenth image's pack 3.353210882 seconds later on
2026-12-22, this firing's provisioning write 2.467334 seconds or more later on 2026-12-21 and
2.455199059 later on 2026-12-23, which are two kinds and not four readings of one, each kind now
having two readings. Predicting the arrival gap is ruled out, whether by adding one per day, by
adding the previous firing's push count or by counting from the previous firing at all, the gap being
the commits pushed since the image was taken while the image's date moves without notice, read with
`git rev-list --count main..origin/main` after a fetch per `FINDINGS/2026-11-15-image-held.md` and
`FINDINGS/2026-11-19-image-moved-after-one-firing.md`; predicting when the image next moves is ruled
out with it and is revived neither by 2026-12-13's finding nor by its first test on 2026-12-14 nor
by its failure on 2026-12-15 nor by 2026-12-16's reading nor by the thirteenth image's arrival on
2026-12-17 nor by its holding on 2026-12-18 nor by the fourteenth's arrival on 2026-12-20 nor by its
holding on 2026-12-21 nor by the fifteenth's arrival on 2026-12-22 nor by its holding on 2026-12-23,
the thirteen closed intervals between changes of signature reading 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2
and 2 days with interval thirteen closed at either two days or three and so not a reading at all,
there having been no container on 2026-12-19, and interval fifteen open at one day, so no five-day
rule may be rediscovered from the first four, no upper bound taken from the thirteen, no floor from
the two readings of 1, no length discounted for being absent from the series, which is the mistake
2026-12-08 made, no length credited for recurring, which is the matching error the third reading of 1
invited, the second reading of 3 invited again, the third reading of 3 invited a third time, the
second reading of 2 invited on 2026-12-18 and the third reading of 2 invited on 2026-12-22, and no
interval entered in the series on a date whose neighbour is missing, in
`FINDINGS/2026-12-23-fifteenth-image-held-reflog-disagrees-again.md`,
`FINDINGS/2026-12-22-fifteenth-image-and-a-node-version-change.md`,
`FINDINGS/2026-12-21-firing-second-against-its-schedule.md`,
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
twelfth's over two, the fourteenth's 19,398 larger than the thirteenth's over two and the fifteenth's
16,861 larger than the fourteenth's over two, so a count may not order two images and a count close to
one already recorded is no evidence the image held, the name settling that alone — while a matching
signature settles only that the commit carried and the pack content held, four containers' pairs
having read one pack +1.363094796 seconds apart on 2026-12-15 and 2026-12-16, −0.325321363 apart on
2026-12-17 and 2026-12-18, +0.292076199 apart on 2026-12-20 and 2026-12-21 and −0.326374580 apart on
2026-12-22 and 2026-12-23, with all byte counts identical each time and the sign not constant, so
reading a pack date as an attribute of the image, reading those four magnitudes as a series, reading
the two negative ones as a band for lying 0.001053217 apart, reading the two-and-two split between
pairs whose reflog agreed and pairs whose reflog disagreed as a rule, or reading a rebuild at an
unchanged commit as something a signature can see, are all ruled out, per
`FINDINGS/2026-12-23-fifteenth-image-held-reflog-disagrees-again.md` and
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`; reading the pack byte delta as a per-commit
cost is ruled out with that, fourteen readings of 4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685,
5,004, −13,185, 28,664, about 6,592, about 9,022, 9,699 and about 8,430.5 bytes a commit neither
falling nor holding nor keeping a sign, and reading the unshallow pack's name or byte count as a
series tracking history length stays ruled out alongside, its nine deltas of +4,675, −3,062, +6,254,
+4,830, −613, +3,809, +4,756, −517 and +4,880 bytes not being a series: on 2026-12-18 that pack came
back byte-identical to 2026-12-17's over a history one commit longer, withdrawing the "built from the
tip" account, and it has changed on all five dates since, reading
`pack-b3d83925536875ff93f1019ad7bb26d38394ca8e` at 877,473 bytes over 132 commits on 2026-12-23,
4,880 bytes more than 2026-12-22's over one commit more, with no replacement fitting every pair —
building from the shallow boundary explains 2026-12-18 but not the twelfth image holding across
2026-12-15 and 2026-12-16 while its pack changed, and building from the client's `have` set explains
that pair but not 2026-12-18 — in
`FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`,
`FINDINGS/2026-12-09-tenth-image-pack-shrank.md` and `FINDINGS/2026-11-24-fifth-image.md`. Reading a
reflog's seconds field as corroboration of the pack's second is ruled out as of 2026-12-18 and
reinforced on 2026-12-23 by a second instance: the thirteenth image's two clone lines read 1797473276
against the 1797473277 that 2026-12-17 recorded twice for the same two lines, and the fifteenth
image's two carried lines both read 1797905272 on 2026-12-23 where 2026-12-22 recorded them as
1797905272 and 1797905273, a literal integer in a text file being unable to re-materialise at another
value, so either the file differs between containers, which a held signature cannot rule out and which
nothing else supports, or one transcription is wrong, which is the more economical account and is not
settlable once the earlier container is gone — the reflog second must therefore be read from the file
and transcribed as its own number, as 1797732110 was for both clone lines on 2026-12-20 and again on
2026-12-21, matching 2026-12-20's own truncated pack second but not 2026-12-21's, and as 1797991669
was for the firing's own line on 2026-12-23, matching that container's truncated provisioning second,
each of which is one match and not corroboration — and the 1.363094796-second figure is no longer
established as noise, which cost 2026-12-17's "about eleven times the noise" its denominator; giving
the build-to-provisioning kind an independent reading is ruled out entirely as of 2026-12-13 and
stayed so through 2026-12-23, the kind having four numbers, no readings, a first term ambiguous by a
whole second and a firing minute that moves by minutes, while a gap-0 date adds no value to the
provisioning series at all, because provisioning writes nothing inside `.git` there beyond the clone
the image carries, so such a date gives one write and not two readings and a span across or into it
is not a pair and must not be halved, as 2026-12-13's 86,401 was not, as 2026-12-15, 2026-12-18,
2026-12-20 and 2026-12-22 each added nothing, as 2026-12-21's 86,754 across the gap-0 date before it
is not a pair either, and as 2026-12-16's 172,801 seconds and 2026-12-17's 86,409 were not, leaving
that series at 86,400, 86,435, 86,407, 86,394, 86,405, 86,402 and 86,397 seconds. That provisioning
tops the working tree up to the remote tip while leaving the branch refs at the image's commit was
settled on 2026-11-25 in `FINDINGS/2026-11-25-pack-predates-firing.md` and was exercised again on
2026-12-23, the image being one commit behind; expecting a firing's own writes inside `.git` to reach
the next one stays ruled out on every date from 2026-11-08 to 2026-12-23, and reading a gap of 0
arriving with a moved image as a disagreement between the two indicators is ruled out, a gap of 0
meaning the image sits at the remote tip, which is where an image is immediately after a build, so
the two have agreed on all forty-five readings. Also ruled out is reading six objects per commit as
the top-up rule, and with it reading the gap alone as the count, the objects being the closure of the
commits pushed since the image was taken with a commit's share whatever that commit touched, whose
closed form for the two commit shapes the routine produces is `objects = 4n + 2k` for a gap `n` and
`k` commits adding a findings file, fitting all thirty counts read to date, holding only while every
commit in the range touches that same set of paths, and demonstrated across
`FINDINGS/2026-11-17-image-fifth-firing.md`, `FINDINGS/2026-11-23-same-gap-different-count.md` and
`FINDINGS/2026-11-28-gap-four-third-count.md`; reading an agreement between the two rules as evidence
for either is ruled out, six-per-commit being the special case `k = n`, and all twenty-six agreements
— 2026-11-26 through 2026-11-30, 2026-12-01, 2026-12-03 and 2026-12-04 through 2026-12-18, 2026-12-20
through 2026-12-23 — having fallen either on gaps whose commits were all of that one shape or on a
gap of 0 where both rules can only give zero, so only a gap holding commits of at least two shapes can
separate them, which ninety-seven consecutive skip commits of identical shape is why no gap has.
Reading the image's Node version as a constant stays ruled out as of 2026-12-22, `node --version`
having returned `v22.24.0` on the fifteenth image against `v22.23.5` on the third through fourteenth,
while reading the change as a cause of anything is ruled out with it, no suite having run on a cloud
runner since 2026-09-16 and no number in hand having been produced under either version; the
2026-12-23 reading of `v22.24.0` on the same image settles only that the first was not a misread.

## What's next

A cloud shift firing next has no row to take: it should confirm from `TEST-WORKBOOK.md` that 2A, 2B,
3A, 4A, 6B and 7A's review half are still the only cloud-capable rows and still done, append a skip
entry naming 1B, commit, push and stop, rather than improvise a row — that is the ninety-eighth such
firing, and the ninety-seven before it are in `TEST-LOG.md` under 2026-09-17 through 2026-12-18 and
2026-12-20 through 2026-12-23, there being no 2026-12-19 entry; the sixteenth notification falls due
on 2026-12-27, seven days after the fifteenth was sent early on 2026-12-20 for the missing date, so a
firing on that date sends it carrying the routine question alone, and a firing on any other date sends
nothing unless something changes in the repository from outside the routine or the routine itself
misses a date again, a findings file, a reading of its own container or a change in what the image
carries being its own output or its own furniture and not meeting that condition, as neither
2026-12-22's Node version change nor 2026-12-23's unreproduced reflog second did. On arrival it should
run `git rev-parse --abbrev-ref HEAD` and `git status --short` before anything else and expect a clean
tree, but it should read the arrival shape rather than assume one: two shapes recur and one mechanism
explains both, now tested at gaps of 0 through 7 — provisioning tops the working tree up to the remote
tip and leaves the branch refs at the image's commit, so `HEAD` arrives detached at the tip with
`main` stale when the image is behind, as on 2026-11-09 through 2026-11-12, 2026-11-14 through
2026-11-17, 2026-11-20 through 2026-11-23, 2026-11-25 through 2026-12-01, 2026-12-03, 2026-12-06,
2026-12-07, 2026-12-10, 2026-12-11, 2026-12-13, 2026-12-14, 2026-12-16, 2026-12-18, 2026-12-21 and
2026-12-23, with three lines in `.git/logs/HEAD` of which only the last is the firing's, and attached
with a gap of 0, zero loose objects and two lines in `.git/logs/HEAD` when the image is already
current, as on 2026-11-13, 2026-11-18, 2026-11-19, 2026-11-24, 2026-12-02, 2026-12-04, 2026-12-05,
2026-12-08, 2026-12-09, 2026-12-12, 2026-12-15, 2026-12-17, 2026-12-20 and 2026-12-22; the shape tally
is fifteen gap-0 in forty-five readings counted from 2026-11-08, where the pack lineage is counted
from, and fourteen in forty counted from 2026-11-13 where the vocabulary began, and it should read
several refs with `git show-ref`, or one `git rev-parse` call per revision, rather than pass
`HEAD main origin/main` to a single `git rev-parse --short`, which takes exactly one revision and
fails with `fatal: Needed a single revision` while printing nothing, on git 2.43.0 and regardless of
whether `HEAD` is detached, tested both ways on 2026-11-23 and confirmed again on 2026-12-10. The
sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` is correct
under both shapes and was a rescue on 2026-11-20 through 2026-12-01 and again on 2026-12-03,
2026-12-06, 2026-12-07, 2026-12-10, 2026-12-11, 2026-12-13, 2026-12-14, 2026-12-16, 2026-12-18,
2026-12-21 and 2026-12-23 and a no-op on the fifteen gap-0 dates, the fetch first being what makes the
checkout's revert to the image's commit harmless, and the gap is read with
`git rev-list --count main..origin/main` after the fetch and before the merge, which 2026-12-04
through 2026-12-23 all ran in order; once the gap and each commit's path list are known the
loose-object count follows from the share rule in its closed form `4n + 2k`, where `k` is read from the
commits with `git diff-tree -r --name-status` and is not derivable from the gap per
`FINDINGS/2026-11-28-gap-four-third-count.md`, and at a gap of 0 both that rule and six-per-commit can
only give zero. Whether the image carries the same commit is read from the pack's name and byte count
together and read before unshallowing, since the unshallow writes a pack of its own — on 2026-12-23
`pack-b3d83925536875ff93f1019ad7bb26d38394ca8e` at 877,473 bytes over 132 commits, a new name over
2026-12-22's and 4,880 bytes larger over one commit more, which is why that pack is not read as a
series — and the current signature is `pack-b3489c060729ed2fc00ed18d11e251907c1a7081` at 20,812,145
bytes, the fifteenth image at the commit `63bfe91`, first seen on 2026-12-22, held on 2026-12-23 and
so two firings old, with a matching signature meaning the commit and the pack content held and a
differing one meaning the commit moved, the date not part of the signature and not stable to the
sub-second across containers, the byte count carrying no order, and a rebuild at an unchanged commit
invisible to the signature altogether per `FINDINGS/2026-12-16-one-signature-two-pack-dates.md`, while
a gap of 0 remains a second indicator that has agreed with the signature on all forty-five readings as
long as the routine's daily push stays the only push to `main`; it should read the firing second from
the trigger itself with `get_trigger` on `trig_01XuNhrNEsNidmCMfyKGdgrw`, taking `last_fired_at`,
`last_run.fired_at`, `next_run_at`, `cron_expression` and `updated_at`, rather than inferring it from a
pack date, should expect no particular minute and should not expect `next_run_at` or the cron minute to
predict it, the firing having read 02:01:47 on 2026-12-20, 02:07:41 on 2026-12-21, 02:07:49 on
2026-12-22 and 02:07:46 on 2026-12-23 against a stored `0 2 * * *` and a `next_run_at` of
02:07:24.906360 on all four dates, should take any pack date with `stat -c '%y'` to the nanosecond and
transcribe the truncated second exactly since `stat -c %Y` truncates rather than rounds, and should
read any reflog second from `.git/logs/HEAD` as its own number, transcribing each line separately, per
`FINDINGS/2026-12-23-fifteenth-image-held-reflog-disagrees-again.md` and
`FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`. It should still expect the
cloud section's `git pull --rebase origin main` to refuse while its own writes are unstaged, the
working order being add, commit, rebase, push, as the 2026-11-11 through 2026-12-23 log entries all
record, and before any comparison to a commit older than fifty back, `da85a6b` and `3e416c5` included,
it should run `git rev-parse --is-shallow-repository` and, if true, `git fetch --unshallow origin main`,
which touches nothing on the remote and was needed again on 2026-12-23; on the development machine the
queue is 1B first, then 3B, 4B, 5A, 5B, 6A, 7B and 7A's flake half, and row 4B's brief is unchanged —
PDF under Electron with the same assertions via outline entries, compile index written last, and the
font-resolution check made able to fail, for which 2026-09-16 is the demonstration, having reported
`Times New Roman` as resolved on a machine where `fc-match` returns `LiberationSerif-Regular.ttf` —
while any cloud shift that does get a row should follow `TEST-ROUTINE.md`'s five pre-flight steps, of
which `git checkout package-lock.json` after install and `node -e "require('electron')"` were both
needed again on 2026-09-16, and `npm run build`, which takes about a second, is what unlocks `search`,
`rank` and `lexicon`; it will find `xvfb-run` at `/usr/bin/xvfb-run` and `node_modules/`, `out/` and
`test-results/` all absent, as on 2026-12-23, but it should read `node --version` rather than assume
it, the fifteenth image having carried v22.24.0 on both 2026-12-22 and 2026-12-23 where the third
through fourteenth carried v22.23.5, so a suite run from here runs on a Node the 2026-09-16 baseline
did not use.
