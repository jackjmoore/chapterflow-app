# Tenth image held one firing; a span of a kind not read before

2026-12-10, cloud firing. Nothing was run: no install, no build, no suite. Everything below is a
reading of the container this firing arrived in.

## The image held

Pack read before any fetch, which is the order that matters because the unshallow writes a pack of
its own.

| | name | bytes |
|---|---|---|
| tenth image, first seen 2026-12-09 | `pack-193715c07f6f4a88d5810d60da9ba0e6b4519b9f` | 20,652,074 |
| this arrival, 2026-12-10 | `pack-193715c07f6f4a88d5810d60da9ba0e6b4519b9f` | 20,652,074 |

Both parts of the signature match, so the image held and is now one firing old. The pack's date is
unchanged at 1796782070, 2026-12-09 02:07:50 UTC, and the date is no part of the signature.

This is the first hold of the tenth image, so interval ten is open and stands at one day or more.
The nine closed intervals still read

    5, 5, 1, 5, 8, 2, 1, 3, 1

and today adds nothing to them. Predicting when the image next moves stays ruled out.

One note on the byte count. Yesterday's shrink, in `FINDINGS/2026-12-09-tenth-image-pack-shrank.md`,
established that a byte count close to one already recorded is no evidence the image held. Today's
count is not close to the recorded one but identical to it, under an identical name. That is what a
hold looks like, but the name is what settles it; an identical byte count under a different name
would still have meant the image moved.

## Arrival shape

Detached at the remote tip with the branch refs stale — the first of the two recurring shapes.

| reading | value |
|---|---|
| `git rev-parse --abbrev-ref HEAD` | `HEAD`, detached |
| HEAD commit | `bdb022a` |
| `refs/heads/main` and `refs/remotes/origin/main` | `9dba30b`, both stale |
| `git status --short` | empty |
| loose objects before any fetch | 6 |
| lines in `.git/logs/HEAD` | 3 |
| gap, `git rev-list --count main..origin/main` after the fetch | 1 |

The rescue sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main`
was needed and worked. The working tree reverted to the image's commit at the checkout and came back
at the merge, which is the already-recorded reason the fetch has to come first.

The gap of 1 is yesterday's push, `bdb022a`, whose paths by `git diff-tree -r --name-status` are the
usual shape: one added `FINDINGS/` file with `TEST-LOG.md` and `TEST-STATE.md` modified. With a gap
`n` of 1 and `k` of 1 the share rule `4n + 2k` gives 6, which is the count read. Six-per-commit gives
6 as well, this being the `k = n` case, so the reading separates the two rules no better than the
thirteen agreements before it did; only a gap holding commits of at least two shapes can.

## A span of a kind not read before

Of the four lines across the three files under `.git/logs`, only one is this firing's: the third line
of `.git/logs/HEAD`, moving HEAD from `9dba30b` to `bdb022a` with no checkout message, stamped
1796868466. The other three — both ref logs and the first two lines of `.git/logs/HEAD` — carry the
image's own second, 1796782070, and `refs/remotes/origin/main` was not updated by provisioning at
all. That is the mechanism already on record: the working tree is topped up to the remote tip and the
branch refs are left at the image's commit.

The span between those two seconds is

    1796868466 − 1796782070 = 86,396 seconds

four seconds under a whole day. It is a span from an image's build to a later firing's provisioning
write, which is a kind not read before, and it has exactly one reading.

It is not a provisioning pair. That series — 86,400, 86,435, 86,407 and 86,394 seconds — is
firing-to-firing between two provisioning writes, and yesterday's firing made none, the image having
been current. It is not a build-to-build span either, the image not having moved. So it joins neither
series, is not halved into one, and supports no rule on its own. Its closeness to 86,400, and to the
86,394 already sitting in the provisioning series, is not evidence that the two kinds of span measure
the same thing.

## Unshallow pack

`git rev-parse --is-shallow-repository` read true and `git fetch --unshallow origin main` was needed
again before any comparison past fifty commits back. Its pack is
`pack-41ac073e02d7c042a2c1e103ed04be132dc478d2` at 812,361 bytes, against yesterday's
`pack-7ef8a1e08ecdabe7871e13da0ad1b76c9e3faef1` at 812,360 over a history one commit shorter. One
byte for one commit is consistent with the already-ruled-out reading of a pack byte delta as a
per-commit cost and adds nothing to it. This pack is not the image's and is no part of the signature.

## Repository state

| reading | value |
|---|---|
| `git diff --stat da85a6b HEAD -- src tests` | empty |
| `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` | empty |
| commits from the root after unshallowing | 120 |
| `da85a6b` back from HEAD | 86 |
| `3e416c5` back from HEAD | 105 |
| `FINDINGS/` files, before this one | 37 |
| Node | v22.23.5 |
| `xvfb-run` | `/usr/bin/xvfb-run` |
| `node_modules/`, `out/`, `test-results/` | all absent |
| issues, pull requests, branches | 0, 0, `main` only |

A multi-revision `git rev-parse --short HEAD main origin/main` failed again with
`fatal: Needed a single revision`, printing nothing, on git 2.43.0 with HEAD attached after the
merge; `git show-ref` served instead. That is the behaviour recorded on 2026-11-23, confirmed a
second time by accident rather than by design.

Nothing in this file changes what a test asserts and none of it needs a decision.
