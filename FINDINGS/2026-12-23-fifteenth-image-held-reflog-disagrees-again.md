# 2026-12-23 — the fifteenth image held, and its reflog second disagrees with yesterday's record

Cloud firing of 2026-12-23. No row was taken; shift 1B is local and the six cloud-capable
rows are done. The checkout was read only apart from the shift's own writes. No install, no
build, no suite run.

This file follows `FINDINGS/2026-12-22-fifteenth-image-and-a-node-version-change.md`, which
recorded the fifteenth image's arrival, and
`FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`, which recorded the
first disagreement of the kind described below.

## The image held

| Reading | 2026-12-22 | 2026-12-23 |
|---|---|---|
| Pack name | `pack-b3489c060729ed2fc00ed18d11e251907c1a7081` | same |
| Pack bytes | 20,812,145 | 20,812,145 |
| `.idx` bytes | 20,700 | 20,700 |
| `.rev` bytes | 2,856 | 2,856 |
| Image commit | `63bfe91` | `63bfe91` |

Name and byte count together are the signature, so the signature held and the fifteenth image
is two firings old. Interval fifteen is open at one day. The thirteen closed intervals are
unchanged at 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2 and 2 days, interval thirteen still absent for
want of a container on 2026-12-19. A held signature settles that the commit and the pack
content held; it cannot see a rebuild at an unchanged commit.

## The reflog second disagrees for the second time

`.git/logs/HEAD` carries two lines from the image. Transcribed from the file today:

```
0000000000000000000000000000000000000000 63bfe911... 1797905272 +0000
63bfe911... 63bfe911... 1797905272 +0000	checkout: moving from 63bfe911... to main
```

Both read 1797905272. The 2026-12-22 log entry records the same two lines as "1797905272 and
1797905273". Line one agrees across the two dates; line two does not.

A literal integer in a text file cannot re-materialise at another value. Either the image's
file differs between the two containers, which a held signature cannot rule out but which no
other reading today supports, or one of the two transcriptions is wrong. The second is the
more economical account and it is not settlable from here: yesterday's container is gone and
its file cannot be re-read.

One detail bears on which transcription is suspect, and it is suggestive rather than
decisive. Yesterday recorded the pack mtime as 1797905272.826562882 and noted that its
truncated second, 1797905272, equalled the clone line's. A reading of 1797905273 for the
adjacent line sits one above that truncation and one above today's reading of the same line,
and .826562882 is the sub-second that would round up to it. That is consistent with a
transcription carried across from the pack's fractional part, but consistency is not evidence
of mechanism and nothing here establishes one.

This is the second instance of the kind first recorded on 2026-12-18, where the thirteenth
image's two clone lines read 1797473276 against the 1797473277 that 2026-12-17 had recorded
twice. Two instances in four same-image pairs. The standing ruling holds and is reinforced: a
reflog second is read from the file and transcribed as its own number, and it does not
corroborate a pack second.

## The pack sub-second differs again, and the two differences co-occur

The same pack read on two dates:

| Date | Pack mtime |
|---|---|
| 2026-12-22 | 1797905272.826562882 |
| 2026-12-23 | 1797905272.500188302 |

Difference: −0.326374580 seconds.

