# Eighth container image held once, and its recorded pack date is two seconds off

2026-12-06, cloud firing, eighty-first to skip. No row was taken and no suite was run. This
file records the arrival readings and one disagreement between a number in
`TEST-STATE.md` and the same file read today.

## The image held

The pack read before unshallowing carries the eighth image's signature unchanged.

| Reading | 2026-12-05 (recorded) | 2026-12-06 (this firing) |
|---|---|---|
| Pack name | `pack-c960150d879a597e6f102e2e756715e7e5b93de8` | `pack-c960150d879a597e6f102e2e756715e7e5b93de8` |
| Pack bytes | 20,650,247 | 20,650,247 |
| Pack date | 2026-12-05 02:07:46 | 2026-12-05 02:07:44 |
| Image commit | `83e570a` | `83e570a` |
| Gap | 0 | 1 |

Name and byte count match, so the image held and the eighth interval is open. The eighth
image was taken on 2026-12-04 or 2026-12-05 — the pack date puts its build at 2026-12-05
02:07:44 — and has now held on one date.

The seven closed intervals stay five, five, one, five, eight, two and one days. This firing
closes nothing and adds no eighth value. One hold after an interval of one is not a return
to longer intervals any more than the two short intervals before it were a trend toward
shorter ones; predicting when the image next moves stays ruled out.

## The pack date disagrees by two seconds

The 2026-12-05 log entry records the eighth image's pack as dated 2026-12-05 02:07:46 and
says both lines in `.git/logs/HEAD` and the lines in the two ref logs were stamped
1796436466. Read today, the same pack — identical name, identical byte count — gives:

```
.pack mtime                           1796436464   (2026-12-05 02:07:44)
.idx mtime                            1796436464
.rev mtime                            1796436464
.git/logs/HEAD line 1                 1796436464
.git/logs/HEAD line 2                 1796436464
.git/logs/refs/heads/main             1796436464
.git/logs/refs/remotes/origin/main    1796436464
```

Two seconds earlier than recorded, on all seven readings, including the two reflog lines,
which are file content rather than file metadata.

Two explanations fit and this firing cannot separate them. Either the 2026-12-05 entry
transcribed 1796436464 as 1796436466, in which case the recorded date and epoch for the
eighth image are wrong by two seconds and nothing else follows; or the image was rebuilt
between the two firings with a byte-identical pack and a clone two seconds earlier, which
would mean a pack's name and byte count can survive a rebuild while its date does not. The
first is the plainer reading. The second cannot be dismissed from inside one container,
because the only copy of yesterday's reading is the sentence that reports it.

Either way the practical rule is the one `TEST-STATE.md` already states, and it is now
load-bearing rather than incidental: whether the image moved is read from the pack's **name
and byte count**, and a date that differs by a couple of seconds while those two match is
not a move. A later firing should not treat the recorded 02:07:46 as a third component to
match against, and should not conclude the image moved on a date difference alone.

## Arrival shape

The detached, image-behind shape, which provisioning produces when the image is behind the
remote tip.

```
git rev-parse --abbrev-ref HEAD      HEAD          (detached)
git rev-parse --short HEAD           a323b46       (remote tip)
git show-ref  refs/heads/main        83e570a       (image commit)
git show-ref  refs/remotes/origin/main 83e570a
git status --short                   clean
loose objects, counted before fetch  6
lines in .git/logs/HEAD              3
```

Of the two reflog lines from the image build at 1796436464, one is the depth-50 clone and
one the checkout of `main`; the third line, at 1796522869, is this firing's provisioning
top-up moving `HEAD` from `83e570a` to `a323b46`. That is the twenty-ninth arrival reading
counted from 2026-11-08 and the twenty-fourth from 2026-11-13, leaving the gap-0 attached
tally at eight in twenty-nine and seven in twenty-four.

`git rev-list --count main..origin/main` printed 1, run after the fetch and before the
merge. `git merge --ff-only origin/main` fast-forwarded `main` from `83e570a` to `a323b46`,
so the rescue sequence did work here rather than being the no-op it was on the gap-0 dates.

## Loose objects

Six, at a gap of 1. The one commit in the range, `a323b46`, adds
`FINDINGS/2026-12-05-eighth-image-interval-one.md` alongside `TEST-LOG.md` and
`TEST-STATE.md`, read with `git diff-tree -r --name-status`, so `k = 1` and `n = 1`.

```
4n + 2k  =  4(1) + 2(1)  =  6     read: 6
```

The seventeenth count consistent with the closed form. Six-per-commit gives 6 as well, the
special case `k = n = 1`, which makes this the tenth agreement between the two rules and as
uninformative as the nine before it: the gap holds one commit of one shape, which is the
case six-per-commit was built from. Only a gap holding commits of at least two shapes can
separate them.

## Spans that are not pairs

The provisioning top-up at 1796522869 stands 86,405 seconds after the image build at
1796436464. That is a build-to-provisioning span, not a firing-to-firing provisioning pair,
because 2026-12-04 and 2026-12-05 were both gap-0 dates on which provisioning wrote nothing
inside `.git`. It adds no fourth value to the series of 86,400, 86,435 and 86,407 seconds
and must not be halved, divided by three, or read as a pair. It is written down only so a
later firing does not mistake it for one.

No pack byte delta is available this time. The image held, so there is no new image pack to
difference against the eighth, and the series of 4,461, 3,134, 3,402, 2,590, 4,963, 5,187
and 7,685 bytes a commit stands at seven readings.

## Unchanged

- `git diff --stat da85a6b HEAD -- src tests` is empty. Nothing under `src/` or `tests/` has
  changed since `da85a6b` of 2026-09-16.
- `git rev-parse --is-shallow-repository` read true; `git fetch --unshallow origin main` was
  needed again before the `da85a6b` comparison. After it the history is 116 commits from the
  root, with `da85a6b` 82 back and `3e416c5` 101. The unshallow wrote a pack of its own,
  `pack-a89f2784d7e12c3c367596571c3f307cf83f6431` at 805,553 bytes, which is why the image
  signature is read before unshallowing.
- `TEST-WORKBOOK.md` is unchanged and still marks 2A, 2B, 3A, 4A, 6B and 7A's review half
  done, 2026-09-11 through 2026-09-16.
- Zero issues and zero pull requests on the repository, open or closed. The fifty-sixth date
  that check has been made.
- Node v22.23.5, `xvfb-run` at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and
  `test-results/` all absent, as `TEST-STATE.md` predicted.
