# The thirteenth image, and a build-to-build deviation ten times the noise floor

2026-12-17, cloud firing, ninety-second to skip. The image moved. The pack read before any fetch is
`pack-7815e19dd2a046cf25e355f0cd862d70b8349817` at 20,775,886 bytes, with its `.idx` at 20,476 and
its `.rev` at 2,824, against the twelfth image's `pack-75204c9c…` at 20,757,842, 20,364 and 2,808.
The commit carried is `9d1d983`, two commits past the twelfth image's `7aebe7d`.

Its date is the result. The pack reads 2026-12-17 02:07:57.016861084, which is 15.5 seconds after
the twelfth image's 02:07:41.471639142. Yesterday's finding dismissed the seconds on top of the
build-to-build spans as noise on the strength of a 1.363-second disagreement between two readings of
one pack. A deviation of 15.5 seconds is about eleven times that, so the dismissal was correct in
its conclusion and wrong in its reason: the deviations are not all at noise size, and their spread is
wider than either series had room for.

## 1. The signature

Read with `stat -c '%n %s %y %Y'` over `.git/objects/pack/*`, before any fetch.

| File | mtime | Seconds | Bytes |
|---|---|---|---|
| `pack-7815e19d….pack` | 2026-12-17 02:07:57.016861084 +0000 | 1797473277 | 20,775,886 |
| `pack-7815e19d….idx` | 2026-12-17 02:07:57.016861084 +0000 | 1797473277 | 20,476 |
| `pack-7815e19d….rev` | 2026-12-17 02:07:57.020861084 +0000 | 1797473277 | 2,824 |

The `.rev` sits 4 ms after the other two, which the twelfth image's reading did not show; all three
shared a date to the nanosecond there. It is 4 ms inside one clone and is recorded only so it is not
read as a second write.

This is the thirteenth image. Interval twelve, open at one day or more since 2026-12-15, closes at
two days. The closed intervals now read 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3 and 2 days with interval
thirteen open. The second reading of 2 is not a pattern and nothing here revives predicting when the
image next moves; the ruling that no length may be credited for recurring applies to this one as it
did to the third reading of 1 and the third of 3.

The pack is 18,044 bytes larger than the twelfth's over two added commits, a twelfth reading in a
series that has given 4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685, 5,004, −13,185, 28,664 and
about 6,592 bytes a commit. The per-commit byte question stays ruled out and this is recorded to
keep it from being rediscovered.

## 2. The deviation, and what it costs

The span from the twelfth image's pack date to the thirteenth's:

| Twelfth image date as read | Span to 1797473277.016861084 | Days × 86,400 plus |
|---|---|---|
| 2026-12-15 (1797300461.471639142) | 172,815.545221942 s | 2 days + 15.545 s |
| 2026-12-16 (1797300462.834733938) | 172,814.182127146 s | 2 days + 14.182 s |

Either reading of the twelfth image puts the deviation above fourteen seconds. Set beside the five
earlier spans — 86,402, 259,200, 86,406, 259,194 and 259,197 seconds, whole days plus +2, 0, +6, −6
and −3 — the deviations now run from −6 to +15.5 seconds, a spread of about 21.5 seconds across six
readings.

That is a reading under the account carried forward from 2026-12-16, that a pack inside an image is
written once and keeps its mtime. Under the other account, that a pack's mtime is set somewhere
between the build and the container, this is not a build-to-build span at all and the series was
already gone. Nothing today separates the two accounts, so the deviation is conditional on the
preference and is not independent evidence for it.

What it settles, on either account, is the magnitude question 2026-12-16 left doubtful. That entry
read the provisioning series' 41-second spread and the withdrawn band's nine seconds as two views of
one wobble, agreeing in direction and not in magnitude, the 41-second spread implying a wander nearer
twenty seconds either side than nine. A 21.5-second spread in the build-to-build deviations is the
larger magnitude, measured in the other series. The two series agree in magnitude once the nine-second
figure is dropped, which it already was.

