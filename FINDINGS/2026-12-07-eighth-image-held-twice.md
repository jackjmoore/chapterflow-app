# Eighth container image held a second time, and the provisioning pair series gains a fourth value

2026-12-07, cloud firing, eighty-second to skip. No row was taken and no suite was run. This
file records the arrival readings. Two are new: the eighth image has now held on two dates,
and the firing-to-firing provisioning spacing has a genuine fourth value for the first time
since 2026-12-01.

## The image held again

The pack read before unshallowing carries the eighth image's signature unchanged for the
second date running.

| Reading | 2026-12-05 (recorded) | 2026-12-06 | 2026-12-07 (this firing) |
|---|---|---|---|
| Pack name | `pack-c960150d…93de8` | `pack-c960150d…93de8` | `pack-c960150d…93de8` |
| Pack bytes | 20,650,247 | 20,650,247 | 20,650,247 |
| Pack date | 2026-12-05 02:07:46 | 2026-12-05 02:07:44 | 2026-12-05 02:07:44 |
| Image commit | `83e570a` | `83e570a` | `83e570a` |
| Gap | 0 | 1 | 2 |

Name and byte count match, so the image held and the eighth interval is still open, now with
the image held on two dates.

The seven closed intervals stay five, five, one, five, eight, two and one days. This firing
closes nothing and adds no eighth value. Two holds after an interval of one are not a return
to longer intervals; predicting when the image next moves stays ruled out. Were the interval
to close tomorrow it would close at three, a length the series has not yet shown, which is a
reason not to expect it rather than a reason to.

## The pack date, read a third time

The 2026-12-06 file left two explanations open for the two-second disagreement between the
2026-12-05 record and the reading taken on 2026-12-06. Read again today, the same pack —
identical name, identical byte count — gives 1796436464 on all seven readings, as on
2026-12-06:

```
.pack mtime                           1796436464   (2026-12-05 02:07:44)
.idx mtime                            1796436464
.rev mtime                            1796436464
.git/logs/HEAD line 1                 1796436464
.git/logs/HEAD line 2                 1796436464
.git/logs/refs/heads/main             1796436464
.git/logs/refs/remotes/origin/main    1796436464
```

**This does not separate the two explanations.** It is worth writing down plainly, because
the agreement is easy to over-read. If the 2026-12-05 entry simply transcribed 1796436464 as
1796436466, today's reading agrees trivially and says nothing. If instead the image was
rebuilt between 2026-12-05 and 2026-12-06 with a byte-identical pack cloned two seconds
earlier, then today's reading says only that the rebuilt image held from 2026-12-06 to
2026-12-07 — which the name and byte count already say. Both explanations predict exactly
what was read. A third reading of one side of a disagreement cannot settle it when the other
side exists only as a sentence in an earlier entry.

What the reading does establish is narrower: the value 1796436464 is stable across two
independent readings a day apart, so there is no continuing drift to explain, and the
disagreement is confined to the single 2026-12-05 figure. The transcription slip remains the
plainer of the two readings on grounds of simplicity alone, not on new evidence. The
practical rule is unchanged and stated in `TEST-STATE.md`: the image signature is the pack's
name and byte count together, the date is not part of it, and no firing should read a
two-second date difference as a move.

## Arrival shape

The detached, image-behind shape, which provisioning produces when the image is behind the
remote tip.

```
git rev-parse --abbrev-ref HEAD        HEAD          (detached)
git rev-parse --short HEAD             2a9e94c       (remote tip)
git show-ref  refs/heads/main          83e570a       (image commit)
git show-ref  refs/remotes/origin/main 83e570a
git status --short                     clean
loose objects, counted before fetch    12
lines in .git/logs/HEAD                3
```

Of the two reflog lines from the image build at 1796436464, one is the depth-50 clone and one
the checkout of `main`; the third line, at 1796609263, is this firing's provisioning top-up
moving `HEAD` from `83e570a` to `2a9e94c`. That is the thirtieth arrival reading counted from
2026-11-08 and the twenty-fifth from 2026-11-13, leaving the gap-0 attached tally at eight in
thirty and seven in twenty-five.

