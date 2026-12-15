# The twelfth image, interval eleven at three days, and a pack date below the band

2026-12-15, cloud firing, ninetieth to skip. The image moved: the pack signature read before any
fetch is `pack-75204c9cef4921d28f98e93fa728f7f492b2f50a` at 20,757,842 bytes, against the eleventh
image's `pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` at 20,738,067. That closes interval eleven
at three days and gives the twelfth image a pack date of 02:07:41, which is the first reading on
record to fall outside the 02:07:43 to 02:07:50 band that 2026-12-13 stated and 2026-12-14 tested
once. The band's lower edge was wrong. What the band was evidence for is narrower than it looked,
and nothing here bears on which day an image is rebuilt.

## 1. The twelfth image

Read before any fetch, with `stat -c '%y %Y %n'` over `.git/objects/pack/*`:

| File | mtime | Seconds | Bytes |
|---|---|---|---|
| `pack-75204c9cef4921d28f98e93fa728f7f492b2f50a.pack` | 2026-12-15 02:07:41.471639142 +0000 | 1797300461 | 20,757,842 |
| `pack-75204c9cef4921d28f98e93fa728f7f492b2f50a.idx` | 2026-12-15 02:07:41.471639142 +0000 | 1797300461 | 20,364 |
| `pack-75204c9cef4921d28f98e93fa728f7f492b2f50a.rev` | 2026-12-15 02:07:41.471639142 +0000 | 1797300461 | 2,808 |

The name differs from the eleventh image's, which settles that the image moved; the byte count is
not consulted for that and carries no order. The image is at `7aebe7d`, the skip commit of
2026-12-14, and is one firing old.

Interval eleven, open at two days or more when 2026-12-14 read it, closes at three days: the
eleventh image was first seen on 2026-12-12 and the twelfth on 2026-12-15. The eleven closed
intervals now read 5, 5, 1, 5, 8, 2, 1, 3, 1, 3 and 3 days.

That is the third reading of 3 and the second consecutive one. Neither is evidence of anything.
Crediting a length for recurring is the error the state file records against the third reading of 1
and the second of 3, and a second consecutive instance is the same error with one more coincidence
behind it; predicting when the image next moves stays ruled out.

The pack is 19,775 bytes larger than the eleventh's over the three commits `779d89f`, `1ab8548`
and `7aebe7d`, or about 6,592 bytes a commit. That is an eleventh reading beside 4,461, 3,134,
3,402, 2,590, 4,963, 5,187, 7,685, 5,004, −13,185 and 28,664, and the per-commit byte question
stays ruled out.

## 2. The pack date falls two seconds below the band

| Reading | Seconds | UTC |
|---|---|---|
| Twelfth image, pack date | 1797300461 | 2026-12-15 02:07:41 |
| Eleventh image, pack date | 1797041264 | 2026-12-12 02:07:44 |
| Tenth image, pack date | 1796782070 | 2026-12-09 02:07:50 |
| Eighth image, pack date as read 2026-12-05 | 1796436466 | 2026-12-05 02:07:46 |
| Eighth image, pack date as read 2026-12-06 and 2026-12-07 | 1796436464 | 2026-12-05 02:07:44 |
| 2026-12-13 top-up write | 1797127665 | 2026-12-13 02:07:45 |
| 2026-12-14 top-up write | 1797214067 | 2026-12-14 02:07:47 |

02:07:41 is two seconds below the lower edge of 02:07:43. It is the seventh reading, the second
taken after the band was stated, and the first to fall outside it. Taken with `stat -c '%y'` to the
nanosecond and transcribed from the truncated second, per the rule 2026-12-12's one-second slip put
in place; `stat -c %Y` agrees at 1797300461.

The band was the minimum and maximum of five readings, not a quantity derived from anything. One
reading outside it shows it was an envelope of what had been seen rather than a bound on what can
be seen, which is what an envelope over five readings should have been expected to be. Re-fitting
the edges to 02:07:41 and 02:07:50 and calling the result a nine-second band would repeat the
mistake one reading later, so the edges are recorded here as readings and not as limits.

What survives is weaker and was never in doubt: all seven readings fall inside the 02:07 minute
against a 02:07 UTC firing, so an image is built at a firing. The seven-second width, the 02:07:43
edge, and 2026-12-14's description of 02:07:47 as the band's first successful prediction do not
survive. The second prediction failed, which is the more informative of the two tests.

