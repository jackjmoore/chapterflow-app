# Seventh firing on the fifth image, and the first reading at a gap of 6

2026-11-30, cloud firing, no row taken. Read only apart from this file, `TEST-LOG.md`,
`TEST-STATE.md` and the commit. No install, no build, no suite run.

Two things were read today that were not already recorded, and both are continuations of
readings already in `FINDINGS/`. The first is that the fifth container image has served a
seventh firing, which takes the fifth interval between image moves to at least seven days and is
the second consecutive reading past the five-day repetition the first four intervals contained.
The second is a loose-object count at a gap of 6, the seventh distinct gap read and the first at
this one. Neither changes what any test asserts and neither needs a decision.

## The image held for a seventh firing

The pack was read before unshallowing, per `FINDINGS/2026-11-25-pack-predates-firing.md`.

| Field | Value |
|---|---|
| Pack name | `pack-2f686ef4fec618d231ab41ca128b5a7b52b964d6.pack` |
| Bytes | 20,592,486 |
| Date | 2026-11-24 02:08:57 |
| Age at this firing | 6 days |

Name, byte count and date all match the fifth image's recorded signature, so the image did not
move and no further check was needed.

This is the seventh firing that signature has served: 2026-11-24, 25, 26, 27, 28, 29 and today.

| Image date | Firings served | Days to the next move |
|---|---|---|
| 2026-11-08 | 5 | 5 |
| 2026-11-13 | 5 | 5 |
| 2026-11-18 | 1 | 1 |
| 2026-11-19 | 5 | 5 |
| 2026-11-24 | 7 so far | at least 7 |

The interval sequence is five, five, one, five, and a fifth interval of at least seven. The
2026-11-29 firing was the first to read past `D + 5` and recorded the five-day repetition as gone;
today is the second such reading and adds only that the fifth interval is longer still. The fifth
image has now served two more firings than any earlier image, so no upper bound on an interval can
be taken from the four completed ones either. This continues to leave the standing conclusion in
`TEST-STATE.md` in place rather than changing it: predicting when the image moves is beyond reach,
and the pack signature is read on arrival rather than inferred from a date.

## Thirty-six loose objects at a gap of 6

`.git/objects` held 36 loose objects at arrival, counted before the gap was read.
`git rev-list --count main..origin/main` read 6 after the fetch — the first gap of 6 recorded.
The six commits are the six preceding skip closes:

