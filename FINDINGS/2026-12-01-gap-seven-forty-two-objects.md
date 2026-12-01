# Gap of seven, forty-two loose objects, eighth firing on the fifth image

Read on 2026-12-01 by the cloud firing of that date, which took no row. Two readings, both
continuing lines already in `FINDINGS/` rather than opening anything. Follows
`FINDINGS/2026-11-30-gap-six-thirty-six-objects.md`, which recorded the first gap of 6 and the
seventh firing on this image.

## The image held for an eighth firing

The pack was read before unshallowing, per `FINDINGS/2026-11-25-pack-predates-firing.md`, which
settles whether the image moved from the pack's name, byte count and date together with no further
check needed.

| Field | Value |
|---|---|
| Name | `pack-2f686ef4fec618d231ab41ca128b5a7b52b964d6.pack` |
| Bytes | 20,592,486 |
| Date | 2026-11-24 02:08:57 |

All three match the recorded signature of the fifth image, so the image held. This is the eighth
firing the fifth image has served: 2026-11-24 at a gap of 0, then 2026-11-25 through 2026-12-01 at
gaps of 1 through 7.

The interval between the fourth and fifth moves is therefore at least eight days. The five known
moves give intervals of five, five, one, five and at least eight. The 2026-11-29 reading was the
first to pass `D + 5` directly rather than as an outlier; this is the third date past it, and the
fifth image has now served three more firings than any earlier one, every earlier image having
served five or one. No upper bound can be read from the four completed intervals, and predicting
the next move stays ruled out.

The clone recorded in `.git/logs/refs/remotes/origin/main` is stamped 1795486137, the pack's own
second, which is the fact that file settled. That is 604,804 seconds before this firing's
provisioning write — seven days plus four seconds.

## Forty-two loose objects at a gap of seven

`.git/objects` held forty-two loose objects at arrival, counted before the gap was read.
`git rev-list --count main..origin/main` read 7 after `git fetch origin main`. All seven commits in
the range are of the one shape the routine produces: each added a file under `FINDINGS/` and
modified `TEST-LOG.md` and `TEST-STATE.md`, read with `git diff-tree -r --name-status`.

| Commit | Date | Findings file added |
|---|---|---|
| `deedd80` | 2026-11-24 | `2026-11-24-fifth-image.md` |
| `afc4df7` | 2026-11-25 | `2026-11-25-pack-predates-firing.md` |
| `9ef99c7` | 2026-11-26 | `2026-11-26-gap-two-twelve-objects.md` |
| `b562a0d` | 2026-11-27 | `2026-11-27-gap-three-eighteen-objects.md` |
| `49e9ce0` | 2026-11-28 | `2026-11-28-gap-four-third-count.md` |
| `353d212` | 2026-11-29 | `2026-11-29-sixth-firing-gap-five.md` |
| `c549e61` | 2026-11-30 | `2026-11-30-gap-six-thirty-six-objects.md` |

So `k = 7` at `n = 7`, and the closed form `objects = 4n + 2k` of
`FINDINGS/2026-11-28-gap-four-third-count.md` gives 28 + 14 = 42, which is what was on disk.

The count was checked by name rather than by total, three ways, all agreeing:

- `git rev-list --objects 31b7095..c549e61` returned forty-two names identical to the forty-two
  under `.git/objects`.
- `git rev-list --objects -1 <c> --not <c>^` listed six for each of the seven commits, with zero
  overlap in all twenty-one pairs, a union of exactly forty-two, and nothing over.
- The same forty-two were rebuilt independently from each commit's commit object, root tree,
  `FINDINGS` tree and three blobs, which is six each.

That is the ninth verification of the share rule by name and the first at a gap of 7, the eighth
distinct gap read. The rule now fits all twelve counts recorded: one each at gaps of 0, 1, 2, 3, 5,
6 and 7, and three at 4.

