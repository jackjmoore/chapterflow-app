# Thirteenth image held; two containers disagree on a reflog second

2026-12-18, cloud firing. No row was taken; the ninety-third firing running to skip. Everything
below is a reading of the container the firing arrived in. Nothing under `src/` or `tests/`
changed, no suite ran, and nothing here changes what a test asserts.

This file follows `FINDINGS/2026-12-17-thirteenth-image-second-deviation-above-noise.md` and
`FINDINGS/2026-12-16-one-signature-two-pack-dates.md`, and corrects a claim in each.

## 1. The image held

The pack read before any fetch, against the thirteenth image as recorded on 2026-12-17:

| File | Today | 2026-12-17 |
|---|---|---|
| `pack-7815e19d….pack` | 20,775,886 bytes | 20,775,886 bytes |
| `pack-7815e19d….idx` | 20,476 bytes | 20,476 bytes |
| `pack-7815e19d….rev` | 2,824 bytes | 2,824 bytes |

Same name, `pack-7815e19dd2a046cf25e355f0cd862d70b8349817`, and the same commit, `9d1d983`. The
signature held, so the commit carried and the pack content held. Interval thirteen is open at two
days or more; the twelve closed intervals still read 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3 and 2 days.
Nothing here revives predicting when the image next moves, which stays ruled out.

## 2. The pack date, read a second time

| Reading | `.pack` and `.idx` mtime | `.rev` mtime |
|---|---|---|
| Today | 2026-12-17 02:07:56.691539721 +0000 | 2026-12-17 02:07:56.695539721 +0000 |
| 2026-12-17 | 2026-12-17 02:07:57.016861084 +0000 | 2026-12-17 02:07:57.020861084 +0000 |

The two readings of one pack differ by 0.325321363 seconds, and the truncated second differs with
them: 02:07:56 today against 02:07:57 yesterday. The 4 ms offset of the `.rev` file reproduced
exactly, which is some evidence that what shifted is the whole set of three and not one file.

This is the second pair of same-pack readings on record, after the twelfth image's 1.363094796
seconds on 2026-12-15 and 2026-12-16. Both disagreements are under two seconds.

## 3. A reflog second disagreed, which an mtime difference does not explain

`.git/logs/HEAD` arrived with three lines. The first two are the image's own clone writes and are
the two lines 2026-12-17 read; the third is this firing's provisioning top-up.

| Line | Transition | Seconds field |
|---|---|---|
| 1 | `0000000` → `9d1d983` | 1797473276 |
| 2 | checkout, `9d1d983` → `main` | 1797473276 |
| 3 | `9d1d983` → `ca5766d` | 1797559666 |

1797473276 is 2026-12-17 02:07:56 UTC. 2026-12-17 recorded both of those same two lines at
1797473277, one second later, in its own arrival table and again in the sentence "Both reflog lines
carry 1797473277, the pack's own second".

A reflog line's seconds field is a literal integer in a text file, written once when the clone ran.
It is content, not an mtime, so it cannot be re-materialised at a different value the way a file
date can. Two readings of the same two lines giving 1797473276 and 1797473277 therefore cannot both
be readings of one file. Two accounts fit, and this container cannot separate them.

- One build, read twice, with one of the two transcriptions wrong — derived from the pack's second
  rather than read from the file, which is what the phrase "the pack's own second" would describe.
- Two builds of the thirteenth image about a third of a second apart, straddling 02:07:57.0, each
  with its own clone second and its own pack mtime. Both would produce the same pack name and byte
  counts, the commit and clone depth being identical, so the signature could not tell them apart —
  which is the blind spot 2026-12-16 named when it ruled out reading a rebuild at an unchanged
  commit as something a signature can see.

Each container's own numbers are internally consistent: today's reflog second and today's truncated
pack second are both 02:07:56, and yesterday's were both 02:07:57. So both readings report the
correspondence between the reflog and the pack, and differ only in where the pair sits. That is
what makes the correspondence weak evidence rather than strong: it holds in each container
separately and does not fix the second.

What follows for later firings:

- The reflog second is read from `.git/logs/HEAD` and transcribed as its own number. It is not
  independent corroboration of the pack second, and must not be written as "the pack's own second".
- The 1.363094796-second figure is no longer established as noise in the measurement. Under the
  second account above it is two real writes, not one write read twice. 2026-12-17's reasoning that
  a deviation of about 15.5 seconds is "about eleven times" the noise therefore loses its
  denominator. Its conclusion survives by the weaker route: 15.5 seconds is larger than any
  disagreement yet seen between two readings of one pack, the largest of which is 1.363094796.
- The first term of any build-to-provisioning span is ambiguous by a whole second, not by a
  fraction. That kind stays ruled out as an independent reading, as of 2026-12-13.

## 4. The interval-twelve span, recomputed

The thirteenth image's pack now has two readings and the twelfth's has two, so the span between
them has four values:

| Twelfth image reading | Thirteenth image reading | Span | 2 days plus |
|---|---|---|---|
| 1797300461.471639142 | 1797473277.016861084 | 172,815.545221942 s | +15.545 s |
| 1797300462.834733938 | 1797473277.016861084 | 172,814.182127146 s | +14.182 s |
| 1797300461.471639142 | 1797473276.691539721 | 172,815.219900579 s | +15.220 s |
| 1797300462.834733938 | 1797473276.691539721 | 172,813.856805783 s | +13.857 s |

One span, four values, a spread of 1.688416159 seconds. Every value is two days plus between
thirteen and sixteen seconds, so 2026-12-17's conclusion holds and its exact figure does not. The
six build-to-build deviations run +2, 0, +6, −6, −3 and somewhere in +13.9 to +15.5 seconds, a
spread of about 21.5 seconds that bounds the wobble without being a quantity to accumulate or
predict from. Reading these spans to the second stays ruled out.

