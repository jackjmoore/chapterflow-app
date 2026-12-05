# Eighth container image; the seventh interval closes at one day

2026-12-05, from the eightieth cloud firing. Follows
`FINDINGS/2026-12-04-seventh-image-interval-two.md`, which recorded the seventh image and closed the
sixth interval at two days, and `FINDINGS/2026-11-25-pack-predates-firing.md`, which established
that a pack date is the image build's clone time.

## The signature read on arrival

Read before unshallowing, since the unshallow writes a pack of its own — here
`pack-571b3ba6c86bf2cb53c2d096db8b8443fed97a5b` at 805,565 bytes.

| Reading | Seventh image, recorded 2026-12-04 | This firing, 2026-12-05 |
|---|---|---|
| Pack name | `pack-c07eb1e739dfff67e1eceb35d6fb19faee497a35` | `pack-c960150d879a597e6f102e2e756715e7e5b93de8` |
| Pack bytes | 20,642,562 | 20,650,247 |
| Pack date | 2026-12-04 02:07:44 | 2026-12-05 02:07:46 |
| Image commit | `d80eab0` | `83e570a` |

Name, byte count and date all differ, so the image moved. This is the eighth image. The seventh was
taken on 2026-12-04 and had been replaced by this firing's arrival the following morning, without
being held on any date.

## The interval series

Seven closed intervals between the eight known images, in days:

```
5, 5, 1, 5, 8, 2, 1
```

One is a second occurrence rather than a new value: the third interval was also one day, from
2026-11-18 to 2026-11-19. The series now holds four distinct values — 1, 2, 5 and 8 — across seven
readings, and the two shortest intervals are the third and the seventh, which are not adjacent.
Predicting when the image next moves stays ruled out in `TEST-STATE.md`; this reading adds a seventh
value rather than narrowing the series, and in particular two consecutive short intervals, two days
then one, must not be read as a trend toward shorter ones.

## Arrival shape

The attached, image-current shape, for the eighth time in twenty-eight readings counted from
2026-11-08 and the seventh in twenty-three counted from 2026-11-13.

```
git rev-parse --abbrev-ref HEAD   main
git status --short                (empty)
git show-ref                      83e570a refs/heads/main
                                  83e570a refs/remotes/origin/main
loose objects before any fetch    0
.git/logs/HEAD                    2 lines, both stamped 1796436466
git rev-list --count main..origin/main (after fetch, before merge)   0
git merge --ff-only origin/main   Already up to date.
```

The gap was read between the fetch and the merge, as on 2026-12-04. The rescue sequence was a no-op,
as on the six earlier gap-0 dates. The gap of 0 agrees with the moved signature, which the two
indicators have now done on all twenty-eight readings.

At a gap of 0 the closed form `objects = 4n + 2k` gives 0, and so does six-per-commit as the special
case `k = n = 0`. The count agrees with both and separates neither; a gap of 0 can only ever give
zero, so this is a sixteenth count consistent with the rule and a ninth agreement between the two,
both vacuous.

## Pack byte delta

One commit sits between the seventh image's commit and this one: `83e570a`, which adds
`FINDINGS/2026-12-04-seventh-image-interval-two.md` alongside `TEST-LOG.md` and `TEST-STATE.md`,
read with `git diff-tree -r --name-status`.

```
20,650,247 - 20,642,562 = 7,685 bytes over 1 commit
```

That is a seventh reading in the series 4,461, 3,134, 3,402, 2,590, 4,963 and 5,187 bytes a commit,
and the highest of the seven by about half again on the sixth. Unlike the sixth it is not an average
over unlike commits — the range holds one commit, of the findings-file shape — so the series now has
a single-commit reading of that shape at 7,685 bytes against earlier figures drawn from ranges of
mixed shapes. Reading the delta as a per-commit cost stays ruled out: the series neither falls nor
holds, and a pack is rewritten whole at each clone, so its size moves with repacking rather than
with the commits added.

## Image build spacing

Both lines in `.git/logs/HEAD` and the lines in the two ref logs are stamped 1796436466, the pack's
own second, so on the 2026-11-25 reasoning they are the image build's clone and not this firing's
provisioning write. At a gap of 0 provisioning tops nothing up and writes nothing inside `.git`, so
this firing adds no fourth value to the provisioning spacing series of 86,400, 86,435 and 86,407
seconds.

The two image builds are 86,402 seconds apart — 1796436466 against the 1796350064 recorded on
2026-12-04. That is a build-to-build span, not a member of the provisioning series, and one reading
supports no rule about either. It is recorded here only so a later firing does not mistake it for a
provisioning pair.

## Toolchain on the eighth image

Unchanged from the third through seventh.

```
node                v22.23.5
xvfb-run            /usr/bin/xvfb-run
node_modules/       absent
out/                absent
test-results/       absent
```

## What this does not say

Nothing here touches a test. `git diff --stat da85a6b HEAD -- src tests` is empty, as it has been
since 2026-09-16, and the workbook table is unchanged by the same check. After
`git fetch --unshallow origin main` the history is 115 commits from the root, with `da85a6b` 81 back
and `3e416c5` 100. The eighth image is a fact about the container the routine runs in, not about
ChapterFlow.
