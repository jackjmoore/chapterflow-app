# Seventh container image; the sixth interval closes at two days

2026-12-04, from the seventy-ninth cloud firing. Follows
`FINDINGS/2026-12-02-sixth-image-interval-eight.md`, which recorded the sixth image and closed the
fifth interval at eight days, and `FINDINGS/2026-11-25-pack-predates-firing.md`, which established
that a pack date is the image build's clone time.

## The signature read on arrival

Read before unshallowing, since the unshallow writes a pack of its own.

| Reading | Sixth image, recorded 2026-12-02 | This firing, 2026-12-04 |
|---|---|---|
| Pack name | `pack-acd193b18ed577fd357cd67854506c46bfe0509d` | `pack-c07eb1e739dfff67e1eceb35d6fb19faee497a35` |
| Pack bytes | 20,632,188 | 20,642,562 |
| Pack date | 2026-12-02 02:08:31 | 2026-12-04 02:07:44 |
| Image commit | `198d8fe` | `d80eab0` |

Name, byte count and date all differ, so the image moved. This is the seventh image. The sixth was
taken on 2026-12-02, held once on 2026-12-03, and had been replaced by this firing's arrival.

## The interval series

Six closed intervals between the seven known images, in days:

```
5, 5, 1, 5, 8, 2
```

Two is a value not seen before. The series now holds four distinct values across six readings, with
no two consecutive intervals equal except the first pair. Predicting when the image next moves stays
ruled out in `TEST-STATE.md`; this reading adds a sixth value to that series rather than narrowing
it, and in particular the eight of the fifth interval is not an upper bound and the one of the third
is not a floor on how soon a move can follow another.

## Arrival shape

The attached, image-current shape, for the seventh time in twenty-seven readings counted from
2026-11-08.

```
git rev-parse --abbrev-ref HEAD   main
git status --short                (empty)
git show-ref                      d80eab0 refs/heads/main
                                  d80eab0 refs/remotes/origin/main
loose objects before any fetch    0
.git/logs/HEAD                    2 lines, both stamped 1796350064
git rev-list --count main..origin/main (after fetch, before merge)   0
git merge --ff-only origin/main   Already up to date.
```

The gap was read between the fetch and the merge this time, which is the step the 2026-12-03 firing
ran out of order. The rescue sequence was a no-op, as on the five earlier gap-0 dates.

At a gap of 0 the closed form `objects = 4n + 2k` gives 0, and so does six-per-commit as the special
case `k = n = 0`. The count agrees with both and separates neither; a gap of 0 can only ever give
zero, which is why `TEST-STATE.md` already treats it as carrying no information about the share rule.

## Pack byte delta

The two commits between the sixth image's commit and this one are `19589c1`, which adds
`FINDINGS/2026-12-02-sixth-image-interval-eight.md` alongside the two markdown files, and `d80eab0`,
which touches only `TEST-LOG.md` and `TEST-STATE.md`.

```
20,642,562 - 20,632,188 = 10,374 bytes over 2 commits
10,374 / 2 = 5,187 bytes a commit
```

That is a sixth reading in the series 4,461, 3,134, 3,402, 2,590 and 4,963 bytes a commit, and the
highest of the six. Reading the delta as a per-commit cost is already ruled out; the series neither
falls nor holds, and this range holds two commit shapes rather than one, so the figure is an average
over unlike commits and should not be compared with the five before it as though it were.

## Provisioning spacing

This firing adds no fourth value to the provisioning spacing series of 86,400, 86,435 and 86,407
seconds. Both lines in `.git/logs/HEAD` and the lines in the two ref logs are stamped 1796350064,
which is the pack's own second, so on the 2026-11-25 reasoning they are the image build's clone and
not this firing's provisioning write. At a gap of 0 provisioning tops nothing up and writes nothing
inside `.git`. The span of 86,347 seconds back to the 2026-12-03 firing's provisioning write at
1796263717 is a build time against a provisioning write and is not a pair.

## Toolchain on the seventh image

Unchanged from the third through sixth.

```
node                v22.23.5
xvfb-run            /usr/bin/xvfb-run
node_modules/       absent
out/                absent
test-results/       absent
```

## What this does not say

Nothing here touches a test. `git diff --stat da85a6b HEAD -- src tests` is empty, as it has been
since 2026-09-16, and the workbook table is unchanged by the same check. The seventh image is a fact
about the container the routine runs in, not about ChapterFlow.
