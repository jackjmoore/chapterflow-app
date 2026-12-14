# The firing-interval reading of 2026-12-13, tested once and held

2026-12-14, cloud firing, eighty-ninth to skip. 2026-12-13 read all three timing kinds as one
measurement of the firing interval, provisionally, on four pack dates and six spans. This firing
is the first arrival since, and offers three tests of it: a re-read of the corrected pack date from
a different container, a sixth reading inside the 02:07:43 to 02:07:50 band, and a sixth reading
in the provisioning series. All three held. The reading stays provisional; one confirming arrival
does not settle it, and nothing here bears on which day an image is rebuilt.

## 1. The eleventh image's pack date re-reads as 1797041264 from a second container

Read before any fetch, with `stat -c '%y %Y %n'` over `.git/objects/pack/*`:

| File | mtime | Seconds | Bytes |
|---|---|---|---|
| `pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb.pack` | 2026-12-12 02:07:44.494770094 +0000 | 1797041264 | 20,738,067 |
| `pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb.idx` | 2026-12-12 02:07:44.494770094 +0000 | 1797041264 | 20,196 |
| `pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb.rev` | 2026-12-12 02:07:44.494770094 +0000 | 1797041264 | 2,784 |

Identical to 2026-12-13's table in every field, to the nanosecond. 2026-12-13 corrected the
2026-12-12 reading of 1797041263 to 1797041264 from a pack present in that firing's container;
this firing reads the same value from a third container built from the same image. That removes
the one objection available to the correction — that the firing doing the correcting might itself
have mis-transcribed — and settles 1797041263 as a transcription slip one second low rather than
a disagreement between two readings of equal weight.

It does not extend to the eighth image's 1796436466 against 1796436464, which stays beyond reach
for want of the pack, and is still supported by analogy only.

## 2. The band holds at six readings

The routine fires at 02:07 UTC. This firing's own write into `.git/logs/HEAD`, the third line, is
at 1797214067, or 2026-12-14 02:07:47.

| Reading | Seconds | UTC |
|---|---|---|
| Eleventh image, pack date | 1797041264 | 2026-12-12 02:07:44 |
| Tenth image, pack date | 1796782070 | 2026-12-09 02:07:50 |
| Eighth image, pack date as read 2026-12-05 | 1796436466 | 2026-12-05 02:07:46 |
| Eighth image, pack date as read 2026-12-06 and 2026-12-07 | 1796436464 | 2026-12-05 02:07:44 |
| 2026-12-13 top-up write | 1797127665 | 2026-12-13 02:07:45 |
| This firing's top-up write | 1797214067 | 2026-12-14 02:07:47 |

02:07:47 is interior to the band, so the band's edges are unchanged at 02:07:43 and 02:07:50 and
its width stays seven seconds. This is the sixth reading to fall inside it and the first taken
after the band was stated, which makes it the band's first prediction rather than another of the
readings it was drawn from. One in-band reading is weak confirmation; the band is wide and a
firing's own write is the kind of reading it was fitted to.

## 3. The provisioning series gains a sixth reading at 86,402 seconds

2026-12-13 and 2026-12-14 both arrived image-behind, so both wrote a third line inside `.git`,
and the two writes are a consecutive pair rather than a span across a gap-0 date:

| From | To | Seconds |
|---|---|---|
| 2026-12-13 02:07:45 | 2026-12-14 02:07:47 | 86,402 |

The series now reads 86,400, 86,435, 86,407, 86,394, 86,405 and 86,402 seconds. The spread stays
41 seconds between 86,394 and 86,435, 86,402 being interior, and the series still brackets 86,400
on both sides. Read as the firing interval measured between consecutive firings, which is what
2026-12-13 concluded, a sixth reading two seconds above 86,400 is what that reading expects and
is not news.

## 4. The build-to-provisioning kind takes a third number and still has no reading

This firing's span from the eleventh image's build to its own provisioning write is 1797214067
less 1797041264, or 172,803 seconds. That is two firing intervals and three seconds, 2026-12-12
02:07:44 to 2026-12-14 02:07:47, the eleventh image having been built at the 2026-12-12 firing.
It joins the 86,401 of 2026-12-13 and the 172,801 of 2026-12-11, and like both it is a firing
interval under another name.

So the kind now has three numbers and no independent readings, which is the state 2026-12-13 put
it in rather than a change to it. Two of the three are of two-interval shape and differ by two
seconds, 172,801 against 172,803, which is the same wobble the band and the provisioning series
show and is not a separate quantity.

## 5. The unshallow pack shrank over a longer history, for the second time

`git fetch --unshallow origin main` wrote `pack-68dfd727c18263d19ccb0bfd60b0acb500dde073` at
854,074 bytes, against 2026-12-13's `pack-e2eb52f2ce771dfce9f0762c0e05f8026668ff75` at 857,136
over a history one commit shorter. The new pack is 3,062 bytes smaller over one added commit.

This is the second instance on record of a pack built from the tip shrinking as history grows,
after the tenth image's pack, which was 13,185 bytes smaller than the ninth's over one added
commit. It adds nothing to the per-commit byte question, which is ruled out, and is recorded only
because it is a second instance rather than a single oddity: a pack's byte count may not be read
as ordered by the history it holds, whoever built it.

## Arrival, for the record

Detached image-behind shape, the twenty-sixth in thirty-seven readings counted from 2026-11-08.
`HEAD` detached at `1ab8548`, the remote tip; `refs/heads/main` and `refs/remotes/origin/main`
both stale at `f258ffc`; a clean tree; three lines in `.git/logs/HEAD`, of which only the last,
at 1797214067, is this firing's; twelve loose objects.

The pack signature read before any fetch is `pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` at
20,738,067 bytes, matching the eleventh image's name and byte count exactly, so the image held.
It is now three firings old, still at `f258ffc`, and interval eleven is open at two days or more.
The ten closed intervals still read 5, 5, 1, 5, 8, 2, 1, 3, 1 and 3 days, and predicting the next
stays ruled out.

The gap read 2 from `git rev-list --count main..origin/main` after the fetch, over `779d89f` and
`1ab8548`, the skip commits of 2026-12-12 and 2026-12-13. `git diff-tree -r --name-status` shows
each adding one findings file and modifying `TEST-LOG.md` and `TEST-STATE.md`, so `k` is 2, and
the share rule's closed form `4n + 2k` gives 12, which is what was read. That is the twenty-third
count it fits. Six-per-commit gives 12 as well, the eighteenth agreement and the eighteenth to
separate nothing, both commits being of the routine's single shape. A gap above 0 has now agreed
with the pack signature on all thirty-seven readings.

The rescue sequence was a rescue rather than a no-op: `git fetch origin main` moved
`origin/main` from `f258ffc` to `1ab8548`, `git checkout main` reported the branch two commits
behind and reverted the tree to `f258ffc`, which the fetch first made harmless, and
`git merge --ff-only origin/main` fast-forwarded to `1ab8548`.
`git rev-parse --is-shallow-repository` read true and the unshallow was needed again before any
comparison to `da85a6b`; after it the history is 124 commits from the root, with `da85a6b` 90
back and `3e416c5` 109.