02:07:56 falls outside the withdrawn 02:07:43 to 02:07:50 band, as 02:07:57 did. Re-fitting the
band to any new pair of extremes would be the third attempt at one mistake. What holds is the
minute and nothing narrower: eleven readings now fall inside 02:07 against a 02:07 UTC firing.

## 5. The unshallow pack held over a longer history, which "built from the tip" does not explain

`git fetch --unshallow origin main` wrote `pack-fbe0c6e82f09b5ef7a3118350d2c2041dddd2366` at
864,545 bytes over a history of 128 commits. That is the same name and the same byte count as
2026-12-17's unshallow pack over 127 commits. A pack's name is the SHA of its content, so the two
fetches transferred the same object set.

| Date | History | Unshallow pack | Bytes | Delta |
|---|---|---|---|---|
| 2026-12-14 | 124 | `pack-68dfd727…` | — | −3,062 |
| 2026-12-15 | 125 | `pack-f6f192ef…` | 860,328 | +6,254 |
| 2026-12-16 | 126 | `pack-f05ecde0…` | 865,158 | +4,830 |
| 2026-12-17 | 127 | `pack-fbe0c6e8…` | 864,545 | −613 |
| 2026-12-18 | 128 | `pack-fbe0c6e8…` | 864,545 | 0 |

Five consecutive readings changed name over one added commit each, which is what the account
carried in `TEST-STATE.md` rests on: that the unshallow pack is built from the tip, so its name
changing while the image holds is expected. The sixth reading did not change, over a history one
commit longer again. That account is contradicted and is withdrawn here.

Two replacements were considered and neither fits both pairs. Building from the shallow boundary,
which the image's commit and clone depth fix, explains today — the extra commit `ca5766d` was
already local before the unshallow, so the older history asked for was the same set — but not
2026-12-15 against 2026-12-16, where the image held and the pack changed. Building from the
client's `have` set explains that pair, the gap differing between them, but then today's pair
should have differed too, today's haves including `ca5766d` where yesterday's gap of 0 included
nothing newer than the image.

So the composition of the unshallow pack is not explained by the tip, by the image commit, or by
the gap alone, and reading its name or byte count as a series that tracks history length is ruled
out. The five deltas of +4,675, −3,062, +6,254, +4,830 and −613 bytes are not a series with a
sixth term of 0; they are readings of a pack whose inputs are not known. The per-commit byte
question gains nothing from it either way, as it already did not.

## 6. Arrival, in full

| Check | Reading |
|---|---|
| `git rev-parse --abbrev-ref HEAD` | `HEAD`, detached at `ca5766d` |
| `refs/heads/main` before fetch | `9d1d983`, the image's commit |
| `refs/remotes/origin/main` before fetch | `9d1d983` |
| Working tree | clean |
| `.git/logs/HEAD` | three lines, the last this firing's at 1797559666 |
| Loose objects | 6 |
| Gap, `git rev-list --count main..origin/main` after fetch | 1 |
| Commits in the gap | `ca5766d`, adding one findings file |

The image-behind shape, the twenty-eighth in forty-one readings counted from 2026-11-08 and the
twenty-fourth in thirty-six from 2026-11-13, leaving the gap-0 count at thirteen and twelve. Refs
were read with `git show-ref`, not with one `git rev-parse --short` over three revisions, which
takes exactly one revision.

`git diff-tree -r --name-status ca5766d` gives one added findings file and two modified documents,
so `k = 1` at a gap of 1 and the share rule `4n + 2k` gives 6 against the 6 counted. That is the
twenty-seventh count the rule fits. Six-per-commit gives 6 as well, `k` equalling `n`, so this is
the twenty-second agreement and separates the two rules no better than the twenty-one before it; a
gap holding commits of at least two shapes is still what would, and ninety-three consecutive skip
commits of one shape is why none has.

The sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main`
fast-forwarded one commit, 3 files changed, 372 insertions and 140 deletions. The provisioning
write at 1797559666 is 2026-12-18 02:07:46 UTC, inside the 02:07 minute. It adds no reading to the
provisioning series, which stays at six: 2026-12-17 was a gap-0 date and wrote nothing inside
`.git` beyond the clone, so 2026-12-16 and today are not consecutive image-behind dates and the
span between them must not be halved into one firing interval.

The span from this image's pack date to today's provisioning write is 86,390 seconds on today's
reading of the pack and 86,389 on 2026-12-17's. The whole-second ambiguity in section 3 is the
second instance of that kind's first term being unreadable, after 2026-12-16's 86,406 against
86,407, and that kind stays ruled out entirely.

## 7. Container and repository

| Check | Reading |
|---|---|
| `node --version` | v22.23.5, as on the third through twelfth images |
| `xvfb-run` | `/usr/bin/xvfb-run` |
| `node_modules/`, `out/`, `test-results/` | all absent |
| `git rev-parse --is-shallow-repository` | true, unshallow needed again |
| `git diff --stat da85a6b HEAD -- src tests` | empty |
| `da85a6b`, `3e416c5` after unshallowing | 94 and 113 commits back |
| Remote branches | `main` only |
| Issues, pull requests | 0 and 0, the sixty-eighth date of the 2026-10-12 check |
| `TEST-WORKBOOK.md` | unchanged; 2A, 2B, 3A, 4A, 6B and 7A's review half all done |

No notification was sent. The fifteenth falls due on 2026-12-22 under the weekly condition the
2026-09-23 entry set, and nothing changed in the repository from outside the routine: zero issues,
zero pull requests, one branch, and no change under `src/` or `tests/`. This file and the readings
in it are the routine's own output and do not meet that condition.