What it does not do is make the spans readable to the second. Six deviations spanning 21.5 seconds
are not a quantity to accumulate or to predict from; they bound the wobble and nothing more.

## 3. The band, outside its extremes for the second time

02:07:57 falls outside the withdrawn 02:07:43 to 02:07:50 band and outside the 02:07:41 to 02:07:50
re-fit that 2026-12-15 ruled out as the same mistake one reading later. Re-fitting now to 02:07:41
through 02:07:57 would be that mistake a third time, and the two readings that have fallen outside an
envelope drawn over five are the reason the envelope was never a bound.

What holds is the minute and nothing narrower. Ten readings now fall inside 02:07 against a 02:07 UTC
firing: an image is built at a firing.

## 4. A gap-0 arrival with every `.git` write in the pack's own second

| Reading | Value |
|---|---|
| Arrival shape | image current, `HEAD` attached at `main` |
| `refs/heads/main`, `refs/remotes/origin/main` | `9d1d983`, both current |
| Working tree | clean |
| `.git/logs/HEAD` | two lines, neither this firing's, both at 1797473277 |
| Loose objects | 0 |
| Gap, `git rev-list --count main..origin/main` after fetch | 0 |
| Commits in the gap | none |

Both reflog lines carry 1797473277, the pack's own second, so nothing inside `.git` was written after
the clone the image carries. That is the second instance of the correspondence; 2026-12-15, the other
gap-0 date on which a new image arrived, read the same way at 1797300461. On a gap-0 date the pack
date and the reflog are one write and not two readings.

The provisioning series therefore takes no reading, staying at six: 86,400, 86,435, 86,407, 86,394,
86,405 and 86,402 seconds. The 86,409 seconds from 2026-12-16's write at 1797386868 to this pack's
second is not a pair — the second term is a build write, not a provisioning write, and the two kinds
may not be spanned.

Loose objects read 0 against the share rule `4n + 2k` at `n = 0`, giving 0, which six-per-commit also
gives. That is the twenty-sixth count the rule fits and the twenty-first agreement between the two
rules; a gap of 0 separates them no better than it ever has, and ninety-two consecutive skip commits
of one shape is why no gap has.

A gap of 0 arriving with a changed signature is the rebuild pairing: the image sits at the remote tip,
which is where it is immediately after a rebuild. The two indicators agree on a fortieth reading.

The rescue sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main`
was a no-op, the thirteenth time on a gap-0 date.

## 5. The rest of the checkout

`git rev-parse --is-shallow-repository` read true and `git fetch --unshallow origin main` was needed
again. Its pack is `pack-fbe0c6e82f09b5ef7a3118350d2c2041dddd2366` at 864,545 bytes over 127 commits,
613 smaller than 2026-12-16's 865,158 over 126. Five consecutive tip-built readings now go +4,675,
−3,062, +6,254, +4,830 and −613 bytes over one added commit each.

After unshallowing, `da85a6b` is 93 commits back and `3e416c5` is 112.
`git diff --stat da85a6b HEAD -- src tests` was empty, so nothing under `src/` or `tests/` has changed
since 2026-09-16, and `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` was empty too, so all six
cloud-capable rows are still marked done.

`node -v` read v22.23.5, as the third through twelfth images did, and `node_modules/`, `out/` and
`test-results/` were all absent, with `xvfb-run` at `/usr/bin/xvfb-run`.

Nothing was run beyond reads: no install, no build, no suite.

## 6. Why the shift was skipped

`TEST-STATE.md` named 1B, which `TEST-SHIFT.md` lists as local. The workbook's cloud-capable rows —
2A, 2B, 3A, 4A, 6B and 7A's review half — are all marked done, 2026-09-11 through 2026-09-16, so the
cloud section's shift-selection rule leaves nothing to take. The seven outstanding rows are all local.

The repository-channel check of 2026-10-12 was repeated for the sixty-seventh date: zero issues open
or closed, zero pull requests open, closed or merged, and `main` the only branch, local and remote.
Nothing has reached this repository from outside the routine in ninety-two days.
