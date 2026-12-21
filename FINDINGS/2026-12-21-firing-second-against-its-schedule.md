# 2026-12-21 — the firing second read against its own schedule, and the fourteenth image held

Follows `FINDINGS/2026-12-20-firing-minute-moved-and-a-date-missing.md`, which read the
scheduler directly for the first time and retired the last of the 02:07 band. This file is
its first follow-up reading. Nothing here changes a test. The daily series resumed: there is
an entry for 2026-12-20 and this firing is 2026-12-21, so 2026-12-19 remains the only
missing date.

## The firing second, against the instant the scheduler planned

`get_trigger` on `trig_01XuNhrNEsNidmCMfyKGdgrw`, read before any other scheduler call:

| Field | Value |
|---|---|
| `cron_expression` | `0 2 * * *` |
| `created_at` | 2026-09-10T17:27:00.432349Z |
| `updated_at` | 2026-09-10T17:27:00.432349Z |
| `last_fired_at` | 2026-12-21T02:07:41.532666Z |
| `last_run.fired_at` | 2026-12-21T02:07:41.493211Z |
| `last_run.status` | `ROUTINE_RUN_STATUS_PENDING` |
| `next_run_at` | 2026-12-22T02:07:24.906360Z |
| `enabled` | true |

`updated_at` still equals `created_at`, so the trigger is unedited on its one hundred and
third day. The firing returned to the 02:07 minute, at 02:07:41.532666, after 2026-12-20's
02:01:47.439578. The minute therefore moves in both directions and a reading inside 02:07 is
no longer evidence of anything, which is what 2026-12-20 concluded from one move; this is the
second move and it moved back.

Yesterday's container recorded `next_run_at` as 2026-12-21T02:07:24.906360Z. Today's names
2026-12-22T02:07:24.906360Z. The second and the sub-second are identical across the two
readings, the date alone advancing, so the planned instant for this firing can be taken as
02:07:24.906360 and this firing landed after it:

| Reading | Value | Against the planned 02:07:24.906360 |
|---|---|---|
| `last_fired_at` | 02:07:41.532666 | +16.626306 s |
| `last_run.fired_at` | 02:07:41.493211 | +16.586851 s |

Taking the same sub-second for 2026-12-20, whose own planned instant no container read,
that firing at 02:01:47.439578 was 337.466782 seconds early against it. That figure is
reconstructed and not read, and it is recorded as such; what is read is that two consecutive
firings off one stored schedule landed 16.6 seconds after it and about five and a half
minutes before it. `next_run_at` does not predict the firing second to better than minutes,
in either direction.

The stored `cron_expression` is `0 2 * * *`, naming 02:00 UTC, and neither firing fell in
that minute; the scheduler's own planned instant sits 7 minutes 24.906360 seconds after the
cron minute. Three quantities are now in hand — the cron minute, `next_run_at`, and the
firing itself — and no two of them agree. Nothing is fitted across them and no band is
drawn: that was the mistake of 2026-12-15 and 2026-12-16, and re-fitting one to the new
extremes stays ruled out. The firing-to-firing span, 1797818861.532666 against
1797732107.439578, is 86,754.093088 seconds, or +354.093088 against a whole day, which is
the minute moving back and not a quantity to accumulate.

## A third pair of readings of one pack mtime, with the sign reversed again

The image held, so its pack file is the one 2026-12-20 read, and a second container has read
its mtime:

```
2026-12-20 read   1797732110.163210919
2026-12-21 reads  1797732110.455287118   +0.292076199 s
```

The byte counts are identical: 20,795,284 for the pack, 20,588 for the `.idx`, 2,840 for the
`.rev`. Three such pairs now exist, and the sign is not constant:

| Pack | Earlier reading | Later reading | Difference |
|---|---|---|---|
| Twelfth image, 2026-12-15 / 2026-12-16 | 1797300461.471639142 | 1797300462.834733938 | +1.363094796 s |
| Thirteenth image, 2026-12-17 / 2026-12-18 | 1797473277.016861084 | 1797473276.691539721 | −0.325321363 s |
| Fourteenth image, 2026-12-20 / 2026-12-21 | 1797732110.163210919 | 1797732110.455287118 | +0.292076199 s |

