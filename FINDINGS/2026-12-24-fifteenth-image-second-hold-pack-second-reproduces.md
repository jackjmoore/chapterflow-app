# 2026-12-24 — the fifteenth image held a second day, and its pack second reproduced exactly

Cloud firing of 2026-12-24. No row was taken; shift 1B is local and the six cloud-capable rows
are done. The checkout was read only apart from the shift's own writes. No install, no build,
no suite run.

This file follows `FINDINGS/2026-12-23-fifteenth-image-held-reflog-disagrees-again.md`, which
recorded the first hold of this image and a reflog second that did not reproduce, and
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`, which opened the same-image pack-date
question.

## The image held for a second day

| Reading | 2026-12-22 | 2026-12-23 | 2026-12-24 |
|---|---|---|---|
| Pack name | `pack-b3489c060729ed2fc00ed18d11e251907c1a7081` | same | same |
| Pack bytes | 20,812,145 | 20,812,145 | 20,812,145 |
| `.idx` bytes | 20,700 | 20,700 | 20,700 |
| `.rev` bytes | 2,856 | 2,856 | 2,856 |
| Image commit | `63bfe91` | `63bfe91` | `63bfe91` |

Name and byte count together are the signature, so the signature held for a second consecutive
firing and the fifteenth image is three firings old. Interval fifteen is open at two days. The
thirteen closed intervals are unchanged at 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2 and 2 days,
interval thirteen still absent for want of a container on 2026-12-19. Nothing here predicts
when the image next moves, and an open interval reaching two days is not evidence it will reach
three.

## The pack sub-second reproduced to the nanosecond

`stat -c '%y'` on the image's pack, today and on the two dates before:

| Date | Pack mtime |
|---|---|
| 2026-12-22 | 1797905272.826562882 |
| 2026-12-23 | 1797905272.500188302 |
| 2026-12-24 | 1797905272.500188302 |

Today's reading is identical to yesterday's in every digit. This is the fifth same-image pair
of consecutive containers and the first to read zero:

| Pair | Image | Difference, seconds |
|---|---|---|
| 2026-12-15 / 2026-12-16 | twelfth | +1.363094796 |
| 2026-12-17 / 2026-12-18 | thirteenth | −0.325321363 |
| 2026-12-20 / 2026-12-21 | fourteenth | +0.292076199 |
| 2026-12-22 / 2026-12-23 | fifteenth | −0.326374580 |
| 2026-12-23 / 2026-12-24 | fifteenth | 0.000000000 |

It is also the first pair taken across the second hold of one image rather than its first, so
it is the first reading of what two containers do with a pack neither of them is the first to
see.

What the zero establishes is narrow and worth stating exactly: a pack mtime can reproduce
across containers to the nanosecond. None of the first four pairs showed that, and the account
under which the mtime is a per-container attribute would not have predicted it. What the zero
does not establish is that the mtime must reproduce; one reading of zero is one reading, and
the four non-zero differences are still in hand and still unexplained. Reading the five
magnitudes as a series stays ruled out, and a set containing a zero makes that plainer rather
than less plain. No band is drawn, and the two-and-two sign split declined yesterday is not
revived by a fifth term that has no sign.

## The reflog lines agree with yesterday against 2026-12-22

`.git/logs/HEAD` carries two lines from the image. Transcribed from the file today, with the
third line being this firing's:

```
0000000000000000000000000000000000000000 63bfe911... 1797905272 +0000
63bfe911... 63bfe911... 1797905272 +0000	checkout: moving from 63bfe911... to main
63bfe911... 8d1091eb... 1798078074 +0000
```

Both carried lines read 1797905272, which is what 2026-12-23 read and what 2026-12-22 recorded
for line one only, its line two having been recorded as 1797905273. Three readings of the same
two lines now exist: two agree and one does not.

This bears on which transcription is suspect, and it does so on a second field. The container
of 2026-12-22 is the odd one out twice over — on the reflog's second line and on the pack's
sub-second — while the containers of 2026-12-23 and 2026-12-24 agree with each other on both.
Yesterday's note that a reading of 1797905273 is consistent with a digit carried across from
the pack's fractional part of .826562882, itself the reading that did not reproduce, is
strengthened by that co-occurrence. It is still not settled: one container disagreeing with two
on two fields is an economical account of a mistake, not a demonstration of one, the container
is gone and its files cannot be re-read, and an image whose files genuinely differed between
builds at one commit would read the same way. The standing ruling is unchanged — a reflog
second is read from the file and transcribed as its own number, and it does not corroborate a
pack second.

One match recorded yesterday did not reproduce. On 2026-12-23 the firing's own reflog line,
1797991669, equalled the truncated second of that firing's first provisioning write. Today the
firing's line reads 1798078074 and the provisioning writes fall at 1798078073.964296679 and
later, so the line is one greater than their truncation. The two writes straddle a second
boundary. That confirms yesterday's reading as one match and not a rule.

## The firing second

Read from the trigger `trig_01XuNhrNEsNidmCMfyKGdgrw` with `get_trigger`:

| Field | Value |
|---|---|
| `last_fired_at` | 2026-12-24T02:07:51.018436Z |
| `last_run.fired_at` | 2026-12-24T02:07:50.978218Z |
| `next_run_at` | 2026-12-25T02:07:24.906360Z |
| `cron_expression` | `0 2 * * *` |
| `updated_at` | 2026-09-10T17:27:00.432349Z, equal to `created_at` |

The two fired-at fields differ by 0.040218 seconds, a fourth reading beside 0.039161, 0.039455
and 0.048155. Four readings spanning 0.009 seconds are four readings and not a constant.

`next_run_at` carries 02:07:24.906360 for a fifth consecutive date with only the date
advancing, so the instant it named for today puts this firing 26.112076 seconds after it. The
five figures against that instant are about −337.466782 reconstructed for 2026-12-20,
+16.626306 for 2026-12-21, +24.566992 for 2026-12-22, +21.863547 for 2026-12-23 and +26.112076
for today. Four consecutive late readings now exist and they run 16.6, 24.6, 21.9, 26.1: the
third is smaller than the second and the fourth larger than the third, so there is no direction
and nothing is fitted across them. Reading `next_run_at` or the cron minute as predicting the
firing second stays ruled out; the cron names 02:00 and no firing has fallen in that minute.

The firing-to-firing span is 86,404.248529 seconds, 4.248529 long of a whole day. The four
spans now read 86,754.093088, 86,407.940686, 86,397.296555 and 86,404.248529 seconds, long,
long, short and long. The sign has changed twice. This is the firing minute wandering and is
not a quantity to accumulate.

## Arrival

The image-behind shape, the thirty-first reading against fifteen gap-0 and forty-six in all
counted from 2026-11-08.

| Reading | Value |
|---|---|
| `HEAD` | detached at `8d1091e`, the remote tip |
| `refs/heads/main` | `63bfe91`, the image's commit |
| `refs/remotes/origin/main` | `63bfe91` before the fetch |
| `git status --short` | empty |
| Lines in `.git/logs/HEAD` | 3, of which the third is the firing's |
| Gap, `git rev-list --count main..origin/main` after the fetch | 2 |
| Loose objects | 12 |

The two commits in the gap are `0dab4cc` of 2026-12-22 and `8d1091e` of 2026-12-23. Each adds
one findings file and modifies `TEST-LOG.md` and `TEST-STATE.md`, read with
`git diff-tree -r --name-status`, so `n = 2` and `k = 2` and the share rule's closed form
`4n + 2k` gives 12 against the 12 found. That is the thirty-first count the rule fits.
Six-per-commit gives 12 as well, this gap being the `k = n` case, so the two rules agree for
the twenty-seventh time and today separates them no better than the twenty-six before; only a
gap holding commits of at least two shapes can, and ninety-eight consecutive skip commits of
one shape is why no gap has.

Provisioning wrote its twelve objects in four groups: three at 1798078073.964296679, five at
.968296679, one at .980296680 and three at .992296680. The first is 2.945860679 seconds after
the firing. That kind now has three readings — 2.467334 or more on 2026-12-21, 2.455199059 on
2026-12-23 and 2.945860679 today — and is still not merged with the pack-write kind's
2.723632812 and 3.353210882. Giving the build-to-provisioning kind an independent reading stays
ruled out.

The rescue sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only
origin/main` ran in order and fast-forwarded `main` two commits to `8d1091e`.

## The rest of the checkout

`git diff --stat da85a6b HEAD -- src tests` is empty, run after
`git fetch --unshallow origin main`. The history is 133 commits from the root, with `da85a6b`
99 back and `3e416c5` 118. `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` is empty as well,
so the workbook's table is unchanged and its six cloud-capable rows are still marked done.

The unshallow pack came back as `pack-1fa3ea9972253ddb7418b8c066b19028d7806ffc` at 874,106
bytes over 133 commits, a new name over 2026-12-23's and 3,367 bytes *smaller* over one commit
more. The ten deltas now read +4,675, −3,062, +6,254, +4,830, −613, +3,809, +4,756, −517,
+4,880 and −3,367 bytes. Reading that pack's name or byte count as a series tracking history
length stays ruled out.

The 2026-10-12 check was repeated for the seventy-third date: zero issues, zero pull requests
and `main` as the only branch.

`node --version` returns `v22.24.0`, a third reading on this image against `v22.23.5` on the
third through fourteenth. `xvfb-run` is at `/usr/bin/xvfb-run`; `node_modules/`, `out/` and
`test-results/` are absent.
