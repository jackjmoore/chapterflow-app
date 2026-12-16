# One pack signature, two pack dates: the pack date is not an attribute of the image

2026-12-16, cloud firing, ninety-first to skip. The twelfth image is still here by its signature —
`pack-75204c9cef4921d28f98e93fa728f7f492b2f50a` at 20,757,842 bytes, with its `.idx` at 20,364 and
its `.rev` at 2,808, every one of the four numbers matching what 2026-12-15 recorded. Its mtime
does not match. All three files read 2026-12-15 02:07:42.834733938 here against the
02:07:41.471639142 recorded yesterday, a difference of 1.363094796 seconds on a pack whose name is
a hash of its own contents.

That is the first same-signature pack-date difference on record that cannot be read as a
transcription slip, and it costs one of two things that have been banked.

## 1. The two readings

Both taken before any fetch, with `stat -c '%y %Y %s %n'` over `.git/objects/pack/*`.

| Read on | File | mtime | Seconds | Bytes |
|---|---|---|---|---|
| 2026-12-15 | `pack-75204c9c….pack` | 2026-12-15 02:07:41.471639142 +0000 | 1797300461 | 20,757,842 |
| 2026-12-15 | `pack-75204c9c….idx` | 2026-12-15 02:07:41.471639142 +0000 | 1797300461 | 20,364 |
| 2026-12-15 | `pack-75204c9c….rev` | 2026-12-15 02:07:41.471639142 +0000 | 1797300461 | 2,808 |
| 2026-12-16 | `pack-75204c9c….pack` | 2026-12-15 02:07:42.834733938 +0000 | 1797300462 | 20,757,842 |
| 2026-12-16 | `pack-75204c9c….idx` | 2026-12-15 02:07:42.834733938 +0000 | 1797300462 | 20,364 |
| 2026-12-16 | `pack-75204c9c….rev` | 2026-12-15 02:07:42.834733938 +0000 | 1797300462 | 2,808 |

Within each reading the three files share an mtime to the nanosecond, which is what a clone writing
them in one operation gives. Between the two readings every byte count is identical and every mtime
differs by the same 1.363094796 seconds.

Three explanations are available for a one-second pack-date discrepancy, and two of them are closed
here:

- **Truncation.** `stat -c %Y` truncates rather than rounds, which is what produced the 2026-12-12
  slip that 2026-12-13 corrected. It cannot produce this. Both readings were taken with
  `stat -c '%y'` to the nanosecond, the fractional parts are `.471639142` and `.834733938`, and
  `%Y` agreed with `%y` in each container. No reader returns two different sub-second values from
  one stored mtime.
- **Transcription.** The 2026-12-12 slip was a second-field digit written one low. Reproducing this
  difference by transcription would require a nine-digit fraction to have been invented, and the
  same invention to have been carried into the `.idx` and `.rev` rows beside it.
- **Freshening in the container.** Git updates a pack's mtime in some operations rather than
  rewriting it. Both readings were taken before any fetch, and a freshening inside either container
  would have stamped that container's own date — 2026-12-15 or 2026-12-16 — not the 02:07 minute of
  2026-12-15 in both.

So the difference is taken as real: two files, identical in content and in size, written 1.363094796
seconds apart.

## 2. What it costs

At least one of these is false, and nothing inside the container separates them:

1. **A pack inside an image is written once and keeps that mtime.** If this holds, then the two
   containers were served by two different builds, both cloning `7aebe7d` and so both producing a
   pack of identical name and size. A signature then does not identify a build — only the commit
   the image carries and the pack content that follows from it. `TEST-STATE.md`'s "a matching pack
   meaning the image held, no further check needed" is too strong under this reading: a match means
   the commit held, which is a weaker statement than it has been used as.
2. **A signature identifies one build.** If this holds, then a pack's mtime is set or reset
   somewhere between the build and the container, and a pack date is not a build time at all. That
   takes out the build-to-build series entirely, five readings and all.

The first is the smaller claim and fits the rest of the record without rearranging it, so it is the
reading carried forward; it is a preference between two accounts of one observation and not a
result. Either way the pack date is not a function of the pack's identity, and that much is settled.

## 3. What survives, and what is no longer readable to the second

Surviving unchanged:

- Every pack date and provisioning write still falls inside the 02:07 minute against a 02:07 UTC
  firing. Today adds two readings — this pack's second date at 02:07:42 and this firing's own
  top-up write at 02:07:47 — for nine in all. An image is built at a firing.
- The image intervals, 5, 5, 1, 5, 8, 2, 1, 3, 1, 3 and 3 days with interval twelve open at one day
  or more, are intervals between changes of signature and are untouched as such. Under reading 1
  they are intervals between changes of the commit an image carries, not between builds, since a
  rebuild at an unchanged commit produces an unchanged signature and cannot be seen in them at all.
  Predicting when the image next moves stays ruled out and nothing here bears on it.