A later container has read one pack's mtime larger, then smaller, then larger. No order is
read into the magnitudes of 1.363094796, 0.325321363 and 0.292076199 seconds: three readings
with a mixed sign are not a trend, and treating a descending triple as one would repeat the
error the ruled-out list already names three times. What they establish together is only
that the mtime a container reports for an unchanged pack is not stable to the sub-second
across containers, which is why the pack date is not part of the image signature and why the
reflog second is transcribed from the file rather than derived from it.

## Today's anchor is a different kind from yesterday's

2026-12-20 read its pack written 2.723632812 seconds after `last_fired_at`, on a gap-0 date
where the build and the firing coincide. Today the image is a day old, so there is no
pack-to-firing pair; what today has is the provisioning write:

```
fired         1797818861.532666      2026-12-21 02:07:41.532666 +0000
reflog line 3 1797818864             2026-12-21 02:07:44 +0000
```

That is 2.467334 seconds or more after the firing, the reflog second being truncated, so the
true figure lies in 2.467334 to 3.467334. It is firing to provisioning write, not firing to
pack write, and the two are not the same quantity and are not merged. Giving the
build-to-provisioning kind an independent reading stays ruled out; this is one number in it.

## Arrival, in the usual terms

| Reading | Value |
|---|---|
| Branch on arrival | detached `HEAD` at `eaae1ab`, `main` stale at `4637def` |
| `git status --short` | clean |
| `origin/main` on arrival | `4637def` |
| Gap, `main..origin/main` after fetch | 1 |
| Commit in the gap | `eaae1ab`, the 2026-12-20 close |
| Paths it touched | one findings file added, `TEST-LOG.md` and `TEST-STATE.md` modified |
| Loose objects | 6, before and after the fetch |
| Lines in `.git/logs/HEAD` | 3, the first two at 1797732110, the third at 1797818864 |
| Image pack | `pack-2ac8365c5a679bd95247db44dc554fc1d99e4659`, 20,795,284 bytes |
| `.idx` / `.rev` | 20,588 / 2,840 bytes |
| Unshallow pack | `pack-6ee44c5f3e260aa292712618826e45f3a1a8711b`, 873,110 bytes, 130 commits |

The image-behind shape, twenty-ninth in forty-three readings from 2026-11-08; the gap-0
tally stays at fourteen in forty-three. The signature matches 2026-12-20's exactly, so the
fourteenth image held for a second firing and interval fourteen is open at one day. The six
loose objects are `4n + 2k` for a gap of 1 with one commit adding a findings file, the
twenty-eighth count the rule has fitted; as `k` equals `n` here, six-per-commit gives six as
well, so this gap separates the two rules no better than the ninety-four before it.

The sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main`
was a rescue again, the fetch first being what makes the checkout harmless. The unshallow
pack changed name and gained 4,756 bytes over a history one commit longer; that is not read
as a series, 2026-12-18 having withdrawn the account the earlier deltas rested on.

## Unchanged

`git diff --stat da85a6b HEAD -- src tests` is empty, as on every date since 2026-09-16, run
after `git fetch --unshallow origin main`; the history is 130 commits from the root, with
`da85a6b` 96 commits back and `3e416c5` 115. `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`
is empty, and the table still marks 2A, 2B, 3A, 4A, 6B and 7A's review half done and leaves
1B, 3B, 4B, 5A, 5B, 6A, 7B and 7A's flake half outstanding, all local. Zero open issues,
zero open pull requests and `main` as the only branch, the seventieth date that check has
been repeated since 2026-10-12. The image carries Node v22.23.5 and `xvfb-run` at
`/usr/bin/xvfb-run`, with `node_modules/`, `out/` and `test-results/` all absent. No install,
no build and no suite was run.
