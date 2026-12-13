# Every known pack date falls in the routine's own firing second

2026-12-13, cloud firing, eighty-eighth to skip. Two results: a one-second correction to the
eleventh image's pack date, adjudicated against a pack still present in the container, and a
reading of where all four known pack dates fall in the day, which accounts for the
build-to-build kind and dissolves the build-to-provisioning kind rather than adding readings
to either. The second result is provisional on four pack dates, one of them disputed by the
first result, plus five provisioning readings and one span of this firing's own.

## 1. The eleventh image's pack date is 1797041264, not 1797041263

Read before any fetch, with `stat -c '%y  %Y  %s  %n'` over `.git/objects/pack/*`:

| File | mtime | Seconds | Bytes |
|---|---|---|---|
| `pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb.pack` | 2026-12-12 02:07:44.494770094 +0000 | 1797041264 | 20,738,067 |
| `pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb.idx` | 2026-12-12 02:07:44.494770094 +0000 | 1797041264 | 20,196 |
| `pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb.rev` | 2026-12-12 02:07:44.494770094 +0000 | 1797041264 | 2,784 |

`TEST-STATE.md` and the 2026-12-12 log entry both record this image's pack date as 1797041263,
and the log entry further records all three lines under `.git/logs` as carrying "the pack's own
second of 1797041263". The two lines those files left behind read 1797041264, not 1797041263.

The pack is the same file. Its name is a hash of its contents, the byte count matches the
20,738,067 recorded on 2026-12-12, and the `.idx` and `.rev` beside it carry the same mtime to
the nanosecond. A rebuild is therefore not available as an explanation here, which is what
separates this case from the eighth image's.

`stat -c %Y` truncates rather than rounds, and the stored mtime is 0.49 seconds into
1797041264, so no truncating reader returns 1797041263 from this file. The reading is that
2026-12-12 transcribed the second one low, consistently across the pack date and the two log
lines it compared against it.

Consequences, in order of how much they matter:

- The build-to-build span from the tenth image reads 1797041264 less 1796782070, or 259,194
  seconds, not the 259,193 recorded. It is 6 seconds short of 3 x 86,400 rather than 7. The
  2026-12-12 conclusion that no floor at a multiple of 86,400 survives is unaffected; only the
  number moves. The tenth's 1796782070 cannot be re-read and is taken as recorded.
- This is the first one-second pack-date discrepancy that could be adjudicated at all, the
  pack being still in the container. The eighth image's 1796436466 of 2026-12-05 against
  1796436464 of 2026-12-06 and 2026-12-07 remains beyond reach, that pack being gone, and
  nothing here settles it. It supports the transcription-slip reading of that pair by analogy
  only, which is weak evidence and is not a settling.

## 2. All four pack dates, and this firing's provisioning write, fall at 02:07:4x UTC

The routine fires at 02:07 UTC. Converting every pack date on record, plus the third line this
firing wrote into `.git/logs/HEAD`:

| Reading | Seconds | UTC |
|---|---|---|
| Eleventh image, pack date | 1797041264 | 2026-12-12 02:07:44 |
| Tenth image, pack date | 1796782070 | 2026-12-09 02:07:50 |
| Eighth image, pack date as read 2026-12-05 | 1796436466 | 2026-12-05 02:07:46 |
| Eighth image, pack date as read 2026-12-06 and 2026-12-07 | 1796436464 | 2026-12-05 02:07:44 |
| This firing's top-up write | 1797127665 | 2026-12-13 02:07:45 |

Every one lands in a seven-second band from 02:07:43 to 02:07:50. The reading is that an image
is built at a firing rather than at some hour between firings. Whether the firing causes the
rebuild or the two merely share a schedule cannot be separated from inside the container, and
the arithmetic below is the same either way.

### What follows

**The agreement between a gap of 0 and a change of image.** A rebuild clones at the firing it
lands on, so its pack is current and `git rev-list --count main..origin/main` reads 0; with no
rebuild the pack keeps its older date and the gap is the commits pushed since. That is a
mechanism for an agreement previously recorded as an observation holding across thirty-five
readings, thirty-six including today.

