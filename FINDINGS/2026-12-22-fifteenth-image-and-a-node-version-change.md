# 2026-12-22 — the fifteenth image, interval fourteen closed at two days, and the first Node version change

Follows `FINDINGS/2026-12-21-firing-second-against-its-schedule.md`, which read the firing
second against the instant the scheduler planned for the first time. This file is its next
reading and adds one fact of a kind the series has not carried before: the image's Node
version moved. Nothing here changes a test. The daily series continues unbroken since
2026-12-20, so 2026-12-19 remains the only missing date since 2026-09-17.

## Node moved from v22.23.5 to v22.24.0

`node --version` on the fifteenth image returns `v22.24.0`. Every image from the third
through the fourteenth returned `v22.23.5`, recorded on each of those dates. This is the
first change in the runtime the image carries since the vocabulary for reading images began
on 2026-11-13, and it is a property of the image, not of the repository: nothing under
`src/`, `tests/` or `package.json` changed, and `package.json` is not read for an engine
constraint by anything the routine runs.

| Image | Node |
|---|---|
| Third through fourteenth, to 2026-12-21 | v22.23.5 |
| Fifteenth, 2026-12-22 | v22.24.0 |

What this is worth is bounded. No suite has run on a cloud runner since 2026-09-16, so the
1,197-of-1,201 figure in `FINDINGS/2026-09-16-week-one-review.md` was taken under v22.23.5
or earlier and no number here was produced under either version. The honest statement is
that the next cloud shift to run a suite runs it on a Node the recorded baseline did not
use, and that a difference in its results would have this as one candidate cause among
others. It is not evidence that anything is broken, and it does not earn a test.

## The fifteenth image, and interval fourteen closed

The signature is read before unshallowing, name and byte count together:

| Reading | Fourteenth image | Fifteenth image |
|---|---|---|
| Pack | `pack-2ac8365c5a679bd95247db44dc554fc1d99e4659` | `pack-b3489c060729ed2fc00ed18d11e251907c1a7081` |
| Pack bytes | 20,795,284 | 20,812,145 |
| `.idx` / `.rev` | 20,588 / 2,840 | 20,700 / 2,856 |
| Commit | `4637def` | `63bfe91` |

The name differs, so the commit moved. The fourteenth image was first seen on 2026-12-20 and
held on 2026-12-21; it is gone on 2026-12-22, so interval fourteen closes at two days and
interval fifteen opens at zero.

That makes thirteen closed readings: 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2, 2. Interval thirteen
is still not among them, 2026-12-19 having had no container, and is not entered now. This is
the third reading of 2 and it is credited with nothing for recurring: that is the error named
four times already on the ruled-out list, most recently when the second reading of 2 invited
it on 2026-12-18. No rule is taken from the thirteen, no bound, no floor, and the series is
kept as a list.

The pack grew 16,861 bytes over the two commits between `4637def` and `63bfe91`, both of them
skip closes. That is about 8,430.5 bytes a commit and it is the fourteenth such reading:

```
4,461  3,134  3,402  2,590  4,963  5,187  7,685  5,004
−13,185  28,664  ~6,592  ~9,022  9,699  ~8,430.5
```

Fourteen figures that neither rise, nor hold, nor keep a sign. Reading the delta as a
per-commit cost stays ruled out, and the byte count still carries no order: the name settles
whether the image moved, alone.

## The firing second, third reading against the planned instant

`get_trigger` on `trig_01XuNhrNEsNidmCMfyKGdgrw`:

| Field | Value |
|---|---|
| `cron_expression` | `0 2 * * *` |
| `created_at` | 2026-09-10T17:27:00.432349Z |
| `updated_at` | 2026-09-10T17:27:00.432349Z |
| `last_fired_at` | 2026-12-22T02:07:49.473352Z |
| `last_run.fired_at` | 2026-12-22T02:07:49.434191Z |
| `last_run.status` | `ROUTINE_RUN_STATUS_PENDING` |
| `next_run_at` | 2026-12-23T02:07:24.906360Z |
| `enabled` | true |

`updated_at` still equals `created_at`, on the trigger's one hundred and fourth day.

`next_run_at` reads 02:07:24.906360 for a third consecutive date, the second and sub-second
identical and only the date advancing: 2026-12-21, 2026-12-22 and now 2026-12-23. It is a
fixed clock instant that the firing does not move. Against the instant it named for today:

| Reading | Value | Against the planned 02:07:24.906360 |
|---|---|---|
| `last_fired_at` | 02:07:49.473352 | +24.566992 s |
| `last_run.fired_at` | 02:07:49.434191 | +24.527831 s |

