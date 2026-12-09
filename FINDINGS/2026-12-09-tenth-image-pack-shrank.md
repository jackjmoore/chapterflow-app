# Tenth container image: interval of one day, and the pack byte count fell

Read on 2026-12-09 by the eighty-fourth cloud firing, which took no row. Nothing was installed,
built or run; every number below is a reading of the container the firing arrived in. The file it
follows is `FINDINGS/2026-12-08-ninth-image-interval-three.md`.

## The image moved, and this is the tenth

The pack read before any fetch and before unshallowing:

| | Name | Bytes | At commit | Pack date |
|---|---|---|---|---|
| Ninth image | `pack-2a618904074eabf75d7fb2e31024270d8eb08f2b` | 20,665,259 | `7415f8e` | 1796695664 |
| Tenth image | `pack-193715c07f6f4a88d5810d60da9ba0e6b4519b9f` | 20,652,074 | `9dba30b` | 1796782070 |

Name and byte count both differ, which is the whole signature, so the image moved and no further
check was needed. Its commit `9dba30b` is yesterday's push, the message `Cloud shift 2026-12-08
skipped: eighty-third firing with no cloud-capable row, 1B blocks`. The pack date 1796782070 is
2026-12-09 02:07:50 UTC, and all four lines across the three files under `.git/logs` carry that same
second, so they are the image build's writes and not this firing's — the 2026-11-25 reading, that a
pack date is a clone time and an image's build time, holds for the fifteenth date.

## The ninth interval closed at one day

The ninth image was first seen on 2026-12-08 and was gone by 2026-12-09, so it survived one day. The
nine closed intervals now read:

```
5, 5, 1, 5, 8, 2, 1, 3, 1
```

One is the second-shortest length the series holds and its third occurrence, after the second and
the sixth intervals. Yesterday's file recorded the mistake of treating a length's absence from the
series as evidence against it; today adds the matching caution in the other direction, that a
length's recurrence is not evidence for it either. Three of the nine intervals are now 1 and three
are 5, which is a distribution over nine readings and not a rule. Predicting when the image next
moves stays ruled out.

## The pack byte count fell, which is new

Ninth image to tenth is one commit, `9dba30b`, of the shape `git diff-tree -r --name-status` has
shown for every routine commit: one added `FINDINGS/` file with `TEST-LOG.md` and `TEST-STATE.md`
modified. The byte delta over that one commit is **−13,185 bytes**. The nine readings:

```
4,461   3,134   3,402   2,590   4,963   5,187   7,685   5,004   −13,185
```

Eight were positive and ranged from 2,590 to 7,685 bytes a commit; the ninth is negative and an
order of magnitude larger in size than any of them. Reading the delta as a per-commit cost was
already ruled out on the spread of the first eight. This reading says something further and stronger:
the pack byte count is not a monotone function of history length at all. The tenth image's pack sits
1,827 bytes above the eighth image's 20,650,247 bytes while holding two commits more of history, so
across three successive images the count rose 15,012 and then fell 13,185.

The plainest explanation available from here is that `git pack-objects` chooses delta chains afresh
on each clone and two clones of nearly the same history need not produce nearly the same pack; the
firing has no way to test that from inside the container and the explanation is offered as a reading,
not a finding. What follows for the routine does not depend on it:

- The byte count may not be used to order two images, or to tell which of two holds more history.
- The signature stays name and byte count together. A name is what distinguishes two packs here;
  the byte count's value is that it is cheap to read and differs in practice, not that it increases.
- Any later firing that reads a byte count close to one in this table must not treat the closeness
  as evidence the image held. The name settles that on its own.

## Build-to-build span, third reading

From the ninth image's 1796695664 to the tenth's 1796782070 is 86,406 seconds. The three spans read:

| From | To | Seconds | Exactly 86,400 × n |
|---|---|---|---|
| Seventh to eighth | 1796350062 to 1796436464 | 86,402 | no |
| Eighth to ninth | 1796436464 to 1796695664 | 259,200 | yes, n = 3 |
| Ninth to tenth | 1796695664 to 1796782070 | 86,406 | no |

Two of the three sit a few seconds above a whole number of days and one is exact. Three readings
support no rule, and the one exact value is no more a scheduling floor than it was yesterday. These
are spans between build times across images, not provisioning pairs, and must not be halved into
pairs or mixed with that series.

## Arrival shape

The attached, image-current shape, for the tenth time in thirty-two readings since 2026-11-08 and
the ninth in twenty-seven since 2026-11-13:

| Reading | Value |
|---|---|
| `git rev-parse --abbrev-ref HEAD` | `main`, attached |
| `main` and `origin/main` | both `9dba30b` |
| `git status --short` | empty |
| Loose objects before any fetch | 0 |
| Lines in `.git/logs/HEAD` | 2 |
| `git rev-list --count main..origin/main`, after fetch, before merge | 0 |
| Rescue sequence `fetch`, `checkout main`, `merge --ff-only` | no-op |

The gap of 0 and the pack signature agree in saying the image is current, for the thirty-second
reading running, the routine's daily push still being the only push to `main`. A gap of 0 means
provisioning wrote nothing of its own inside `.git`, so there is no fifth provisioning-pair value and
that series stands at four readings of 86,400, 86,435, 86,407 and 86,394 seconds. The loose-object
count of 0 is what the share rule `4n + 2k` and six-per-commit both predict at a gap of 0, so it
tests neither, as on the nine earlier gap-0 dates.

## Repository state, unchanged

`git rev-parse --is-shallow-repository` read true and `git fetch --unshallow origin main` was needed
again before any comparison past fifty commits; the unshallow wrote its own pack,
`pack-7ef8a1e08ecdabe7871e13da0ad1b76c9e3faef1` at 812,360 bytes, which is why the image signature is
read first. After it the history is 119 commits from the root, with `da85a6b` 85 back and `3e416c5`
104. `git diff --stat da85a6b HEAD -- src tests` was empty and so was `git diff --stat da85a6b HEAD
-- TEST-WORKBOOK.md`. Node is v22.23.5 on the tenth image as on the third through ninth, `xvfb-run`
is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent.

## One correction to a count

`TEST-STATE.md` as rewritten on 2026-12-08 said the routine had added findings files on twenty-seven
dates. The directory holds 36 files, of which 7 are week one's, 2026-09-10 through 2026-09-16,
leaving 29 added by the routine across 28 distinct dates, 2026-11-06 being the first and 2026-11-07
the one date carrying two. The dates figure was one low; the file count of twenty-nine was right.
With this file the numbers are 30 files across 29 dates.
