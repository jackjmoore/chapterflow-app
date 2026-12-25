# Sixteenth image, interval fifteen closed at three days, and `xvfb-run` at a new path

2026-12-25, cloud firing. No row taken; this file records the container readings only.

## The image moved

The pack signature changed, so the fifteenth image is gone and a sixteenth has arrived.

| Reading | Fifteenth image | Sixteenth image |
|---|---|---|
| Pack name | `pack-b3489c060729ed2fc00ed18d11e251907c1a7081` | `pack-90e851c4e09007d0137ea78124f5e1d212176fb6` |
| Pack bytes | 20,812,145 | 20,834,353 |
| `.idx` bytes | 20,700 | 20,840 |
| `.rev` bytes | 2,856 | 2,876 |
| Commit | `63bfe91` | `8710759` |
| First seen | 2026-12-22 | 2026-12-25 |

The signature is the name and the byte count together. The name settles that the commit moved; the
byte count orders nothing and is recorded for the arithmetic below, not as evidence.

`63bfe91..8710759` is three commits — `0dab4cc`, `8d1091e` and `8710759`, each adding one findings
file and modifying `TEST-LOG.md` and `TEST-STATE.md`. The pack grew 22,208 bytes over those three,
about 7,402.7 bytes a commit if the growth is divided evenly, which is an arithmetic mean and not a
cost. It is the fifteenth such reading, after 4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685, 5,004,
−13,185, 28,664, about 6,592, about 9,022, 9,699 and about 8,430.5 bytes a commit. The set neither
falls nor holds nor keeps a sign, and reading it as a per-commit cost stays ruled out.

## Interval fifteen closed at three days

The fifteenth image was first seen on 2026-12-22, held on 2026-12-23 and 2026-12-24, and is gone
today. Interval fifteen therefore closes at three days.

Closed intervals, in order:

5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2, 2, 3

That is fourteen readings. Interval thirteen is excluded from the series proper, its neighbour date
2026-12-19 having had no container, so its length is either two days or three and is not a reading.
Interval sixteen opens today at zero days.

Nothing follows from a fourth reading of 3. The standing ruling on predicting when the image next
moves is unchanged and is not revived by this interval: no length is credited for recurring, which
is the error the third reading of 1, the second and third readings of 3 and the second and third
readings of 2 each invited in turn, and a fourth reading of 3 invites it again. The series has
fourteen terms, a spread of 1 to 8, and no two consecutive terms in agreement more often than chance
would give.

## Arrival shape

Gap-0, the sixteenth such reading in forty-seven counted from 2026-11-08, and the fifteenth in
forty-two counted from 2026-11-13 where the vocabulary began.

- `git rev-parse --abbrev-ref HEAD` → `main`, attached.
- `refs/heads/main` and `refs/remotes/origin/main` both at `8710759`, the remote tip.
- `git status --short` empty.
- Zero loose objects under `.git/objects`.
- Two lines in `.git/logs/HEAD`.
- `git rev-list --count main..origin/main` after the fetch → 0.