The state file also read the band's seven seconds and the provisioning series' 41-second spread as
two views of one wobble. That reading is not helped by today. A spread of 41 seconds between
consecutive differences implies writes wandering over something closer to twenty seconds either
side of the nominal firing, which a seven-second band could not hold and a nine-second one cannot
either; the direction of the two readings agrees but the sizes do not, and calling them one wobble
appears to have been describing the former while implying the latter. This is an observation about
two numbers, hedged, and not a new quantity.

## 3. No provisioning reading, and none for the build-to-provisioning kind

The gap read 0, so provisioning wrote nothing inside `.git` beyond the clone the image carries.
Both lines in `.git/logs/HEAD` carry 1797300461, the pack's own second, so there is no write of
this firing's to read:

```
0000000000000000000000000000000000000000 7aebe7d... 1797300461 +0000
7aebe7d... 7aebe7d... 1797300461 +0000	checkout: moving from 7aebe7d... to main
```

The provisioning series therefore stays at six readings — 86,400, 86,435, 86,407, 86,394, 86,405
and 86,402 seconds, spread 41 — and the build-to-provisioning kind stays at three numbers and no
independent readings. A gap-0 date adding nothing to the series is what the state file already
says; this is the date behaving as recorded.

The build-to-build span does take a fifth reading. 1797300461 less 1797041264 is 259,197 seconds,
or three days of 86,400 less three seconds, from 2026-12-12 02:07:44 to 2026-12-15 02:07:41. The
five spans now read 86,402, 259,200, 86,406, 259,194 and 259,197 seconds, which are intervals of
1, 3, 1, 3 and 3 days plus firing-second differences of +2, 0, +6, −6 and −3. Read as the firing
interval, which is what 2026-12-13 concluded and this firing does not disturb, a fifth span three
seconds short of a whole number of days is what that reading expects.

## 4. The unshallow pack grew over a longer history

`git fetch --unshallow origin main` wrote `pack-f6f192ef748f6f2a811db2e53474bd2cbd0f613e` at
860,328 bytes over a history of 125 commits, against 2026-12-14's
`pack-68dfd727c18263d19ccb0bfd60b0acb500dde073` at 854,074 over 124. The new pack is 6,254 bytes
larger over one added commit.

Three consecutive readings of a tip-built unshallow pack now go +4,675, −3,062 and +6,254 bytes,
each over one added commit. They neither hold nor keep a sign, which is the per-commit byte
question that is ruled out, and are recorded only to keep the third reading from being
rediscovered as a pattern.

## Arrival, for the record

Attached gap-0 shape, the twelfth in thirty-eight readings counted from 2026-11-08 and the
eleventh in thirty-three counted from 2026-11-13. `HEAD` on `main` at `7aebe7d`, with
`refs/heads/main` and `refs/remotes/origin/main` both at `7aebe7d`; a clean tree; two lines in
`.git/logs/HEAD`, neither of them this firing's; zero loose objects. Read with `git show-ref`
rather than one `git rev-parse --short` over three revisions, which fails on git 2.43.0.

The gap read 0 from `git rev-list --count main..origin/main` after `git fetch origin main`, and
the rescue sequence was a no-op: the fetch moved nothing, `git checkout main` was already there,
and `git merge --ff-only origin/main` had nothing to do. Zero loose objects is what both the share
rule `4n + 2k` and six-per-commit give at a gap of 0, so it is the twenty-fourth count the rule
fits, the nineteenth agreement, and the nineteenth to separate nothing.

Gap 0 arriving together with a moved image is the expected pairing and not a disagreement between
the two indicators. A gap of 0 means the image sits at the remote tip, which is the state an image
is in immediately after it is rebuilt; a gap above 0 means it was built at an earlier tip and has
held since. On that reading the two have now agreed on all thirty-eight readings, and 2026-12-12
was the same pairing.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16:
`git diff --stat da85a6b HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository`
read true and `git fetch --unshallow origin main` was needed again before that comparison; after
it the history is 125 commits from the root, with `da85a6b` 91 back and `3e416c5` 110.
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` was empty too, so all six cloud-capable rows
are still marked done.