`git rev-list --count main..origin/main` printed 2, run after the fetch and before the merge.
`git merge --ff-only origin/main` fast-forwarded `main` from `83e570a` to `2a9e94c`, so the
rescue sequence did work here rather than being the no-op it was on the gap-0 dates. The gap
of 2 agrees with the held signature, which the two indicators have now done on all thirty
readings.

## Loose objects

Twelve, at a gap of 2. Both commits in the range add a findings file alongside `TEST-LOG.md`
and `TEST-STATE.md`, read with `git diff-tree -r --name-status`, so `k = 2` and `n = 2`:

```
2a9e94c   A  FINDINGS/2026-12-06-eighth-image-held-pack-date.md   M  TEST-LOG.md  M  TEST-STATE.md
a323b46   A  FINDINGS/2026-12-05-eighth-image-interval-one.md     M  TEST-LOG.md  M  TEST-STATE.md

4n + 2k  =  4(2) + 2(2)  =  12     read: 12
```

The eighteenth count consistent with the closed form. Six-per-commit gives 12 as well, the
special case `k = n = 2`, which makes this the eleventh agreement between the two rules and
as uninformative as the ten before it: the gap holds two commits of one shape, which is the
case six-per-commit was built from. Only a gap holding commits of at least two shapes can
separate them, and eighty-two consecutive skip commits of identical shape are why no such gap
has appeared.

## A genuine fourth provisioning pair

This firing's provisioning write is at 1796609263 and 2026-12-06's was at 1796522869:

```
1796609263 − 1796522869  =  86,394 seconds
```

This one is a pair, unlike the spans recorded on 2026-12-02, 2026-12-04, 2026-12-05 and
2026-12-06. Both dates are consecutive, and both had a gap above 0, so provisioning wrote
inside `.git` on each — which is the condition the three earlier pairs met and the gap-0 dates
break. The chain last ran on 2026-12-01 and has been unavailable since.

| Pair | Seconds |
|---|---|
| 2026-11-28 → 2026-11-29 | 86,400 |
| 2026-11-29 → 2026-11-30 | 86,435 |
| 2026-11-30 → 2026-12-01 | 86,407 |
| 2026-12-06 → 2026-12-07 | 86,394 |

Four readings, all four distinct, now spanning 41 seconds from 86,394 to 86,435 and bracketing
86,400 on both sides. The 86,400 of the first pair was a coincidence rather than a floor, which
the 2026-11-30 entry suspected and this reading confirms from the other direction: a value
below 86,400 was not available before today. Reading the firing-to-firing spacing as fixed
stays ruled out, and the four values support no replacement rule either — not a drift, since
they do not move in one direction, and not a bound, since four readings of a quantity with no
known mechanism fix nothing.

No pack byte delta is available this time. The image held, so there is no new image pack to
difference against the eighth, and the series of 4,461, 3,134, 3,402, 2,590, 4,963, 5,187 and
7,685 bytes a commit stands at seven readings for the second date running.

## Unchanged

- `git diff --stat da85a6b HEAD -- src tests` is empty. Nothing under `src/` or `tests/` has
  changed since `da85a6b` of 2026-09-16.
- `git rev-parse --is-shallow-repository` read true; `git fetch --unshallow origin main` was
  needed again before the `da85a6b` comparison. After it the history is 117 commits from the
  root, with `da85a6b` 83 back and `3e416c5` 102. The unshallow wrote a pack of its own,
  `pack-e1259c57923c8075410f3b732eb490aa0d8f9c91` at 838,666 bytes, which is why the image
  signature is read before unshallowing.
- `TEST-WORKBOOK.md` is unchanged and still marks 2A, 2B, 3A, 4A, 6B and 7A's review half
  done, 2026-09-11 through 2026-09-16.
- Zero issues and zero pull requests on the repository, open or closed, and `main` is the only
  branch. The fifty-seventh date that check has been made.
- Node v22.23.5, `xvfb-run` at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and
  `test-results/` all absent, as `TEST-STATE.md` predicted.