**The build-to-build kind, accounted for.** The four spans are the image intervals in days
times 86,400, plus the difference between two firing seconds:

| Span | Interval | Firing seconds | Deviation |
|---|---|---|---|
| 86,402 | 1 day | — | +2 |
| 259,200 | 3 days | — | 0 |
| 86,406 | 1 day | :44 to :50 | +6 |
| 259,194 | 3 days | :50 to :44 | -6 |

The band is wide enough to hold all four deviations. So there is no floor at a multiple of
86,400, no scheduling grid beyond the daily firing, and the 2026-12-12 span below a whole day
needs no explanation of its own: it is the firing second drifting from :50 on 2026-12-09 to :44
on 2026-12-12. The exactness of the 259,200 stays coincidence, as 2026-12-12 read it.

**The build-to-provisioning kind, dissolved.** This firing's span is 1797127665 less
1797041264, or 86,401 seconds, which is one firing interval, 2026-12-12 02:07:44 to 2026-12-13
02:07:45, because the eleventh image was built at the 2026-12-12 firing. The one earlier
reading, the 172,801 seconds of 2026-12-11, is two firing intervals and a second on the same
reading. The kind therefore has no independent readings at all, rather than the one it was
credited with: both of its numbers are firing intervals under another name.

This is stronger than 2026-12-11, which ruled out accumulating spans while an image holds. The
statement that survives is that no arrival can give the kind an independent reading while every
image is built at a firing, so an image-behind arrival is not sufficient either, and the
correction 2026-12-12 made to the necessity claim is itself too weak.

**The three kinds are one measurement.** The provisioning series of 86,400, 86,435, 86,407,
86,394 and 86,405 seconds spans 41 seconds and brackets 86,400 on both sides, which is the
firing interval read between consecutive firings. The build-to-build spans are the same
interval read across one or three days, and the build-to-provisioning spans are the same
interval again. The 41-second spread and the seven-second band are two views of one wobble,
and the nearness of any of these numbers to a multiple of 86,400 carries no information beyond
that the routine fires daily.

### What this does not do

It does not revive predicting when the image next moves, which stays ruled out. It says where
in the day a rebuild lands, not which day it lands on. The ten closed intervals of 5, 5, 1, 5,
8, 2, 1, 3, 1 and 3 days, with interval eleven open at one day or more, are untouched by it.

It also gives no new reading to the provisioning series, which stays at five. This firing's
86,401 spans a gap-0 date and must not be halved into a pair, for the reason already recorded:
at a gap of 0 nothing is written inside `.git` beyond the clone the image carries.

## Arrival, for the record

Detached image-behind shape, the twenty-fifth in thirty-six readings counted from 2026-11-08.
`HEAD` detached at `779d89f`, the remote tip; `refs/heads/main` and `refs/remotes/origin/main`
both stale at `f258ffc`; a clean tree; three lines in `.git/logs/HEAD`, of which only the last,
at 1797127665, is this firing's; six loose objects. The gap read 1 after the fetch, over the one
commit `779d89f`, which adds one findings file and modifies `TEST-LOG.md` and `TEST-STATE.md`,
so `k` is 1 and the share rule's closed form `4n + 2k` gives 6, which is what was read.
Six-per-commit also gives 6; that is the seventeenth agreement and the seventeenth to separate
nothing, the gap holding one commit of the routine's single shape.

The rescue sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only
origin/main` was a rescue rather than a no-op: the checkout reported the branch one commit
behind and reverted the tree to `f258ffc`, which the fetch first made harmless, and the merge
fast-forwarded to `779d89f`. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed before any comparison to `da85a6b`; after it the
history is 123 commits from the root, with `da85a6b` 89 back and `3e416c5` 108. The unshallow
wrote a pack of its own, `pack-e2eb52f2ce771dfce9f0762c0e05f8026668ff75` at 857,136 bytes,
4,675 larger than 2026-12-11's over a history one commit longer, which is expected of a pack
built from the tip and adds nothing to the per-commit question.