The rescue sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main`
was a no-op, as it is on every gap-0 date; the merge reported `Already up to date.`

A gap of 0 arriving with a moved image is agreement between the two indicators and not disagreement:
a gap of 0 means the image sits at the remote tip, which is where an image is immediately after a
build. The two have now agreed on all forty-seven readings.

At a gap of 0 both the share rule `4n + 2k` and six-per-commit can only give zero, so today
separates them no better than the twenty-seven dates before it. The count of agreements between the
two rules reaches twenty-eight and means no more than it did at twenty-seven.

## Pack second and reflog second

The pack mtime reads

1798164472.341853926

which is 2026-12-25 02:07:52.341853926 UTC, taken with `stat -c '%y'`. Against the firing's
`last_fired_at` of 02:07:49.046971 that is 3.294882926 seconds later. It is the third reading of the
pack-write kind, after 2.723632812 on 2026-12-20 and 3.353210882 on 2026-12-22, both of which were
also dates on which a new image arrived. The provisioning kind still has three readings — 2.467334
or more on 2026-12-21, 2.455199059 on 2026-12-23 and 2.945860679 on 2026-12-24 — and the two kinds
stay unmerged. Giving either an independent reading remains ruled out.

Both lines in `.git/logs/HEAD` read

1798164472

transcribed from the file line by line, which equals the truncated pack second exactly. Per the
standing ruling that is one match and not corroboration; the same reading on 2026-12-23 was followed
on 2026-12-24 by a line one above its provisioning write, which withdrew the equality as a rule.

No same-image pack pair is available today, the image having moved, so the set of five differences
— +1.363094796, −0.325321363, +0.292076199, −0.326374580 and 0.000000000 — gains no sixth term.

## The firing second

Read from the trigger `trig_01XuNhrNEsNidmCMfyKGdgrw` with `get_trigger`.

| Field | Value |
|---|---|
| `last_fired_at` | 2026-12-25T02:07:49.046971Z |
| `last_run.fired_at` | 2026-12-25T02:07:49.007405Z |
| `next_run_at` | 2026-12-26T02:07:24.906360Z |
| `cron_expression` | `0 2 * * *` |
| `updated_at` | 2026-09-10T17:27:00.432349Z, still equal to `created_at` |

The two fired timestamps differ by 0.039566 seconds, a fifth reading after 0.039161, 0.039455,
0.048155 and 0.040218. The five span 0.008994 seconds and are not a constant.

`next_run_at` carries 02:07:24.906360 for a sixth consecutive date with only the date advancing. The
instant it named for today puts this firing 24.140611 seconds after it. The six figures against that
instant are about −337.466782 reconstructed for 2026-12-20, then +16.626306, +24.566992, +21.863547,
+26.112076 and +24.140611. The five late readings run 16.6, 24.6, 21.9, 26.1 and 24.1 — up, down, up,
down. There is no direction and nothing may be fitted across them. Reading either the cron or
`next_run_at` as predicting the firing second stays ruled out.

The firing-to-firing span is

86,398.028535 seconds

1.971465 short of a whole day, where the four before ran 354.093088 long, 7.940686 long, 2.703445
short and 4.248529 long. The sign has now changed three times. It is the minute wandering and is not
accumulated.

## `xvfb-run` has moved

`which xvfb-run` returns

/usr/local/bin/xvfb-run

where every reading up to and including 2026-12-24 recorded `/usr/bin/xvfb-run`. The binary is still
present and still on `PATH`, so nothing a shift does is blocked by this; `TEST-SHIFT.md`'s rule is to
run Electron-hosted suites under `xvfb-run -a` when it is available, and it is.

The change arrived with the sixteenth image and is a fact about the image, not about the repository.
It is recorded so that a later shift expecting the old path does not read its absence there as the
tool being missing. One reading establishes the new path on this image and nothing about whether it
holds; whether the move and the Node version change of 2026-12-22 share a cause is not something a
container can tell from inside.

## Other readings

- `node --version` → `v22.24.0`, the first reading on the sixteenth image and the fourth overall,
  after three on the fifteenth. The third through fourteenth images carried `v22.23.5`. Reading the
  version as a constant stays ruled out and reading the change as a cause of anything stays ruled out
  with it, no suite having run on a cloud runner since 2026-09-16.
- `node_modules/`, `out/` and `test-results/` all absent, as on every cloud date.
- `git rev-parse --is-shallow-repository` → `true` on arrival; `git fetch --unshallow origin main`
  was run before any comparison to `da85a6b`, per `FINDINGS/2026-11-08-shallow-clone-history.md`.
- After unshallowing: 134 commits from the root, `da85a6b` 100 back, `3e416c5` 119 back.
- `git diff --stat da85a6b HEAD -- src tests` is empty. Nothing under `src/` or `tests/` has changed
  since `da85a6b` of 2026-09-16.
- `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` is empty. The table is unchanged.
- The unshallow pack came back as `pack-f798527a03e2a95b3caff88081bd9aac46b75708` at 883,098 bytes
  over 134 commits, 8,992 bytes larger than 2026-12-24's over one commit more. That is an eleventh
  delta after +4,675, −3,062, +6,254, +4,830, −613, +3,809, +4,756, −517, +4,880 and −3,367. The set
  is not a series and reading it as one stays ruled out.
- The 2026-10-12 check, for the seventy-fourth date: zero issues, zero pull requests, `main` the only
  branch on the remote.
