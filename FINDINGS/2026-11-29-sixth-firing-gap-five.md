# Sixth firing on the fifth image, and the first reading at a gap of 5

2026-11-29, cloud firing, no row taken. Read only apart from this file, `TEST-LOG.md`,
`TEST-STATE.md` and the commit. No install, no build, no suite run.

Two things were read today that were not already known. The first is that the fifth container
image has served a sixth firing, which no image had done before, and which falsifies the only
interval between image moves that had ever repeated. The second is a loose-object count at a gap
of 5, the sixth distinct gap read and the first at this one.

## The image held for a sixth firing

The pack was read before unshallowing, per `FINDINGS/2026-11-25-pack-predates-firing.md`.

| Field | Value |
|---|---|
| Pack name | `pack-2f686ef4fec618d231ab41ca128b5a7b52b964d6.pack` |
| Bytes | 20,592,486 |
| Date | 2026-11-24 02:08:57 |
| Age at this firing | 5 days |

Name, byte count and date all match the fifth image's recorded signature, so the image did not
move and no further check was needed.

This is the sixth firing that signature has served: 2026-11-24, 25, 26, 27, 28 and today. Every
earlier image served either five firings or one.

| Image date | Firings served | Days to the next move |
|---|---|---|
| 2026-11-08 | 5 | 5 |
| 2026-11-13 | 5 | 5 |
| 2026-11-18 | 1 | 1 |
| 2026-11-19 | 5 | 5 |
| 2026-11-24 | 6 so far | at least 6 |

Three of the four completed intervals were five days, and under that repetition an image taken on
a date `D` moved on `D + 5`. The fifth image was taken on 2026-11-24, so `D + 5` is today. It did
not move. The interval sequence is therefore five, five, one and five, with a fifth interval of at
least six, and the only regularity the four completed intervals contained no longer holds. This
does not change the standing conclusion in `TEST-STATE.md` that predicting when the image moves is
beyond reach; it is the first reading that contradicts the repetition directly rather than by the
one-day outlier of 2026-11-18, and it is recorded so that a later firing does not rediscover a
five-day rule from the first four intervals alone.

The unshallow wrote a pack of its own, `pack-01b6b828…` at 814,167 bytes dated 2026-11-29
02:09:47. That is 1,624 bytes larger than the 812,543 of 2026-11-28 over the one commit between
them. Per `FINDINGS/2026-11-24-fifth-image.md` a byte delta is not read as a per-commit cost.

## Thirty loose objects at a gap of 5

`.git/objects` held 30 loose objects at arrival, counted before the gap was read.
`git rev-list --count main..origin/main` read 5 after the fetch — the first gap of 5 recorded.
The five commits are the five preceding skip closes:

| Commit | Date | Paths touched |
|---|---|---|
| `deedd80` | 2026-11-24 | `A FINDINGS/2026-11-24-fifth-image.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |
| `afc4df7` | 2026-11-25 | `A FINDINGS/2026-11-25-pack-predates-firing.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |
| `9ef99c7` | 2026-11-26 | `A FINDINGS/2026-11-26-gap-two-twelve-objects.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |
| `b562a0d` | 2026-11-27 | `A FINDINGS/2026-11-27-gap-three-eighteen-objects.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |
| `49e9ce0` | 2026-11-28 | `A FINDINGS/2026-11-28-gap-four-third-count.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |

All five are the shape that adds a findings file, so `k = 5` at `n = 5`, and the closed form
`objects = 4n + 2k` of `FINDINGS/2026-11-28-gap-four-third-count.md` gives
`4 × 5 + 2 × 5 = 30`, which is what was on disk.

The count was checked by name, not by total. `git rev-list --objects 31b7095..49e9ce0` returned 30
object names, and the sorted list was identical to the 30 names found under `.git/objects`.
Each commit's own six objects were listed with `git rev-list --objects -1 <c> --not <c>^`: six for
each of the five, zero overlap in all ten pairs, union exactly 30, nothing left over. That is the
seventh verification of the share rule by name and the first at a gap of 5.

Thirty is the ceiling a gap of 5 can reach under the rule, whose range there is 20 to 30. The rule
now has one reading at each of the gaps 0, 1, 2, 3 and 5 and three at a gap of 4, ten counts in
all, and fits every one.

### The agreement with six-per-commit is again uninformative

Thirty is also what the discarded six-per-commit rule predicts, since that rule is the special
case `k = n`. This is the fourth agreement, after 2026-11-26, 2026-11-27 and 2026-11-28, and like
those three it fell on a range whose commits were all of the one shape six-per-commit was built
from. Per `TEST-STATE.md` an agreement on such a range is evidence for neither rule. The
separating readings remain 2026-11-21, 2026-11-22 and 2026-11-23, and only a gap holding commits
of at least two shapes can separate the two rules again.

## Arrival shape

The image-behind shape, for the eighteenth time in twenty-two readings since 2026-11-08, and the
fifth detached arrival running.

- `git rev-parse --abbrev-ref HEAD` read `HEAD`.
- `git show-ref` put `refs/heads/main` and `refs/remotes/origin/main` both at `31b7095`, the
  image's commit, while `HEAD` stood at the remote tip `49e9ce0`.
- `git status --short` was clean.

`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a rescue
rather than a no-op: the checkout reverted the working tree to `31b7095` and the fast-forward
brought it back to `49e9ce0`, 7 files changed, 980 insertions and 102 deletions. That is the
thirteenth reading of the top-up mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md`, now
seen at gaps of 0, 1, 2, 3, 4 and 5.

## Container writes inside `.git`

`.git/logs/HEAD` held three lines: two stamped 1795486137 and 1795486138 from the image's own
depth-50 clone, and a third stamped 1795918099 for 2026-11-29 02:08:19, this firing's only
provisioning write, moving `HEAD` from `31b7095` to `49e9ce0`. That is 431,962 seconds after the
clone — five days less thirty-eight seconds, and exactly 86,400 more than the 345,562 read on
2026-11-28 against the same clone. All 30 loose objects carry mtimes inside a 32-millisecond
window at that same second.

`.git/logs/refs/heads/main` and `.git/logs/refs/remotes/origin/main` each held one line from the
clone before this firing's own fetch and merge appended to them. Nothing the 2026-11-28 firing
wrote inside `.git` survived into this one, so the expectation that it might stays ruled out on
every date from 2026-11-08 to 2026-11-29.

## What did not change

- `src/` and `tests/`: `git diff --stat da85a6b HEAD -- src tests` is empty, run after
  `git fetch --unshallow origin main`. After unshallowing the history is 109 commits from the
  root, with `da85a6b` 75 back and `3e416c5` 94.
- `TEST-WORKBOOK.md`: `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` is empty. All six
  cloud-capable rows are still marked done and 1B is still outstanding and still local.
- The repository channel: zero issues, open or closed, and zero pull requests, open, closed or
  merged. Forty-ninth date that check has been made.
- Node v22.23.5; `xvfb-run` at `/usr/bin/xvfb-run`; `node_modules/`, `out/` and `test-results/`
  all absent.

Neither reading changes what any test asserts, and neither needs a decision from Jack.
