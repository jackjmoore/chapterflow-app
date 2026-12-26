# Seventeenth image, interval sixteen at one day, and a pack-write gap above the three before it

2026-12-26, cloud container, read only. No install, no build, no suite run. This file follows
`FINDINGS/2026-12-25-sixteenth-image-interval-three-and-xvfb-path.md`, which recorded the sixteenth
image and the move of `xvfb-run`, and it does not amend it.

## What was read

| Reading | Value |
|---|---|
| Pack name | `pack-9fbc6d25ed2c27c469b99b8329543217c71119c1` |
| Pack bytes | 20,839,143 |
| `.idx` bytes | 20,868 |
| `.rev` bytes | 2,880 |
| Image commit | `9dd8370` |
| Pack mtime | 1798250880.897120392 (2026-12-26 02:08:00.897120392 +0000) |
| `.git/logs/HEAD` line 1 | 1798250880 |
| `.git/logs/HEAD` line 2 | 1798250881 |
| Loose objects | 0 |
| `git rev-list --count main..origin/main` | 0 |
| `last_fired_at` | 2026-12-26T02:07:56.045100Z |
| `last_run.fired_at` | 2026-12-26T02:07:56.002275Z |
| `next_run_at` | 2026-12-27T02:07:24.906360Z |
| `cron_expression` | `0 2 * * *` |
| `updated_at` | 2026-09-10T17:27:00.432349Z |
| `node --version` | v22.24.0 |
| `which xvfb-run` | `/usr/local/bin/xvfb-run` |
| Unshallow pack | `pack-36f2f522ce912af8286d8aace2c5e8c3478236c0`, 890,462 bytes, 135 commits |

## The image moved after one day

The name differs from the sixteenth image's `pack-90e851c4e09007d0137ea78124f5e1d212176fb6` at
20,834,353 bytes, so a seventeenth image is here and interval sixteen closes at one day, the
sixteenth having been first seen on 2026-12-25 and not held at all. The fifteen closed readings are
now 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2, 2, 3 and 1, and the fourth reading of 1 is credited with
nothing: no length is credited for recurring, which is the error the third reading of 1 invited, the
second and third readings of 3 invited, the fourth reading of 3 invited on 2026-12-25 and the second
and third readings of 2 invited before them. Interval seventeen opens today at zero days. Neither
this reading nor the pairing of a three-day interval with a one-day interval revives predicting when
the image next moves, which stays ruled out.

The pack grew 4,790 bytes over the one commit `9dd8370`. That is the sixteenth per-commit figure,
after 4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685, 5,004, −13,185, 28,664, about 6,592, about
9,022, 9,699, about 8,430.5 and about 7,402.7, and it leaves the set no more a series and no more a
cost than the fifteen before it. The byte count still carries no order and a count close to one
already recorded is still no evidence an image held; the name settles that alone.

## The pack-write gap is 4.852020392 seconds

Against the firing's `last_fired_at` of 02:07:56.045100, which is 1798250876.045100, the pack mtime
of 1798250880.897120392 is 4.852020392 seconds later. This is the fourth reading of the pack-write
kind, after 2.723632812 on 2026-12-20, 3.353210882 on 2026-12-22 and 3.294882926 on 2026-12-25, and
all four fall on dates a new image arrived. It sits about 1.5 seconds above the highest of the three
before it, which widens the kind's spread to 2.129 seconds across four readings and is the reason
this file exists; it is not read as a trend, four readings in no order being too few for one, and the
build-to-provisioning kind keeps its own three readings and is not merged with it.

## The two reflog lines disagree by one second

Line 1, the clone, reads 1798250880 and equals the truncated pack second of 1798250880. Line 2, the
checkout, reads 1798250881 and stands one above it. Each line was transcribed as its own number per
the standing ruling. The agreement on line 1 is one match and not corroboration, and line 2 is a
further instance of a reflog second not equalling the pack second — the same shape as 2026-12-24,
where the firing's own line stood one above the provisioning write. Nothing here lifts the ruling of
2026-12-18 that a reflog second does not corroborate a pack second.

No same-image pack pair was available, the image having moved, so the five cross-container
differences of +1.363094796, −0.325321363, +0.292076199, −0.326374580 and 0.000000000 gain no sixth
term.

## Firing timings

`last_fired_at` and `last_run.fired_at` differ by 0.042825 seconds, a sixth reading after 0.039161,
0.039455, 0.048155, 0.040218 and 0.039566. The six span 0.008994 seconds, unchanged, and are not a
constant.

`next_run_at` reads 02:07:24.906360 for a seventh consecutive date with only the date advancing. The
instant it named for today puts this firing 31.138740 seconds after it. The seven figures against
that planned instant are about −337.466782 reconstructed for 2026-12-20, then +16.626306,
+24.566992, +21.863547, +26.112076, +24.140611 and +31.138740. The six late readings run 16.6, 24.6,
21.9, 26.1, 24.1 and 31.1 — up, down, up, down, up — so there is still no direction, and today's
figure sitting 5.0 seconds above the previous high is not a ceiling being raised but the sixth
reading of a quantity with no established spread. Reading either the cron or `next_run_at` as
predicting the firing second stays ruled out.

The firing-to-firing span is 86,406.998129 seconds, 6.998129 long, where the five before it ran
354.093088 long, 7.940686 long, 2.703445 short, 4.248529 long and 1.971465 short. The sign has
changed four times. It is the minute wandering and is not accumulated.

## Arrival shape and the rest

The arrival was the gap-0 shape: `HEAD` attached at `main`, `refs/heads/main` and
`refs/remotes/origin/main` both at `9dd8370`, a clean `git status --short`, zero loose objects and
two lines in `.git/logs/HEAD`. That is the seventeenth gap-0 reading in forty-eight counted from
2026-11-08, and the sixteenth in forty-three counted from 2026-11-13. At a gap of 0 both the share
rule `4n + 2k` and six-per-commit can only give zero, so the twenty-ninth agreement between them
separates them no better than the twenty-eight before. A gap of 0 arriving with a moved image is
agreement, an image at the remote tip being where an image is immediately after a build, so the two
indicators have agreed on all forty-eight readings. The rescue sequence `git fetch origin main`,
`git checkout main`, `git merge --ff-only origin/main` ran in order and was a no-op, the merge
reporting `Already up to date.`

`which xvfb-run` returns `/usr/local/bin/xvfb-run`, a second reading on that path after 2026-12-25's
first, against `/usr/bin/xvfb-run` on every image through 2026-12-24. Two readings establish that the
path held across one image change; they do not establish that it is fixed, the old path having looked
fixed across twelve images. `node --version` returns v22.24.0, a fifth reading and the first on this
image.

`git diff --stat da85a6b HEAD -- src tests` is empty, run after `git fetch --unshallow origin main`,
with 135 commits from the root, `da85a6b` 101 back and `3e416c5` 120. `git diff --stat da85a6b HEAD
-- TEST-WORKBOOK.md` is empty too. The unshallow pack came back as
`pack-36f2f522ce912af8286d8aace2c5e8c3478236c0` at 890,462 bytes over 135 commits, 7,364 bytes larger
than 2026-12-25's over one commit more, a twelfth delta that leaves that set no more a series than
the eleven before it.

The 2026-10-12 check was repeated for the seventy-fifth date: zero issues, zero pull requests, and
`main` as the only branch. `node_modules/`, `out/` and `test-results/` are all absent.
