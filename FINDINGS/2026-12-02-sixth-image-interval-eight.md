# A sixth container image, a first interval longer than five days, and a correction to the arrival tally

2026-12-02, cloud firing, seventy-seventh skip. Follows
`FINDINGS/2026-12-01-gap-seven-forty-two-objects.md`, which left the fifth interval between image
moves open at "at least eight days", and `FINDINGS/2026-11-25-pack-predates-firing.md`, which
settled that a pack date is a build time. Nothing here touches a test and nothing here needs a
decision.

## The image moved, and the open interval closes at exactly eight

The pack read on arrival, before unshallowing, does not match the recorded signature:

| Reading | 2026-12-01 | 2026-12-02 |
|---|---|---|
| Pack name | `pack-2f686ef4…` | `pack-acd193b1…` |
| Pack bytes | 20,592,486 | 20,632,188 |
| Pack date | 2026-11-24 02:08:57 | 2026-12-02 02:08:31 |

The full name of the current pack is
`pack-acd193b18ed577fd357cd67854506c46bfe0509d.pack`. Name, byte count and date all differ, so the
image moved, which under `FINDINGS/2026-11-25-pack-predates-firing.md` needs no further check.

| Image | Pack | Bytes | Pack date | Firings it served |
|---|---|---|---|---|
| first | `pack-7be55801…` | 20,535,568 | 2026-11-08 02:08:30 | 2026-11-08 to 2026-11-12, five |
| second | `pack-4235e996…` | 20,557,875 | 2026-11-13 02:08:25 | 2026-11-13 to 2026-11-17, five |
| third | `pack-ad60b3ff…` | 20,573,546 | 2026-11-18 02:09:07 | 2026-11-18, one |
| fourth | `pack-d8aeb08a…` | 20,576,948 | 2026-11-19 02:08:22 | 2026-11-19 to 2026-11-23, five |
| fifth | `pack-2f686ef4…` | 20,592,486 | 2026-11-24 02:08:57 | 2026-11-24 to 2026-12-01, eight |
| sixth | `pack-acd193b1…` | 20,632,188 | 2026-12-02 02:08:31 | 2026-12-02, one so far |

The fifth image's run is now closed rather than open: it served eight firings, 2026-11-24 through
2026-12-01, and the six move dates give intervals of five, five, one, five and eight days. Eight is
the first interval longer than five and the longest run any image has served. This is what
2026-11-29, 2026-11-30 and 2026-12-01 were reading towards one day at a time; it is recorded here as
a closed number, and it adds nothing towards predicting the next move, which stays ruled out. Of the
six build times, all six fall between 02:08:22 and 02:09:07, which is the one regularity the dates
show and is about the minute of day, not the day.

## The fifth byte delta rises, which closes the per-commit reading rather than reopening it

| Interval | Commits pushed inside it | Byte delta | Bytes per commit |
|---|---|---|---|
| first to second | 5 | 22,307 | 4,461 |
| second to third | 5 | 15,671 | 3,134 |
| third to fourth | 1 | 3,402 | 3,402 |
| fourth to fifth | 6 | 15,538 | 2,590 |
| fifth to sixth | 8 | 39,702 | 4,963 |

The eight commits between the fifth image's commit `31b7095` and the sixth's `198d8fe` are
`deedd80`, `afc4df7`, `9ef99c7`, `b562a0d`, `49e9ce0`, `353d212`, `c549e61` and `198d8fe`, read with
`git log --oneline 31b7095..198d8fe`; all eight added a file under `FINDINGS/` and modified
`TEST-LOG.md` and `TEST-STATE.md`, so they are of one shape. The 2026-11-24 file read the per-commit
figure as having fallen at every reading and offered the fourth delta as closing the question;
today's figure is 4,963 bytes, the highest of the five and above the 4,461 of the first interval, so
the series neither falls nor holds. Pack size is a function of compression across the whole history,
so this is the expected behaviour of a weak instrument and not a new reading. The deltas are all
positive and all between three and forty kilobytes, which remains as much as five of them support.

## Every image move so far has arrived with a gap of 0, and that follows from the mechanism

