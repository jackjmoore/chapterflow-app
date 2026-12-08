# Ninth container image; the eighth interval closed at three

2026-12-08, cloud firing. No suite was run and no row was taken; the readings below are of the
container the firing arrived in. They follow `FINDINGS/2026-12-07-eighth-image-held-twice.md`,
which left the eighth interval open with the image held on two dates.

## The image moved

The pack read before unshallowing differs from the eighth image's signature in both name and byte
count, so the image moved and this is the ninth.

| Reading | Eighth image | Ninth image |
|---|---|---|
| Pack name | `pack-c960150d879a597e6f102e2e756715e7e5b93de8` | `pack-2a618904074eabf75d7fb2e31024270d8eb08f2b` |
| Pack bytes | 20,650,247 | 20,665,259 |
| Pack date | 1796436464 | 1796695664 |
| Image commit | `83e570a` | `7415f8e` |

1796695664 is 2026-12-08 02:07:44 UTC, seventeen seconds before this firing's first command at
02:08:01, so the ninth image was built this morning. That matches the seventh and eighth images,
each built the morning it was first seen, and is read as build time per
`FINDINGS/2026-11-25-pack-predates-firing.md` rather than as anything this firing did.

## The eighth interval is three days

The eighth image was first seen on 2026-12-05 and held on 2026-12-06 and 2026-12-07. Its interval
closes today at three days. The eight closed intervals between the nine known images now read:

5, 5, 1, 5, 8, 2, 1, 3

Three is a length the series had not shown before today. `TEST-STATE.md` as rewritten on 2026-12-07
said in terms that a close on 2026-12-08 would put the interval at three, that three was a length
the series had not shown, and that this was a reason not to expect the close rather than a reason to
expect it. The close happened. The reasoning that produced that sentence is wrong in the direction
it leaned: a length's absence from a short series is not evidence against that length, and nothing in
the eight readings licenses either expecting or discounting any particular next value. Predicting
when the image next moves stays ruled out, and this reading is one more demonstration of why rather
than a step toward a rule.

## Pack byte delta: an eighth reading

The ninth image's pack is 15,012 bytes larger than the eighth's. Three commits separate `83e570a`
from `7415f8e`, and `git diff-tree -r --name-status` shows all three of one shape — one added
`FINDINGS/` file, `TEST-LOG.md` and `TEST-STATE.md` modified:

| Commit | Paths |
|---|---|
| `a323b46` | A `FINDINGS/2026-12-05-eighth-image-interval-one.md`, M `TEST-LOG.md`, M `TEST-STATE.md` |
| `2a9e94c` | A `FINDINGS/2026-12-06-eighth-image-held-pack-date.md`, M `TEST-LOG.md`, M `TEST-STATE.md` |
| `7415f8e` | A `FINDINGS/2026-12-07-eighth-image-held-twice.md`, M `TEST-LOG.md`, M `TEST-STATE.md` |

15,012 divided by 3 is 5,004 bytes a commit, which is an average over a range rather than a
single-commit reading and is approximate for that reason. The series now reads:

4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685, 5,004

The eighth value is neither the highest nor the lowest and sits near the middle of the eight. It
neither continues the rise to 7,685 nor returns to the low end, so the series still neither falls
nor holds, and reading the delta as a per-commit cost stays ruled out.

## The 2026-12-05 pack-date discrepancy is now beyond reading

The eighth image's pack read 1796436466 in the 2026-12-05 record and 1796436464 on both 2026-12-06
and 2026-12-07. `FINDINGS/2026-12-06-eighth-image-held-pack-date.md` and
`FINDINGS/2026-12-07-eighth-image-held-twice.md` ruled out settling which of a transcription slip or
a rebuild with a byte-identical pack produced it, on the grounds that both explanations predicted the
same later reading. That image is now gone from the containers the routine sees, so no further
reading of its pack is available on any date. The question is closed by the loss of the evidence
rather than answered, and the slip stays the plainer reading on simplicity alone, as it was.

## Build-to-build span

1796695664 less 1796436464 is 259,200 seconds, which is exactly three times 86,400. This is a
build-to-build span and not a provisioning pair, the distinction `TEST-STATE.md` draws, and it is the
second such span read: the first, from the seventh image's build at 1796350064 to the eighth's, was
86,402 seconds. Two spans, one of them exact and one not, support no rule, and the exactness here
should not be read as a scheduling floor any more than the first provisioning pair's exact 86,400
could be.

## Arrival shape

| Reading | Value |
|---|---|
| `git rev-parse --abbrev-ref HEAD` | `main`, attached |
| `git status --short` | empty |
| `main` and `origin/main` | both `7415f8e`, the image's commit and the remote tip |
| Gap after `git fetch origin main` | 0 |
| Loose objects before any fetch | 0 |
| Lines in `.git/logs/HEAD` | 2 |

This is the attached, image-current shape, the ninth such reading in thirty-one since 2026-11-08 and
the eighth in twenty-six since 2026-11-13. The rescue sequence `git fetch origin main`,
`git checkout main`, `git merge --ff-only origin/main` was a no-op, as on the eight earlier gap-0
dates. All four lines across the three files under `.git/logs` are stamped 1796695664, the pack's own
second, so they are the image build's writes and not this firing's; nothing an earlier firing wrote
inside `.git` survived, which now holds on every date from 2026-11-08 to 2026-12-08.

A gap of 0 means provisioning wrote nothing inside `.git` of its own, so no fifth provisioning pair
value is available and that series stands at four readings — 86,400, 86,435, 86,407 and 86,394
seconds. The gap of 0 also agrees with the pack signature in saying the image is current, the
thirty-first reading on which the two indicators have agreed.

At a gap of 0 the loose-object count is 0 under the share rule `4n + 2k` and under six-per-commit
alike, so today's reading of 0 tests neither, as on the eight earlier gap-0 dates.

## Unchanged

- `git diff --stat da85a6b HEAD -- src tests` is empty, so nothing under `src/` or `tests/` has
  changed since `da85a6b` of 2026-09-16.
- `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` is empty, so the workbook table still marks
  2A, 2B, 3A, 4A, 6B and 7A's review half as the only rows done.
- After `git fetch --unshallow origin main`, which was needed again, the history is 118 commits from
  the root, with `da85a6b` 84 back and `3e416c5` 103. The unshallow's own pack is
  `pack-49079412ec317d5dc1fac67aaacac7a97d784e3e` at 810,599 bytes.
- Node is v22.23.5 on the ninth image as on the third through eighth, `xvfb-run` is at
  `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent.
- Zero issues, zero pull requests and `main` as the only branch, the fifty-eighth date that check
  has been made.
