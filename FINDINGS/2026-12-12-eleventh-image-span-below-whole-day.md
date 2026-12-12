# Eleventh image: interval ten is three days, and a build-to-build span below a whole day

2026-12-12, cloud firing, eighty-seventh to take no row. No install, no build and no suite run.
Follows `FINDINGS/2026-12-11-build-span-not-independent.md`, which left the build-to-build kind at
three readings and the build-to-provisioning kind at one.

## The image moved

The pack signature read before any fetch, which is where it must be read because the unshallow
writes a pack of its own:

| Reading | Name | Bytes |
|---|---|---|
| Tenth image, 2026-12-09 to 2026-12-11 | `pack-193715c07f6f4a88d5810d60da9ba0e6b4519b9f` | 20,652,074 |
| This firing | `pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` | 20,738,067 |

The names differ, so the image moved; that settles it alone, with no further check needed and the
byte count carrying no order. The eleventh image is at `f258ffc`, which is three commits past the
tenth image's `9dba30b` — the skip commits of 2026-12-09, 2026-12-10 and 2026-12-11, each touching
one new findings file plus `TEST-LOG.md` and `TEST-STATE.md`.

The arrival agreed: `HEAD` attached on `main`, `main` and `origin/main` both at `f258ffc`, a clean
tree, zero loose objects, two lines in `.git/logs/HEAD`, and a gap of 0 from
`git rev-list --count main..origin/main` after the fetch. The rescue sequence was a no-op. That is
the eleventh gap-0 arrival in thirty-five readings counted from 2026-11-08, and the tenth in thirty
counted from 2026-11-13; a gap of 0 has now agreed with the pack signature on all thirty-five.

## Interval ten closes at three days

The tenth image was first seen on 2026-12-09 and the eleventh on 2026-12-12, so interval ten is
three days. The ten closed intervals between the eleven known images now read:

```
5, 5, 1, 5, 8, 2, 1, 3, 1, 3
```

Interval eleven is open at zero days or more. Predicting when the image next moves stays ruled out.
Three is now the second reading of that length, which is no evidence for it: crediting a length for
recurring is the error the third reading of 1 invited on 2026-12-08, and it applies here unchanged.
No upper bound follows from ten readings, no floor from the two readings of 1, and nothing follows
from 4, 6, 7 or anything above 8 being absent from the series.

## The build-to-build span is seven seconds below three days

The pack date is the image's build time, by the fresh-clone finding of 2026-11-25, which held again
here: the pack mtime is 1797041263 and all three lines across the three files under `.git/logs`
carry that same second, there being no top-up line at a gap of 0.

```
1797041263 − 1796782070 = 259,193 seconds
3 × 86,400           = 259,200 seconds
difference               = −7 seconds
```

That is the fourth reading of the build-to-build kind, and the first below a whole number of days:

| Reading | Seconds | Against a whole day |
|---|---|---|
| 1 | 86,402 | +2 |
| 2 | 259,200 | exact |
| 3 | 86,406 | +6 |
| 4 | 259,193 | −7 |

The earlier note that these were "one exact and two a few seconds above" described three readings,
not a property of the kind. The four now bracket whole-day multiples on both sides, which is the
shape the provisioning series already has around 86,400, and no floor at a multiple of 86,400
survives. The exactness of reading 2 is unexplained and, on this evidence, appears to be
coincidence rather than a scheduling grid; that is a reading of four numbers and should be treated
as provisional.

## Neither timing series gains a reading today

The provisioning series stays at five readings — 86,400, 86,435, 86,407, 86,394 and 86,405 seconds.
A gap of 0 writes nothing inside `.git` beyond the clone, so this firing is not half of a pair, and
the span from it to the 2026-12-11 provisioning write must not be halved into one.

The build-to-provisioning kind stays at one reading, the 172,801 seconds of 2026-12-11, despite the
image having moved. With a gap of 0 the pack date is this firing's clone time and the image's build
time at once, so that span is 0 by construction and is not a measurement. The kind needs an arrival
where the image is behind, not merely a date where the image changed. This corrects the expectation
in `TEST-STATE.md` of 2026-12-11, which said the kind "can gain a second only across a change of
image"; a change of image is necessary and not sufficient.

## Pack byte delta, recorded and not used

The eleventh image's pack is 85,993 bytes larger than the tenth's over three added commits, about
28,664 bytes a commit if the delta were a per-commit cost. The ten readings of that quotient now
run 4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685, 5,004, −13,185 and 28,664 bytes, which neither
fall nor hold nor keep a sign, so reading the delta as a per-commit cost stays ruled out. The
unshallow's own pack is `pack-3470afd860802fa8b0f10ac79025ce0c070ccaf1` at 852,461 bytes, 845 bytes
smaller than yesterday's across a history one commit longer, which adds nothing to that either.

## The share rule was not tested

At a gap of 0 the closed form `4n + 2k` gives 0 and six-per-commit gives 0, and 0 loose objects were
read. That is the sixteenth agreement between the two rules and the sixteenth to separate nothing.
Only a gap holding commits of at least two shapes can separate them.

## Unchanged

`git diff --stat da85a6b HEAD -- src tests` is empty, as is the same diff for `TEST-WORKBOOK.md`.
`git rev-parse --is-shallow-repository` read true and `git fetch --unshallow origin main` was needed
before those comparisons; after it the history is 122 commits from the root, with `da85a6b` 88 back
and `3e416c5` 107. Node is v22.23.5 on the eleventh image as on the third through tenth,
`xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are absent.