This is the fourth same-image pair of the kind recorded in
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`. Set beside the reflog:

| Pair | Image | Pack date difference | Reflog |
|---|---|---|---|
| 2026-12-15 / 2026-12-16 | twelfth | +1.363094796 | agreed |
| 2026-12-17 / 2026-12-18 | thirteenth | −0.325321363 | disagreed by one |
| 2026-12-20 / 2026-12-21 | fourteenth | +0.292076199 | agreed |
| 2026-12-22 / 2026-12-23 | fifteenth | −0.326374580 | disagreed by one |

Two of each, and the two disagreements fall on the two negative differences, whose magnitudes
are 0.001053217 apart. The temptation is to read that as a rule. It is declined. Four pairs
split two and two is a result chance produces often, reading these magnitudes as a series is
already ruled out, and the ruling is not weakened by the fourth reading landing near the
second. No band is drawn around −0.325 and −0.326, and no account of either difference is
offered. Recorded so a fifth pair can be set against it, not as a finding about the image.

## Firing

Read from `get_trigger` on `trig_01XuNhrNEsNidmCMfyKGdgrw`.

| Field | Value |
|---|---|
| `last_fired_at` | 2026-12-23T02:07:46.769907Z |
| `last_run.fired_at` | 2026-12-23T02:07:46.721752Z |
| `next_run_at` | 2026-12-24T02:07:24.906360Z |
| `cron_expression` | `0 2 * * *` |
| `updated_at` | 2026-09-10T17:27:00.432349Z, equal to `created_at` |

The two fired-at fields differ by 0.048155 seconds, a third reading after 0.039161 and
0.039455. Three readings, no constant.

`next_run_at` carries 02:07:24.906360 for a fourth consecutive date with only the date
advancing. The instant it named for today puts this firing 21.863547 seconds after it. The
four figures against that instant are about −337.466782 reconstructed for 2026-12-20,
+16.626306 for 2026-12-21, +24.566992 for 2026-12-22 and +21.863547 for today. The third late
reading is smaller than the second, so the two-in-a-row that was declined as a direction on
2026-12-22 is not one now either. Nothing is fitted across the four and no band is drawn.
Reading the cron minute or `next_run_at` as predicting the firing second stays ruled out.

Firing to firing: 86,397.296555 seconds, which is 2.703445 short of a whole day where the
previous two spans ran 354.093088 and 7.940686 long. The sign changed. The span is the minute
wandering and is not accumulated.

## Arrival

The image-behind shape: `HEAD` detached at the remote tip `0dab4cc`, `refs/heads/main` and
`refs/remotes/origin/main` both stale at `63bfe91`, a clean `git status --short`. That is the
thirtieth reading of this shape against fifteen gap-0 readings, forty-five in all counted from
2026-11-08.

`git rev-list --count main..origin/main` after the fetch: 1. The one commit in the gap,
`0dab4cc`, adds `FINDINGS/2026-12-22-fifteenth-image-and-a-node-version-change.md` and
modifies `TEST-LOG.md` and `TEST-STATE.md`, read with `git diff-tree -r --name-status`. So
`n = 1`, `k = 1`, and `4n + 2k` gives 6.

Loose objects found: 6. The thirtieth count the share rule fits. Six-per-commit gives 6 as
well, this being the `k = n` case, so the two rules agree for the twenty-sixth time and today
separates them no better than the twenty-five before it. Ninety-seven consecutive skip commits
of one shape is why.

Provisioning wrote four loose objects at 1797991669.225106059 and two at .233106059, which is
2.455199059 seconds after the firing for the first and 2.463199059 for the last. That is the
second reading of the provisioning kind, after 2026-12-21's 2.467334 seconds or more. Two
readings, not a constant, and not merged with the pack-write kind's 2.723632812 and
3.353210882.

The firing's own reflog line reads 1797991669, equal to the loose objects' truncated second.
One match, not corroboration.

`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was the rescue,
as on every image-behind date.

## Repository

`git diff --stat da85a6b HEAD -- src tests` is empty, run after `git fetch --unshallow origin
main`. Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16.
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` is empty, and the table was read: 2A, 2B,
3A, 4A, 6B and 7A's review half are the cloud-capable rows and all six are done.

After unshallowing, 132 commits from the root, with `da85a6b` 98 back and `3e416c5` 117.

The unshallow pack came back as `pack-b3d83925536875ff93f1019ad7bb26d38394ca8e` at 877,473
bytes over 132 commits, against 2026-12-22's `pack-c72ea9ce62c9efab7ab657098dad41a8cf01d62c`
at 872,593 over 131. The ninth delta, +4,880 bytes, joins +4,675, −3,062, +6,254, +4,830,
−613, +3,809, +4,756 and −517. Not a series, and no account fits every pair.

The 2026-10-12 check was repeated for the seventy-second date: zero issues, zero pull requests
and `main` as the only branch.

## Container

`node --version` returns `v22.24.0`, a second reading on the fifteenth image. Yesterday's
single reading is therefore not a misread, and v22.24.0 is a property this image carries
rather than a one-off. It remains a property of the image and not of the repository, and no
number in hand was produced under either version, no suite having run on a cloud runner since
2026-09-16.

`xvfb-run` is at `/usr/bin/xvfb-run`. `node_modules/`, `out/` and `test-results/` are absent.