| Commit | Date | Paths touched |
|---|---|---|
| `deedd80` | 2026-11-24 | `A FINDINGS/2026-11-24-fifth-image.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |
| `afc4df7` | 2026-11-25 | `A FINDINGS/2026-11-25-pack-predates-firing.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |
| `9ef99c7` | 2026-11-26 | `A FINDINGS/2026-11-26-gap-two-twelve-objects.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |
| `b562a0d` | 2026-11-27 | `A FINDINGS/2026-11-27-gap-three-eighteen-objects.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |
| `49e9ce0` | 2026-11-28 | `A FINDINGS/2026-11-28-gap-four-third-count.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |
| `353d212` | 2026-11-29 | `A FINDINGS/2026-11-29-sixth-firing-gap-five.md`, `M TEST-LOG.md`, `M TEST-STATE.md` |

All six are the shape that adds a findings file, so `k = 6` at `n = 6`, and the closed form
`objects = 4n + 2k` of `FINDINGS/2026-11-28-gap-four-third-count.md` gives
`4 × 6 + 2 × 6 = 36`, which is what was on disk.

The count was checked by name, not by total. `git rev-list --objects 31b7095..353d212` returned 36
object names, and the sorted list was identical to the 36 names found under `.git/objects`. Each
commit's own six objects were listed with `git rev-list --objects -1 <c> --not <c>^`: six for each
of the six, zero overlap in all fifteen pairs, union exactly 36, nothing left over. The closure was
also rebuilt independently from the commit, root tree, `FINDINGS` tree and three blobs of each
commit, giving the same 36 names. That is the eighth verification of the share rule by name and the
first at a gap of 6.

Thirty-six is the ceiling a gap of 6 can reach under the rule, whose range there is 24 to 36. The
rule now has one reading at each of the gaps 0, 1, 2, 3, 5 and 6 and three at a gap of 4, eleven
counts in all, and fits every one.

### The agreement with six-per-commit is again uninformative

Thirty-six is also what the discarded six-per-commit rule predicts, since that rule is the special
case `k = n`. This is the fifth agreement, after 2026-11-26, 2026-11-27, 2026-11-28 and 2026-11-29,
and like those four it fell on a range whose commits were all of the one shape six-per-commit was
built from. Per `TEST-STATE.md` an agreement on such a range is evidence for neither rule. The
separating readings remain 2026-11-21, 2026-11-22 and 2026-11-23, and only a gap holding commits of
at least two shapes can separate the two rules again. Five agreements running is a consequence of
the routine producing one commit shape every day, not of the rules converging.

## Arrival shape

The image-behind shape, for the nineteenth time in twenty-three readings since 2026-11-08, and the
sixth detached arrival running.

- `git rev-parse --abbrev-ref HEAD` read `HEAD`.
- `git show-ref` put `refs/heads/main` and `refs/remotes/origin/main` both at `31b7095`, the
  image's commit, while `HEAD` stood at the remote tip `353d212`.
- `git status --short` was clean.

`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a rescue rather
than a no-op: the checkout reverted the working tree to `31b7095` and the fast-forward brought it
back to `353d212`, 8 files changed, 1,209 insertions and 115 deletions. That is the fourteenth
reading of the top-up mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md`, now seen at gaps of
0, 1, 2, 3, 4, 5 and 6.

## Container writes inside `.git`

`.git/logs/HEAD` held three lines: two stamped 1795486137 and 1795486138 from the image's own
depth-50 clone, and a third stamped 1796004534 for 2026-11-30 02:08:54, this firing's only
provisioning write, moving `HEAD` from `31b7095` to `353d212`. That is 518,397 seconds after the
clone, six days less three seconds. It is 86,435 seconds after the 1795918099 read on 2026-11-29
against the same clone, not the 86,400 that the 2026-11-28 to 2026-11-29 pair happened to differ by,
so the firing-to-firing spacing drifts by seconds and the one exact day between those two readings
should not be read as a fixed schedule. All 36 loose objects carry mtimes inside a 40-millisecond
window at that same second.

`.git/logs/refs/heads/main` and `.git/logs/refs/remotes/origin/main` each held one line from the
clone before this firing's own fetch and merge appended to them. Nothing the 2026-11-29 firing wrote
inside `.git` survived into this one, so the expectation that it might stays ruled out on every date
from 2026-11-08 to 2026-11-30.

The unshallow again wrote a pack of its own, `pack-de5066e5…` at 816,091 bytes dated 2026-11-30
02:09:57, which is why the image's pack is read before unshallowing and not after. It is 1,924 bytes
larger than the 814,167 of 2026-11-29 over the one commit between them. Per
`FINDINGS/2026-11-24-fifth-image.md` a byte delta is not read as a per-commit cost.

## What did not change

- `src/` and `tests/`: `git diff --stat da85a6b HEAD -- src tests` is empty, run after
  `git fetch --unshallow origin main`. After unshallowing the history is 110 commits from the root,
  with `da85a6b` 76 back and `3e416c5` 95.
- `TEST-WORKBOOK.md`: `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` is empty. All six
  cloud-capable rows are still marked done and 1B is still outstanding and still local.
- The repository channel: zero issues, open or closed, and zero pull requests, open, closed or
  merged. Fiftieth date that check has been made.
- Node v22.23.5; `xvfb-run` at `/usr/bin/xvfb-run`; `node_modules/`, `out/` and `test-results/`
  all absent.