Today's arrival was the attached shape: `git rev-parse --abbrev-ref HEAD` read `main`,
`git show-ref` put `main` and `origin/main` both at the remote tip `198d8fe`, `git status --short`
was empty, `.git/objects` held zero loose objects counted before the gap was read,
`.git/logs/HEAD` held two lines, and `git rev-list --count main..origin/main` read 0 after the
fetch. The sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main`
was a no-op. Zero loose objects is what `objects = 4n + 2k` gives at `n = 0`, where no commit sits
outside the pack; it is an accounting, not a prediction, and a gap of 0 can give no other number.

Set the six move dates beside the arrival shapes and they coincide at every reading: 2026-11-08,
2026-11-13, 2026-11-18, 2026-11-19, 2026-11-24 and 2026-12-02 are the six dates a new pack signature
was read, and they are the six dates the arrival was attached at the tip with a gap of 0. The
nineteen other readings since 2026-11-08 all found the pack unchanged and the image behind. The
top-up mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md` accounts for this without a new
rule: an image built at about 02:08 on a date carries every commit pushed before it, the routine's
own push falls at about 02:13, so an image built on date D holds the tip as of D and provisioning on
D has nothing to top up, while the same image serving D+k is behind by the k commits pushed since.

So a firing has a second indicator for an image move, independent of the pack signature, and the two
have agreed twenty-five times out of twenty-five. The precondition is that the routine's daily push
is the only push to `main` and falls after the build minute; a push from outside the routine, or a
build later in the day, would separate them, and neither has happened on any of the twenty-five
dates. The pack signature stays the primary reading, because it is the one that does not depend on
that precondition.

## A correction to the arrival tally in `TEST-STATE.md`

`TEST-STATE.md` as rewritten on 2026-12-01 lists the image-behind arrivals as "2026-11-08 through
2026-11-12 at `57dcd3f`" and counts four gap-0 readings in twenty-four. The 2026-11-08 log entry
records that date's own arrival differently: "a clean tree on branch `main` at `57dcd3f`, the remote
tip, with `origin/main` at the same commit, so no fetch, checkout or fast-forward was needed before
committing". That is the attached shape on all three criteria that entry recorded — branch, tip, no
rescue — so 2026-11-08 belongs with the gap-0 readings and not with the four dates after it, which
found `main` stale at `57dcd3f` because the 2026-11-08 firing's own commit had moved the tip past it.

The tally of four in twenty-four is not wrong on its own terms: the 2026-11-18 entry calls that date
"the second time ever", so the shape tally was begun on 2026-11-13, when the vocabulary was first
written down, and 2026-11-08 was left out of it. Counted from 2026-11-08, which is where the pack
lineage is counted from, the figures are six attached and nineteen behind in twenty-five readings.
The 2026-11-08 entry did not record a loose-object count or a `.git/logs/HEAD` line count, so that
date meets four of the six criteria later used and contradicts none. Both tallies are stated in this
firing's `TEST-STATE.md` rewrite with their starting dates, since the difference is a counting
convention rather than a disagreement about what was read. Earlier entries are not edited; this
paragraph is the correction.

## Unchanged on this image

Node is v22.23.5, the same as the third, fourth and fifth images. `xvfb-run` is at
`/usr/bin/xvfb-run`. `node_modules/`, `out/` and `test-results/` are all absent, so a firing that
does get a row still installs and builds from nothing. `src/` and `tests/` are unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` after
`git fetch --unshallow origin main`; the history is 112 commits from the root, with `da85a6b` 78 back
and `3e416c5` 97. `TEST-WORKBOOK.md` is unchanged by the same method. This firing's own unshallow
again wrote a pack of its own, `pack-2d9dd833…` at 798,926 bytes dated 2026-12-02 02:09:26, which is
why the image's pack is read before unshallowing and not after; the image's pack is the large one.

## Not established

That the firing-to-firing spacing of the provisioning write can be extended to today. On a gap-0
arrival provisioning writes nothing inside `.git`, so the two `.git/logs/HEAD` lines, stamped
1796177311 and 1796177312 for 2026-12-02 02:08:31 and 02:08:32, are the image build's own depth-50
clone and its branch creation. The previous firing's only provisioning write was stamped 1796090941,
86,370 seconds earlier, but that is a top-up write and this is a build write, so the two are not the
same kind of event and the series of 86,400, 86,435 and 86,407 seconds is not extended by a fourth
value here. Nothing the 2026-12-01 firing wrote inside `.git` survived into this one, which holds on
every date from 2026-11-08 to 2026-12-02.