Three dates now have a figure against that instant: 2026-12-20 at about −337.466782 seconds,
reconstructed and not read; 2026-12-21 at +16.626306; 2026-12-22 at +24.566992. Two late
readings in a row are not a direction and nothing is fitted across the three. Drawing a band
through them is the mistake of 2026-12-15 and 2026-12-16 and re-drawing it on new extremes
stays ruled out; the cron minute names 02:00 and neither the planned instant nor any firing
has fallen in it.

The two scheduler fields differ by 0.039161 seconds today and differed by 0.039455 yesterday.
Two readings of one small difference are recorded and nothing is made of them.

The firing-to-firing span is 86,407.940686 seconds, +7.940686 against a whole day, where the
previous span was 86,754.093088. These are the minute wandering and are not accumulated.

## Pack write against the firing, on a gap-0 date

The image moved, so the pack is this container's own and the pair exists:

```
fired      1797905269.473352    2026-12-22 02:07:49.473352 +0000
pack mtime 1797905272.826562882 2026-12-22 02:07:52.826562882 +0000   +3.353210882 s
```

This is firing to pack write, the kind 2026-12-20 read at 2.723632812 seconds, also on a
gap-0 date with a moved image. The kind now has two readings, 2.723632812 and 3.353210882,
and they are left as two readings. The firing-to-provisioning-write kind, which 2026-12-21
read at 2.467334 seconds or more, is a different quantity and is not merged with these;
giving it an independent reading stays ruled out.

Both reflog seconds are transcribed from `.git/logs/HEAD` rather than derived: 1797905272 on
the clone line and 1797905273 on the checkout. The clone line equals the pack's truncated
second of 1797905272 today, where 2026-12-18's two did not equal the pack second recorded for
the same file a day earlier. A match on one date is not corroboration and does not revive
reading the reflog as a check on the pack.

## Arrival, in the usual terms

| Reading | Value |
|---|---|
| Branch on arrival | attached, `main` at `63bfe91` |
| `git status --short` | clean |
| `origin/main` on arrival | `63bfe91` |
| Gap, `main..origin/main` after fetch | 0 |
| Loose objects | 0, before and after the fetch |
| Lines in `.git/logs/HEAD` | 2, at 1797905272 and 1797905273 |
| Image pack | `pack-b3489c060729ed2fc00ed18d11e251907c1a7081`, 20,812,145 bytes |
| `.idx` / `.rev` | 20,700 / 2,856 bytes |
| Unshallow pack | `pack-c72ea9ce62c9efab7ab657098dad41a8cf01d62c`, 872,593 bytes, 131 commits |

The gap-0 shape, fifteenth in forty-four readings counted from 2026-11-08 and fourteenth in
thirty-nine counted from 2026-11-13. A gap of 0 arriving with a moved image is the two
indicators agreeing for the forty-fourth time, not disagreeing: a gap of 0 means the image
sits at the remote tip, which is where an image is immediately after a build, and this image
was built at the 2026-12-21 close.

The loose-object count is zero, which `4n + 2k` gives for a gap of 0, as does six-per-commit.
At a gap of 0 both rules can only give zero, so this date separates them no better than the
ninety-five before it; only a gap holding commits of at least two shapes could, and ninety-six
consecutive skip commits of one shape is why none has. The sequence `git fetch origin main`,
`git checkout main`, `git merge --ff-only origin/main` was a no-op, as on every gap-0 date.

The unshallow pack came back as `pack-c72ea9ce62c9efab7ab657098dad41a8cf01d62c` at 872,593
bytes over 131 commits, against 2026-12-21's `pack-6ee44c5f3e260aa292712618826e45f3a1a8711b`
at 873,110 over 130: a new name and 517 bytes fewer over a history one commit longer. That is
one more pair no account fits, and the pack stays unread as a series.

## Unchanged

`git diff --stat da85a6b HEAD -- src tests` is empty, as on every date since 2026-09-16, run
after `git fetch --unshallow origin main`; the history is 131 commits from the root, with
`da85a6b` 97 commits back and `3e416c5` 116. `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`
is empty, and the table still marks 2A, 2B, 3A, 4A, 6B and 7A's review half done and leaves
1B, 3B, 4B, 5A, 5B, 6A, 7B and 7A's flake half outstanding, all local. Zero open issues, zero
open pull requests and `main` as the only branch, the seventy-first date that check has been
repeated since 2026-10-12. `xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/`
and `test-results/` are all absent. No install, no build and no suite was run.