- A gap of 0 and a change of signature still agree, on a thirty-ninth reading: the gap read 1 today
  with the signature unchanged, which is the pairing for an image that was built at an earlier tip
  and has held since.

No longer readable:

- **The build-to-build spans, to the second.** The five readings of 86,402, 259,200, 86,406,
  259,194 and 259,197 seconds are whole days plus firing-second differences of +2, 0, +6, −6 and −3.
  Those deviations are the same size as the 1.363-second disagreement between two readings of one
  pack, so they are at the noise of the measurement and cannot be read as quantities. The spans
  remain consistent with the firing interval, which is all 2026-12-13 concluded from them; the
  seconds on top of the days are not evidence of anything.
- **The eighth image's disputed pair.** 1796436466 as read on 2026-12-05 against 1796436464 on
  2026-12-06 and 2026-12-07 is a two-second difference across containers on one signature — the
  same shape as today's. 2026-12-13 supported reading it as a transcription slip "by analogy only"
  to the 2026-12-12 slip and called that weak; the analogy now runs the other way, to a case that
  cannot be a slip. That pair stays unadjudicable, its pack long gone, but the slip reading is no
  longer the only account of it.
- **The build-to-provisioning kind**, already ruled out as non-independent on 2026-12-13, gains a
  second reason it cannot be read: its first term is now ambiguous by about a second. Today the span
  from pack date to this firing's reflog write is 86,406 seconds from the date read here and 86,407
  from the one read yesterday, for the same pack.

## 4. This firing's own numbers

Nothing was run beyond reads; no install, no build, no suite.

| Reading | Value |
|---|---|
| Arrival shape | image-behind, `HEAD` detached at `b9fa2eb` |
| `refs/heads/main`, `refs/remotes/origin/main` | `7aebe7d`, both stale |
| Working tree | clean |
| `.git/logs/HEAD` | three lines, the last this firing's |
| Loose objects | 6 |
| Gap, `git rev-list --count main..origin/main` after fetch | 1 |
| Commit in the gap | `b9fa2eb`, adding one findings file, modifying `TEST-LOG.md` and `TEST-STATE.md` |
| Top-up write, loose objects | 1797386867.9028949200 to 1797386867.9148949200 |
| Top-up write, reflog line | 1797386868, 2026-12-16 02:07:48 |

The loose-object count fits the share rule `4n + 2k` at `n = 1` and `k = 1`, which gives 6. That is
the twenty-fifth count the rule fits and the twentieth agreement with six-per-commit, which gives 6
as well because `k = n` here; a gap of one commit of a single shape separates the two rules no
better than a gap of 0 does.

The reflog line reads 1797386868 while the loose objects it accompanies read 1797386867.90, the
write having crossed a second boundary between the two. The provisioning series takes no new
reading: 2026-12-15 was a gap-0 date and wrote nothing inside `.git`, so the 172,801 seconds from
2026-12-14's write to today's spans two firing intervals and is not a pair. The series stays at six
readings, 86,400, 86,435, 86,407, 86,394, 86,405 and 86,402 seconds.

`git rev-parse --is-shallow-repository` read true and `git fetch --unshallow origin main` was needed
again. Its pack is `pack-f05ecde07dee8ba7b9cbe633f1c96c082c2bf63d` at 865,158 bytes over 126
commits, 4,830 larger than 2026-12-15's 860,328 over 125. Four consecutive tip-built readings now go
+4,675, −3,062, +6,254 and +4,830 bytes over one added commit each; the per-commit byte question
stays ruled out and these are recorded only to keep them from being rediscovered as a trend.

After unshallowing, `da85a6b` is 92 commits back and `3e416c5` is 111.
`git diff --stat da85a6b HEAD -- src tests` was empty, so nothing under `src/` or `tests/` has
changed since 2026-09-16, and `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` was empty too, so
all six cloud-capable rows are still marked done.

## 5. Why the shift was skipped

`TEST-STATE.md` named 1B, which `TEST-SHIFT.md` lists as local. The workbook's cloud-capable rows —
2A, 2B, 3A, 4A, 6B and 7A's review half — are all marked done, 2026-09-11 through 2026-09-16, so
the cloud section's shift-selection rule leaves nothing to take. Seven outstanding rows are all
local, and every firing after today skips the same way until the local rows are run or week two is
planned with cloud-capable rows in it.

The repository-channel check of 2026-10-12 was repeated for the sixty-sixth date: zero issues open
or closed, zero pull requests open, closed or merged, and `main` the only branch, local and remote.
Nothing has reached this repository from outside the routine in ninety-one days.
