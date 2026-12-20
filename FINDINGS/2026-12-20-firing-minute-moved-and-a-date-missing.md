# 2026-12-20 — the firing minute moved, 2026-12-19 is missing, and the pack date has a real anchor

Follows `FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`,
`FINDINGS/2026-12-17-thirteenth-image-second-deviation-above-noise.md` and
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`. Nothing here changes a test. It
retires a line of reasoning those three files and about a dozen before them were building,
and it records the first break in the routine's daily series.

## Two readings that are not container readings

Previous firings inferred the firing second from the pack date and from writes inside
`.git`, because nothing else in the container records it. This firing read the scheduler
directly instead, with `get_trigger` on `trig_01XuNhrNEsNidmCMfyKGdgrw`:

| Field | Value |
|---|---|
| `cron_expression` | `0 2 * * *` |
| `created_at` | 2026-09-10T17:27:00.432349Z |
| `updated_at` | 2026-09-10T17:27:00.432349Z |
| `last_fired_at` | 2026-12-20T02:01:47.439578Z |
| `last_run.fired_at` | 2026-12-20T02:01:47.405428Z |
| `next_run_at` | 2026-12-21T02:07:24.906360Z |
| `enabled` | true |

`updated_at` equals `created_at`, so the trigger has not been edited since the day it was
made. The firing minute moved anyway: this firing was 02:01:47, where the eleven pack dates
read from 2026-11-08 onward all fell inside the 02:07 minute, and the next firing is
scheduled for 02:07:24. The minute is therefore not a property of the routine and never was
one; it is where the scheduler happened to put a daily job, and it can move by minutes
between one firing and the next without the definition changing.

## What that retires

The 02:07:43 to 02:07:50 band was withdrawn on 2026-12-15, and re-fitting its edges was
ruled out twice after that. What survived was weaker and was still being carried: that a
pack date or provisioning write falls inside the 02:07 minute against an 02:07 firing, so
an image is built at a firing. The first half of that is now false and the second half no
longer needs it, because the firing second can be read from the scheduler.

The build-to-build deviations of +2, 0, +6, −6, −3 and somewhere in +13.9 to +15.5 seconds
were read as the wobble in when a container is built, bounded at about 21.5 seconds. They
were at least partly scheduler jitter in when the job fired, and that jitter has no bound
at tens of seconds. This firing's span, against both readings of the thirteenth image's
pack:

| From | Span, seconds | Deviation from 3 × 86,400 |
|---|---|---|
| 2026-12-18's reading, 1797473276.691539721 | 258,833.471671198 | −366.528328802 |
| 2026-12-17's reading, 1797473277.016861084 | 258,833.146349835 | −366.853650165 |

About −366.5 to −366.9 seconds, which is the roughly six-minute move of the firing minute
and not a container-build quantity. The six earlier deviations are a floor on the jitter,
not a bound on anything, and accumulating or predicting from them is ruled out for the same
reason the band was.

## A real anchor, for the first time

The fourteenth image's pack was written 2.723632812 seconds after `last_fired_at` and
2.757782936 seconds after `last_run.fired_at`:

```
fired   1797732107.439578      2026-12-20 02:01:47.439578 +0000
pack    1797732110.163210919   2026-12-20 02:01:50.163210919 +0000
```

Both reflog clone lines in `.git/logs/HEAD` read 1797732110, the pack's own truncated
second, so this container is internally consistent in the way 2026-12-17's was and
2026-12-18's was not. One reading is not a series: a second firing that reads both numbers
is what would make this a measurement, and until then the figure above is one pair.

What it does settle is the direction of the account. The image was not built on some earlier
night and carried forward; its pack was written under three seconds after this firing was
dispatched, with a gap of 0 and the branch attached. On a gap-0 date where the signature has
changed, the container was built at that firing.

## 2026-12-19 produced nothing

`TEST-LOG.md` holds entries for 2026-09-17 through 2026-12-18 with no date missing, 93 in a
row. There is no `## 2026-12-19` heading, no commit dated 2026-12-19, and `TEST-STATE.md`
still reads "Last updated: 2026-12-18". The tip on arrival was `4637def` of 2026-12-18
02:16:22, and the history is 129 commits from the root against 128 on 2026-12-18.

Every one of the 93 firings committed, so a firing that ran and reached its close would have
left a commit. Either 2026-12-19 did not fire or it died before writing anything. The
container cannot tell which: `get_trigger` returns only the last run, and trigger-fired
sessions are not in the default `list_sessions` page. This is the first break in the series
and the first date since 2026-09-17 with no entry.

It also explains the three-day span above without the image having held for three days. The
thirteenth image was read on 2026-12-17 and 2026-12-18; there was no reading on 2026-12-19;
the fourteenth was read today. Interval thirteen closed at two days or three and the
container cannot say which, so it is not a reading of a length and must not be entered in
the series as one.

## Arrival, in the usual terms

| Reading | Value |
|---|---|
| Branch on arrival | `main`, attached |
| `git status --short` | clean |
| `HEAD` and `origin/main` | both `4637defdd590f91d4ed07e7a3e54de299cb37d47` |
| Gap, `main..origin/main` after fetch | 0 |
| Loose objects | 0, before and after the fetch |
| Lines in `.git/logs/HEAD` | 2, both at 1797732110 |
| Image pack | `pack-2ac8365c5a679bd95247db44dc554fc1d99e4659`, 20,795,284 bytes |
| `.idx` / `.rev` | 20,588 / 2,840 bytes |
| Unshallow pack | `pack-1c9f33587a6a5df8a958953e417412e3bcbb04af`, 868,354 bytes, 129 commits |

The gap-0 shape, fourteenth in forty-two readings from 2026-11-08. The signature changed, so
this is the fourteenth image, at the commit `4637def`; the pack is 19,398 bytes larger than
the thirteenth's over two added commits, which orders nothing, the byte count carrying no
order. A gap of 0 arriving with a moved image is the two indicators agreeing, a gap of 0
meaning the image sits at the remote tip, which is where an image is immediately after a
build — forty-two readings, no disagreement.

The unshallow pack changed name and gained 3,809 bytes over a history one commit longer.
That is not read as a series; 2026-12-18 withdrew the account the earlier deltas rested on.

As a gap-0 date this adds nothing to the provisioning series, which stays at 86,400, 86,435,
86,407, 86,394, 86,405 and 86,402 seconds: provisioning wrote only the clone the image
carries, one write and not two readings, so no span across today may be halved.

## Unchanged

`git diff --stat da85a6b HEAD -- src tests` is empty, as on every date since 2026-09-16, run
after `git fetch --unshallow origin main`; `da85a6b` is 95 commits back and `3e416c5` 114.
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` is empty, and the table still marks 2A,
2B, 3A, 4A, 6B and 7A's review half done and leaves 1B, 3B, 4B, 5A, 5B, 6A, 7B and 7A's
flake half outstanding, all of them local. Zero open issues, zero open pull requests and
`main` as the only branch, the sixty-ninth date that check has been repeated since
2026-10-12. No install, no build and no suite was run.