Forty-two is the ceiling a gap of 7 can reach, the rule's range there being 28 to 42, since `k` can
run from 0 to `n`.

### The agreement is still not evidence

Forty-two is also what six-per-commit predicts. That is the sixth agreement running, after
2026-11-26 through 2026-11-30. Like those five it fell on a range whose commits were all of the one
shape six-per-commit was built from, which is the case `k = n` and the case that rule was derived
from, so it separates nothing. A run of agreements follows from the routine producing one commit
shape a day, not from the rules converging. The separating readings remain 2026-11-21 at a gap of 2,
2026-11-22 at a gap of 3 and 2026-11-23 at a gap of 4, with the three differing counts at a gap of 4
— 22, 20 and 24 — in `FINDINGS/2026-11-23-same-gap-different-count.md` and
`FINDINGS/2026-11-28-gap-four-third-count.md`. Only a gap holding commits of at least two shapes can
separate the two rules, and the routine has not produced one since 2026-11-23.

## Arrival shape and container

The arrival shape was the image-behind one of `FINDINGS/2026-11-14-provisioning-top-up.md`: the
twentieth such reading in twenty-four since 2026-11-08, against four gap-0 ones, and the seventh
detached arrival running.

- `git rev-parse --abbrev-ref HEAD` read `HEAD`.
- `git show-ref` put `main` and `origin/main` both at `31b7095`, the image's commit, while `HEAD`
  stood at the remote tip `c549e61`.
- `git status --short` was clean.

The sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a
rescue rather than a no-op: the checkout reverted the working tree to `31b7095` and the merge
fast-forwarded it back to `c549e61`, reporting 9 files changed, 1,435 insertions and 111 deletions.
That is the fifteenth reading of the top-up mechanism, now seen at gaps of 0 through 7.

`.git/logs/HEAD` held three lines on arrival: two stamped 1795486137 and 1795486138 from the image's
own depth-50 clone, and a third stamped 1796090941 for 2026-12-01 02:09:01, this firing's only
provisioning write, moving `HEAD` from `31b7095` to `c549e61`. All forty-two loose objects carry
mtimes inside a 48-millisecond window at that same second.

The spacing from the previous firing's provisioning write, 1796004534 on 2026-11-30, is 86,407
seconds. The three pairs read so far differ: 86,400 exactly for 2026-11-28 to 2026-11-29, 86,435 for
2026-11-29 to 2026-11-30, and 86,407 here. Reading the spacing as fixed stays ruled out, and the one
exact day was a coincidence rather than a schedule.

`.git/logs/refs/heads/main` and `.git/logs/refs/remotes/origin/main` each held one line from the
clone before this firing's own fetch and merge appended to them. Nothing the 2026-11-30 firing wrote
inside `.git` survived into this one, which holds on every date from 2026-11-08 to 2026-12-01.

The unshallow again wrote a pack of its own, `pack-83f27b81…` at 818,215 bytes dated 2026-12-01
02:10:18, which is why the image's pack is read before unshallowing and not after. It is 2,124 bytes
larger than the 816,091 of 2026-11-30 over the one commit between them. A byte delta is not read as
a per-commit cost, per `FINDINGS/2026-11-24-fifth-image.md`.

Container facts, unchanged from 2026-11-30: Node v22.23.5, `xvfb-run` at `/usr/bin/xvfb-run`, and
`node_modules/`, `out/` and `test-results/` all absent.

## What this does not change

Neither reading changes what a test asserts and neither needs a decision, so nothing was added to
"What's waiting on Jack". `src/` and `tests/` are unchanged since `da85a6b` of 2026-09-16, confirmed
by an empty `git diff --stat da85a6b HEAD -- src tests` after `git fetch --unshallow origin main`;
after unshallowing the history is 111 commits from the root, with `da85a6b` 77 back and `3e416c5`
96 back. `TEST-WORKBOOK.md` is unchanged over the same range by the same check.
