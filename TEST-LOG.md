# Test log

Append only. Never edited, never reordered, never summarised in place. Newest entries at the
bottom.

Not read in full by any shift. A shift reads this file only when `TEST-STATE.md` points at a
specific entry, or when the weekly review deliberately covers the last seven days. If something
matters to the next shift, the shift that found it writes a pointer into `TEST-STATE.md` —
nothing is found by searching this file.

Two entry types per shift. A shift-open marker is written and committed before any work begins,
so that a run which dies mid-shift leaves evidence of what was in flight. A shift-close entry is
written unconditionally at the end, including when nothing was found.

---

## 2026-09-09 — setup, by hand

Not a shift. Blind spot pass run in a chat session to establish what can and cannot run in a
cloud routine; findings written to `FINDINGS/2026-09-09-headless-viability.md`. Strategy written
to `TESTING-PLAN.md`, week one to `TEST-WORKBOOK.md`, and `TEST-STATE.md` created by hand to
establish its format.

Headline result: Electron runs in the cloud under a virtual framebuffer, so the constraint is
fonts, system libraries and timing rather than displays. Three blockers identified before
anything can be scheduled — the runner chains suites with `&&` and rebuilds the app about ten
times, four CDP suites bind fixed ports, and 84 files are uncommitted against a commit dated
2026-08-22.

One existing check found to be unable to fail: the hidden-window suite verifies the resolved
font by reading computed style, which reports the requested family rather than the one in use,
so it passes when Times New Roman is absent and a fallback is substituted.

Runner rework started. No routine has run.

---

## 2026-09-10 — shift 1A open

Baseline shift. The working tree is committed as it stands (last commit before this was
2026-08-22), `TEST-WORKBOOK.md` is written from the agreed seven-day plan, and every suite is
run once through `scripts/run-tests.mjs` to record per-suite status and duration. Nothing is
fixed this shift beyond what stops the runner completing. In flight: the full suite run.

## 2026-09-10 — shift 1A close

Baseline established. The working tree was committed as `3e416c5` (everything since
2026-08-22, about 115 files), then `TEST-WORKBOOK.md` was written from the agreed seven-day plan
and `TEST-STATE.md` rewritten. The runner ran all twenty-one suites to completion in just under
eighteen minutes: seventeen passed, 867 assertions in total. Per-suite table and the
text of every failure in `FINDINGS/2026-09-10-baseline-run.md`.

Four suites did not pass. freshness and lexicon fail as they did on 2026-09-09 and for the
same reasons, so neither is new. searchui failed three assertions of the kind the 2026-09-09
note already called intermittent. polish failed eight, all in the Story Bible hover card and the
Lexicon alphabet strip; the hover card was the subject of the two commits before the baseline,
so these may be real and are the first thing shift 1B should rerun.

Two things noted on the way. The folder `UsersjackmOneDriveDocumentsChapterFlow Demo` in the
repo root is an empty binder created on 2026-08-20; its name is a Windows path with the
backslashes eaten by a JavaScript string literal, and the surviving `C:` prefix made it
drive-relative, so it landed in the current directory. Current suites pass paths through
JSON.stringify and cannot reproduce it; it is safe to delete. And bookrender took 420 seconds,
which has no earlier number to compare against.

The `FINDINGS/2026-09-09-headless-viability.md` file the earlier entries point at does not exist
on disk and was never committed. Nothing in this shift depended on it.

## 2026-09-10 — setup, by hand

Not a shift. `TEST-SHIFT.md` written as the single entry point for an automated shift: what to
read at the start and in what order, the rules during, what to write at the close and in what
order, and which workbook rows can run on a cloud runner. `TESTING-PLAN.md` gained one sentence
pointing at it. Nothing else changed.

## 2026-09-11 — shift 2A open

Cloud shift. `TEST-STATE.md` names 1B, which `TEST-SHIFT.md` lists as local-only, so the
substitute rule applies and this shift takes row 2A, the earliest cloud-capable row not yet
done: filesystem integration part one — write ordering under contention, observer failure never
failing a save, the unreadable-binder guard, and the same guard on every other store that has
one. A data bug found gets a failing test before anything else; renderer changes are out of
scope. In flight: a clean `npm install --legacy-peer-deps`, then the new tests through
`scripts/run-tests.mjs` with results in `test-results/2026-09-11-shift-2A`.

## 2026-09-11 — shift 2A close

Row 2A done on a cloud runner in place of 1B, which is local-only. New suite
`tests/filesystem.test.ts`, registered in `scripts/run-tests.mjs` and `test:build` as
`filesystem`: 24 assertions, all passing, 0.4 seconds, Electron-hosted with no window and no
timing assertion. It covers write ordering under contention, what a failed write does to the
queue, the observer never being able to fail a save, and the `loadFailed` guard on both
`binder.json` and `storybible/index.json`. Per-section table, the mutation checks and the
cloud-runner notes are in `FINDINGS/2026-09-11-filesystem-part-one.md`.

The suite was checked against deliberate breakage twice rather than trusted because it was
green. Removing the per-path queue in `atomicWrite` and the `loadFailed` return in
`binderStore` failed five assertions; removing only the guard in both stores failed five. The
first run also exposed a defect in the test, not the app: a missing guard made a mutation
reject and threw out of the suite, abandoning three sections, so `pokeBinder` now swallows
each rejection.

Two things recorded rather than asserted, both decisions rather than defects. Only
binderStore and storyBibleStore carry the guard; the other fifteen project stores read, fall
back to an empty file when the read throws, and write the whole file back, which was
demonstrated on `mentions.json` — two records seeded, file truncated, one mutation later the
file held one record and no trace of the other two. And a write whose rename fails leaves its
temp file beside the target, so the deferred `.tmp-*` sweep is about live failures too, not
only crashes.

Noticed on the way. The Electron binary failed to download on the first
`npm install --legacy-peer-deps` with a 502 from `release-assets.githubusercontent.com` and
needed `node node_modules/electron/install.js` run once more. `npm install` on this runner
rewrote `package-lock.json`, dropping `libc` from thirty optional dependency entries; that was
reverted and is not in this commit. And `compilestore` took 0.5 seconds here against 17.0 on
2026-09-10, which bears on whether the development machine was busy during the baseline; five
other suites were run beside it to confirm the runner change disturbed nothing, 242 assertions
across the six, all passing.

## 2026-09-12 — shift 2B open

`TEST-STATE.md` still names 1B, which `TEST-SHIFT.md` lists as local-only, so the substitute
rule applies again and this shift takes row 2B, the earliest cloud-capable row not yet done:
binder integration part two — delete cascade leaving nothing in `documents/`, snapshots or span
tags; duplicate yielding fresh ids with copied content; random valid moves preserving node
count and every id; bulk insert refusing duplicates and protected ids; and four legacy binder
shapes opening and round-tripping. A data bug found gets a failing test before anything else;
renderer changes are reported, not made. In flight: a clean `npm install --legacy-peer-deps`
checked with `node -e "require('electron')"`, then the new suite through
`scripts/run-tests.mjs` with results in `test-results/2026-09-12-shift-2B`.

## 2026-09-12 — shift 2B close

Row 2B done on a cloud runner in place of 1B, which is local-only and has now been deferred
twice. New suite `tests/binder.test.ts`, registered in `scripts/run-tests.mjs` and `test:build`
as `binder`: 68 assertions, all passing, 0.4 seconds, Electron-hosted with no window and no
timing assertion. It covers the delete cascade into `documents/`, snapshots and span tags;
duplicate minting fresh ids with copied content; sixty seeded moves over a 26-node tree;
bulk insert refusing six kinds of invalid batch; and four legacy binder shapes opening and
holding still. The per-section table, the mutation checks and the neighbour run are in
`FINDINGS/2026-09-12-binder-part-two.md`.

The suite was checked against deliberate breakage three times rather than trusted because it
was green — the delete and duplicate paths, the insert validation and the move guards, and the
two legacy migrations — failing 6, 7 and 5 assertions in turn. Two defects in the test came out
of it, both fixed. The control assertion for the sixty moves compared the tree with itself,
because `getState()` returns the live `state.tree` and a snapshot held as a reference mutates
with it. And the third mutation reproduced 2A's finding exactly: a lost node threw and
abandoned the sections after it, 51 assertions instead of 68, so every walk that can meet a
missing node now returns an empty list instead.

One thing traced through the source and recorded rather than asserted, because a crash cannot
be provoked from inside a suite. `insertSubtree`'s own comment states the rule — documents
written before the binder, so a crash leaves discoverable orphan files rather than chapters
that exist and are empty. `duplicateNode` persists the binder before copying content, and
`deleteNode` deletes content before persisting the binder; both land on the side that comment
calls indistinguishable from data loss. Neither loses anything that existed before the
operation, and reordering either is a behaviour decision, so nothing was changed.

Eight neighbouring suites were run beside it to confirm the runner change disturbed nothing —
export, compile, book, filesystem, compilestore, structure, scrivmeta, scrivrtf — 325
assertions, all passing, 393 with the new suite. Noticed on the way: both cloud-runner problems
of 2026-09-11 recurred in the same form, the Electron binary failing to download on install and
`npm install` dropping `libc` from thirty lockfile entries, so both are reliable rather than
incidental. And `structure` took 0.4 seconds here against 10.1 on the development machine on
2026-09-10, with `compilestore` at 0.4 against 17.0.

## 2026-09-13 — shift 3A open

`TEST-STATE.md` still names 1B, which `TEST-SHIFT.md` lists as local-only and which has now
been deferred twice, so the substitute rule applies again and this shift takes row 3A, the
earliest cloud-capable row not yet done: a deterministic project generator for the Small and
Realistic shapes. Fixed seed all the way down and no fresh UUIDs, so two runs of the same seed
produce byte-identical trees; planted per-document word counts and named entity placements
carried in a ground-truth file beside the project; and the same file shapes the stores
themselves write, checked by opening a generated project through the binder store rather than
by eye. A data bug found gets a failing test before anything else; renderer changes are
reported, not made. In flight: a clean `npm install --legacy-peer-deps` checked with
`node -e "require('electron')"`, the generator under `scripts/`, a `generator` suite through
`scripts/run-tests.mjs`, and results in `test-results/2026-09-13-shift-3A`.

## 2026-09-13 — shift 3A close

Row 3A done on a cloud runner in place of 1B, which is local-only and has now been deferred
three times. New generator `scripts/make-fixture-project.mjs` with a type declaration beside it,
and a new suite `tests/generator.test.ts`, registered in `scripts/run-tests.mjs` and
`test:build` as `generator`: 76 assertions, all passing, 0.7 seconds, Electron-hosted with no
window and no timing assertion. Small is 6 documents and 1,370 words; Realistic is 58 documents
and 123,274 words, of which exactly 120,000 are in Draft across 48 chapters in four parts, and
takes 0.2 seconds to write 73 files. The per-section table, the mutation checks and the
neighbour run are in `FINDINGS/2026-09-13-fixture-generator.md`.

Determinism holds for both shapes: two runs of one shape and seed write the same file names,
the same bytes and the same ground-truth file, and a different seed changes the prose and every
id while keeping the structure. Ground truth is measured off the finished text rather than off
the generator's bookkeeping and the two are compared before anything is written. The app's own
`countWords`, `prepareMentionMatching` and `findMentionsInText` are what the suite checks the
planted numbers with — 508 planted entity occurrences across 56 documents in Realistic, each
document detecting exactly what it was given and nothing else. `binder.json` is byte-identical
after `binderStore` loads it and writes it back, with no `.pre-structure` sidecar, so a
generated project fires no migration and no repair.

The suite was checked against deliberate breakage five times rather than trusted because it was
green — non-deterministic ids, an extra field backfilled by `normalizeTree`, a changed snippet
limit in `spanTagStore`, a changed `countWords`, and `prepareMentionMatching` sorting
shortest-first — failing 6, 2, 2, 4 and 4 assertions in turn. One defect in the test came out of
it, the same shape as the ones 2A and 2B each found: the byte-comparison loop threw ENOENT on a
file the second run had not written and abandoned the sections after it, 5 assertions instead of
76. A missing file now counts as a difference, and each shape's sections are wrapped so one
cannot carry off the other.

One thing confirmed directly and recorded rather than asserted. The main process extracts a
document's text two different ways: `searchIndex.stripHtml` turns a tag into a space, and
`mentionStore` uses `parse(html).textContent`, which turns it into nothing. A name in the first
words after a heading is therefore glued to the heading and cannot be detected as a mention,
while the search index finds it — demonstrated on 2026-09-13 with `Ottiline` after `<h1>Low
Water</h1>`. Changing it would move detection counts in every existing project, so nothing was
changed; the generator works around it by never planting a name in a document's first sentence.

Nine neighbouring suites were run beside it to confirm the runner change disturbed nothing —
export, compile, book, filesystem, binder, compilestore, structure, scrivmeta, scrivrtf — 393
assertions, all passing, 469 with the new suite. Noticed on the way: the Electron binary
downloaded cleanly on `npm install --legacy-peer-deps` this time, unlike 2026-09-11 and
2026-09-12, so that problem is not reliable; `npm install` again dropped `libc` from the same
thirty lockfile entries, which was reverted; and `structure` took 0.3 seconds here against 10.1
on the development machine on 2026-09-10, with `compilestore` at 0.4 against 17.0.

## 2026-09-14 — shift 4A open

`TEST-STATE.md` still names 1B, which `TEST-SHIFT.md` lists as local-only and which has now
been deferred three times, so the substitute rule applies again and this shift takes row 4A,
the earliest cloud-capable row not yet done: compile structure in Node for TXT, Markdown and
DOCX. Section count against the compile scope, word parity against the generator's truth file
with a stated tolerance, the last paragraph of the last document present in the output, an
empty document giving an empty section rather than being dropped, and front and back matter in
the order the binder holds them. A data or compile bug found gets a failing test before
anything else; renderer changes are reported, not made. In flight: a clean
`npm install --legacy-peer-deps` checked with `node -e "require('electron')"`, a `compilestruct`
suite through `scripts/run-tests.mjs`, and results in `test-results/2026-09-14-shift-4A`.

## 2026-09-14 — shift 4A close

Row 4A done on a cloud runner in place of 1B, which is local-only and has now been deferred
four times. New suite `tests/compileStructure.test.ts`, registered in `scripts/run-tests.mjs`
and `test:build` as `compilestruct`: 66 assertions, all passing, 2.5 seconds, Node-hosted with
no window and no timing assertion. It compiles the generator's Realistic shape — 4 parts, 48
chapters, 120,000 planted Draft words, a Matter folder of three — to txt, Markdown and docx and
reads each result back, 840,639 bytes of plain text and 3,362 docx paragraphs per full compile.
The per-section table, the tolerances, the mutation checks and the neighbour run are in
`FINDINGS/2026-09-14-compile-structure.md`.

The five properties the row asked for all hold. One section per binder node and no more, in all
three formats, with every heading accounted for: 52 structural plus one `<h1>` per document in
the docx, and the title, the Contents caption, 52 sections and 48 documents in the Markdown. A
partial scope of 26 nodes compiles 26 sections, and an excluded chapter is gone in its prose as
well as its heading. Word parity is exact rather than tolerant where it can be — the recorded
body count is 120,000 against 120,000 planted, and 28,554 against 28,554 for a one-part scope —
with 2% allowed for the artifacts themselves, whose scaffolding costs +402, +451 and +150 words
on 120,000. The last paragraph of chapter 48 is the last thing in the `.txt` file and the last
docx paragraph with text in it. An empty document keeps its section, its heading and its
Contents entry in all three formats and contributes no words.

One compile bug found, recorded rather than fixed because it is a decision about output rather
than a defect with an obvious fix. Front matter sits on opposite sides of the table of contents
depending on the format: `projectToPdfHtml` and `projectToDocxBuffer` both split the leading
matter off and emit it before the Contents — the comment at the PDF one says a title page after
a Contents page reads backwards — while `projectToPlainText` and `projectToMarkdown` build the
Contents first and then emit every section in order, matter included. Nothing is lost or
duplicated; back matter is consistent in all four. Both orders are now asserted as they stand,
the txt and md one labelled as the disagreement it is, so a change to either arrives as a
failure. It is in "What's waiting on Jack".

The suite was checked against deliberate breakage five times rather than trusted because it was
green — a document with no blocks dropped from the walk, matter given a Markdown section
heading, the last section lost from the plain-text render, matter allowed into the recorded
word count, and heading text dropped from `blocksToPlainText` — failing 6, 1, 11, 1 and 3
assertions in turn, with all 66 reached every time. The fifth is why the body count is asserted
exactly: dropping every document's own `<h1>` loses 91 words out of 120,000, which is 0.08% and
inside any percentage tolerance anyone would write down. No defect in the test came out of the
mutation runs, the first time in four shifts; three came out of the first green run and were
fixed before the recorded one, all of them the suite mismeasuring rather than the app
misbehaving.

Noticed on the way, and the reason this suite could be Node-hosted at all: nothing on the txt,
Markdown or docx path opens a BrowserWindow, and the only thing keeping the project-level
renderers out of a Node host was `projectRoot` computing its default from `app.getPath` at
module load. `tests/electronForNode.ts` stands in for the `electron` module for this one suite
through an aliased second `esbuild` step in `test:build`; every other suite still bundles with
`--external:electron`, and `compilestore` is unchanged and still Electron-hosted.

Ten neighbouring suites were run in the same invocation to confirm the runner registration and
the `test:build` change disturbed nothing — export, compile, book, filesystem, binder,
generator, compilestore, structure, scrivmeta, scrivrtf — 469 assertions, all passing, 535 with
the new suite. `npm install` again dropped `libc` from the same thirty lockfile entries, which
was reverted; `node_modules/electron` again arrived without a `dist/`, and the
`node -e "require('electron')"` check repaired it by itself this time. `structure` took 0.4
seconds here against 10.1 on the development machine on 2026-09-10 and `compilestore` 0.5
against 17.0; `filesystem` took 4.9 against 0.3 on the last three cloud shifts, which is a cold
Electron start rather than a regression.

## 2026-09-15 — shift 6B open

`TEST-STATE.md` names shift 1B, which `TEST-SHIFT.md` lists as local-only, so the cloud
substitute rule is taken for the fifth shift running and row 6B is run instead: reference rot at
store level. In flight will be a new suite over three cascades — a Story Bible item delete taking
its sheet, its images and its mentions; a document delete clearing comments, mentions and
submission links; and timeline pruning dropping links to deleted items and nothing else — written
against the generator's fixtures in a temporary directory, Node-hosted through
`tests/electronForNode.ts` if the stores involved reach no `app` call at load time and
Electron-hosted otherwise. Anything found is recorded in a findings file and gets a failing test
before a fix; a fix only if it is store-level in `src/main`.

## 2026-09-15 — shift 6B close

Row 6B done on a cloud runner in place of 1B, which is local-only and has now been deferred five
times. New suite `tests/references.test.ts`, registered in `scripts/run-tests.mjs` and
`test:build` as `references`: 102 assertions, all passing, 0.1 seconds, Node-hosted through the
`electronForNode.ts` shim with no window and no timing assertion. The per-section table, the
mutation checks and the neighbour run are in `FINDINGS/2026-09-15-reference-rot.md`.

All three cascades the row asked for hold. A Story Bible item delete takes its sheet file, both
images its sheet referenced, and every mention record naming it including the manual one, while
the neighbouring item keeps its record, sheet, image and mentions byte for byte and its name
stays claimed in the suppression list. A document delete returns both documents under a folder
and clears their comments and mentions, and nulls `documentId` and `snapshotId` on the
submission sent from one of them while keeping its `documentNameAtSend` tombstone, its recipient,
its notes and its creation time; the submission sent from the surviving document is byte-identical
afterwards, `updatedAt` included. Emptying Trash was asserted separately rather than trusted to
be the same code. Timeline pruning removed seven dead references — five links and two
relationships — across five entries, kept every entry and their order, restamped only the entries
that actually lost something, and left `binder.json` and `storybible/index.json` untouched; a
second prune returned 0 and rewrote neither file.

One bug found and fixed, with the failing assertion written first. A deleted Story Bible item's
sheet text stayed searchable for the rest of the session: the search index is maintained by an
observer on `atomicWrite`, which never sees a delete, and `documentStore.deleteDocument` was the
only place compensating for that. `storyBibleSheetStore.deleteSheet` unlinked
`storybible/sheets/<id>.json` silently, so the sheet's block entries stayed in the index with no
file behind them, returning hits that pointed at an item no longer in the Story Bible. The item's
own name, aliases and summary dropped out on their own, because those live in
`storybible/index.json`, which is rewritten rather than unlinked. The fix is
`searchIndex.onSheetDeleted`, three lines mirroring `onDocumentDeleted`, called from `deleteSheet`
— store-level in `src/main` with no renderer side. `search` (41 assertions) and `rank` (72) were
run afterwards and both pass. The staleness was never permanent: `searchIndex.open()` drops
sources whose files have vanished, and the suite asserts the post-reopen case separately, which
passed before the fix as well as after.

The suite was checked against six deliberate mutations rather than trusted because it was green —
a dropped `commentStore` line in the real `binder:delete` handler, manual mentions spared by an
item delete, only the first of a sheet's images taken, the prune removing entries left with no
links, `documentNameAtSend` cleared with the document link, and a comment delete dropping every
comment rather than one document's — failing 1, 3, 1, 7, 1 and 2 assertions in turn, with all 102
reached every time. The first of those is why the suite reads the four handler bodies out of
`src/main/index.ts` and compares the store calls in them: the suite's own cascades are
restatements of index.ts, so a line dropped from the real handler is invisible to every other
section. No defect in the test came out of the mutation runs, the second shift running; two came
out of writing it and were fixed before the first recorded run, both the suite mismeasuring.

Noticed on the way and recorded rather than fixed: `documentImageStore.deleteImage` is exported
and has no caller anywhere in `src/`, so a manuscript image file outlives both the image being
removed from the text and the document being deleted, while the Story Bible side of the same
feature cleans up on all three paths. That is an orphan rather than a loss and belongs with the
deferred sweep item, so it is not asserted — an assertion that the orphan survives would pin it.
Also recorded: `binder:delete` cascades after `deleteNode` has already written `binder.json`, so a
crash in that window leaves comment bodies naming a document the binder no longer lists, which
compounds the write-ordering finding of 2026-09-12 rather than being a new one.

Fourteen neighbouring suites were run in the same invocation — export, compile, compilestruct,
book, filesystem, binder, generator, compilestore, structure, lexicon, search, rank, scrivmeta,
scrivrtf — 655 assertions with one failure, 757 with the new suite. The failure is `lexicon` on
the one spellcheck assertion `TEST-SHIFT.md` already records as a fresh-profile failure; the
assertion that failed is that one and it was not spent time on. This is the first cloud shift to
run `search`, `rank` and `lexicon` at all: they are marked `needsBuild`, and `npm run build` —
never invoked by the four cloud shifts before this one — took 948 milliseconds on this runner, so
a cloud shift touching `src/main` should run it rather than skip those suites. `npm install`
again dropped `libc` from the same thirty lockfile entries, which was reverted;
`node_modules/electron` again arrived without a `dist/`, and the `node -e "require('electron')"`
check repaired it by itself. `structure` took 0.4 seconds here against 10.1 on the development
machine on 2026-09-10 and `compilestore` 0.4 against 17.0; `filesystem` took 8.0 as the first
Electron-hosted suite in the run, which is a cold start rather than a regression.

## 2026-09-16 — shift 7A open (review half)

`TEST-STATE.md` names shift 1B, which `TEST-SHIFT.md` lists as local-only, so the cloud
substitute rule is taken for the sixth shift running. The earliest cloud-capable row not yet
marked done is 7A, and only its review half can run here: the weekly review in this log and the
routine definition listing the cloud-capable suites. Its other half — the Wide ceiling shape in
the generator and the full suite twice back to back for flake and duration — needs a quiet
machine and stays for a local shift. In flight will be one full run through
`scripts/run-tests.mjs` into `test-results/2026-09-16-shift-7A` to put a current number against
the 2026-09-10 baseline, with `npm run build` first so `search`, `rank` and `lexicon` are
included, then a findings file for the week and the routine definition.

## 2026-09-16 — weekly review, week of 2026-09-10

The one deliberate read of the last seven days, written by the review half of shift 7A. Numbers
and the per-suite table are in `FINDINGS/2026-09-16-week-one-review.md`; this entry is the
account.

Six of the fourteen planned rows ran — 1A, 2A, 2B, 3A, 4A and 6B — plus this half of 7A. Five
suites were written, all in the cloud, all still green: `filesystem` on 2026-09-11, `binder` on
2026-09-12, `generator` on 2026-09-13, `compilestruct` on 2026-09-14 and `references` on
2026-09-15, 336 assertions between them. The suite went from 21 suites and 867 assertions to 26
and 1,201, a rise of 39%. One bug was found and fixed, `searchIndex.onSheetDeleted` on
2026-09-15. Twenty-one deliberate mutations were run across the five suites and every one failed
at least one assertion; six defects in the tests came out of writing them and none out of the
mutation runs in the last two shifts.

Against that, no B row ran except 6B, and every outstanding row — 1B, 3B, 4B, 5A, 5B, 6A, 7B and
the flake half of 7A — is marked local. The substitute rule worked exactly as written and kept
six shifts productive; the price is that everything needing a display or a quiet machine is
untouched and 1B has been deferred six times. That is the week's one structural problem and it
is not something another cloud shift can fix.

A full run of all twenty-six suites was made today to put a number beside the baseline: 23 of 26
passed, 1,197 assertions of 1,201, 4 minutes 19 seconds against just under eighteen minutes for
twenty-one suites on 2026-09-10. Four assertions did not pass. `lexicon` failed the same
spellcheck assertion as 2026-09-10, character for character, now on a second operating system.
`pagination` failed one and `live` two, all three of them page counts or layout measurements, and
all three because `fc-match "Times New Roman"` on this runner returns Liberation Serif; the
arithmetic reproducing both pagination figures exactly from the line height is in the findings
file. That is the font constraint in `TESTING-PLAN.md` arriving as a red suite rather than as a
rule, and nothing was tuned to make it green.

Three results bear directly on 1B and all three point away from the code. `polish` passed 114 of
114 here against 106 of 114 on 2026-09-10, with all eight of the baseline's failing areas green,
including the hover card's fourteen dismissal assertions and the Lexicon alphabet strip.
`searchui` passed 96 of 96 against 93, its three baseline failures passing by their exact labels.
And `bookrender` took 4.0 seconds against 420.3. The renderer under test is the baseline's
renderer: `git diff --stat 3e416c5..HEAD -- src/` is two main-process files and 18 added lines,
nothing under `src/renderer` all week. None of this proves the development machine passes — it is
one run, on Linux, under Xvfb — but the two commits before the baseline are no longer the leading
explanation for the eight polish failures, and a busy machine is.

`freshness` passed here, 6 of 6, which `TEST-SHIFT.md` said was impossible. Its packaged-build
section already skips itself when no installed copy exists; what failed the four cloud shifts
before 2026-09-15 was a missing `out/`, because none of them ran `npm run build`. The same
omission is why they skipped `search`, `rank` and `lexicon`. The rule is corrected in `9ba3ca3`.
That also settles one of the questions standing against Jack's name without needing him.

Four questions are still waiting on Jack and none has moved: `documentImageStore.deleteImage`
with no caller, front-matter ordering in TXT and Markdown, `mentionStore` extracting text
differently from `searchIndex`, and the fifteen stores without the `loadFailed` guard. Two are
compounded by later findings rather than answered. Week two should not start until they are
looked at, because three of the four are decisions that would change what a test asserts.

## 2026-09-16 — shift 7A close (review half)

The review half of row 7A done on a cloud runner in place of 1B, which is local-only and has now
been deferred six times. Two deliverables, both new files: `FINDINGS/2026-09-16-week-one-review.md`
and `TEST-ROUTINE.md`, committed in `91a081f`. The weekly review is the entry above. No test was
written, changed or deleted this shift, and nothing in `src/` was touched.

`TEST-ROUTINE.md` is row 7A's routine definition: one firing a day into a fresh session running
one shift and stopping, the runner's six requirements, the five pre-flight steps in order, the
suite-by-suite cloud split with its evidence, what a firing may and may not change, the prompt
text, and three things worth settling before it is scheduled. The cloud-capable list it carries
is 20 suites and 858 assertions, every one of which passed today, named explicitly as a runner
invocation so a cloud run does not have to produce reds and then explain them. `lexicon`,
`pagination` and `live` are off that list and hold all four of today's failing assertions.

One full run of all twenty-six suites, results in `test-results/2026-09-16-shift-7A`: 23 of 26
passed, 1,197 of 1,201 assertions, 4 minutes 19 seconds. It is the first cloud run of
`pagination`, `pageview`, `revision`, `editorfeatures`, `pdf`, `bookrender`, `searchui`, `polish`,
`dashboard` and `live`, so ten suites have a cloud number for the first time. The four failures
and what they mean are in the review entry above and in the findings file. The flake half of this
row — two full runs back to back — was not attempted: it is local, and one run says nothing about
flake.

`TEST-SHIFT.md` was changed in `9ba3ca3`, on its own and with the reason in the commit message,
which is the first change to the brief since it was written on 2026-09-10. Its cloud section now
tells a shift to run `npm run build`, states that `freshness` passes once it has, and names
`pagination` and `live` as cloud-excluded for the font. The old rule cost four shifts three
suites each.

Noticed on the way. `npm install` again dropped `libc` from the same thirty lockfile entries, the
sixth time in six cloud shifts, and was reverted. `node_modules/electron` again arrived without a
`dist/` and the `node -e "require('electron')"` check repaired it, the third time in three.
`npm run build` took 1.0 seconds and `npm run test:build` 0.6. Every Electron-hosted suite on the
development machine sat between 10.1 and 32.8 seconds on 2026-09-10 whatever work it did, against
0.3 to 0.9 here, which would be explained by a fixed per-suite startup cost of ten to sixteen
seconds on that machine; that is inferred from the shape of the numbers and a local shift should
confirm it. `bookrender` is not explained by it and stays the number to watch.

There is now no cloud-capable row left in the week-one workbook. A cloud shift firing after this
one has nothing to take and should append a skip entry naming the local row that blocks it, per
`TEST-SHIFT.md`, until week two is planned.

## 2026-09-17 — cloud shift, skipped

No row was taken and no suite was run. `TEST-STATE.md` names shift 1B in "What's in progress";
`TEST-SHIFT.md`'s "Which shifts can run where" lists 1B as local, so the substitute rule applies,
and `TEST-WORKBOOK.md` marks all six cloud-capable rows — 2A on 2026-09-11, 2B on 2026-09-12,
3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16 — as
done. There is no earliest cloud-capable row left to take, so this entry is the skip entry the
cloud section calls for, naming 1B as the local row that blocks.

The checkout was read only. `npm install` was not run, `npm run build` was not run, no suite ran,
and nothing under `src/`, `tests/`, `FINDINGS/` or `test-results/` was created or changed. The
only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was
written, because no shift was opened; a skip that logged an open would read as a run that died.

This is the first firing to skip, and it repeats until something changes off the runner. Seven
rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of
7A. A firing a day that can only append a skip entry is worth pausing or repointing rather than
leaving to run, which is a decision for Jack and is recorded in `TEST-STATE.md` under "What's
waiting on Jack". Week two is unplanned, and the four questions standing in that section since
2026-09-11 would change what a test asserts, so they are the work that unblocks the runner.

## 2026-09-18 — cloud shift, skipped

No row was taken and no suite was run, for the second firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress"; `TEST-SHIFT.md`'s "Which shifts can run where" lists 1B as local,
so the substitute rule applies, and `TEST-WORKBOOK.md` still marks all six cloud-capable rows —
2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's
review half on 2026-09-16 — as done. The workbook was re-read rather than assumed: its table is
unchanged since `da85a6b`, and the two paragraphs above it still name the same cloud-capable set.
There is no earliest cloud-capable row left to take, so this entry is the skip entry the cloud
section calls for, naming 1B as the local row that blocks.

The checkout was read only, as on 2026-09-17. `npm install` was not run, `npm run build` was not
run, no suite ran, and nothing under `src/`, `tests/`, `FINDINGS/` or `test-results/` was created
or changed. `origin/main` was at `59d296e`, the 2026-09-17 skip commit, so nothing in the
repository has changed since that shift and no number in `TEST-STATE.md` has moved. The only files
this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written, because
no shift was opened.

Two firings have now produced two skip entries and no test run, on 2026-09-17 and 2026-09-18.
Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half
of 7A. The routine cannot recover on its own: nothing a cloud runner can do adds a cloud-capable
row, so every firing from here repeats this entry until the local rows are run, week two is
planned with cloud-capable rows in it, or the routine is paused. That is the first item under
"What's waiting on Jack" in `TEST-STATE.md` and has been since 2026-09-17; the four testing
questions standing there since 2026-09-11 are the work that would unblock the runner, and three
of them would change what a test asserts.

## 2026-09-19 — cloud shift, skipped

No row was taken and no suite was run, for the third firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still lists 1B
as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than assumed: its
table is unchanged since `da85a6b` on 2026-09-16, and it still marks all six cloud-capable rows —
2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's
review half on 2026-09-16 — as done. There is no earliest cloud-capable row left to take, so this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks.

The checkout was read only, as on 2026-09-17 and 2026-09-18. `npm install` was not run, `npm run
build` was not run, no suite ran, and nothing under `src/`, `tests/`, `FINDINGS/` or
`test-results/` was created or changed. `origin/main` was at `a983d96`, the 2026-09-18 skip commit,
and a `git pull --rebase origin main` reported the checkout already up to date, so nothing in the
repository has changed since that shift and no number in `TEST-STATE.md` has moved. The only files
this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written, because
no shift was opened.

Three firings have now produced three skip entries and no test run, on 2026-09-17, 2026-09-18 and
2026-09-19. The last shift to run a suite was 7A on 2026-09-16, three days ago; the last commit to
touch `src/`, `tests/` or `FINDINGS/` was `da85a6b`, the same day. Seven rows are outstanding and
all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A. The routine still cannot
recover on its own, and the three skips are evidence enough that it will not: nothing a cloud
runner can do adds a cloud-capable row, so every firing from here repeats this entry until the
local rows are run, week two is planned with cloud-capable rows in it, or the routine is paused.
That is the first item under "What's waiting on Jack" in `TEST-STATE.md` and has been since
2026-09-17; the four testing questions standing there since 2026-09-11 are the work that would
unblock the runner, and three of them would change what a test asserts.

## 2026-09-20 — cloud shift, skipped

No row was taken and no suite was run, for the fourth firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still lists 1B
as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than assumed: its
table is unchanged since `da85a6b` on 2026-09-16, and it still marks all six cloud-capable rows —
2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's
review half on 2026-09-16 — as done. There is no earliest cloud-capable row left to take, so this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks.

The checkout was read only, as on 2026-09-17, 2026-09-18 and 2026-09-19. `npm install` was not run,
`npm run build` was not run, no suite ran, and nothing under `src/`, `tests/`, `FINDINGS/` or
`test-results/` was created or changed. `origin/main` was at `4ad60b3`, the 2026-09-19 skip commit,
and a `git pull --rebase origin main` reported the checkout already up to date; `git diff
--name-only da85a6b HEAD` lists `TEST-LOG.md` and `TEST-STATE.md` and nothing else, so the four
skips are the entire history since 7A closed. The only files this shift writes are `TEST-LOG.md`
and `TEST-STATE.md`. No shift-open entry was written, because no shift was opened.

Four firings have now produced four skip entries and no test run, on 2026-09-17, 2026-09-18,
2026-09-19 and 2026-09-20. The last shift to run a suite was 7A on 2026-09-16, four days ago;
`FINDINGS/` still holds seven files, the newest dated 2026-09-16. Seven rows are outstanding and
all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A. The routine cannot
recover on its own, and four skips are evidence enough that it will not: nothing a cloud runner can
do adds a cloud-capable row, so every firing from here repeats this entry until the local rows are
run, week two is planned with cloud-capable rows in it, or the routine is paused. That is the first
item under "What's waiting on Jack" in `TEST-STATE.md` and has been since 2026-09-17; the four
testing questions standing there since 2026-09-11 are the work that would unblock the runner, and
three of them would change what a test asserts.

## 2026-09-21 — cloud shift, skipped

No row was taken and no suite was run, for the fifth firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still lists 1B
as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than assumed: its
table is unchanged since `da85a6b` on 2026-09-16, and it still marks all six cloud-capable rows —
2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's
review half on 2026-09-16 — as done. There is no earliest cloud-capable row left to take, so this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks.

The checkout was read only, as on 2026-09-17 through 2026-09-20. `npm install` was not run, `npm
run build` was not run, no suite ran, and nothing under `src/`, `tests/`, `FINDINGS/` or
`test-results/` was created or changed. `origin/main` was at `7dd08e2`, the 2026-09-20 skip commit,
and a `git pull --rebase origin main` reported the checkout already up to date; `git diff
--name-only da85a6b HEAD` lists `TEST-LOG.md` and `TEST-STATE.md` and nothing else, so the five
skips are the entire history since 7A closed. `FINDINGS/` still holds seven files, the newest dated
2026-09-16. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open
entry was written, because no shift was opened.

Five firings have now produced five skip entries and no test run, on 2026-09-17, 2026-09-18,
2026-09-19, 2026-09-20 and 2026-09-21. The last shift to run a suite was 7A on 2026-09-16, five
days ago; the week-one workbook is seven days long and its last day was 2026-09-16, so every firing
since has been past the end of the plan rather than early in it. Seven rows are outstanding and all
seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A. The routine cannot recover on
its own, and five skips are evidence enough that it will not: nothing a cloud runner can do adds a
cloud-capable row, so every firing from here repeats this entry until the local rows are run, week
two is planned with cloud-capable rows in it, or the routine is paused. That is the first item
under "What's waiting on Jack" in `TEST-STATE.md` and has been since 2026-09-17; the four testing
questions standing there since 2026-09-11 are the work that would unblock the runner, and three of
them would change what a test asserts. This firing sent Jack a notification saying so, which the
four before it did not.

## 2026-09-22 — cloud shift, skipped

No row was taken and no suite was run, for the sixth firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still lists 1B
as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than assumed: its
table is unchanged since `da85a6b` on 2026-09-16, and it still marks all six cloud-capable rows —
2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's
review half on 2026-09-16 — as done. There is no earliest cloud-capable row left to take, so this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks. It is
also what "What's next" in `TEST-STATE.md` instructed this firing to do, in place of improvising a
row.

The checkout was read only, as on 2026-09-17 through 2026-09-21. `npm install` was not run, `npm run
build` was not run, no suite ran, `test-results/` was never created, and nothing under `src/`,
`tests/` or `FINDINGS/` was created or changed. `origin/main` was at `844e6dd`, the 2026-09-21 skip
commit, and a `git pull --rebase origin main` reported the checkout already up to date; `git diff
--name-only da85a6b HEAD` lists `TEST-LOG.md` and `TEST-STATE.md` and nothing else, so the six skips
are the entire history since 7A closed. `FINDINGS/` still holds seven files, the newest dated
2026-09-16. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open
entry was written, because no shift was opened.

Six firings have now produced six skip entries and no test run, on 2026-09-17 through 2026-09-22.
The last shift to run a suite was 7A on 2026-09-16, six days ago, and the week-one workbook ended
that same day, so all six firings have been past the end of the plan rather than early in it. Seven
rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A.
Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats this entry
until the local rows are run, week two is planned with cloud-capable rows in it, or the routine is
paused. The 2026-09-21 firing sent Jack a notification saying exactly that; nothing in the
repository has changed in the day since, so this firing sent a second one rather than let the
silence read as health. The four testing questions standing under "What's waiting on Jack" since
2026-09-11 are the work that would unblock the runner, and three of them would change what a test
asserts.

## 2026-09-23 — cloud shift, skipped

No row was taken and no suite was run, for the seventh firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still lists 1B
as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than assumed: its
table is unchanged since `da85a6b` on 2026-09-16, and it still marks all six cloud-capable rows —
2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's
review half on 2026-09-16 — as done. There is no earliest cloud-capable row left to take, so this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks. It is
also what "What's next" in `TEST-STATE.md` instructed this firing to do, in place of improvising a
row.

The checkout was read only, as on 2026-09-17 through 2026-09-22. `npm install` was not run, `npm run
build` was not run, no suite ran, `test-results/` was never created, and nothing under `src/`,
`tests/` or `FINDINGS/` was created or changed. `origin/main` was at `9ea2530`, the 2026-09-22 skip
commit, and a `git pull --rebase origin main` reported the checkout already up to date; `git diff
--name-only da85a6b HEAD` lists `TEST-LOG.md` and `TEST-STATE.md` and nothing else, so the seven
skips are the entire history since 7A closed. `FINDINGS/` still holds seven files, the newest dated
2026-09-16. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open
entry was written, because no shift was opened.

Seven firings have now produced seven skip entries and no test run, on 2026-09-17 through
2026-09-23, which is a full week of them. The last shift to run a suite was 7A on 2026-09-16, seven
days ago, and the week-one workbook ended that same day, so the skips now cover exactly as many days
as the week they follow. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A,
7B and the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing
from here repeats this entry until the local rows are run, week two is planned with cloud-capable
rows in it, or the routine is paused.

This firing sent Jack no notification, which is a deliberate departure from the two before it. The
2026-09-21 and 2026-09-22 firings each sent one carrying the same question, and nothing in the
repository has changed since: `origin/main` moved only by their own skip commits, no findings file
was added, and no answer to any of the five questions under "What's waiting on Jack" arrived. A
third identical message on the third consecutive day adds no information and spends attention that
the first two already asked for, so the question is left standing in `TEST-STATE.md` where a shift
reading it will find it. A later firing should send one again when something changes, or when a
further week of skips has passed without an answer, rather than daily.

## 2026-09-24 — cloud shift, skipped

No row was taken and no suite was run, for the eighth firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still lists 1B
as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than assumed, and
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` returned empty, so its table is unchanged since
`da85a6b` on 2026-09-16 and still marks all six cloud-capable rows — 2A on 2026-09-11, 2B on
2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16
— as done. There is no earliest cloud-capable row left to take, so this entry is the skip entry the
cloud section calls for, naming 1B as the local row that blocks. It is also what "What's next" in
`TEST-STATE.md` instructed this firing to do, in place of improvising a row.

The checkout was read only, as on 2026-09-17 through 2026-09-23. `npm install` was not run, `npm run
build` was not run, no suite ran, `test-results/` was never created, and nothing under `src/`,
`tests/` or `FINDINGS/` was created or changed. `origin/main` was at `e6b7200`, the 2026-09-23 skip
commit, and a `git pull --rebase origin main` reported the checkout already up to date; `git diff
--name-only da85a6b HEAD` lists `TEST-LOG.md` and `TEST-STATE.md` and nothing else, so the eight
skips are the entire history since 7A closed. `FINDINGS/` still holds seven files, the newest dated
2026-09-16. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open
entry was written, because no shift was opened.

Eight firings have now produced eight skip entries and no test run, on 2026-09-17 through
2026-09-24, one day past a full week of them. The last shift to run a suite was 7A on 2026-09-16,
eight days ago, and the week-one workbook ended that same day, so the skips now outlast the week
they follow. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the
flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from here
repeats this entry until the local rows are run, week two is planned with cloud-capable rows in it,
or the routine is paused.

This firing sent Jack no notification, for the second day running and for the reason the 2026-09-23
entry gives. The 2026-09-21 and 2026-09-22 firings each sent one carrying the same question, and
nothing in the repository has changed since: `origin/main` moved only by the skip commits of
2026-09-23 and the two before it, no findings file was added, and no answer to any of the five
questions under "What's waiting on Jack" arrived. The condition the 2026-09-23 entry set for sending
again — something changes, or a further week of skips passes without an answer — is not met on
2026-09-24; two days of that week have passed, and it falls due on 2026-09-29 if the silence holds.

## 2026-09-25 — cloud shift, skipped

No row was taken and no suite was run, for the ninth firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still lists 1B
as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than assumed, and
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` returned empty, so its table is unchanged since
`da85a6b` on 2026-09-16 and still marks all six cloud-capable rows — 2A on 2026-09-11, 2B on
2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16
— as done. There is no earliest cloud-capable row left to take, so this entry is the skip entry the
cloud section calls for, naming 1B as the local row that blocks. It is also what "What's next" in
`TEST-STATE.md` instructed this firing to do, in place of improvising a row.

The checkout was read only, as on 2026-09-17 through 2026-09-24. `npm install` was not run, `npm run
build` was not run, no suite ran, `test-results/` was never created, and nothing under `src/`,
`tests/` or `FINDINGS/` was created or changed. The checkout arrived on a detached HEAD at `b277ccf`,
the 2026-09-24 skip commit, which is also where `origin/main` stood; `git checkout main` and `git
pull --rebase origin main` fast-forwarded the local branch to the same commit, and `git diff
--name-only da85a6b HEAD` lists `TEST-LOG.md` and `TEST-STATE.md` and nothing else, so the nine skips
are the entire history since 7A closed. `FINDINGS/` still holds seven files, the newest dated
2026-09-16. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open
entry was written, because no shift was opened.

Nine firings have now produced nine skip entries and no test run, on 2026-09-17 through 2026-09-25,
two days past a full week of them. The last shift to run a suite was 7A on 2026-09-16, nine days ago,
and the week-one workbook ended that same day, so the skips now outlast the week they follow by two
days. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake
half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats
this entry until the local rows are run, week two is planned with cloud-capable rows in it, or the
routine is paused.

This firing sent Jack no notification, for the third day running and for the reason the 2026-09-23
entry gives. The 2026-09-21 and 2026-09-22 firings each sent one carrying the same question, and
nothing in the repository has changed since: `origin/main` moved only by the skip commits of
2026-09-23, 2026-09-24 and this one, no findings file was added, and no answer to any of the five
questions under "What's waiting on Jack" arrived. The condition the 2026-09-23 entry set for sending
again — something changes, or a further week of skips passes without an answer — is not met on
2026-09-25; three days of that week have passed, and it falls due on 2026-09-29 if the silence holds.

## 2026-09-26 — cloud shift, skipped

No row was taken and no suite was run, for the tenth firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still lists 1B
as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than assumed, and
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` returned empty, so its table is unchanged since
`da85a6b` on 2026-09-16 and still marks all six cloud-capable rows — 2A on 2026-09-11, 2B on
2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16
— as done. There is no earliest cloud-capable row left to take, so this entry is the skip entry the
cloud section calls for, naming 1B as the local row that blocks. It is also what "What's next" in
`TEST-STATE.md` instructed this firing to do, in place of improvising a row.

The checkout was read only, as on 2026-09-17 through 2026-09-25. `npm install` was not run, `npm run
build` was not run, no suite ran, `test-results/` was never created, and nothing under `src/`,
`tests/` or `FINDINGS/` was created or changed. The checkout arrived on a detached HEAD at `16ab582`,
the 2026-09-25 skip commit, which is also where `origin/main` stood; the local `main` branch was two
commits behind at `e6b7200`, and `git checkout main` followed by `git pull --rebase origin main`
fast-forwarded it to `16ab582`. `git diff --name-only da85a6b HEAD` lists `TEST-LOG.md` and
`TEST-STATE.md` and nothing else, so the ten skips are the entire history since 7A closed;
`git diff --stat da85a6b HEAD -- src tests` is empty. `FINDINGS/` still holds seven files, the newest
dated 2026-09-16. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

Ten firings have now produced ten skip entries and no test run, on 2026-09-17 through 2026-09-26,
three days past a full week of them. The last shift to run a suite was 7A on 2026-09-16, ten days
ago, and the week-one workbook ended that same day, so the skips now outlast the week they follow by
three days. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the
flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from here
repeats this entry until the local rows are run, week two is planned with cloud-capable rows in it,
or the routine is paused.

This firing sent Jack no notification, for the fourth day running and for the reason the 2026-09-23
entry gives. The 2026-09-21 and 2026-09-22 firings each sent one carrying the same question, and
nothing in the repository has changed since: `origin/main` moved only by the skip commits of
2026-09-23 through 2026-09-25, no findings file was added, and no answer to any of the five questions
under "What's waiting on Jack" arrived. The condition the 2026-09-23 entry set for sending again —
something changes, or a further week of skips passes without an answer — is not met on 2026-09-26;
four days of that week have passed, and it falls due on 2026-09-29 if the silence holds.

## 2026-09-27 — cloud shift, skipped

No row was taken and no suite was run, for the eleventh firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still lists 1B
as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than assumed, and
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` returned empty, so its table is unchanged since
`da85a6b` on 2026-09-16 and still marks all six cloud-capable rows — 2A on 2026-09-11, 2B on
2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16
— as done. There is no earliest cloud-capable row left to take, so this entry is the skip entry the
cloud section calls for, naming 1B as the local row that blocks. It is also what "What's next" in
`TEST-STATE.md` instructed this firing to do, in place of improvising a row.

The checkout was read only, as on 2026-09-17 through 2026-09-26. `npm install` was not run, `npm run
build` was not run, no suite ran, `test-results/` was never created, and nothing under `src/`,
`tests/` or `FINDINGS/` was created or changed. `git diff --name-only da85a6b HEAD` lists
`TEST-LOG.md` and `TEST-STATE.md` and nothing else, so the eleven skips are the entire history since
7A closed; `git diff --stat da85a6b HEAD -- src tests` is empty. `FINDINGS/` still holds seven files,
the newest dated 2026-09-16. All ten commits between `da85a6b` and this one are skip commits authored
by Claude, checked with `git log --format='%h %an %s'`, so no commit from Jack has landed and no
answer to the five questions under "What's waiting on Jack" arrived through the repository. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

One detail of the checkout is worth recording, since three firings have now met it and each spent a
step on it. The checkout arrived on a detached HEAD at `fe4a7fa`, the 2026-09-26 skip commit, which
is also where `origin/main` stood, while the local `main` branch sat at `e6b7200` — the same commit
it sat at on 2026-09-26, when it was two behind, and three behind today. The gap therefore appears to
grow by one commit per firing because the local `main` ref arrives at `e6b7200` every time rather
than following the remote, which is a reading of three data points and not a confirmed mechanism.
`git checkout main` followed by `git pull --rebase origin main` fast-forwarded it to `fe4a7fa` in one
step, as on 2026-09-25 and 2026-09-26; a later cloud shift should expect both the detached HEAD and
a `main` several commits stale, and should not read the stale ref as lost work.

Eleven firings have now produced eleven skip entries and no test run, on 2026-09-17 through
2026-09-27, four days past a full week of them. The last shift to run a suite was 7A on 2026-09-16,
eleven days ago, and the week-one workbook ended that same day, so the skips now outlast the week
they follow by four days. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A,
7B and the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing
from here repeats this entry until the local rows are run, week two is planned with cloud-capable
rows in it, or the routine is paused.

This firing sent Jack no notification, for the fifth day running and for the reason the 2026-09-23
entry gives. The 2026-09-21 and 2026-09-22 firings each sent one carrying the same question, and
nothing in the repository has changed since: `origin/main` moved only by the skip commits of
2026-09-23 through 2026-09-26, no findings file was added, and no answer to any of the five questions
arrived. The condition the 2026-09-23 entry set for sending again — something changes, or a further
week of skips passes without an answer — is not met on 2026-09-27; five days of that week have
passed, and it falls due on 2026-09-29, two firings from now, if the silence holds.

## 2026-09-28 — cloud shift, skipped

No row was taken and no suite was run, for the twelfth firing running. `TEST-STATE.md` still names
shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still lists 1B
as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than assumed, and
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` returned empty, so its table is unchanged since
`da85a6b` on 2026-09-16 and still marks all six cloud-capable rows — 2A on 2026-09-11, 2B on
2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16
— as done. There is no earliest cloud-capable row left to take, so this entry is the skip entry the
cloud section calls for, naming 1B as the local row that blocks. It is also what "What's next" in
`TEST-STATE.md` instructed this firing to do, in place of improvising a row.

The checkout was read only, as on 2026-09-17 through 2026-09-27. `npm install` was not run, `npm run
build` was not run, no suite ran, `test-results/` was never created and does not exist, and nothing
under `src/`, `tests/` or `FINDINGS/` was created or changed. `git diff --name-only da85a6b HEAD`
lists `TEST-LOG.md` and `TEST-STATE.md` and nothing else, so the eleven skips before this one are the
entire history since 7A closed; `git diff --stat da85a6b HEAD -- src tests` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All eleven commits between `da85a6b` and this
one are skip commits authored by Claude, checked with `git log --format='%h %an %s'`, so no commit
from Jack has landed and no answer to the five questions under "What's waiting on Jack" arrived
through the repository. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The stale-`main` reading of the 2026-09-27 entry held for a fourth firing, and the mechanism now
looks settled rather than inferred. The checkout arrived on a detached HEAD at `25acf3d`, the
2026-09-27 skip commit, which is also where `origin/main` stood once fetched, while the local `main`
branch again sat at `e6b7200` — the same commit it sat at on 2026-09-25, 2026-09-26 and 2026-09-27,
now four behind rather than three. Four firings have found `main` at `e6b7200` and the gap one commit
wider each time, which is what a checkout that clones at a fixed point and then detaches would do;
the ref is not lost work and needs no recovery. `git checkout main` followed by `git pull --rebase
origin main` fast-forwarded it to `25acf3d` in one step, as on the three firings before it. The local
`origin/main` ref also arrived stale at `e6b7200` and needed `git fetch origin main` before any
comparison to the remote was meaningful, which is worth one step in a later shift's pre-flight.

Twelve firings have now produced twelve skip entries and no test run, on 2026-09-17 through
2026-09-28, five days past a full week of them. The last shift to run a suite was 7A on 2026-09-16,
twelve days ago, and the week-one workbook ended that same day, so the skips now outlast the week
they follow by five days. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A,
7B and the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing
from here repeats this entry until the local rows are run, week two is planned with cloud-capable
rows in it, or the routine is paused.

This firing sent Jack no notification, for the sixth day running and for the reason the 2026-09-23
entry gives. The 2026-09-21 and 2026-09-22 firings each sent one carrying the same question, and
nothing in the repository has changed since: `origin/main` moved only by the skip commits of
2026-09-23 through 2026-09-27, no findings file was added, and no answer to any of the five questions
arrived. The condition the 2026-09-23 entry set for sending again — something changes, or a further
week of skips passes without an answer — is not met on 2026-09-28; six days of that week have passed,
and it falls due on 2026-09-29, the next firing, if the silence holds. A firing on 2026-09-29 or later
should send it rather than defer it again.

## 2026-09-29 — cloud shift, skipped

No row was taken and no suite was run, for the thirteenth firing running. `TEST-STATE.md` still
names shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still
lists 1B as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than
assumed, and `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` returned empty, so its table is
unchanged since `da85a6b` on 2026-09-16 and still marks all six cloud-capable rows — 2A on
2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review
half on 2026-09-16 — as done. There is no earliest cloud-capable row left to take, so this entry is
the skip entry the cloud section calls for, naming 1B as the local row that blocks. It is also what
"What's next" in `TEST-STATE.md` instructed this firing to do, in place of improvising a row.

The checkout was read only, as on 2026-09-17 through 2026-09-28. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, and nothing under `src/`, `tests/` or `FINDINGS/` was created or changed.
`git diff --name-only da85a6b HEAD` lists `TEST-LOG.md` and `TEST-STATE.md` and nothing else, so the
twelve skips before this one are the entire history since 7A closed; `git diff --stat da85a6b HEAD --
src tests` is empty. `FINDINGS/` still holds seven files, the newest dated 2026-09-16. All twelve
commits between `da85a6b` and this one are skip commits authored by Claude, checked with `git log
--format='%h %an %s'`, so no commit from Jack has landed and no answer to the five questions under
"What's waiting on Jack" arrived through the repository. The only files this shift writes are
`TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written, because no shift was opened.

The stale-`main` mechanism recorded on 2026-09-28 held for a fifth firing and needed no
investigation. The checkout arrived on a detached HEAD at `9b1cb84`, the 2026-09-28 skip commit,
while the local `main` branch again sat at `e6b7200`, the 2026-09-23 skip commit — the same place it
sat on 2026-09-25 through 2026-09-28, now five behind rather than four. The local `origin/main` ref
also arrived at `e6b7200`, so `git fetch origin main` was run before any comparison to the remote,
which moved it `e6b7200..9b1cb84`; without that fetch the remote would have read five commits behind
where it actually stood. `git checkout main` followed by `git pull --rebase origin main`
fast-forwarded `main` to `9b1cb84` in one step, as on the four firings before it. `xvfb-run` is
present at `/usr/bin/xvfb-run` on this runner, which is recorded only so a later cloud shift with a
row to run need not check.

Thirteen firings have now produced thirteen skip entries and no test run, on 2026-09-17 through
2026-09-29, six days past a full week of them. The last shift to run a suite was 7A on 2026-09-16,
thirteen days ago, and the week-one workbook ended that same day, so the skips now outlast the week
they follow by six days. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A,
7B and the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing
from here repeats this entry until the local rows are run, week two is planned with cloud-capable
rows in it, or the routine is paused.

This firing sent Jack a notification, the third the routine has sent and the first since 2026-09-22,
ending six days of deliberate silence on 2026-09-23 through 2026-09-28. The condition the 2026-09-23
entry set for sending again — something changes, or a further week of skips passes without an answer
— fell due today, seven days after 2026-09-22, with nothing changed: `origin/main` moved only by the
six skip commits of 2026-09-23 through 2026-09-28, no findings file was added, and no answer to any
of the five questions arrived. The notification carries the one question that can end the skips,
which is the first under "What's waiting on Jack": whether the daily routine should keep firing when
a skip entry is the only outcome available to it. It names the two things that would give it a row
again — running the local queue starting at 1B, or planning week two with cloud-capable rows in it —
so an answer of either kind ends the sequence. No further notification should be sent until
something changes or a further week passes without an answer, on the reasoning of the 2026-09-23
entry; on this silence that falls due on 2026-10-06.

## 2026-09-30 — cloud shift, skipped

No row was taken and no suite was run, for the fourteenth firing running. `TEST-STATE.md` still
names shift 1B in "What's in progress", and `TEST-SHIFT.md`'s "Which shifts can run where" still
lists 1B as local, so the substitute rule applies. `TEST-WORKBOOK.md` was re-read rather than
assumed, and `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` returned empty, so its table is
unchanged since `da85a6b` on 2026-09-16 and still marks all six cloud-capable rows — 2A on
2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review
half on 2026-09-16 — as done. There is no earliest cloud-capable row left to take, so this entry is
the skip entry the cloud section calls for, naming 1B as the local row that blocks. It is also what
"What's next" in `TEST-STATE.md` instructed this firing to do, in place of improvising a row.

The checkout was read only, as on 2026-09-17 through 2026-09-29. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, and nothing under `src/`, `tests/` or `FINDINGS/` was created or changed.
`git diff --name-only da85a6b HEAD` lists `TEST-LOG.md` and `TEST-STATE.md` and nothing else, so the
thirteen skips before this one are the entire history since 7A closed; `git diff --stat da85a6b HEAD
-- src tests` is empty. `FINDINGS/` still holds seven files, the newest dated 2026-09-16. All
thirteen commits between `da85a6b` and this one are skip commits authored by Claude, checked with
`git log --format='%h %an %s'`, so no commit from Jack has landed and no answer to the five questions
under "What's waiting on Jack" arrived through the repository. The only files this shift writes are
`TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written, because no shift was opened.

The stale-`main` mechanism recorded on 2026-09-28 held for a sixth firing and needed no
investigation. The checkout arrived on a detached HEAD at `75ee027`, the 2026-09-29 skip commit,
while the local `main` branch again sat at `e6b7200`, the 2026-09-23 skip commit — the same place it
sat on 2026-09-25 through 2026-09-29, now six behind rather than five. The local `origin/main` ref
also arrived at `e6b7200`, so `git fetch origin main` was run before any comparison to the remote,
which moved it `e6b7200..75ee027`; without that fetch the remote would have read six commits behind
where it actually stood. `git checkout main` followed by `git pull --rebase origin main`
fast-forwarded `main` to `75ee027` in one step, as on the five firings before it. `xvfb-run` is
present at `/usr/bin/xvfb-run` on this runner, which is recorded only so a later cloud shift with a
row to run need not check.

Fourteen firings have now produced fourteen skip entries and no test run, on 2026-09-17 through
2026-09-30, a full week past a full week of them. The last shift to run a suite was 7A on
2026-09-16, fourteen days ago, and the week-one workbook ended that same day, so the skips now
outlast the week they follow by a further week. Seven rows are outstanding and all seven are local:
1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A. Nothing a cloud runner can do adds a
cloud-capable row, so every firing from here repeats this entry until the local rows are run, week
two is planned with cloud-capable rows in it, or the routine is paused.

This firing sent no notification, on the condition the 2026-09-23 entry set and the 2026-09-29 entry
restated: nothing has changed, and a further week of silence does not fall due until 2026-10-06.
`origin/main` moved only by the single skip commit of 2026-09-29, no findings file was added, and no
answer to any of the five questions arrived, so the three notifications of 2026-09-21, 2026-09-22 and
2026-09-29 stand as the whole record of what has been asked. The next one falls due on 2026-10-06 if
the silence holds to then, and carries the same question: whether the daily routine should keep
firing when a skip entry is the only outcome available to it.

## 2026-10-01 — cloud shift, skipped

The fifteenth firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the fourteen firings before this one. So this entry
is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is also
what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-09-30. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, and nothing under `src/`, `tests/` or `FINDINGS/` was created or changed.
`git diff --stat da85a6b HEAD -- src tests` is empty. `FINDINGS/` still holds seven files, the newest
dated 2026-09-16. All fourteen commits between `da85a6b` and this one are skip commits authored by
Claude, checked with `git log --format='%an' da85a6b..HEAD`, which returns fourteen lines all reading
`Claude`, so no commit from Jack has landed and no answer to the five questions under "What's waiting
on Jack" arrived through the repository. The only files this shift writes are `TEST-LOG.md` and
`TEST-STATE.md`. No shift-open entry was written, because no shift was opened.

The stale-`main` mechanism recorded on 2026-09-28 did not hold this firing, after six firings in
which it did. The checkout arrived on branch `main` at `53d1a51`, the 2026-09-30 skip commit and the
tip of the remote, with the local `origin/main` ref already at the same commit and the working tree
clean — not a detached HEAD, and not a local `main` left behind at `e6b7200`, which is where
2026-09-25 through 2026-09-30 each found it. `git fetch origin main` was still run before comparing
to the remote and moved nothing. No `git checkout main` was needed. This is recorded as an
observation, not a fix: nothing in the repository changed to cause it, so a later cloud shift should
still expect either shape and fetch before it compares. `xvfb-run` is present at `/usr/bin/xvfb-run`
on this runner.

Fifteen firings have now produced fifteen skip entries and no test run, on 2026-09-17 through
2026-10-01. The last shift to run a suite was 7A on 2026-09-16, fifteen days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by eight days. Seven rows
are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A.
Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats this entry
until the local rows are run, week two is planned with cloud-capable rows in it, or the routine is
paused.

This firing sent no notification, on the condition the 2026-09-23 entry set and the 2026-09-29 and
2026-09-30 entries restated: nothing has changed, and a further week of silence does not fall due
until 2026-10-06. `origin/main` moved only by the single skip commit of 2026-09-30, no findings file
was added, and no answer to any of the five questions arrived, so the three notifications of
2026-09-21, 2026-09-22 and 2026-09-29 stand as the whole record of what has been asked. The next one
falls due on 2026-10-06 if the silence holds to then, and carries the same question: whether the
daily routine should keep firing when a skip entry is the only outcome available to it.

## 2026-10-02 — cloud shift, skipped

The sixteenth firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the fifteen firings before this one. So this entry
is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is also
what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-01. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All fifteen commits between `da85a6b` and this
one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD`, which
returns fifteen lines all reading `Claude`, so no commit from Jack has landed and no answer to the
five questions under "What's waiting on Jack" arrived through the repository. The only files this
shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written, because no
shift was opened.

The checkout arrived in a third shape, neither of the two recorded so far. It was a detached HEAD at
`c05ecba`, the 2026-10-01 skip commit and the tip of the remote, with local `main` and the
`origin/main` ref both one commit behind at `53d1a51` and the working tree clean. That is not the
clean-branch-at-the-tip shape of 2026-10-01, and not the stale-`main`-several-commits-behind shape of
2026-09-25 through 2026-09-30: the detached commit was ahead of the local branch, not behind it. The
cloud section's own instruction covered it without change — `git checkout main` then
`git pull --rebase origin main` fast-forwarded `main` from `53d1a51` to `c05ecba`, 97 insertions
across `TEST-LOG.md` and `TEST-STATE.md`, and left HEAD on `main` at the remote tip before anything
was written. This is recorded as an observation, not a fix: nothing in the repository changed to
cause it, so a later cloud shift should expect any of the three shapes, fetch before it compares, and
check it is on `main` before committing. `xvfb-run` is present at `/usr/bin/xvfb-run` on this runner.

Sixteen firings have now produced sixteen skip entries and no test run, on 2026-09-17 through
2026-10-02. The last shift to run a suite was 7A on 2026-09-16, sixteen days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by nine days. Seven rows
are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A.
Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats this entry
until the local rows are run, week two is planned with cloud-capable rows in it, or the routine is
paused.

This firing sent no notification, on the condition the 2026-09-23 entry set and the 2026-09-29,
2026-09-30 and 2026-10-01 entries restated: nothing has changed, and a further week of silence does
not fall due until 2026-10-06. `origin/main` moved only by the single skip commit of 2026-10-01, no
findings file was added, and no answer to any of the five questions arrived, so the three
notifications of 2026-09-21, 2026-09-22 and 2026-09-29 stand as the whole record of what has been
asked. The next one falls due on 2026-10-06 if the silence holds to then, and carries the same
question: whether the daily routine should keep firing when a skip entry is the only outcome
available to it.

## 2026-10-03 — cloud shift, skipped

The seventeenth firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the sixteen firings before this one. So this entry
is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is also
what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-02. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All sixteen commits between `da85a6b` and this
one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD`, which
returns sixteen lines all reading `Claude`, so no commit from Jack has landed and no answer to the
five questions under "What's waiting on Jack" arrived through the repository. The only files this
shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written, because no
shift was opened.

The checkout arrived in the third of the three recorded shapes, the one 2026-10-02 first saw, and
with a wider gap. It was a detached HEAD at `b41b2c5`, the 2026-10-02 skip commit and the tip of the
remote, with local `main` two commits behind at `53d1a51` and the working tree clean; the
`origin/main` ref was also at `53d1a51` until `git fetch origin main` advanced it to `b41b2c5`. The
detached commit was again ahead of the local branch rather than behind it, so the gap has grown from
one commit to two while the shape held. The cloud section's instruction covered it without change —
`git checkout main` then `git pull --rebase origin main` fast-forwarded `main` from `53d1a51` to
`b41b2c5`, 152 insertions across `TEST-LOG.md` and `TEST-STATE.md`, and left HEAD on `main` at the
remote tip before anything was written. This stays an observation, not a fix: nothing in the
repository changed to cause it, and the pattern suggests the stale local branch simply falls further
behind the longer the skips run, so a later cloud shift should still expect any of the three shapes,
fetch before it compares, and check it is on `main` before committing. `xvfb-run` is present at
`/usr/bin/xvfb-run` on this runner.

Seventeen firings have now produced seventeen skip entries and no test run, on 2026-09-17 through
2026-10-03. The last shift to run a suite was 7A on 2026-09-16, seventeen days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by ten days. Seven rows
are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A.
Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats this entry
until the local rows are run, week two is planned with cloud-capable rows in it, or the routine is
paused.

This firing sent no notification, on the condition the 2026-09-23 entry set and the 2026-09-29,
2026-09-30, 2026-10-01 and 2026-10-02 entries restated: nothing has changed, and a further week of
silence does not fall due until 2026-10-06, three days from now. `origin/main` moved only by the
single skip commit of 2026-10-02, no findings file was added, and no answer to any of the five
questions arrived, so the three notifications of 2026-09-21, 2026-09-22 and 2026-09-29 stand as the
whole record of what has been asked. The next one falls due on 2026-10-06 if the silence holds to
then, and carries the same question: whether the daily routine should keep firing when a skip entry
is the only outcome available to it.

## 2026-10-04 — cloud shift, skipped

The eighteenth firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the seventeen firings before this one. So this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which
is also what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a
row.

The checkout was read only, as on 2026-09-17 through 2026-10-03. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All seventeen commits between `da85a6b` and
this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD |
sort | uniq -c`, which returns the single line `17 Claude`, so no commit from Jack has landed and no
answer to the five questions under "What's waiting on Jack" arrived through the repository. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the third of the three recorded shapes for the third firing running, and
with the gap one commit wider again. It was a detached HEAD at `44bf539`, the 2026-10-03 skip commit
and the tip of the remote, with local `main` three commits behind at `53d1a51` and the working tree
clean; the `origin/main` ref was also at `53d1a51` until `git fetch origin main` advanced it to
`44bf539`. The gap between the detached HEAD and the local branch has now gone one, two, three
commits on 2026-10-02, 2026-10-03 and 2026-10-04, which is consistent with `main` and the
`origin/main` ref both being left at whatever the image was built with while the detached checkout
tracks the live tip. The cloud section's instruction covered it without change — `git checkout main`
then `git pull --rebase origin main` fast-forwarded `main` from `53d1a51` to `44bf539`, 206
insertions across `TEST-LOG.md` and `TEST-STATE.md`, and left HEAD on `main` at the remote tip
before anything was written. This stays an observation, not a fix. A later cloud shift should still
expect any of the three shapes, fetch before it compares, and check it is on `main` before
committing. `xvfb-run` is present at `/usr/bin/xvfb-run` on this runner.

Eighteen firings have now produced eighteen skip entries and no test run, on 2026-09-17 through
2026-10-04. The last shift to run a suite was 7A on 2026-09-16, eighteen days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by eleven days. Seven
rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A.
Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats this entry
until the local rows are run, week two is planned with cloud-capable rows in it, or the routine is
paused.

This firing sent no notification, on the condition the 2026-09-23 entry set and the 2026-09-29
through 2026-10-03 entries restated: nothing has changed, and a further week of silence does not
fall due until 2026-10-06, two days from now. `origin/main` moved only by the single skip commit of
2026-10-03, no findings file was added, and no answer to any of the five questions arrived, so the
three notifications of 2026-09-21, 2026-09-22 and 2026-09-29 stand as the whole record of what has
been asked. The next one falls due on 2026-10-06 if the silence holds to then, and carries the same
question: whether the daily routine should keep firing when a skip entry is the only outcome
available to it.

## 2026-10-05 — cloud shift, skipped

The nineteenth firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the eighteen firings before this one. So this entry
is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is also
what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-04. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All eighteen commits between `da85a6b` and
this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD |
sort | uniq -c`, which returns the single line `18 Claude`, so no commit from Jack has landed and no
answer to the five questions under "What's waiting on Jack" arrived through the repository. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the third of the three recorded shapes for the fourth firing running, and
with the gap one commit wider again. It was a detached HEAD at `9c6c2a1`, the 2026-10-04 skip commit
and the tip of the remote, with local `main` four commits behind at `53d1a51` and the working tree
clean; the `origin/main` ref was also at `53d1a51` until `git fetch origin main` advanced it to
`9c6c2a1`. The gap between the detached HEAD and the local branch has now gone one, two, three, four
commits on 2026-10-02 through 2026-10-05, while `main` and the `origin/main` ref have both stayed at
`53d1a51`, the commit of 2026-09-30, for all four — consistent with the image being built once on
2026-09-30 or soon after and the detached checkout tracking the live tip since. The cloud section's
instruction covered it without change — `git checkout main` then `git pull --rebase origin main`
fast-forwarded `main` from `53d1a51` to `9c6c2a1`, 262 insertions and 49 deletions across
`TEST-LOG.md` and `TEST-STATE.md`, and left HEAD on `main` at the remote tip before anything was
written. This stays an observation, not a fix. A later cloud shift should still expect any of the
three shapes, fetch before it compares, and check it is on `main` before committing. `xvfb-run` is
present at `/usr/bin/xvfb-run` on this runner.

Nineteen firings have now produced nineteen skip entries and no test run, on 2026-09-17 through
2026-10-05. The last shift to run a suite was 7A on 2026-09-16, nineteen days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by twelve days. Seven
rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A.
Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats this entry
until the local rows are run, week two is planned with cloud-capable rows in it, or the routine is
paused.

This firing sent no notification, on the condition the 2026-09-23 entry set and the 2026-09-29
through 2026-10-04 entries restated: nothing has changed, and a further week of silence does not
fall due until 2026-10-06, one day from now. `origin/main` moved only by the single skip commit of
2026-10-04, no findings file was added, and no answer to any of the five questions arrived, so the
three notifications of 2026-09-21, 2026-09-22 and 2026-09-29 stand as the whole record of what has
been asked. The next one falls due on 2026-10-06, which is the firing after this one if the silence
holds to then, and carries the same question: whether the daily routine should keep firing when a
skip entry is the only outcome available to it.

## 2026-10-06 — cloud shift, skipped

The twentieth firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the nineteen firings before this one. So this entry
is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is also
what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-05. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All nineteen commits between `da85a6b` and
this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD |
sort | uniq -c`, which returns the single line `19 Claude`, so no commit from Jack has landed and no
answer to the five questions under "What's waiting on Jack" arrived through the repository. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the third of the three recorded shapes for the fifth firing running, and
with the gap one commit wider again. It was a detached HEAD at `e13f69e`, the 2026-10-05 skip commit
and the tip of the remote, with local `main` five commits behind at `53d1a51` and the working tree
clean; the `origin/main` ref was also at `53d1a51` until `git fetch origin main` advanced it to
`e13f69e`. The gap between the detached HEAD and the local branch has now gone one, two, three,
four, five commits on 2026-10-02 through 2026-10-06, while `main` and the `origin/main` ref have both
stayed at `53d1a51`, the commit of 2026-09-30, for all five — consistent with the image being built
once on 2026-09-30 or soon after and the detached checkout tracking the live tip since, and the gap
widening by exactly one commit a day is what that reading predicts. The cloud section's instruction
covered it without change — `git checkout main` then `git pull --rebase origin main` fast-forwarded
`main` from `53d1a51` to `e13f69e`, 317 insertions and 49 deletions across `TEST-LOG.md` and
`TEST-STATE.md`, and left HEAD on `main` at the remote tip before anything was written. This stays an
observation, not a fix. A later cloud shift should still expect any of the three shapes, fetch before
it compares, and check it is on `main` before committing. `xvfb-run` is present at
`/usr/bin/xvfb-run` on this runner.

Twenty firings have now produced twenty skip entries and no test run, on 2026-09-17 through
2026-10-06. The last shift to run a suite was 7A on 2026-09-16, twenty days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by thirteen days and have
run for longer than week one itself. Seven rows are outstanding and all seven are local: 1B, 3B, 4B,
5A, 5B, 6A, 7B and the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so
every firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent one notification, the fourth, on the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-05 entries restated: a further week of silence after the notification of
2026-09-29 falls due today, and nothing has changed. `origin/main` moved only by the single skip
commit of 2026-10-05, no findings file was added, and no answer to any of the five questions
arrived. The notification carries the same question as the three before it, on 2026-09-21,
2026-09-22 and 2026-09-29: whether the daily routine should keep firing when a skip entry is the
only outcome available to it. If the silence holds, the next one falls due on 2026-10-13, a week
from today, on the same condition.

## 2026-10-07 — cloud shift, skipped

The twenty-first firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the twenty firings before this one. So this entry is
the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is also
what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-06. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All twenty commits between `da85a6b` and this
one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD | sort |
uniq -c`, which returns the single line `20 Claude`, so no commit from Jack has landed and no answer
to the five questions under "What's waiting on Jack" arrived through the repository. The only files
this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written, because no
shift was opened.

The checkout arrived in the first of the three recorded shapes, for the first time since 2026-10-01,
and the gap of the previous five firings was gone. HEAD was on branch `main` at `47e35c6`, the
2026-10-06 skip commit and the tip of the remote, with a clean working tree and the `origin/main` ref
already at `47e35c6` before `git fetch origin main` was run, which moved nothing. No `git checkout
main` and no `git pull --rebase origin main` were needed before writing, the first firing since
2026-10-01 for which that was true. The detached-HEAD gap of 2026-10-02 through 2026-10-06 — one,
two, three, four, five commits, while `main` and the `origin/main` ref both stayed at `53d1a51` —
has therefore reset to zero rather than widening to six, which is what rebuilding the image on or
after 2026-10-06 would produce and is consistent with the reading the 2026-10-06 entry gave that gap.
A later cloud shift should still expect any of the three shapes, fetch before it compares, and check
it is on `main` before committing, since one firing in the clean shape does not retire the other two.
`xvfb-run` is present at `/usr/bin/xvfb-run` on this runner.

Twenty-one firings have now produced twenty-one skip entries and no test run, on 2026-09-17 through
2026-10-07. The last shift to run a suite was 7A on 2026-09-16, twenty-one days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by fourteen days and have
run for twice as long as week one itself. Seven rows are outstanding and all seven are local: 1B, 3B,
4B, 5A, 5B, 6A, 7B and the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row,
so every firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-06 entries restated calls for: the fourth notification went on 2026-10-06
and the next falls due on 2026-10-13, a week after it, so a firing on 2026-10-07 is inside that week
and stays quiet. Four notifications have carried the question of whether the daily routine should
keep firing when a skip entry is the only outcome available to it, on 2026-09-21, 2026-09-22,
2026-09-29 and 2026-10-06, and none has been answered. If the silence holds, the fifth falls due on
2026-10-13 on the same condition.

## 2026-10-08 — cloud shift, skipped

The twenty-second firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the twenty-one firings before this one. So this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is
also what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-07. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All twenty-one commits between `da85a6b` and
this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD |
sort | uniq -c`, which returns the single line `21 Claude`, so no commit from Jack has landed and no
answer to the five questions under "What's waiting on Jack" arrived through the repository. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the third of the three recorded shapes, the one 2026-10-02 through 2026-10-06
found, after 2026-10-07 found the first. HEAD was detached from `refs/heads/main` at `d520277`, the
2026-10-07 skip commit and the tip of the remote, with a clean working tree, while branch `main` sat
one commit behind at `47e35c6`; the `origin/main` ref was also at `47e35c6` before `git fetch origin
main`, which moved it to `d520277`. `git checkout main` and `git pull --rebase origin main` were both
needed before writing, the pull fast-forwarding `main` by the one commit, so the gap this firing
found was one rather than the zero of 2026-10-07 or the five of 2026-10-06. That pattern — a reset to
zero on 2026-10-07 and a gap of one on 2026-10-08 — fits the image being rebuilt from the remote tip
at some point and the detached HEAD then advancing one commit per firing while `main` lags, which is
how 2026-10-02 began; a later cloud shift should expect any of the three shapes, fetch before it
compares, and check it is on `main` before committing. `xvfb-run` is present at `/usr/bin/xvfb-run`
on this runner.

Twenty-two firings have now produced twenty-two skip entries and no test run, on 2026-09-17 through
2026-10-08. The last shift to run a suite was 7A on 2026-09-16, twenty-two days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by fifteen days. Seven
rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake half of 7A.
Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats this entry
until the local rows are run, week two is planned with cloud-capable rows in it, or the routine is
paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-07 entries restated calls for: the fourth notification went on 2026-10-06
and the next falls due on 2026-10-13, a week after it, so a firing on 2026-10-08 is inside that week
and stays quiet. Four notifications have carried the question of whether the daily routine should
keep firing when a skip entry is the only outcome available to it, on 2026-09-21, 2026-09-22,
2026-09-29 and 2026-10-06, and none has been answered. If the silence holds, the fifth falls due on
2026-10-13 on the same condition, five firings from now.

## 2026-10-09 — cloud shift, skipped

The twenty-third firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the twenty-two firings before this one. So this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is
also what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-08. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All twenty-two commits between `da85a6b` and
this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD |
sort | uniq -c`, which returns the single line `22 Claude`, so no commit from Jack has landed and no
answer to the five questions under "What's waiting on Jack" arrived through the repository. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the third of the three recorded shapes, the one 2026-10-02 through 2026-10-06
and 2026-10-08 found. HEAD was detached from `refs/heads/main` at `f25fef0`, the 2026-10-08 skip
commit and the tip of the remote, with a clean working tree, while branch `main` sat two commits
behind at `47e35c6`; the `origin/main` ref was also at `47e35c6` before `git fetch origin main`,
which moved it to `f25fef0`. `git checkout main` and `git pull --rebase origin main` were both needed
before writing, the pull fast-forwarding `main` by the two commits it lagged, so the gap this firing
found was two against the one of 2026-10-08 and the zero of 2026-10-07. The gap growing by one a day
from the 2026-10-07 reset fits the reading the 2026-10-08 entry offered: the image is rebuilt from
the remote tip at some point and the detached HEAD then advances one commit per firing while `main`
stays where the image left it. On that reading a firing on 2026-10-10 would find a gap of three, so a
later cloud shift should still expect any of the three shapes, fetch before it compares, and check it
is on `main` before committing. `xvfb-run` is present at `/usr/bin/xvfb-run` on this runner.

Twenty-three firings have now produced twenty-three skip entries and no test run, on 2026-09-17
through 2026-10-09. The last shift to run a suite was 7A on 2026-09-16, twenty-three days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by sixteen
days. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake
half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats
this entry until the local rows are run, week two is planned with cloud-capable rows in it, or the
routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-08 entries restated calls for: the fourth notification went on 2026-10-06
and the next falls due on 2026-10-13, a week after it, so a firing on 2026-10-09 is inside that week
and stays quiet. Four notifications have carried the question of whether the daily routine should
keep firing when a skip entry is the only outcome available to it, on 2026-09-21, 2026-09-22,
2026-09-29 and 2026-10-06, and none has been answered. If the silence holds, the fifth falls due on
2026-10-13 on the same condition, four firings from now.

## 2026-10-10 — cloud shift, skipped

The twenty-fourth firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the twenty-three firings before this one. So this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is
also what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-09. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All twenty-three commits between `da85a6b` and
this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD |
sort | uniq -c`, which returns the single line `23 Claude`, so no commit from Jack has landed and no
answer to the five questions under "What's waiting on Jack" arrived through the repository. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the third of the three recorded shapes, the one 2026-10-02 through 2026-10-06,
2026-10-08 and 2026-10-09 found. HEAD was detached from `refs/heads/main` at `c1f8631`, the
2026-10-09 skip commit and the tip of the remote, with a clean working tree, while branch `main` sat
three commits behind at `47e35c6`; the `origin/main` ref was also at `47e35c6` before `git fetch
origin main`, which moved it to `c1f8631`. `git checkout main` and `git pull --rebase origin main`
were both needed before writing, the pull fast-forwarding `main` by the three commits it lagged, so
the gap this firing found was three against the two of 2026-10-09, the one of 2026-10-08 and the zero
of 2026-10-07. Three is exactly what the 2026-10-09 entry predicted for a firing on 2026-10-10, which
is the first time the gap reading has been tested forward and held: the image appears to have been
built from the remote tip on 2026-10-07 and the detached HEAD then advances one commit per firing
while `main` stays at the commit the image left it on, `47e35c6`. On that reading a firing on
2026-10-11 would find a gap of four, but a rebuilt image would reset it to zero, so a later cloud
shift should still expect any of the three shapes, fetch before it compares, and check it is on
`main` before committing. `xvfb-run` is present at `/usr/bin/xvfb-run` on this runner.

Twenty-four firings have now produced twenty-four skip entries and no test run, on 2026-09-17
through 2026-10-10. The last shift to run a suite was 7A on 2026-09-16, twenty-four days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by seventeen
days. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake
half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats
this entry until the local rows are run, week two is planned with cloud-capable rows in it, or the
routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-09 entries restated calls for: the fourth notification went on 2026-10-06
and the next falls due on 2026-10-13, a week after it, so a firing on 2026-10-10 is inside that week
and stays quiet. Four notifications have carried the question of whether the daily routine should
keep firing when a skip entry is the only outcome available to it, on 2026-09-21, 2026-09-22,
2026-09-29 and 2026-10-06, and none has been answered. If the silence holds, the fifth falls due on
2026-10-13 on the same condition, three firings from now.

## 2026-10-11 — cloud shift, skipped

The twenty-fifth firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the twenty-four firings before this one. So this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is
also what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-10. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All twenty-four commits between `da85a6b` and
this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD |
sort | uniq -c`, which returns the single line `24 Claude`, so no commit from Jack has landed and no
answer to the five questions under "What's waiting on Jack" arrived through the repository. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the third of the three recorded shapes, the one 2026-10-02 through 2026-10-06
and 2026-10-08 through 2026-10-10 found. HEAD was detached from `refs/heads/main` at `3b77fa2`, the
2026-10-10 skip commit and the tip of the remote, with a clean working tree, while branch `main` sat
four commits behind at `47e35c6`; the `origin/main` ref was also at `47e35c6` before `git fetch
origin main`, which moved it to `3b77fa2`. `git checkout main` and `git pull --rebase origin main`
were both needed before writing, the pull fast-forwarding `main` by the four commits it lagged, so
the gap this firing found was four against the three of 2026-10-10, the two of 2026-10-09, the one of
2026-10-08 and the zero of 2026-10-07. Four is exactly what the 2026-10-10 entry predicted for a
firing on 2026-10-11, the second consecutive date on which the gap reading has been tested forward
and held: the image appears to have been built from the remote tip on 2026-10-07 and the detached
HEAD then advances one commit per firing while `main` stays at `47e35c6`, the commit the image left
it on. On that reading a firing on 2026-10-12 would find a gap of five, but a rebuilt image would
reset it to zero, so a later cloud shift should still expect any of the three shapes, fetch before it
compares, and check it is on `main` before committing. `xvfb-run` is present at `/usr/bin/xvfb-run`
on this runner.

Twenty-five firings have now produced twenty-five skip entries and no test run, on 2026-09-17
through 2026-10-11. The last shift to run a suite was 7A on 2026-09-16, twenty-five days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by eighteen
days. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake
half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats
this entry until the local rows are run, week two is planned with cloud-capable rows in it, or the
routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-10 entries restated calls for: the fourth notification went on 2026-10-06
and the next falls due on 2026-10-13, a week after it, so a firing on 2026-10-11 is inside that week
and stays quiet. Four notifications have carried the question of whether the daily routine should
keep firing when a skip entry is the only outcome available to it, on 2026-09-21, 2026-09-22,
2026-09-29 and 2026-10-06, and none has been answered. If the silence holds, the fifth falls due on
2026-10-13 on the same condition, two firings from now.

## 2026-10-12 — cloud shift, skipped

The twenty-sixth firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the twenty-five firings before this one. So this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is
also what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-11. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All twenty-five commits between `da85a6b` and
this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD |
sort | uniq -c`, which returns the single line `25 Claude`. This firing also checked the two
repository channels outside the commit history that an answer could have arrived through, which no
earlier firing had checked: the repository has zero issues, open or closed, and zero pull requests,
open, closed or merged. So no answer to the five questions under "What's waiting on Jack" has
arrived through the repository by any route. The only files this shift writes are `TEST-LOG.md` and
`TEST-STATE.md`. No shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, the one 2026-10-02 through 2026-10-06
and 2026-10-08 through 2026-10-11 found. HEAD was detached from `refs/heads/main` at `d9168d6`, the
2026-10-11 skip commit and the tip of the remote, with a clean working tree, while branch `main` sat
five commits behind at `47e35c6`; the `origin/main` ref was also at `47e35c6` before `git fetch
origin main`, which moved it to `d9168d6`. `git checkout main` and `git pull --rebase origin main`
were both needed before writing, the pull fast-forwarding `main` by the five commits it lagged, so
the gap this firing found was five against the four of 2026-10-11, the three of 2026-10-10, the two
of 2026-10-09, the one of 2026-10-08 and the zero of 2026-10-07. Five is exactly what the 2026-10-11
entry predicted for a firing on 2026-10-12, the third consecutive date on which the gap reading has
been tested forward and held: the image appears to have been built from the remote tip on 2026-10-07
and the detached HEAD then advances one commit per firing while `main` stays at `47e35c6`, the commit
the image left it on. On that reading a firing on 2026-10-13 would find a gap of six, but a rebuilt
image would reset it to zero, so a later cloud shift should still expect any of the three shapes,
fetch before it compares, and check it is on `main` before committing. `xvfb-run` is present at
`/usr/bin/xvfb-run` on this runner.

Twenty-six firings have now produced twenty-six skip entries and no test run, on 2026-09-17 through
2026-10-12. The last shift to run a suite was 7A on 2026-09-16, twenty-six days ago, and the
week-one workbook ended that same day, so the skips now outlast the week they follow by nineteen
days. Seven rows are outstanding and all seven are local: 1B, 3B, 4B, 5A, 5B, 6A, 7B and the flake
half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats
this entry until the local rows are run, week two is planned with cloud-capable rows in it, or the
routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-11 entries restated calls for: the fourth notification went on 2026-10-06
and the next falls due on 2026-10-13, a week after it, so a firing on 2026-10-12 is inside that week
by one day and stays quiet. Four notifications have carried the question of whether the daily routine
should keep firing when a skip entry is the only outcome available to it, on 2026-09-21, 2026-09-22,
2026-09-29 and 2026-10-06, and none has been answered. If the silence holds, the fifth falls due on
2026-10-13 on the same condition, the next firing after this one.

## 2026-10-13 — cloud shift, skipped

The twenty-seventh firing in a row to take no row and run no suite. `TEST-STATE.md` named 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local — it drives the built app and records
durations — so the cloud section's shift-selection rule sent this firing to the earliest
cloud-capable workbook row not yet done. There is none. `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done, 2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through
2026-09-16, and its table has not changed since `da85a6b`: `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md` is empty, as it was on each of the twenty-six firings before this one. So this
entry is the skip entry the cloud section calls for, naming 1B as the local row that blocks, which is
also what "What's next" in `TEST-STATE.md` instructed this firing to do rather than improvise a row.

The checkout was read only, as on 2026-09-17 through 2026-10-12. `npm install` was not run,
`node_modules/` does not exist, `npm run build` was not run, no suite ran, `test-results/` was never
created and does not exist, `out/` does not exist, and nothing under `src/`, `tests/` or `FINDINGS/`
was created or changed. `git diff --stat da85a6b HEAD -- src tests FINDINGS` is empty. `FINDINGS/`
still holds seven files, the newest dated 2026-09-16. All twenty-six commits between `da85a6b` and
this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD |
sort | uniq -c`, which returns the single line `26 Claude`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed, and
zero pull requests, open, closed or merged. So no answer to the five questions under "What's waiting
on Jack" has arrived through the repository by any route, on either of the two dates that check has
been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open
entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, the one 2026-10-02 through 2026-10-06
and 2026-10-08 through 2026-10-12 found. HEAD was detached from `refs/heads/main` at `c757fc1`, the
2026-10-12 skip commit and the tip of the remote, with a clean working tree, while branch `main` sat
six commits behind at `47e35c6`; the `origin/main` ref was also at `47e35c6` before `git fetch origin
main`, which moved it to `c757fc1`. `git checkout main` and `git pull --rebase origin main` were both
needed before writing, the pull fast-forwarding `main` by the six commits it lagged and touching only
`TEST-LOG.md` and `TEST-STATE.md`, so the gap this firing found was six against the five of
2026-10-12, the four of 2026-10-11, the three of 2026-10-10, the two of 2026-10-09, the one of
2026-10-08 and the zero of 2026-10-07. Six is exactly what the 2026-10-12 entry predicted for a
firing on 2026-10-13, the fourth consecutive date on which the gap reading has been tested forward
and held: the image appears to have been built from the remote tip on 2026-10-07 and the detached
HEAD then advances one commit per firing while `main` stays at `47e35c6`, the commit the image left
it on. On that reading a firing on 2026-10-14 would find a gap of seven, but a rebuilt image would
reset it to zero, so a later cloud shift should still expect any of the three shapes, fetch before it
compares, and check it is on `main` before committing. `xvfb-run` is present at `/usr/bin/xvfb-run`
on this runner.

Twenty-seven firings have now produced twenty-seven skip entries and no test run, on 2026-09-17
through 2026-10-13. The last shift to run a suite was 7A on 2026-09-16, twenty-seven days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by twenty
days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with
the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from
here repeats this entry until the local rows are run, week two is planned with cloud-capable rows in
it, or the routine is paused.

This firing sent the fifth notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-12 entries restated calls for: the fourth went on 2026-10-06 and a week of
silence after it falls due today, so 2026-10-13 is the first firing outside that week. The five
notifications, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06 and 2026-10-13, have all carried the
same question, whether the daily routine should keep firing when a skip entry is the only outcome
available to it, and the first four were not answered. If the silence holds, the sixth falls due on
2026-10-20 on the same condition.

## 2026-10-14 — cloud shift, skipped

The twenty-eighth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all twenty-seven commits from `da85a6b`
to this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD
| sort | uniq -c`, which returns the single line `27 Claude`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the three dates that
check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, the one 2026-10-02 through
2026-10-06 and 2026-10-08 through 2026-10-13 found. HEAD was detached from `refs/heads/main` at
`87351d9`, the 2026-10-13 skip commit and the tip of the remote, with a clean working tree, while
branch `main` sat seven commits behind at `47e35c6`; the `origin/main` ref was also at `47e35c6`
before `git fetch origin main`, which moved it to `87351d9`. `git checkout main` and `git pull
--rebase origin main` were both needed before writing, the pull fast-forwarding `main` by the seven
commits it lagged and touching only `TEST-LOG.md` and `TEST-STATE.md`, so the gap this firing found
was seven against the six of 2026-10-13, the five of 2026-10-12, the four of 2026-10-11, the three
of 2026-10-10, the two of 2026-10-09, the one of 2026-10-08 and the zero of 2026-10-07. Seven is
exactly what the 2026-10-13 entry predicted for a firing on 2026-10-14, the fifth consecutive date
on which the gap reading has been tested forward and held: the image appears to have been built
from the remote tip on 2026-10-07 and the detached HEAD then advances one commit per firing while
`main` stays at `47e35c6`, the commit the image left it on. On that reading a firing on 2026-10-15
would find a gap of eight, but a rebuilt image would reset it to zero, so a later cloud shift
should still expect any of the three shapes, fetch before it compares, and check it is on `main`
before committing. `xvfb-run` is present at `/usr/bin/xvfb-run` on this runner.

Twenty-eight firings have now produced twenty-eight skip entries and no test run, on 2026-09-17
through 2026-10-14. The last shift to run a suite was 7A on 2026-09-16, twenty-eight days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
twenty-one days, three weeks to the day. Seven rows are outstanding and all seven are local — 1B,
3B, 4B, 5A, 5B, 6A, 7B — along with the flake half of 7A. Nothing a cloud runner can do adds a
cloud-capable row, so every firing from here repeats this entry until the local rows are run, week
two is planned with cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-13 entries restated calls for: the fifth went on 2026-10-13 and a week
of silence after it falls due on 2026-10-20, so a firing before that date with nothing changed
sends none and the count stays at five. The five, on 2026-09-21, 2026-09-22, 2026-09-29,
2026-10-06 and 2026-10-13, have all carried the same question, whether the daily routine should
keep firing when a skip entry is the only outcome available to it, and none has been answered. If
the silence holds, the sixth falls due on 2026-10-20 on the same condition.

## 2026-10-15 — cloud shift, skipped

The twenty-ninth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all twenty-eight commits from `da85a6b`
to this one are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD
| sort | uniq -c`, which returns the single line `28 Claude`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the four dates that
check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The checkout arrived in the first of the three recorded shapes, the one 2026-10-01 and 2026-10-07
found, and not the third shape the eleven firings before this one found. HEAD was on branch `main`
at `8ec562f`, the 2026-10-14 skip commit and the tip of the remote, with a clean working tree and a
gap of zero; the `origin/main` ref was already at `8ec562f` before `git fetch origin main`, which
moved nothing. Neither `git checkout main` nor a pull was needed before writing. The gap of eight
the 2026-10-14 entry predicted for this date did not appear, so the reading that had held forward on
five consecutive dates — the image built from the remote tip on 2026-10-07, the detached HEAD
advancing one commit per firing while `main` stayed at `47e35c6` — ended here, by the one mechanism
that entry named as able to end it: the image appears to have been rebuilt, which reset the gap to
zero exactly as it did on 2026-10-07 after the detached run of 2026-09-25 through 2026-09-30. On
that reading a firing on 2026-10-16 would find either a gap of one, if the pattern after a rebuild
repeats what 2026-10-08 found, or another zero if the image is rebuilt again, so the gap is worth
reading forward but a later cloud shift should still expect any of the three shapes, fetch before it
compares, and check it is on `main` before committing. `xvfb-run` is present at `/usr/bin/xvfb-run`
on this runner. No install, no build and no suite was run; the checkout was read only apart from the
two files above.

Twenty-nine firings have now produced twenty-nine skip entries and no test run, on 2026-09-17
through 2026-10-15. The last shift to run a suite was 7A on 2026-09-16, twenty-nine days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
twenty-two days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B —
along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-14 entries restated calls for: the fifth went on 2026-10-13 and a week of
silence after it falls due on 2026-10-20, so a firing before that date with nothing changed sends
none and the count stays at five. The five, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06 and
2026-10-13, have all carried the same question, whether the daily routine should keep firing when a
skip entry is the only outcome available to it, and none has been answered. The changed checkout
shape is not a change in that sense — it is a fact about the runner image, not about the work
queued — so it does not bring the sixth notification forward. If the silence holds, the sixth falls
due on 2026-10-20 on the same condition.

## 2026-10-16 — cloud shift, skipped

The thirtieth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all twenty-nine commits from `da85a6b` to
the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `29 Claude`. This firing repeated the
two repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the five dates that
check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, which is the first of the two
outcomes the 2026-10-15 entry named as possible for this date. HEAD was detached at `1b82dbc`, the
2026-10-15 skip commit and the tip of the remote, with a clean working tree; branch `main` was one
commit behind it at `8ec562f`, and the `origin/main` ref was at `8ec562f` too until `git fetch
origin main` moved it `8ec562f..1b82dbc`. So the gap was one, not the zero a second rebuild would
have given, and `git checkout main` followed by `git pull --rebase origin main` was needed to
fast-forward `main` to `1b82dbc` before anything was written. That is the same shape 2026-10-08
found one day after the 2026-10-07 reset, so the post-rebuild pattern the 2026-10-15 entry described
appears to have repeated: an image built from the remote tip, then a detached HEAD advancing one
commit per firing while `main` stays where the image left it. On that reading a firing on 2026-10-17
would find a gap of two, and the gap would grow by one per firing until the image is rebuilt again;
this is a reading of two post-rebuild dates rather than a settled fact, so a later cloud shift should
still expect any of the three shapes, fetch before it compares, and check it is on `main` before
committing. `xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No install, no build and no
suite was run; the checkout was read only apart from the two files above.

Thirty firings have now produced thirty skip entries and no test run, on 2026-09-17 through
2026-10-16. The last shift to run a suite was 7A on 2026-09-16, thirty days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by twenty-three days.
Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with the
flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from here
repeats this entry until the local rows are run, week two is planned with cloud-capable rows in it,
or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-15 entries restated calls for: the fifth went on 2026-10-13 and a week of
silence after it falls due on 2026-10-20, so a firing before that date with nothing changed sends
none and the count stays at five. The five, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06 and
2026-10-13, have all carried the same question, whether the daily routine should keep firing when a
skip entry is the only outcome available to it, and none has been answered. The checkout shape
returning to the third of the three is not a change in that sense — it is a fact about the runner
image, not about the work queued — so it does not bring the sixth notification forward. If the
silence holds, the sixth falls due on 2026-10-20 on the same condition.

## 2026-10-17 — cloud shift, skipped

The thirty-first consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all thirty commits from `da85a6b` to the
checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `30 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the six dates that
check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, with a gap of two, which is exactly
what the 2026-10-16 entry predicted for this date. HEAD was detached from `refs/heads/main` at
`f03ddcf`, the 2026-10-16 skip commit and the tip of the remote, with a clean working tree; branch
`main` sat two commits behind at `8ec562f`, and the `origin/main` ref was at `8ec562f` too until
`git fetch origin main` moved it `8ec562f..f03ddcf`. `git checkout main` and `git pull --rebase
origin main` were both needed before writing, the pull fast-forwarding `main` by the two commits it
lagged and touching only `TEST-LOG.md` and `TEST-STATE.md`. So the post-rebuild reading has now held
forward on two consecutive dates — zero on 2026-10-15 when the image was rebuilt, one on 2026-10-16,
two here — and matches the shape of the earlier run after the 2026-10-07 rebuild, where the gap grew
by one per firing to seven. On that reading a firing on 2026-10-18 would find a gap of three, and the
gap would keep growing by one per firing until the image is rebuilt again, which resets it to zero;
a later cloud shift should still expect any of the three shapes, fetch before it compares, and check
it is on `main` before committing. `xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No
install, no build and no suite was run; the checkout was read only apart from the two files above.

Thirty-one firings have now produced thirty-one skip entries and no test run, on 2026-09-17 through
2026-10-17. The last shift to run a suite was 7A on 2026-09-16, thirty-one days ago, and the
week-one workbook ended that same day, so the skips now outlast the week they follow by twenty-four
days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with
the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from
here repeats this entry until the local rows are run, week two is planned with cloud-capable rows in
it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-16 entries restated calls for: the fifth went on 2026-10-13 and a week of
silence after it falls due on 2026-10-20, three days after this firing, so a firing before that date
with nothing changed sends none and the count stays at five. The five, on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06 and 2026-10-13, have all carried the same question, whether the daily routine
should keep firing when a skip entry is the only outcome available to it, and none has been answered.
The gap of two is not a change in that sense — it is a fact about the runner image, not about the
work queued, and it is the predicted value rather than a new shape — so it does not bring the sixth
notification forward. If the silence holds, the sixth falls due on 2026-10-20 on the same condition,
and a firing on that date or after it should send it.

## 2026-10-18 — cloud shift, skipped

The thirty-second consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all thirty-one commits from `da85a6b` to
the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `31 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the seven dates that
check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, with a gap of three, which is
exactly what the 2026-10-17 entry predicted for this date. HEAD was detached from
`refs/heads/main` at `1e55377`, the 2026-10-17 skip commit and the tip of the remote, with a clean
working tree; branch `main` sat three commits behind at `8ec562f`, and the `origin/main` ref was at
`8ec562f` too until `git fetch origin main` moved it `8ec562f..1e55377`. `git checkout main` and
`git pull --rebase origin main` were both needed before writing, the pull fast-forwarding `main` by
the three commits it lagged and touching only `TEST-LOG.md` and `TEST-STATE.md`. So the post-rebuild
reading has now held forward on three consecutive dates — zero on 2026-10-15 when the image was
rebuilt, one on 2026-10-16, two on 2026-10-17, three here — and the growth of one per firing has now
been predicted in advance and confirmed twice running, which is the same shape the run after the
2026-10-07 rebuild took to seven. On that reading a firing on 2026-10-19 would find a gap of four,
and the gap would keep growing by one per firing until the image is rebuilt again, which resets it
to zero; a later cloud shift should still expect any of the three shapes, fetch before it compares,
and check it is on `main` before committing. `xvfb-run` is present at `/usr/bin/xvfb-run` on this
runner. No install, no build and no suite was run; the checkout was read only apart from the two
files above.

Thirty-two firings have now produced thirty-two skip entries and no test run, on 2026-09-17 through
2026-10-18. The last shift to run a suite was 7A on 2026-09-16, thirty-two days ago, and the
week-one workbook ended that same day, so the skips now outlast the week they follow by twenty-five
days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with
the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from
here repeats this entry until the local rows are run, week two is planned with cloud-capable rows in
it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-17 entries restated calls for: the fifth went on 2026-10-13 and a week of
silence after it falls due on 2026-10-20, two days after this firing, so a firing before that date
with nothing changed sends none and the count stays at five. The five, on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06 and 2026-10-13, have all carried the same question, whether the daily routine
should keep firing when a skip entry is the only outcome available to it, and none has been answered.
The gap of three is not a change in that sense — it is a fact about the runner image, not about the
work queued, and it is the predicted value rather than a new shape — so it does not bring the sixth
notification forward. If the silence holds, the sixth falls due on 2026-10-20 on the same condition,
and a firing on that date or after it should send it.

## 2026-10-19 — cloud shift, skipped

The thirty-third consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all thirty-two commits from `da85a6b` to
the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `32 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the eight dates that
check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, with a gap of four, which is
exactly what the 2026-10-18 entry predicted for this date. HEAD was detached from
`refs/heads/main` at `d6188a4`, the 2026-10-18 skip commit and the tip of the remote, with a clean
working tree; branch `main` sat four commits behind at `8ec562f`, the 2026-10-14 skip commit, and
the `origin/main` ref was at `8ec562f` too until `git fetch origin main` moved it `8ec562f..d6188a4`.
`git checkout main` and `git pull --rebase origin main` were both needed before writing, the pull
fast-forwarding `main` by the four commits it lagged and touching only `TEST-LOG.md` and
`TEST-STATE.md`. So the post-rebuild reading has now held forward on four consecutive dates — zero
on 2026-10-15 when the image was rebuilt, one on 2026-10-16, two on 2026-10-17, three on 2026-10-18,
four here — and the growth of one per firing has now been predicted in advance and confirmed three
times running, one more than the run after the 2026-10-07 rebuild managed before it reached seven.
On that reading a firing on 2026-10-20 would find a gap of five, and the gap would keep growing by
one per firing until the image is rebuilt again, which resets it to zero; a later cloud shift should
still expect any of the three shapes, fetch before it compares, and check it is on `main` before
committing. `xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No install, no build and no
suite was run; the checkout was read only apart from the two files above.

Thirty-three firings have now produced thirty-three skip entries and no test run, on 2026-09-17
through 2026-10-19. The last shift to run a suite was 7A on 2026-09-16, thirty-three days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
twenty-six days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B —
along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-18 entries restated calls for: the fifth went on 2026-10-13 and a week of
silence after it falls due on 2026-10-20, one day after this firing, so a firing before that date
with nothing changed sends none and the count stays at five. The five, on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06 and 2026-10-13, have all carried the same question, whether the daily routine
should keep firing when a skip entry is the only outcome available to it, and none has been answered.
The gap of four is not a change in that sense — it is a fact about the runner image, not about the
work queued, and it is the predicted value rather than a new shape — so it does not bring the sixth
notification forward. The next firing is the first that can send it: if the silence holds, the sixth
falls due on 2026-10-20 on the same condition, and a firing on that date or after it should send it.

## 2026-10-20 — cloud shift, skipped

The thirty-fourth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all thirty-three commits from `da85a6b`
to the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `33 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the nine dates that
check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The checkout arrived in the first of the three recorded shapes, not the third: branch `main` was
checked out at `dfde4fa`, the 2026-10-19 skip commit and the tip of the remote, with a clean working
tree and a gap of zero. Neither `git checkout main` nor a fast-forward was needed before writing;
`git fetch origin main` moved nothing and `git pull --rebase origin main` reported `Already up to
date.`. So the gap of five that the 2026-10-19 entry predicted for this date was not found, and the
growth of one per firing has been broken by a rebuild for the second time — the first reset was
2026-10-15 after the run to seven that began 2026-10-08, this is the second after a run to four, and
on both occasions the reset was to zero and arrived without warning. The reading that survives both
resets is narrower than the one the last four entries carried forward: the gap grows by one per
firing while the image stands, and a rebuild returns it to zero on a date no firing has been able to
predict. A later cloud shift should still expect any of the three shapes, fetch before it compares,
and check it is on `main` before committing, rather than rely on an extrapolated gap. `xvfb-run` is
present at `/usr/bin/xvfb-run` on this runner. No install, no build and no suite was run; the
checkout was read only apart from the two files above.

Thirty-four firings have now produced thirty-four skip entries and no test run, on 2026-09-17
through 2026-10-20. The last shift to run a suite was 7A on 2026-09-16, thirty-four days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
twenty-seven days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B —
along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent the sixth notification, which is what the condition the 2026-09-23 entry set and
the 2026-09-29 through 2026-10-19 entries restated calls for: the fifth went on 2026-10-13, a week
of silence after it falls due today, and this is the first firing on or after that date. The six, on
2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13 and 2026-10-20, have all carried the same
question, whether the daily routine should keep firing when a skip entry is the only outcome
available to it, and the first five have gone unanswered. On the same condition the seventh falls due
on 2026-10-27 if the silence holds; a firing before that date with nothing changed sends none and the
count stays at six. The absence of the predicted gap is not a change in that sense either — it is a
fact about the runner image, not about the work queued — so it would not have brought the seventh
forward had the sixth not already been due.

## 2026-10-21 — cloud shift, skipped

The thirty-fifth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all thirty-four commits from `da85a6b`
to the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `34 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the ten dates that
check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The checkout arrived in the first of the three recorded shapes for the second firing running:
branch `main` was checked out at `2822516`, the 2026-10-20 skip commit and the tip of the remote,
with a clean working tree and a gap of zero. Neither `git checkout main` nor a fast-forward was
needed before writing; `git fetch origin main` moved nothing and `git pull --rebase origin main`
reported `Already up to date.`. The 2026-10-20 entry declined to predict a gap for this date, and
the gap found is zero, so the reading that entry settled on is unchanged rather than confirmed: the
gap grows by one per firing while the image stands, and a rebuild returns it to zero on a date no
firing has been able to predict. Two consecutive zeroes are consistent with an image rebuilt on or
after 2026-10-20 and not yet aged, which is what the second reset of 2026-10-20 implies, but one
repeat is not enough to say the growth has stopped. A later cloud shift should still expect any of
the three shapes, fetch before it compares, and check it is on `main` before committing, rather
than rely on an extrapolated gap. `xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No
install, no build and no suite was run; the checkout was read only apart from the two files above.

Thirty-five firings have now produced thirty-five skip entries and no test run, on 2026-09-17
through 2026-10-21. The last shift to run a suite was 7A on 2026-09-16, thirty-five days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
twenty-eight days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B —
along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-20 entries restated calls for: the sixth went on 2026-10-20, a week of
silence after it falls due on 2026-10-27, and this firing is before that date with nothing changed,
so the count stays at six. The gap of zero found for a second firing is not a change in that sense
either — it is a fact about the runner image, not about the work queued — and would not bring the
seventh forward.

## 2026-10-22 — cloud shift, skipped

The thirty-sixth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all thirty-five commits from `da85a6b`
to the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `35 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the eleven dates that
check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, after two firings in the first:
a detached HEAD at `f1c66c8`, the 2026-10-21 skip commit and the tip of the remote, with branch
`main` one commit behind it at `2822516` and a clean working tree, so the gap is one. `git checkout
main` and a fast-forward were both needed before writing; `git fetch origin main` moved the
`origin/main` ref from `2822516` to `f1c66c8` and `git pull --rebase origin main` then replayed the
one commit, reporting the two-file diffstat of the 2026-10-21 entry. The 2026-10-21 entry declined
to read two consecutive zeroes as the growth having stopped, and the gap of one found here is the
first reading that bears on that: it is what one firing's growth from a zero looks like, so the
reading the 2026-10-20 entry settled on stands unchanged — the gap grows by one per firing while
the image stands, and a rebuild returns it to zero on a date no firing has been able to predict,
as happened on 2026-10-15 from seven and on 2026-10-20 from four. A later cloud shift should still
expect any of the three shapes, fetch before it compares, and check it is on `main` before
committing, rather than rely on an extrapolated gap. `xvfb-run` is present at `/usr/bin/xvfb-run`
on this runner. No install, no build and no suite was run; the checkout was read only apart from
the two files above.

Thirty-six firings have now produced thirty-six skip entries and no test run, on 2026-09-17
through 2026-10-22. The last shift to run a suite was 7A on 2026-09-16, thirty-six days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
twenty-nine days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B —
along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-21 entries restated calls for: the sixth went on 2026-10-20, a week of
silence after it falls due on 2026-10-27, and this firing is five days before that date with
nothing changed, so the count stays at six. The gap of one is not a change in that sense either —
it is a fact about the runner image, not about the work queued — and would not bring the seventh
forward.

## 2026-10-23 — cloud shift, skipped

The thirty-seventh consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all thirty-six commits from `da85a6b`
to the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `36 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the twelve dates that
check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No
shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes for the second firing running: a
detached HEAD at `bc470d4`, the 2026-10-22 skip commit and the tip of the remote, with branch
`main` two commits behind it at `2822516` and a clean working tree, so the gap is two. `git
checkout main` and a fast-forward were both needed before writing; `git fetch origin main` moved
the `origin/main` ref from `2822516` to `bc470d4` and the fast-forward then replayed the two
commits of 2026-10-21 and 2026-10-22, reporting a two-file diffstat. The branch ref in the image
has stood at `2822516` on both this firing and the last while the remote tip advanced twice, which
is the mechanism behind the growth rather than anything either firing did, and the gap of two is
the second consecutive reading of it: one on 2026-10-22, two here, so the growth of one per firing
has now been seen twice since the zeroes of 2026-10-20 and 2026-10-21 and the reading the
2026-10-20 entry settled on stands unchanged — the gap grows by one per firing while the image
stands, and a rebuild returns it to zero on a date no firing has been able to predict, as happened
on 2026-10-15 from seven and on 2026-10-20 from four. A later cloud shift should still expect any
of the three shapes, fetch before it compares, and check it is on `main` before committing, rather
than rely on an extrapolated gap. `xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No
install, no build and no suite was run; the checkout was read only apart from the two files above.

Thirty-seven firings have now produced thirty-seven skip entries and no test run, on 2026-09-17
through 2026-10-23. The last shift to run a suite was 7A on 2026-09-16, thirty-seven days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by thirty
days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with
the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from
here repeats this entry until the local rows are run, week two is planned with cloud-capable rows
in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-22 entries restated calls for: the sixth went on 2026-10-20, a week of
silence after it falls due on 2026-10-27, and this firing is four days before that date with
nothing changed, so the count stays at six. The gap of two is not a change in that sense either —
it is a fact about the runner image, not about the work queued — and would not bring the seventh
forward.

## 2026-10-24 — cloud shift, skipped

The thirty-eighth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all thirty-seven commits from `da85a6b`
to the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `37 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the thirteen dates
that check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`.
No shift-open entry was written, because no shift was opened.

The checkout arrived in the first of the three recorded shapes, after two firings in the third: a
clean branch `main` at `b7adfb4`, the 2026-10-23 skip commit and the tip of the remote, with a
clean working tree, so the gap is zero and neither `git checkout main` nor a fast-forward was
needed. `git fetch origin main` left the `origin/main` ref where it already stood, at `b7adfb4`.
This is the third recorded reset to zero — on 2026-10-15 from seven, on 2026-10-20 from four, and
here from the two of 2026-10-23 — and it arrived on a date no firing predicted, which is the same
way the first two arrived. The reading the 2026-10-20 entry settled on therefore stands unchanged
after a third confirmation: the gap grows by one per firing while the runner image stands, and a
rebuild returns it to zero on a date no firing has been able to predict. The run of growth that
began from the zeroes of 2026-10-20 and 2026-10-21 reached one on 2026-10-22 and two on 2026-10-23
and ends here. A later cloud shift should still expect any of the three shapes, fetch before it
compares, and check it is on `main` before committing, rather than rely on an extrapolated gap.
`xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No install, no build and no suite was
run; the checkout was read only apart from the two files above.

Thirty-eight firings have now produced thirty-eight skip entries and no test run, on 2026-09-17
through 2026-10-24. The last shift to run a suite was 7A on 2026-09-16, thirty-eight days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
thirty-one days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B —
along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-23 entries restated calls for: the sixth went on 2026-10-20, a week of
silence after it falls due on 2026-10-27, and this firing is three days before that date with
nothing changed, so the count stays at six. The reset of the gap to zero is not a change in that
sense either — it is a fact about the runner image, not about the work queued — and would not
bring the seventh forward. The firing of 2026-10-27, if the routine is still running then, is the
one that sends it.

## 2026-10-25 — cloud shift, skipped

The thirty-ninth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all thirty-eight commits from `da85a6b`
to the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `38 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the fourteen dates
that check has been made. The only files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`.
No shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, after one firing in the first: a
detached HEAD at `671dce0`, the 2026-10-24 skip commit and the tip of the remote, with branch
`main` one commit behind it at `b7adfb4` and a clean working tree, so the gap is one and both `git
checkout main` and a fast-forward were needed before committing. `git fetch origin main` moved the
`origin/main` ref from `b7adfb4` to `671dce0`, which is where the detached HEAD already stood. The
one commit of the gap is the 2026-10-24 firing's own skip commit, so this is growth of one per
firing from the zero of 2026-10-24, the fourth such run of growth and the fourth time it has begun
from a reset. The reading the 2026-10-20 entry settled on and 2026-10-24 confirmed a third time
therefore holds for a fourth firing: the gap grows by one per firing while the runner image stands,
and a rebuild returns it to zero on a date no firing has been able to predict. A later cloud shift
should still expect any of the three shapes, fetch before it compares, and check it is on `main`
before committing, rather than rely on an extrapolated gap — one here does not mean two tomorrow.
`xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No install, no build and no suite was
run; the checkout was read only apart from the two files above.

Thirty-nine firings have now produced thirty-nine skip entries and no test run, on 2026-09-17
through 2026-10-25. The last shift to run a suite was 7A on 2026-09-16, thirty-nine days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
thirty-two days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B —
along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-24 entries restated calls for: the sixth went on 2026-10-20, a week of
silence after it falls due on 2026-10-27, and this firing is two days before that date with
nothing changed, so the count stays at six. The growth of the gap back to one is not a change in
that sense either — it is a fact about the runner image, not about the work queued. The firing of
2026-10-27, if the routine is still running then, is the one that sends the seventh.

## 2026-10-26 — cloud shift, skipped

The fortieth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all thirty-nine commits from `da85a6b`
to the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `39 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the fifteen dates
that check has been made. `FINDINGS/` holds the same seven files it held on 2026-09-16. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the third of the three recorded shapes for a second firing running: a
detached HEAD at `9357e73`, the 2026-10-25 skip commit and the tip of the remote, with branch
`main` two commits behind it at `b7adfb4` and a clean working tree, so the gap is two and both `git
checkout main` and a fast-forward were needed before committing. `git fetch origin main` moved the
`origin/main` ref from `b7adfb4` to `9357e73`, which is where the detached HEAD already stood. The
two commits of the gap are the 2026-10-24 and 2026-10-25 firings' own skip commits, so this is the
second consecutive firing of growth in the run that began from the zero of 2026-10-24: zero on
2026-10-24, one on 2026-10-25, two here. The reading the 2026-10-20 entry settled on therefore
holds for a fifth firing: the gap grows by one per firing while the runner image stands, and a
rebuild returns it to zero on a date no firing has been able to predict — on 2026-10-15 from seven,
on 2026-10-20 from four and on 2026-10-24 from two. A later cloud shift should still expect any of
the three shapes, fetch before it compares, and check it is on `main` before committing, rather
than rely on an extrapolated gap; two here does not mean three tomorrow. `xvfb-run` is present at
`/usr/bin/xvfb-run` on this runner. No install, no build and no suite was run; the checkout was
read only apart from the two files above.

Forty firings have now produced forty skip entries and no test run, on 2026-09-17 through
2026-10-26. The last shift to run a suite was 7A on 2026-09-16, forty days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by thirty-three days.
Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with the
flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from
here repeats this entry until the local rows are run, week two is planned with cloud-capable rows
in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set and the
2026-09-29 through 2026-10-25 entries restated calls for: the sixth went on 2026-10-20, a week of
silence after it falls due on 2026-10-27, and this firing is one day before that date with nothing
changed, so the count stays at six. The growth of the gap to two is not a change in that sense
either — it is a fact about the runner image, not about the work queued — and does not bring the
seventh forward by a day. The firing of 2026-10-27, if the routine is still running then, is the
one that sends the seventh.

## 2026-10-27 — cloud shift, skipped

The forty-first consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all forty commits from `da85a6b` to the
checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `40 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the sixteen dates
that check has been made. `FINDINGS/` holds the same seven files it held on 2026-09-16. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the first of the three recorded shapes, after two firings in the third: a
clean working tree on branch `main` at `437a418`, the 2026-10-26 skip commit and the tip of the
remote, so the gap is zero and neither a checkout nor a fast-forward was needed before committing.
`git fetch origin main` left the `origin/main` ref at `437a418`, where `HEAD` and `main` already
stood, all three reported by one `git rev-parse HEAD origin/main main`. The gap was two on
2026-10-26 and growth of one per firing would have put it at three here, so the runner image was
rebuilt between the two firings and this is the fourth reset to zero — on 2026-10-15 from seven, on
2026-10-20 from four, on 2026-10-24 from two and here from the three it would have been. That is
the fourth time a rebuild has landed on a date no firing predicted, and the run of growth that
began on 2026-10-24 lasted two firings, against the earlier runs of seven and four, so a later
cloud shift should still expect any of the three shapes, fetch before it compares, and check it is
on `main` before committing, rather than carry a gap forward from the entry above it. `xvfb-run` is
present at `/usr/bin/xvfb-run` on this runner. No install, no build and no suite was run; the
checkout was read only apart from the two files above.

Forty-one firings have now produced forty-one skip entries and no test run, on 2026-09-17 through
2026-10-27. The last shift to run a suite was 7A on 2026-09-16, forty-one days ago, and the
week-one workbook ended that same day, so the skips now outlast the week they follow by thirty-four
days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with
the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from
here repeats this entry until the local rows are run, week two is planned with cloud-capable rows
in it, or the routine is paused.

This firing sent the seventh notification, which is what the condition the 2026-09-23 entry set
calls for: the sixth went on 2026-10-20, a week of silence after it fell due on 2026-10-27, and
that is this date. It carries the same question the six before it carried — whether the daily cloud
routine should keep firing when a skip entry is the only outcome available to it — with the forty
days of skips since the sixth stated plainly, and it names the two ways the routine becomes useful
again: plan week two with cloud-capable rows in it, or run 1B locally. The count is now seven, on
2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20 and 2026-10-27. Under the
same condition the eighth falls due on 2026-11-03, a week of silence after this one, and a firing
before that date sends nothing.

## 2026-10-28 — cloud shift, skipped

The forty-second consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all forty-one commits from `da85a6b` to
the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `41 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the seventeen dates
that check has been made. `FINDINGS/` holds the same seven files it held on 2026-09-16. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the first of the three recorded shapes for the second firing running: a
clean working tree on branch `main` at `fa1d32b`, the 2026-10-27 skip commit and the tip of the
remote, so the gap is zero and neither a checkout nor a fast-forward was needed before committing.
`git fetch origin main` left the `origin/main` ref at `fa1d32b`, where `HEAD` and `main` already
stood, all three reported by one `git rev-parse HEAD origin/main main`. The gap was zero on
2026-10-27 and growth of one per firing would have put it at one here, so the runner image was
rebuilt between the two firings and this is the fifth reset to zero — on 2026-10-15 from seven, on
2026-10-20 from four, on 2026-10-24 from two, on 2026-10-27 from three and here from the one it
would have been. Two consecutive firings have now found a gap of zero, which had not happened
before, and the rebuilds have landed on 2026-10-15, 2026-10-20, 2026-10-24, 2026-10-27 and
2026-10-28, the last two on consecutive dates, so the runs of growth have gone seven, four, two,
one and now zero; a later cloud shift should still expect any of the three shapes, fetch before it
compares, and check it is on `main` before committing, rather than carry a gap forward from the
entry above it or read the shortening runs as a trend. `xvfb-run` is present at `/usr/bin/xvfb-run`
on this runner. No install, no build and no suite was run; the checkout was read only apart from
the two files above.

Forty-two firings have now produced forty-two skip entries and no test run, on 2026-09-17 through
2026-10-28. The last shift to run a suite was 7A on 2026-09-16, forty-two days ago, and the
week-one workbook ended that same day, so the skips now outlast the week they follow by thirty-five
days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with
the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from
here repeats this entry until the local rows are run, week two is planned with cloud-capable rows
in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the seventh went on 2026-10-27, the eighth falls due on 2026-11-03 after a week of silence, and a
firing before that date sends nothing. The count stays at seven, on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20 and 2026-10-27. This firing found nothing the
seventh notification did not already carry: the same question, one further skip, and no answer
through the repository.

## 2026-10-29 — cloud shift, skipped

The forty-third consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all forty-two commits from `da85a6b` to
the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `42 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the eighteen dates that
check has been made. `FINDINGS/` holds the same seven files it held on 2026-09-16. The only files
this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written, because
no shift was opened.

The checkout arrived in the third of the three recorded shapes, after two firings in the first: a
clean working tree on a detached HEAD at `2c6ea86`, the 2026-10-28 skip commit and the tip of the
remote, with the local `main` ref one commit behind it at `fa1d32b`. `git fetch origin main` moved
the `origin/main` ref from `fa1d32b` to `2c6ea86`, where `HEAD` already stood, so the ref was stale
by the same one commit before the fetch; `git checkout main` and a fast-forward to `origin/main`
were needed before committing. The gap was zero on 2026-10-28 and growth of one per firing puts it
at one here, so the runner image was not rebuilt between the two firings and the fifth reset to
zero has been followed by one firing of growth. The rebuilds remain those of 2026-10-15,
2026-10-20, 2026-10-24, 2026-10-27 and 2026-10-28, and the completed runs of growth remain seven,
four, two, one and zero, with the current run at one; a later cloud shift should still expect any
of the three shapes, fetch before it compares, and check it is on `main` before committing, rather
than carry a gap forward from the entry above it or read the five reset dates as a pattern.
`xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No install, no build and no suite was
run; the checkout was read only apart from the two files above.

Forty-three firings have now produced forty-three skip entries and no test run, on 2026-09-17
through 2026-10-29. The last shift to run a suite was 7A on 2026-09-16, forty-three days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
thirty-six days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B —
along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the seventh went on 2026-10-27, the eighth falls due on 2026-11-03 after a week of silence, and a
firing before that date sends nothing. The count stays at seven, on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20 and 2026-10-27. This firing found nothing the
seventh notification did not already carry: the same question, one further skip, and no answer
through the repository.

## 2026-10-30 — cloud shift, skipped

The forty-fourth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all forty-three commits from `da85a6b` to
the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `43 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the nineteen dates that
check has been made. `FINDINGS/` holds the same seven files it held on 2026-09-16. The only files
this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written, because
no shift was opened.

The checkout arrived in the third of the three recorded shapes, for the second firing running: a
clean working tree on a detached HEAD at `c95d68d`, the 2026-10-29 skip commit and the tip of the
remote, with the local `main` ref two commits behind it at `fa1d32b`. `git fetch origin main` moved
the `origin/main` ref from `fa1d32b` to `c95d68d`, where `HEAD` already stood, so the ref was stale
by the same two commits before the fetch; `git checkout main` and a fast-forward to `origin/main`
were needed before committing. The gap was one on 2026-10-29 and growth of one per firing puts it
at two here, so the runner image was not rebuilt between the two firings and the fifth reset to
zero has been followed by two firings of growth. The rebuilds remain those of 2026-10-15,
2026-10-20, 2026-10-24, 2026-10-27 and 2026-10-28, and the completed runs of growth remain seven,
four, two, one and zero, with the current run at two; a later cloud shift should still expect any
of the three shapes, fetch before it compares, and check it is on `main` before committing, rather
than carry a gap forward from the entry above it or read the five reset dates as a pattern.
`xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No install, no build and no suite was
run; the checkout was read only apart from the two files above.

Forty-four firings have now produced forty-four skip entries and no test run, on 2026-09-17
through 2026-10-30. The last shift to run a suite was 7A on 2026-09-16, forty-four days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
thirty-seven days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B
— along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the seventh went on 2026-10-27, the eighth falls due on 2026-11-03 after a week of silence, and a
firing before that date sends nothing. The count stays at seven, on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20 and 2026-10-27. This firing found nothing the
seventh notification did not already carry: the same question, one further skip, and no answer
through the repository.

## 2026-10-31 — cloud shift, skipped

The forty-fifth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all forty-four commits from `da85a6b` to
the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `44 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the twenty dates that
check has been made. `FINDINGS/` holds the same seven files it held on 2026-09-16. The only files
this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written, because
no shift was opened.

The checkout arrived in the first of the three recorded shapes, after two firings in the third: a
clean working tree on branch `main` at `7c00bc6`, the 2026-10-30 skip commit and the tip of the
remote, with `HEAD`, `main` and the `origin/main` ref all three at that same commit. `git fetch
origin main` moved nothing, so the `origin/main` ref was not stale, and no checkout and no
fast-forward were needed before committing. The gap was two on 2026-10-30 and growth of one per
firing would have put it at three here, so the reset to zero means the runner image was rebuilt
between the two firings; it is the sixth such reset, from the three the gap would otherwise have
been. The rebuilds are now those of 2026-10-15, 2026-10-20, 2026-10-24, 2026-10-27, 2026-10-28 and
2026-10-31, and the completed runs of growth are seven, four, two, one, zero and two, with the
current run at zero; six reset dates no firing predicted are still not a pattern to extrapolate,
and a later cloud shift should expect any of the three shapes, fetch before it compares, and check
it is on `main` before committing, rather than carry a gap forward from the entry above it.
`xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No install, no build and no suite was
run; the checkout was read only apart from the two files above.

Forty-five firings have now produced forty-five skip entries and no test run, on 2026-09-17
through 2026-10-31. The last shift to run a suite was 7A on 2026-09-16, forty-five days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
thirty-eight days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B
— along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the seventh went on 2026-10-27, the eighth falls due on 2026-11-03 after a week of silence, and a
firing before that date sends nothing. The count stays at seven, on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20 and 2026-10-27. This firing found nothing the
seventh notification did not already carry: the same question, one further skip, and no answer
through the repository.

## 2026-11-01 — cloud shift, skipped

The forty-sixth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all forty-five commits from `da85a6b` to
the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `45 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the twenty-one dates
that check has been made. `FINDINGS/` holds the same seven files it held on 2026-09-16. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the third of the three recorded shapes, after one firing in the first: a
clean working tree on a detached `HEAD` at `5c8863c`, the 2026-10-31 skip commit and the tip of the
remote, with branch `main` and the `origin/main` ref both at `7c00bc6`, one commit behind it. `git
fetch origin main` moved the `origin/main` ref from `7c00bc6` to `5c8863c`, so the ref was stale,
and `git checkout main` followed by `git merge --ff-only origin/main` were needed before
committing. The gap was zero on 2026-10-31 and growth of one per firing puts it at one here, so the
runner image was not rebuilt between the two firings and the sixth reset to zero has been followed
by one firing of growth. The rebuilds remain those of 2026-10-15, 2026-10-20, 2026-10-24,
2026-10-27, 2026-10-28 and 2026-10-31, and the completed runs of growth remain seven, four, two,
one, zero and two, with the current run at one; a later cloud shift should still expect any of the
three shapes, fetch before it compares, and check it is on `main` before committing, rather than
carry a gap forward from the entry above it or read the six reset dates as a pattern.
`xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No install, no build and no suite was
run; the checkout was read only apart from the two files above.

Forty-six firings have now produced forty-six skip entries and no test run, on 2026-09-17
through 2026-11-01. The last shift to run a suite was 7A on 2026-09-16, forty-six days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
thirty-nine days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B
— along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the seventh went on 2026-10-27, the eighth falls due on 2026-11-03 after a week of silence, and a
firing before that date sends nothing. The count stays at seven, on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20 and 2026-10-27. This firing found nothing the
seventh notification did not already carry: the same question, one further skip, and no answer
through the repository.

## 2026-11-02 — cloud shift, skipped

The forty-seventh consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` still marks
all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and its table is still unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There was no substitute
row to take, so this firing appends a skip entry and stops, as the cloud section directs. Nothing
under `src/`, `tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests FINDINGS`, and all forty-six commits from `da85a6b` to
the checkout tip are skip commits authored by Claude, checked with `git log --format='%an'
da85a6b..HEAD | sort | uniq -c`, which returns the single line `46 Claude`; `git diff --name-only
da85a6b HEAD` returns only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two
repository-channel checks 2026-10-12 introduced: the repository has zero issues, open or closed,
and zero pull requests, open, closed or merged. So no answer to the five questions under "What's
waiting on Jack" has arrived through the repository by any route, on any of the twenty-two dates
that check has been made. `FINDINGS/` holds the same seven files it held on 2026-09-16. The only
files this shift writes are `TEST-LOG.md` and `TEST-STATE.md`. No shift-open entry was written,
because no shift was opened.

The checkout arrived in the third of the three recorded shapes, as on 2026-11-01: a clean working
tree on a detached `HEAD` at `b510ba9`, the 2026-11-01 skip commit and the tip of the remote, with
branch `main` and the `origin/main` ref both at `7c00bc6`, two commits behind it. `git fetch origin
main` moved the `origin/main` ref from `7c00bc6` to `b510ba9`, so the ref was stale, and `git
checkout main` followed by `git merge --ff-only origin/main` were needed before committing. The gap
was one on 2026-11-01 and growth of one per firing puts it at two here, so the runner image was not
rebuilt between the two firings and the sixth reset to zero has been followed by two firings of
growth. The rebuilds remain those of 2026-10-15, 2026-10-20, 2026-10-24, 2026-10-27, 2026-10-28 and
2026-10-31, and the completed runs of growth remain seven, four, two, one, zero and two, with the
current run at two; a later cloud shift should still expect any of the three shapes, fetch before it
compares, and check it is on `main` before committing, rather than carry a gap forward from the
entry above it or read the six reset dates as a pattern. `xvfb-run` is present at
`/usr/bin/xvfb-run` on this runner. No install, no build and no suite was run; the checkout was read
only apart from the two files above.

Forty-seven firings have now produced forty-seven skip entries and no test run, on 2026-09-17
through 2026-11-02. The last shift to run a suite was 7A on 2026-09-16, forty-seven days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by forty
days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with
the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from
here repeats this entry until the local rows are run, week two is planned with cloud-capable rows in
it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the seventh went on 2026-10-27, the eighth falls due on 2026-11-03 after a week of silence, and a
firing before that date sends nothing. The count stays at seven, on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20 and 2026-10-27. This firing is the last one that
falls before that date, so the firing after it is the one that sends the eighth. It found nothing
the seventh notification did not already carry: the same question, one further skip, and no answer
through the repository.

## 2026-11-03 — cloud shift, skipped

The forty-eighth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` was re-read
rather than assumed, and it still marks all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on
2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16 — its table still
unchanged since `da85a6b`, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. There was no substitute row to take, so this entry is the skip entry the cloud
section calls for, naming 1B as the local row that blocks, which is also what "What's next" in
`TEST-STATE.md` instructed this firing to do in place of improvising a row. Nothing under `src/`,
`tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty `git diff --stat
da85a6b HEAD -- src tests FINDINGS`, and all forty-seven commits from `da85a6b` to the checkout tip
are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD | sort |
uniq -c`, which returns the single line `47 Claude`; `git diff --name-only da85a6b HEAD` returns
only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two repository-channel checks
2026-10-12 introduced: the repository has zero issues, open or closed, and zero pull requests, open,
closed or merged. So no answer to the questions under "What's waiting on Jack" has arrived through
the repository by any route, on any of the twenty-three dates that check has been made. `FINDINGS/`
holds the same seven files it held on 2026-09-16. The only files this shift writes are `TEST-LOG.md`
and `TEST-STATE.md`. No shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, as 2026-11-01 and 2026-11-02 did: a
clean working tree on a detached `HEAD` at `bd8e0b0`, the remote tip, with branch `main` and the
`origin/main` ref both at `7c00bc6`, three commits behind, so `git fetch origin main` moved a stale
ref from `7c00bc6` to `bd8e0b0` and a checkout and a fast-forward were both needed before
committing. The gap was two on 2026-11-02 and growth of one per firing puts it at three here, so the
runner image was not rebuilt between the two firings and the sixth reset to zero is now followed by
three firings of growth. The rebuilds remain those of 2026-10-15, 2026-10-20, 2026-10-24,
2026-10-27, 2026-10-28 and 2026-10-31, and the completed runs of growth before them seven, four,
two, one, zero and two, so neither the runs nor the six reset dates are a pattern a later firing
should extrapolate; it should fetch before it compares and check it is on `main` before committing.
`xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No install, no build and no suite was
run; the checkout was read only apart from the two files above.

Forty-eight firings have now produced forty-eight skip entries and no test run, on 2026-09-17
through 2026-11-03. The last shift to run a suite was 7A on 2026-09-16, forty-eight days ago, and
the week-one workbook ended that same day, so the skips now outlast the week they follow by
forty-one days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B —
along with the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every
firing from here repeats this entry until the local rows are run, week two is planned with
cloud-capable rows in it, or the routine is paused.

This firing sent the eighth notification, which is what the condition the 2026-09-23 entry set
calls for: the seventh went on 2026-10-27, a week of silence after it falls due on 2026-11-03, and
that is this date. It carries the same question the seven before it carried — whether the daily
cloud routine should keep firing when a skip entry is the only outcome available to it — with the
forty-one days by which the skips now outlast week one stated plainly, and it names the two ways the
routine becomes useful again: the local rows being run on the development machine, or week two being
planned with cloud-capable rows in it. The count goes to eight, on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27 and 2026-11-03. Under the same weekly
condition the ninth falls due on 2026-11-10, so any firing before that date sends nothing unless
something in the repository changes.

## 2026-11-04 — cloud shift, skipped

The forty-ninth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` was re-read
rather than assumed, and it still marks all six as done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on
2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16 — its table still
unchanged since `da85a6b`, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. There was no substitute row to take, so this entry is the skip entry the cloud
section calls for, naming 1B as the local row that blocks, which is also what "What's next" in
`TEST-STATE.md` instructed this firing to do in place of improvising a row. Nothing under `src/`,
`tests/` or `FINDINGS/` has changed since `da85a6b` either, confirmed by an empty `git diff --stat
da85a6b HEAD -- src tests FINDINGS`, and all forty-eight commits from `da85a6b` to the checkout tip
are skip commits authored by Claude, checked with `git log --format='%an' da85a6b..HEAD | sort |
uniq -c`, which returns the single line `48 Claude`; `git diff --name-only da85a6b HEAD` returns
only `TEST-LOG.md` and `TEST-STATE.md`. This firing repeated the two repository-channel checks
2026-10-12 introduced: the repository has zero issues, open or closed, and zero pull requests, open,
closed or merged. So no answer to the questions under "What's waiting on Jack" has arrived through
the repository by any route, on any of the twenty-four dates that check has been made. `FINDINGS/`
holds the same seven files it held on 2026-09-16. The only files this shift writes are `TEST-LOG.md`
and `TEST-STATE.md`. No shift-open entry was written, because no shift was opened.

The checkout arrived in the third of the three recorded shapes, as 2026-11-01 through 2026-11-03
did: a clean working tree on a detached `HEAD` at `03241dc`, the remote tip, with branch `main` and
the `origin/main` ref both at `7c00bc6`, four commits behind, so `git fetch origin main` moved a
stale ref from `7c00bc6` to `03241dc` and a checkout and a fast-forward were both needed before
committing. The gap was three on 2026-11-03 and growth of one per firing puts it at four here, so
the runner image was not rebuilt between the two firings and the sixth reset to zero is now followed
by four firings of growth. The rebuilds remain those of 2026-10-15, 2026-10-20, 2026-10-24,
2026-10-27, 2026-10-28 and 2026-10-31, and the completed runs of growth before them seven, four,
two, one, zero and two, so neither the runs nor the six reset dates are a pattern a later firing
should extrapolate; it should fetch before it compares and check it is on `main` before committing.
`xvfb-run` is present at `/usr/bin/xvfb-run` on this runner. No install, no build and no suite was
run; the checkout was read only apart from the two files above.

Forty-nine firings have now produced forty-nine skip entries and no test run, on 2026-09-17 through
2026-11-04. The last shift to run a suite was 7A on 2026-09-16, forty-nine days ago, and the
week-one workbook ended that same day, so the skips now outlast the week they follow by forty-two
days. Seven rows are outstanding and all seven are local — 1B, 3B, 4B, 5A, 5B, 6A, 7B — along with
the flake half of 7A. Nothing a cloud runner can do adds a cloud-capable row, so every firing from
here repeats this entry until the local rows are run, week two is planned with cloud-capable rows in
it, or the routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the eighth went on 2026-11-03, the ninth falls due a week after it on 2026-11-10, and nothing in the
repository changed between the two dates — the workbook table, `src/`, `tests/` and `FINDINGS/` are
all unchanged since `da85a6b`, and the issue and pull request counts are both still zero. The count
stays at eight, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20,
2026-10-27 and 2026-11-03, all eight unanswered. Under the same weekly condition the firings of
2026-11-05 through 2026-11-09 send nothing either, unless something in the repository changes, and
the firing of 2026-11-10 sends the ninth.

## 2026-11-05 — cloud shift, skipped

The fiftieth consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied: take the earliest cloud-capable workbook row not yet done. `TEST-WORKBOOK.md` was re-read
rather than assumed, and it still marks all six cloud-capable rows done — 2A on 2026-09-11, 2B on
2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on
2026-09-16 — its table unchanged since `da85a6b`, confirmed by an empty `git diff --stat da85a6b
HEAD -- TEST-WORKBOOK.md`. Reading the table's own non-done rows gives 1B, 3B, 4B, 5A, 5B, 6A, 7B
and 7A's remaining half, which are the eight the "Which shifts can run where" list puts on the
development machine, so there was no substitute row to take and this entry is the skip entry the
cloud section calls for, naming 1B as the local row that blocks. Nothing under `src/`, `tests/` or
`FINDINGS/` has changed since `da85a6b` either, confirmed by an empty `git diff --stat da85a6b HEAD
-- src tests FINDINGS`, and `FINDINGS/` holds the same seven files it held on 2026-09-16. The
repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged, so no answer to anything under "What's waiting on Jack" has
arrived through the repository on any of the twenty-five dates that check has been made. No install,
no build and no suite was run; the only files written are `TEST-LOG.md` and `TEST-STATE.md`, and no
shift-open entry was written because no shift was opened.

The checkout arrived in the third of the three recorded shapes, as 2026-11-01 through 2026-11-04
did: a clean tree on a detached `HEAD` at `e9f50c9`, the remote tip, with branch `main` and the
`origin/main` ref both at `7c00bc6`, five commits behind, so `git fetch origin main` moved a stale
ref and a checkout and a fast-forward were both needed before committing. The gap was four on
2026-11-04, so it grew by one and the runner image was not rebuilt between the two firings. The
arithmetic beyond that is not worth recording: six resets to zero have each landed on a date no
firing predicted, and the conclusion a later firing needs is only to run `git fetch origin main`
before comparing to the remote and to check it is on `main` before committing. `xvfb-run` is
present at `/usr/bin/xvfb-run` on this runner.

Fifty firings have now produced fifty skip entries and no test run, on 2026-09-17 through
2026-11-05. The last shift to run a suite was 7A on 2026-09-16, fifty days ago, and the week-one
workbook ended that same day, so the skips now outlast the week they follow by forty-three days.
Shift 1B has been deferred fifty-six times, six firings taking a substitute cloud row and fifty
skipping. Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats
this entry until the local rows are run, week two is planned with cloud-capable rows in it, or the
routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the eighth went on 2026-11-03, the ninth falls due on 2026-11-10, and nothing in the repository
changed in between — the workbook table, `src/`, `tests/` and `FINDINGS/` all unchanged since
`da85a6b`, and the issue and pull request counts both still zero. The count stays at eight, on
2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27 and 2026-11-03,
all eight unanswered. The firings of 2026-11-06 through 2026-11-09 send nothing either unless
something in the repository changes, and the firing of 2026-11-10 sends the ninth.

## 2026-11-06 — cloud shift, skipped

The fifty-first consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied. `TEST-WORKBOOK.md` was re-read rather than assumed, and it still marks all six
cloud-capable rows done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14,
6B on 2026-09-15 and 7A's review half on 2026-09-16 — its table unchanged since `da85a6b`,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. Reading the table's own
non-done rows gives 1B, 3B, 4B, 5A, 5B, 6A, 7B and 7A's remaining half, which are the eight the
"Which shifts can run where" list puts on the development machine, so there was no substitute row
to take and this entry is the skip entry the cloud section calls for, naming 1B as the local row
that blocks. Nothing under `src/`, `tests/` or `FINDINGS/` had changed since `da85a6b` on arrival,
confirmed by an empty `git diff --stat da85a6b HEAD -- src tests FINDINGS`, and `FINDINGS/` held
the same seven files it held on 2026-09-16. No install, no build and no suite was run:
`node_modules/`, `out/` and `test-results/` were all absent on arrival and were left so, and the
runner has Node v22.23.4 and `xvfb-run` at `/usr/bin/xvfb-run`. No shift-open entry was written
because no shift was opened.

Unlike the fifty firings before it, this one wrote a findings file:
`FINDINGS/2026-11-06-mangled-path-folder.md`, which takes the eighth file into `FINDINGS/` and
answers one of the four parts of 1B's brief, "find what wrote the mangled-path folder in the repo
root". The occasion was noticing that the folder is named outright in `.gitignore`, in three lines
carried since `59d296e` on 2026-09-17, the first skip commit, and that the string `mangled` appears
nowhere in the 234 KB of this log before this entry, so no firing had written the mechanism down in
the fifty days the name sat there. The ignored name
`/UsersjackmOneDriveDocumentsChapterFlow Demo/` is `C:\Users\jackm\OneDrive\Documents\ChapterFlow
Demo` with the drive letter and every backslash removed and the one space kept, which points at a
shell eating `\` as an escape rather than at `node:path`, and `scripts/make-demo-project.mjs` takes
its target raw from `process.argv[2]` on line 21 and calls `mkdir` with `recursive: true` on line
489, so a relative target is created under the working directory without complaint. The guard on
line 27 does not catch it, because it refuses only an existing `binder.json` and a mangled target
names a folder that does not exist yet. This is hedged on purpose: no Windows shell was driven here
and `/verifyDemo.mjs`, ignored under the same comment and untracked, could not be read, so the
caller is unverified. Two of 1B's four parts — delete the folder, quote the target — need no
investigation on the development machine now, and the folder itself cannot be deleted from a cloud
runner, because `git log --all --diff-filter=A --name-only` over the whole history shows no path
with a backslash, colon or quote was ever tracked and a clean checkout does not contain it.

The checkout arrived in the third of the three recorded shapes, as 2026-11-01 through 2026-11-05
did: a clean tree on a detached `HEAD` at `91c56a2`, the remote tip, with branch `main` and the
`origin/main` ref both at `7c00bc6`, six commits behind, so `git fetch origin main` moved a stale
ref and a checkout and a fast-forward were both needed before committing. The gap was five on
2026-11-05, so it grew by one and the runner image was not rebuilt between the two firings. The
arithmetic beyond that is not worth recording, for the reason 2026-11-05 gave: six resets to zero
have each landed on a date no firing predicted, and the conclusion a later firing needs is only to
run `git fetch origin main` before comparing to the remote and to check it is on `main` before
committing.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged, so no answer to anything under "What's waiting on Jack" has
arrived through the repository on any of the twenty-six dates that check has been made. Fifty-one
firings have now produced fifty-one skip entries and no test run, on 2026-09-17 through 2026-11-06.
The last shift to run a suite was 7A on 2026-09-16, fifty-one days ago, and the week-one workbook
ended that same day, so the skips now outlast the week they follow by forty-four days. Shift 1B has
been deferred fifty-seven times, six firings taking a substitute cloud row and fifty-one skipping.
Nothing a cloud runner can do adds a cloud-capable row, so every firing from here repeats this
entry until the local rows are run, week two is planned with cloud-capable rows in it, or the
routine is paused.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the eighth went on 2026-11-03, the ninth falls due on 2026-11-10, and nothing on Jack's side of the
repository changed in between — the workbook table, `src/` and `tests/` all unchanged since
`da85a6b`, and the issue and pull request counts both still zero. The findings file this firing
wrote is its own output, not a change arriving from outside, so it does not meet that condition; it
needs no decision, blocks nothing, and spending a notification on it four days early would dilute
the ninth, which carries the question that does need answering. The count stays at eight, on
2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27 and 2026-11-03,
all eight unanswered. The firings of 2026-11-07 through 2026-11-09 send nothing either unless
something changes in the repository, and the firing of 2026-11-10 sends the ninth.

## 2026-11-07 — cloud shift, skipped

The fifty-second consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied. `TEST-WORKBOOK.md` was re-read rather than assumed, and it still marks all six
cloud-capable rows done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14,
6B on 2026-09-15 and 7A's review half on 2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. The table's own non-done rows are 1B, 3B, 4B,
5A, 5B, 6A, 7B and 7A's remaining half, which are the eight the "Which shifts can run where" list
puts on the development machine, so there was no substitute row to take and this entry is the skip
entry the cloud section calls for, naming 1B as the local row that blocks. No install, no build and
no suite was run: `node_modules/`, `out/` and `test-results/` were all absent on arrival and were
left so, and the runner has Node v22.23.4 and `xvfb-run` at `/usr/bin/xvfb-run`. No shift-open
entry was written because no shift was opened.

This firing wrote two findings files, the second and third written by a skipping firing after
fifty-one wrote none and 2026-11-06 wrote one. Both come out of tracked files alone and neither
runs or changes anything.

`FINDINGS/2026-11-07-unreachable-baseline.md` records that `da85a6b`, the commit fifty-two state
rewrites have told each firing to diff against, is not an ancestor of `HEAD`:
`git merge-base --is-ancestor da85a6b HEAD` exits 1. The repository's root commit is `a983d96` of
2026-09-18 02:04:38, the second skip commit, which adds every tracked path in one import; there are
50 commits in total, 49 after the root, all 50 authored by `Claude`, so the pushed history begins
the day after the first skip and contains none of the week-one shift commits. Those are present as
unreachable objects instead — `git fsck --unreachable` finds seven commits dated 2026-09-15 to
2026-09-17 inside the one packfile the clone arrived with, three of them authored by Jack Moore and
including both halves of 7A, with no branch, tag or remote ref reaching any of them. `59d296e`, the
commit `FINDINGS/2026-11-06-mangled-path-folder.md` named yesterday as the origin of the
`.gitignore` lines, is one of the seven. No content is lost: `git diff --stat da85a6b a983d96 -- src
tests` is empty and the two commits differ across the whole tree only in `TEST-LOG.md` and
`TEST-STATE.md`, by 108 insertions and 58 deletions, which is the 2026-09-17 entry folded into the
import. What is lost is the commit sequence of those three days, and whether it survives in a clone
on the development machine was not established here.

The consequence is operational, and is why that file was worth writing rather than noting in a
sentence. The `da85a6b` diff is load-bearing in `TEST-STATE.md` and resolves today only because
those unreachable objects happen to be packed in this image's clone; a checkout arriving without
them, after a remote GC, gets a bad-object error instead of an empty diff, and a firing could read
that as a change under `src/` or stall on it. This state rewrite therefore diffs against the root
commit `a983d96`, which is reachable from `main` and byte-identical to `da85a6b` for `src` and
`tests`, and keeps `da85a6b` named only as the week-one baseline for the 2026-09-10 numbers, which
is what it is. Both forms were run this firing and both are empty. `a983d96` is not a substitute
for the two documents that do differ.

`FINDINGS/2026-11-07-structure-header.md` answers part 3 of 1B's brief, "correct the structure
suite's stale header", which no file had described. `tests/structure.test.ts` is 618 lines and
calls `section()` thirteen times; its header comment describes ten of the thirteen and never
mentions the sections at lines 231, 478 and 562 — notes as metadata, `insertSubtree` in one
persist, and `importSnapshot` keeping its given timestamp. Nothing in the header is wrong: all ten
of its claims were checked against the section list and hold, including "45+ documents", where
`buildLegacyTree()` on line 67 builds 47. So the defect is incompleteness by three sections, not
error, and the edit is three clauses in the header's second paragraph with no assertion and no
behaviour change. Two of the three unmentioned sections are importer paths, which fits the importer
landing after the header was written, but no commit shows it: the file has one commit in the
history, the root import, for the reason the other findings file gives.

The checkout arrived in the third of the three recorded shapes, as 2026-11-01 through 2026-11-06
did: a clean tree on a detached `HEAD` at `6dcdd75`, the remote tip, with branch `main` and the
`origin/main` ref both at `7c00bc6`, seven commits behind, so `git fetch origin main` moved a stale
ref and a checkout and a fast-forward were both needed before committing. The gap was six on
2026-11-06, so it grew by one and the runner image was not rebuilt between the two firings; the
packfile is dated 2026-10-31, which is consistent with that and is the same image that carries the
unreachable objects. The arithmetic beyond that is not worth recording, for the reason 2026-11-05
gave.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged, so no answer to anything under "What's waiting on Jack" has
arrived through the repository on any of the twenty-seven dates that check has been made. All 50
commits since the root are the routine's own, so nothing has reached this repository from outside
it since 2026-09-18. Fifty-two firings have now produced fifty-two skip entries and no test run, on
2026-09-17 through 2026-11-07. The last shift to run a suite was 7A on 2026-09-16, fifty-two days
ago. Shift 1B has been deferred fifty-eight times, six firings taking a substitute cloud row and
fifty-two skipping, and its brief is now three parts of work for the machine: parts 3 and 5 are
both reduced to known edits by findings files, leaving the two reruns, the concurrent-run proof and
the `bookrender` duration.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the eighth went on 2026-11-03, the ninth falls due on 2026-11-10, and nothing on Jack's side of the
repository changed in between — the workbook table, `src/` and `tests/` all unchanged, and the issue
and pull request counts both still zero. The two findings files are this firing's own output, not a
change arriving from outside, so they do not meet that condition; the question of how the history
came to start on 2026-09-18 is Jack's to answer but blocks nothing, loses no content, and is fully
recorded with its fix applied, so it travels with the ninth rather than four days ahead of it. The
count stays at eight, on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20,
2026-10-27 and 2026-11-03, all eight unanswered. The firings of 2026-11-08 and 2026-11-09 send
nothing either unless something changes in the repository, and the firing of 2026-11-10 sends the
ninth, which should carry the unreachable-history question beside the routine question.

## 2026-11-08 — cloud shift, skipped

The fifty-third consecutive firing to take no row. `TEST-STATE.md` named shift 1B as next, and
`TEST-SHIFT.md` lists 1B under the shifts that run locally, so the cloud section's substitute rule
applied. `TEST-WORKBOOK.md` was re-read rather than assumed, and it still marks all six
cloud-capable rows done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14,
6B on 2026-09-15 and 7A's review half on 2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. Its non-done rows are 1B, 3B, 4B, 5A, 5B, 6A,
7B and 7A's remaining half, which are the eight the "Which shifts can run where" list puts on the
development machine, so there was no substitute row to take and this entry is the skip entry the
cloud section calls for, naming 1B as the local row that blocks. No install, no build and no suite
was run: `node_modules/`, `out/` and `test-results/` were all absent on arrival and were left so,
and the runner has Node v22.23.4 and `xvfb-run` at `/usr/bin/xvfb-run`. No shift-open entry was
written because no shift was opened.

This firing wrote one findings file, `FINDINGS/2026-11-08-shallow-clone-history.md`, and it
corrects yesterday's. The checkout arrives as a shallow clone of fixed depth 50:
`git rev-parse --is-shallow-repository` returns true and `.git/shallow` holds
`4ad60b30630bf91e516646dee5c518a8c3f4e6e2`. That is what `FINDINGS/2026-11-07-unreachable-baseline.md`
read as a root commit. The arithmetic settles it on both dates — `git rev-list --count
a983d96^..6dcdd75` is 50 for yesterday's HEAD and `git rev-list --count 4ad60b3^..57dcd3f` is 50
for today's — so the boundary advances one commit per firing, and yesterday's seven unreachable
commits are the seven immediately preceding its boundary, left reachable from nothing by the
shallow graft rather than by anything the remote did. `git fetch --unshallow origin main`, which
changes nothing on the remote, gives 86 commits from the root `9d1ccdc` of 2026-08-20, 59 authored
by `Claude` and 27 by `Jack Moore`, with `3e416c5`, `da85a6b` and `a983d96` all present and all
ancestors of `HEAD` — `git merge-base --is-ancestor da85a6b HEAD` exits 0. Nothing is lost, both
halves of 7A are in the reachable history, and the fourteen commits of 2026-08-20 to 2026-08-22
that precede the 2026-09-10 baseline are there too and have never been mentioned in a state
rewrite.

The operational consequence is the opposite of yesterday's. Substituting `a983d96` for `da85a6b`
does not survive a shallow checkout and did not survive this one: `git diff --stat a983d96 HEAD --
src tests` failed with `fatal: bad revision 'a983d96'`, because the boundary had already moved one
commit past it. Any commit older than fifty back is absent, so no choice of commit fixes this and
the check has to undo the shallowness first. Run after `--unshallow`, both forms are empty and
`src/` and `tests/` are unchanged since `da85a6b` — the claim fifty-two rewrites have made, checked
for the first time against a commit that is in the history. Against `3e416c5` the week-one work
shows as 8 files and 3,112 insertions, the two store fixes and the six test files, which is
independent evidence that week one is reachable and not only packed. `TEST-SHIFT.md`'s cloud
section says nothing about the shallow clone; it is Jack's document and was not edited, so the
check is recorded in `TEST-STATE.md` instead.

The checkout arrived in the first of the three recorded shapes, not the third: a clean tree on
branch `main` at `57dcd3f`, the remote tip, with `origin/main` at the same commit, so no fetch,
checkout or fast-forward was needed before committing. The seven-commit gap of 2026-11-07 is gone
and the pack is dated with the clone rather than 2026-10-31, so the runner image was rebuilt
between the two firings — the seventh rebuild to reset the gap to zero, and the first on a date a
firing had predicted no better than the six before it. The arithmetic beyond that is not worth
recording, for the reason 2026-11-05 gave.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged, so no answer to anything under "What's waiting on Jack" has
arrived through the repository on any of the twenty-eight dates that check has been made. All 71
commits since the 2026-09-10 baseline are accounted for, the last by Jack Moore is `da85a6b` of
2026-09-16, and the 52 after it are the routine's own, so nothing has reached this repository from
outside it in fifty-three days. Fifty-three firings have now produced fifty-three skip entries and
no test run, on 2026-09-17 through 2026-11-08. The last shift to run a suite was 7A on 2026-09-16,
fifty-three days ago. Shift 1B has been deferred fifty-nine times, six firings taking a substitute
cloud row and fifty-three skipping, and its brief is unchanged at three parts of work for the
machine.

This firing sent no notification, which is what the condition the 2026-09-23 entry set calls for:
the eighth went on 2026-11-03, the ninth falls due on 2026-11-10, and nothing on Jack's side of the
repository changed in between — the workbook table, `src/` and `tests/` all unchanged, and the issue
and pull request counts both still zero. The findings file is this firing's own output, not a change
arriving from outside, so it does not meet that condition, which is the reasoning 2026-11-06 and
2026-11-07 both recorded and which holds the more plainly here: the file retires a question rather
than raising one, nothing is broken, nothing is lost, and nothing is asked of Jack today that was
not already asked eight times. What it changes is the wording the ninth should carry. The
2026-11-07 entry queued the unreachable-history question for 2026-11-10; it should not go, because
it has an answer, and the ninth carries the routine question alone. The count stays at eight, on
2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27 and 2026-11-03,
all eight unanswered. The firing of 2026-11-09 sends nothing either unless something changes in the
repository.

## 2026-11-09 — cloud shift, skipped

The fifty-fourth firing in a row to take no row. `TEST-STATE.md` named shift 1B,
`TEST-SHIFT.md`'s "Which shifts can run where" lists 1B as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11
through 2026-09-16. `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` is empty, so the table has
not changed since Jack last touched it on 2026-09-16, and the cloud section's substitution rule
has nothing to substitute. Per that section this firing appended this entry, rewrote
`TEST-STATE.md`, committed and pushed, and stopped. No install, no build, no suite.

`git diff --stat da85a6b HEAD -- src tests` is empty: `src/` and `tests/` are unchanged since
`da85a6b` of 2026-09-16, now for the fifty-fourth rewrite running. The check was made in the form
`FINDINGS/2026-11-08-shallow-clone-history.md` prescribes — `git rev-parse
--is-shallow-repository` returned true, then `git fetch --unshallow origin main`, after which the
history is 87 commits from the root `9d1ccdc` of 2026-08-20, one more than yesterday's 86, the one
more being yesterday's own skip commit `aaf88c6`. Of the 72 commits since the `3e416c5` baseline,
60 are by `Claude` and 12 by `Jack Moore`, and the last by Jack Moore is still `da85a6b` of
2026-09-16, fifty-four days ago.

The checkout arrived in a shape none of the fifty-three firings before it saw, and it is written up
in `FINDINGS/2026-11-09-inherited-checkout.md`. `HEAD` was detached at `aaf88c6`, yesterday's own
close commit and the current remote tip; the local branch `main` still pointed at `57dcd3f`, the
tip as of 2026-11-07; `origin/main` pointed there too until fetched; and the tree was clean. The
reflog shows `main` created from `refs/remotes/origin/main` at 2026-11-08 02:08:30 and not since,
`.git/shallow` held two depth-50 boundaries rather than one — `4ad60b3` measured from `57dcd3f` and
`7dd08e2` measured from `aaf88c6`, both exactly 50 commits back — and the pack, `logs/` and `refs/`
are dated 2026-11-08 while `config` and `HEAD` are dated 2026-11-09. The reading those support is
that this container inherited yesterday's `.git` and fetched the tip into it, rather than cloning
fresh. The operational point is that `git checkout main` alone leaves the tree a commit behind,
with yesterday's log entry and state rewrite reverted and
`FINDINGS/2026-11-08-shallow-clone-history.md` absent, so a firing that appended from there would
have committed a log with 2026-11-08 missing and a findings file deleted. The brief's own
`git pull --rebase origin main` prevents that if it runs after the checkout; this firing used
`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main`, which reported
the expected one-commit fast-forward and a clean tree.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero
pull requests, open, closed or merged. That is the twenty-ninth date it has been made, and no
answer to anything under "What's waiting on Jack" has arrived through the repository on any of
them. Nothing has reached this repository from outside the routine in fifty-four days. Fifty-four
firings have now produced fifty-four skip entries and no test run, on 2026-09-17 through
2026-11-09, and the last shift to run a suite was 7A on 2026-09-16. Shift 1B has been deferred
sixty times, six firings taking a substitute cloud row and fifty-four skipping, and its brief is
unchanged at three parts of work for the machine.

The runner facts are as 2026-11-08 left them: `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.4,
and `node_modules/` and `out/` both absent, so any firing that does get a row still installs and
builds from nothing.

This firing sent no notification. The condition the 2026-09-23 entry set is weekly unless
something on Jack's side of the repository changes, the eighth went on 2026-11-03 and the ninth
falls due on 2026-11-10; the workbook table, `src/` and `tests/` are all unchanged and the issue
and pull request counts are both still zero, so nothing arrived from outside. The checkout shape
is a runner fact this firing observed and wrote up itself, which is its own output and not a
change from outside, the same reasoning 2026-11-06, 2026-11-07 and 2026-11-08 recorded for their
own findings files; it also cost nothing and lost nothing, the fast-forward having put the tree
where it belonged. The ninth notification still falls due on 2026-11-10 and still carries the
routine question alone — whether the daily cloud routine should keep firing — with the
checkout-shape finding worth one clause at most, as a pointer to the findings file.

## 2026-11-10 — cloud shift, skipped

The fifty-fifth firing in a row to take no row. `TEST-STATE.md` named shift 1B,
`TEST-SHIFT.md`'s "Which shifts can run where" lists 1B as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11
through 2026-09-16. `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` is empty, so the table has
not changed since Jack last touched it on 2026-09-16, fifty-five days ago, and the cloud section's
substitution rule has nothing to substitute. Per that section this firing appended this entry,
rewrote `TEST-STATE.md`, committed and pushed, and stopped. No install, no build, no suite.

`git diff --stat da85a6b HEAD -- src tests` is empty: `src/` and `tests/` are unchanged since
`da85a6b` of 2026-09-16, now for the fifty-fifth rewrite running. The check was made in the form
`FINDINGS/2026-11-08-shallow-clone-history.md` prescribes — `git rev-parse
--is-shallow-repository` returned true, then `git fetch --unshallow origin main`, after which the
history is 88 commits from the root `9d1ccdc` of 2026-08-20, one more than yesterday's 87, the one
more being yesterday's own skip commit `4e80372`. Of the 73 commits since the `3e416c5` baseline,
61 are by `Claude` and 12 by `Jack Moore`, and the last by Jack Moore is still `da85a6b`.

The checkout arrived in yesterday's shape with one number changed, and the reflog behind it
contradicts one reading in `FINDINGS/2026-11-09-inherited-checkout.md`, so it is written up in
`FINDINGS/2026-11-10-frozen-git-snapshot.md`. `HEAD` was detached at `4e80372`, yesterday's close
commit and the current remote tip, the tree was clean, and the local branch `main` was two commits
behind at `57dcd3f` rather than one. The reason is that the `.git` restored into the container is a
fixed snapshot taken at 2026-11-08 02:08:30, not yesterday's: `.git/logs/refs/remotes/origin/main`
holds exactly two events, the 2026-11-08 depth-50 bootstrap fetch and this firing's own fetch at
2026-11-10 02:09:06, with no entry for 2026-11-09 even though that firing ran a fetch, a checkout
and a merge against the same `.git`, and the one pre-existing pack is dated 2026-11-08 02:08.
Writes inside `.git` therefore appear not to survive the container, the branch ref stays at the
2026-11-07 tip while the remote advances, and the gap should be 3 commits on 2026-11-11. Nothing
was lost: all fifty-five close commits are on the remote, and the three-command sequence —
`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` — took a
two-commit fast-forward with no change needed, since `merge --ff-only` takes any gap. Had
`git checkout main` been used alone it would today have reverted two firings rather than one,
deleting both `FINDINGS/2026-11-08-shallow-clone-history.md` and
`FINDINGS/2026-11-09-inherited-checkout.md`.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero
pull requests, open, closed or merged. That is the thirtieth date it has been made, and no answer
to anything under "What's waiting on Jack" has arrived through the repository on any of them.
Nothing has reached this repository from outside the routine in fifty-five days. Fifty-five
firings have now produced fifty-five skip entries and no test run, on 2026-09-17 through
2026-11-10, and the last shift to run a suite was 7A on 2026-09-16. Shift 1B has been deferred
sixty-one times, six firings taking a substitute cloud row and fifty-five skipping, and its brief
is unchanged at three parts of work for the machine.

The runner facts are as 2026-11-09 left them: `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.4,
and `node_modules/` and `out/` both absent, so any firing that does get a row still installs and
builds from nothing.

This firing sent the ninth notification. The condition the 2026-09-23 entry set is weekly unless
something on Jack's side of the repository changes; the eighth went on 2026-11-03, the ninth fell
due on 2026-11-10, and nothing arrived from outside to bring it forward or to add to it — the
workbook table, `src/` and `tests/` are all unchanged and the issue and pull request counts are
both still zero. It carried the routine question alone, whether the daily cloud routine should
keep firing, with one clause pointing at `FINDINGS/2026-11-10-frozen-git-snapshot.md`. The tenth
falls due on 2026-11-17 under the same condition.

## 2026-11-11 — cloud shift, skipped

The fifty-sixth firing in a row to take no row. `TEST-STATE.md` named shift 1B,
`TEST-SHIFT.md`'s "Which shifts can run where" lists 1B as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11
through 2026-09-16. `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` is empty, so the table has
not changed since Jack last touched it on 2026-09-16, fifty-six days ago, and the cloud section's
substitution rule again has nothing to substitute. Per that section this firing appended this
entry, rewrote `TEST-STATE.md`, committed and pushed, and stopped. No install, no build, no suite.

`git diff --stat da85a6b HEAD -- src tests` is empty: `src/` and `tests/` are unchanged since
`da85a6b` of 2026-09-16, now for the fifty-sixth rewrite running. The check was made in the form
`FINDINGS/2026-11-08-shallow-clone-history.md` prescribes — `git rev-parse
--is-shallow-repository` returned true, then `git fetch --unshallow origin main`, after which the
history is 89 commits from the root `9d1ccdc` of 2026-08-20, one more than yesterday's 88, the one
more being yesterday's own skip commit `e02a08c`. Of the 74 commits since the `3e416c5` baseline,
62 are by `Claude` and 12 by `Jack Moore`, and the last by Jack Moore is still `da85a6b`.

The checkout arrived in the shape `FINDINGS/2026-11-10-frozen-git-snapshot.md` predicted, with the
one number it predicted. `HEAD` was detached at `e02a08c`, yesterday's close commit and the current
remote tip, the tree was clean, and the local branch `main` was three commits behind at `57dcd3f`
rather than two. The three-command sequence took the three-commit fast-forward unchanged, as
`merge --ff-only` takes any gap, and the merge restored
`FINDINGS/2026-11-08-shallow-clone-history.md`, `FINDINGS/2026-11-09-inherited-checkout.md` and
`FINDINGS/2026-11-10-frozen-git-snapshot.md`, which `git checkout main` alone would have left
deleted along with three firings' log entries and state rewrites. The snapshot reading is now
confirmed twice rather than inferred once: `.git/logs/refs/remotes/origin/main` still holds exactly
two events, the 2026-11-08 02:08:30 bootstrap fetch ending at `57dcd3f` and this firing's own fetch
at 2026-11-11 02:09:19, with no entry for 2026-11-09 or 2026-11-10 even though both ran a fetch, a
checkout and a merge against this same `.git`, and the one pre-existing pack is still
`pack-7be55801c5032cc9fb75a501b038622adea3b6f3.pack` at 20,535,568 bytes dated 2026-11-08 02:08,
unchanged in name, size and date. Two days of writes are now missing rather than one, which is what
a fixed snapshot predicts and what an inherited-from-yesterday `.git` does not. The gap should be 4
commits on 2026-11-12. No findings file was written for this: it confirms an existing file rather
than correcting it, and the handling is unchanged.

The cloud section's "Before each commit, `git pull --rebase origin main`" cannot run in that order
as written, which no entry in fifty-six firings has recorded. With the shift's own writes to
`TEST-LOG.md` and `TEST-STATE.md` still unstaged it refuses with `cannot pull with rebase: You have
unstaged changes`, so the order that works is `git add`, `git commit`, then
`git pull --rebase origin main`, then `git push origin HEAD:main`. Run that way today the rebase
reported `Current branch main is up to date` and the push took `e02a08c..d89e579` on the first
attempt. The refusal is the expected response to a dirty tree and not a sign that anything is
wrong; a firing that meets it should stage and commit first rather than investigate.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero
pull requests, open, closed or merged. That is the thirty-first date it has been made, and no
answer to anything under "What's waiting on Jack" has arrived through the repository on any of
them. Nothing has reached this repository from outside the routine in fifty-six days; every one of
the 74 commits since `3e416c5` that is not Jack's twelve is a routine firing's. Fifty-six firings
have now produced fifty-six skip entries and no test run, on 2026-09-17 through 2026-11-11, and the
last shift to run a suite was 7A on 2026-09-16. Shift 1B has been deferred sixty-two times, six
firings taking a substitute cloud row and fifty-six skipping, and its brief is unchanged at three
parts of work for the machine.

The runner facts are as 2026-11-10 left them: `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.4,
and `node_modules/`, `out/` and `test-results/` all absent, so any firing that does get a row still
installs and builds from nothing.

This firing sent no notification. The condition the 2026-09-23 entry set is weekly unless something
on Jack's side of the repository changes; the ninth went on 2026-11-10 and the tenth falls due on
2026-11-17. Nothing arrived from outside to bring it forward — the workbook table, `src/` and
`tests/` are all unchanged and the issue and pull request counts are both still zero — and a
confirmation the routine produced about its own container is its own output and does not meet the
condition, which is the same reasoning 2026-11-06 through 2026-11-10 recorded.

## 2026-11-12 — cloud shift, skipped

The fifty-seventh firing running took no row. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, and `TEST-WORKBOOK.md` still marks
all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The seven outstanding rows are 1B, 3B, 4B, 5A, 5B, 6A and 7B, plus 7A's flake
half, and every one of them is local. The checkout was read only: no install, no build, no suite
run. `src/` and `tests/` are unchanged since `da85a6b` of 2026-09-16, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests` after `git fetch --unshallow origin main`, which was
needed again because the clone arrived shallow at depth 50 and `da85a6b` is 76 commits back.

The arrival gap was 5 commits, not the 4 that `FINDINGS/2026-11-10-frozen-git-snapshot.md` and this
file's 2026-11-11 entry both predicted. The cause is that the gap counts commits pushed since
`57dcd3f`, not days elapsed, and the 2026-11-11 firing pushed two — `d89e579`, its skip close, and
`2e455ad`, its addendum on the `git pull --rebase` ordering. The predictions had been made by adding
one per day, which also explains why 2026-11-11 arrived at 3 against a predicted 2. Traced, with the
rule to use instead, in `FINDINGS/2026-11-12-commit-gap-rule.md`; the handling is unchanged, since
`git merge --ff-only origin/main` takes a fast-forward of any size and it took this one without
complaint. That file is the fourteenth in `FINDINGS/` and the first since 2026-11-10.

The frozen-snapshot reading is now confirmed three times. On arrival
`.git/logs/refs/remotes/origin/main` held exactly one event, the 2026-11-08 02:08:30 bootstrap fetch
ending at `57dcd3f`, with no entry for 2026-11-09, 2026-11-10 or 2026-11-11, each of which ran a
fetch, a checkout and a merge against this same `.git`, and the one pre-existing pack was still
`pack-7be55801c5032cc9fb75a501b038622adea3b6f3.pack` at 20,535,568 bytes dated 2026-11-08 02:08,
unchanged in name, size and date. Three days of writes are now missing rather than two. `HEAD`
arrived detached at `2e455ad`, the remote tip, with a clean tree, so the merge restored nothing that
was not already in the working files; `git checkout main` alone would have reverted four firings'
log entries, state rewrites and six findings files.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the thirty-second date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Of the 76
commits since `3e416c5`, 64 are routine firings' and 12 carry Jack's git identity, the most recent
of those being `da85a6b` of 2026-09-16, itself a shift close rather than work from outside. Nothing
has reached this repository from outside the routine in fifty-seven days, and the last shift to run
a suite was 7A on 2026-09-16. Shift 1B has now been deferred sixty-three times, six firings taking a
substitute cloud row and fifty-seven skipping, and its brief is unchanged at three parts of work for
the machine.

The runner facts are as 2026-11-11 left them: `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.4, and
`node_modules/`, `out/` and `test-results/` all absent, so any firing that does get a row still
installs and builds from nothing. The working order recorded on 2026-11-11 was used again and held:
`git add`, `git commit`, `git pull --rebase origin main`, `git push origin HEAD:main`.

This firing sent no notification. The condition the 2026-09-23 entry set is weekly unless something
on Jack's side of the repository changes; the ninth went on 2026-11-10 and the tenth falls due on
2026-11-17. Nothing arrived from outside to bring it forward — the workbook table, `src/` and
`tests/` are all unchanged and the issue and pull request counts are both still zero — and a
correction the routine makes to its own earlier prediction about its own container is its own
output, which does not meet the condition, the same reasoning 2026-11-06 through 2026-11-11
recorded.

## 2026-11-13 — cloud shift, skipped

The fifty-eighth firing running took no row. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, and `TEST-WORKBOOK.md` still marks
all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The seven outstanding rows are 1B, 3B, 4B, 5A, 5B, 6A and 7B, plus 7A's flake
half, and every one of them is local. The checkout was read only: no install, no build, no suite
run. `src/` and `tests/` are unchanged since `da85a6b` of 2026-09-16, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests` after `git fetch --unshallow origin main`, which was
needed again because the clone arrived shallow at depth 50; `da85a6b` is 58 commits back and
`3e416c5` is 77, the 76 this entry's 2026-11-12 predecessor gave for `da85a6b` having been the
distance to `3e416c5` as it stood that day.

The frozen `.git` snapshot is gone. The arrival gap was 0, not the 6 that
`FINDINGS/2026-11-12-commit-gap-rule.md` predicted: `HEAD` arrived on the branch `main` rather
than detached, with local `main`, `origin/main` and the remote tip all at `4245f99`, and a clean
tree. The cause is not that `.git` writes began carrying forward — the reflog still holds exactly
one event — but that the image restored into the container is no longer the fixed 2026-11-08 one.
`.git/logs/refs/remotes/origin/main` holds a single bootstrap fetch dated 2026-11-13 02:08:26,
28 seconds before this firing began, and the pack is `pack-4235e996…` at 20,557,875 bytes dated
2026-11-13, where every firing from 2026-11-08 onward found `pack-7be55801…` at 20,535,568 bytes
dated 2026-11-08. The bootstrap also now creates and checks out the local branch at the tip one
second after fetching, which is what makes the gap 0 rather than small. Traced in
`FINDINGS/2026-11-13-snapshot-replaced.md`, the fifteenth file in `FINDINGS/`; one firing cannot
tell whether this is a one-off or the new steady state.

The three-command arrival sequence was run anyway and is now a no-op: `git fetch origin main`
reported nothing to do, `git checkout main` was already there, and `git merge --ff-only
origin/main` reported `Already up to date`. It is still the right thing to run, because the
sequence is correct under both arrival shapes and a firing cannot establish which one the next
firing gets. What is ruled out is predicting the gap from the previous firing's push count; the
number is read with `git rev-list --count main..origin/main` after a fetch.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero
pull requests, open, closed or merged. That is the thirty-third date it has been made, and no
answer to anything under "What's waiting on Jack" has arrived through the repository on any of
them. Of the 77 commits since `3e416c5`, 65 are routine firings' and 12 carry Jack's git identity,
the most recent of those being `da85a6b` of 2026-09-16, itself a shift close rather than work from
outside. Nothing has reached this repository from outside the routine in fifty-eight days, and the
last shift to run a suite was 7A on 2026-09-16. Shift 1B has now been deferred sixty-four times,
six firings taking a substitute cloud row and fifty-eight skipping, and its brief is unchanged at
three parts of work for the machine.

The runner facts are as 2026-11-12 left them: `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.4,
and `node_modules/`, `out/` and `test-results/` all absent, so any firing that does get a row
still installs and builds from nothing.

This firing sent no notification. The condition the 2026-09-23 entry set is weekly unless
something on Jack's side of the repository changes; the ninth went on 2026-11-10 and the tenth
falls due on 2026-11-17. Nothing arrived from outside to bring it forward — the workbook table,
`src/` and `tests/` are all unchanged and the issue and pull request counts are both still zero —
and a change in how the routine's own container is provisioned, observed by the routine itself, is
its own output rather than Jack's, which does not meet the condition. That is the same reasoning
2026-11-06 through 2026-11-12 recorded.

## 2026-11-14 — cloud shift, skipped

The fifty-ninth firing running took no row. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, and `TEST-WORKBOOK.md` still marks
all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The seven outstanding rows are 1B, 3B, 4B, 5A, 5B, 6A and 7B, plus 7A's flake
half, and every one of them is local. The checkout was read only: no install, no build, no suite
run. `src/` and `tests/` are unchanged since `da85a6b` of 2026-09-16, confirmed by an empty
`git diff --stat da85a6b HEAD -- src tests` after `git fetch --unshallow origin main`, which was
needed again because the clone arrived shallow at depth 50; after unshallowing the history is 93
commits from the root, with `da85a6b` 59 commits back and `3e416c5` 78.

The frozen `.git` snapshot is not gone, and the 2026-11-13 entry above was wrong to say so. A
third arrival shape appeared — `HEAD` detached at the remote tip `e4d58ec` while both
`refs/heads/main` and `refs/remotes/origin/main` read `4245f99`, the tree clean, and the gap 1
after fetching — and the `.git` holding those refs is dated 2026-11-13: the pack is
`pack-4235e996…` at 20,557,875 bytes dated 2026-11-13 and the bootstrap fetch in
`.git/logs/refs/remotes/origin/main` is dated 2026-11-13 02:08:25, a day before this firing began.
So the image is fixed again, as 2026-11-08 through 2026-11-12 found, and was re-snapshotted once
between 2026-11-12 and 2026-11-13 rather than beginning to be cloned per firing. One mechanism
covers all three shapes: provisioning tops the working tree up to the current remote tip and
leaves the branch refs at whatever the image holds, which detaches `HEAD` when the image is behind
and does nothing when the image is already current. On this firing the top-up wrote six loose
objects at 2026-11-14 02:08:26 — the exact closure of `e4d58ec` against the packed `4245f99`, one
commit, two trees and three blobs for the three files that commit touched — and moved `HEAD` with
an empty reason field in `.git/logs/HEAD`. Traced in
`FINDINGS/2026-11-14-provisioning-top-up.md`, the sixteenth file in `FINDINGS/`, which names what
would falsify it on 2026-11-15.

The three-command arrival sequence was a rescue again rather than the no-op it was on 2026-11-13.
`FINDINGS/2026-11-10-frozen-git-snapshot.md`'s warning that `git checkout main` reverts the tree to
the image's commit applied, `main` being `4245f99` while the tree was at `e4d58ec`, and the order
is what made it safe: `git fetch origin main` moved `origin/main` to the tip, `git checkout main`
reverted the tree as warned, and `git merge --ff-only origin/main` put it back. Reading the gap
with `git rev-list --count main..origin/main` after a fetch rather than predicting it stays the
rule; what the 2026-11-12 prediction of 6 got wrong was counting from the previous firing instead
of from the date the image was taken.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero
pull requests, open, closed or merged. That is the thirty-fourth date it has been made, and no
answer to anything under "What's waiting on Jack" has arrived through the repository on any of
them. Of the 78 commits since `3e416c5`, 66 are routine firings' and 12 carry Jack's git identity,
the most recent of those being `da85a6b` of 2026-09-16, itself a shift close rather than work from
outside. Nothing has reached this repository from outside the routine in fifty-nine days, and the
last shift to run a suite was 7A on 2026-09-16. Shift 1B has now been deferred sixty-five times,
six firings taking a substitute cloud row and fifty-nine skipping, and its brief is unchanged at
three parts of work for the machine.

The runner facts are as 2026-11-13 left them: `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.4,
and `node_modules/`, `out/` and `test-results/` all absent, so any firing that does get a row
still installs and builds from nothing.

This firing sent no notification. The condition the 2026-09-23 entry set is weekly unless
something on Jack's side of the repository changes; the ninth went on 2026-11-10 and the tenth
falls due on 2026-11-17. Nothing arrived from outside to bring it forward — the workbook table,
`src/` and `tests/` are all unchanged and the issue and pull request counts are both still zero —
and a correction to how this routine reads its own container, observed by the routine itself, is
its own output rather than Jack's, which does not meet the condition. That is the same reasoning
2026-11-06 through 2026-11-13 recorded.

## 2026-11-15 — cloud shift, skipped

The sixtieth firing running took no row. `TEST-STATE.md` named shift 1B, which `TEST-SHIFT.md`'s
"Which shifts can run where" lists as local, and `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 —
its table unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. The
seven outstanding rows are 1B, 3B, 4B, 5A, 5B, 6A and 7B, plus 7A's flake half, and every one of
them is local. The checkout was read only: no install, no build, no suite run. `src/` and `tests/`
are unchanged since `da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD --
src tests` after `git fetch --unshallow origin main`, which was needed again because the clone
arrived shallow at depth 50; after unshallowing the history is 94 commits from the root, with
`da85a6b` 60 commits back and `3e416c5` 79.

The falsification test `FINDINGS/2026-11-14-provisioning-top-up.md` set passed in full, which is
the first time this routine has checked a prediction about its own container and had it hold. All
three named conditions arrived: `.git` held the same `pack-4235e996…` at 20,557,875 bytes dated
2026-11-13 02:08:25, identical to yesterday's reading down to the byte and the second rather than
merely the same date; `refs/heads/main` and `refs/remotes/origin/main` both arrived at `4245f99`
with `HEAD` detached at the tip `eaad6a7` and the tree clean; and provisioning wrote 12 loose
objects at 2026-11-15 02:08:45 that are the exact closure of `e4d58ec` and `eaad6a7` against the
packed `4245f99` — two commits, four trees and six blobs, six per commit for the three files each
touched. So the image is the same 2026-11-13 clone for a third firing, the top-up mechanism holds,
and the gap read with `git rev-list --count main..origin/main` after the fetch was 2, being the two
commits pushed since the image was taken. Recorded with the arrival table extended to a fourth date
in `FINDINGS/2026-11-15-image-held.md`, the seventeenth file in `FINDINGS/`. Predicting the gap
stays ruled out; that 2 is one more than yesterday's 1 follows from one firing having pushed once in
between, not from a rule.

The arrival sequence was a rescue again rather than a no-op. The warning in
`FINDINGS/2026-11-10-frozen-git-snapshot.md` that `git checkout main` reverts the tree to the
image's commit applied, `main` being `4245f99` while the tree was at `eaad6a7`, and the order is
what made it safe: `git fetch origin main` moved `origin/main` to the tip, the checkout reverted
the tree as warned, and
`git merge --ff-only origin/main` put it back, reporting 4 files changed and 368 insertions.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the thirty-fifth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Of the 79
commits since `3e416c5`, 67 are routine firings' and 12 carry Jack's git identity, the most recent
of those still `da85a6b` of 2026-09-16, itself a shift close rather than work from outside. Nothing
has reached this repository from outside the routine in sixty days, and the last shift to run a
suite was 7A on 2026-09-16. Shift 1B has now been deferred sixty-six times, six firings taking a
substitute cloud row and sixty skipping, and its brief is unchanged at three parts of work for the
machine.

The runner facts are as 2026-11-14 left them: `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.4, and
`node_modules/`, `out/` and `test-results/` all absent, so any firing that does get a row still
installs and builds from nothing.

This firing sent no notification. The condition the 2026-09-23 entry set is weekly unless something
on Jack's side of the repository changes; the ninth went on 2026-11-10 and the tenth falls due on
2026-11-17. Nothing arrived from outside to bring it forward — the workbook table, `src/` and
`tests/` are all unchanged and the issue and pull request counts are both still zero — and a
prediction about this container that the routine made and checked itself is its own output rather
than Jack's, which does not meet the condition. That is the same reasoning 2026-11-06 through
2026-11-14 recorded.

## 2026-11-16 — cloud shift, skipped

The sixty-first firing running took no row. `TEST-STATE.md` named shift 1B, which `TEST-SHIFT.md`'s
"Which shifts can run where" lists as local, and `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 —
its table unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. The
seven outstanding rows are 1B, 3B, 4B, 5A, 5B, 6A and 7B, plus 7A's flake half, and every one of
them is local. The checkout was read only: no install, no build, no suite run. `src/` and `tests/`
are unchanged since `da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD --
src tests` after `git fetch --unshallow origin main`, which was needed again because the clone
arrived shallow at depth 50; after unshallowing the history is 95 commits from the root, with
`da85a6b` 61 commits back and `3e416c5` 80.

The container image has now held for a fourth firing. `.git` arrived with the same
`pack-4235e996…` at 20,557,875 bytes dated 2026-11-13 02:08:25, identical to the three previous
readings down to the byte and the second; `refs/heads/main` and `refs/remotes/origin/main` both at
`4245f99` with `HEAD` detached at the tip `1d60683` and the tree clean, which is the detached shape
of 2026-11-08 through 2026-11-12 and 2026-11-14 through 2026-11-15. Provisioning wrote 18 loose
objects at 2026-11-16 02:09:07, and `comm` against `git rev-list --objects 4245f99..1d60683` shows
them to be its exact closure with nothing on either side: 3 commits, 6 trees and 9 blobs, six per
commit for the three files each of `e4d58ec`, `eaad6a7` and `1d60683` touched. That is the first
time the six-per-commit reading of `FINDINGS/2026-11-14-provisioning-top-up.md` has been taken at
three commits rather than two, so the top-up mechanism holds at n=3 as well; it fits in two
sentences, so no eighteenth `FINDINGS/` file was written for it. The gap read with `git rev-list
--count main..origin/main` after the fetch was 3, being the three commits pushed since the image was
taken; predicting it stays ruled out, and that 3 is one more than the 2 of 2026-11-15 follows from
one firing having pushed once in between rather than from a rule.

The arrival sequence was a rescue again rather than a no-op. `main` was `4245f99` while the tree was
at `1d60683`, so the warning in `FINDINGS/2026-11-10-frozen-git-snapshot.md` applied: the fetch
moved `origin/main` to the tip, `git checkout main` reverted the tree as warned, and `git merge
--ff-only origin/main` put it back, reporting 5 files changed and 522 insertions. `HEAD`'s reflog
held two entries, both dated 2026-11-13 02:08:25, and `origin/main`'s held one `fetch --no-progress
--depth 50 origin main: storing head` at the same second, so nothing either the 2026-11-14 or the
2026-11-15 firing wrote inside `.git` reached this one.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the thirty-sixth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Of the 80
commits since `3e416c5`, 68 are routine firings' and 12 carry Jack's git identity, the most recent
of those still `da85a6b` of 2026-09-16, itself a shift close rather than work from outside. Nothing
has reached this repository from outside the routine in sixty-one days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred sixty-seven times — six firings
taking a substitute cloud row and sixty-one skipping.

The runner facts are as 2026-11-15 left them: `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.4, and
`node_modules/`, `out/` and `test-results/` all absent, so any firing that does get a row still
installs and builds from nothing.

This firing sent no notification. The condition the 2026-09-23 entry set is weekly unless something
on Jack's side of the repository changes; the ninth went on 2026-11-10 and the tenth falls due on
2026-11-17. Nothing arrived from outside to bring it forward — the workbook table, `src/` and
`tests/` are all unchanged and the issue and pull request counts are both still zero — and a reading
of this container that the routine took itself is its own output rather than Jack's, which does not
meet the condition. That is the same reasoning 2026-11-06 through 2026-11-15 recorded.

## 2026-11-17 — cloud shift, skipped

The sixty-second firing running took no row. `TEST-STATE.md` named shift 1B, which `TEST-SHIFT.md`'s
"Which shifts can run where" lists as local, and `TEST-WORKBOOK.md` still marks all six
cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through 2026-09-16 —
its table unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. The
seven outstanding rows are 1B, 3B, 4B, 5A, 5B, 6A and 7B, plus 7A's flake half, and every one of
them is local. The checkout was read only: no install, no build, no suite run. `src/` and `tests/`
are unchanged since `da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD --
src tests` after `git fetch --unshallow origin main`, which was needed again because the clone
arrived shallow at depth 50; after unshallowing the history is 96 commits from the root, with
`da85a6b` 62 commits back and `3e416c5` 81.

The container image has now held for a fifth firing, and this one earned an eighteenth `FINDINGS/`
file at `FINDINGS/2026-11-17-image-fifth-firing.md` rather than a log paragraph, because it corrects
two things rather than only extending one. `.git` arrived with the same `pack-4235e996…` at
20,557,875 bytes dated 2026-11-13 02:08:25, identical to the four previous readings down to the byte
and the second, with `refs/heads/main` and `refs/remotes/origin/main` both at `4245f99`, `HEAD`
detached at the tip `cbb59ae` and the tree clean. Provisioning wrote 22 loose objects at 2026-11-17
02:08:15, and a `diff` against `git rev-list --objects 4245f99..cbb59ae` shows them to be its exact
closure with nothing on either side: 4 commits, 7 trees and 11 blobs. That is 22 where the
"six per commit" wording of `FINDINGS/2026-11-15-image-held.md` predicts 24, because `cbb59ae` wrote
no findings file and so cost one commit, one tree and two blobs rather than six; the rule is the
closure of the commits pushed since the image was taken, and a commit's share is whatever it
touched. The top-up mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md` now holds at one, two,
three and four commits.

The second correction is to the count of reflogs. There are three files under `.git/logs`, not two:
`.git/logs/refs/remotes/origin/main` and `.git/logs/refs/heads/main` each held one bootstrap event
at 1794535705, which is 2026-11-13 02:08:25, while `.git/logs/HEAD` held three — those same two
image-build entries and one unlabelled top-up entry at 1794881295, which is 2026-11-17 02:08:15,
moving `HEAD` from `4245f99` to `cbb59ae`. A later firing counting lines in `.git/logs/HEAD` should
expect three. What the earlier claim was for is unchanged: no entry in any of the three was written
by a previous firing's container, so expecting a firing's own `.git` writes to reach the next one
stays ruled out on every date from 2026-11-08 to 2026-11-17.

The arrival sequence was a rescue again rather than a no-op. `main` was `4245f99` while the tree was
at `cbb59ae`, so the warning in `FINDINGS/2026-11-10-frozen-git-snapshot.md` applied: the fetch
moved `origin/main` to the tip, `git checkout main` reverted the tree as warned, and `git merge
--ff-only origin/main` put it back. The gap read with `git rev-list --count main..origin/main` after
the fetch was 4, being the four commits pushed since the image was taken; predicting it stays ruled
out, and that 4 is one more than the 3 of 2026-11-16 follows from one firing having pushed once in
between rather than from a rule.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the thirty-seventh date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Of the 81
commits since `3e416c5`, 69 are routine firings' and 12 carry Jack's git identity, the most recent
of those still `da85a6b` of 2026-09-16, itself a shift close rather than work from outside. Nothing
has reached this repository from outside the routine in sixty-two days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred sixty-eight times — six firings
taking a substitute cloud row and sixty-two skipping.

The runner facts are as 2026-11-16 left them: `xvfb-run` at `/usr/bin/xvfb-run`, Node v22.23.4, and
`node_modules/`, `out/` and `test-results/` all absent, so any firing that does get a row still
installs and builds from nothing.

This firing sent the tenth notification. The condition the 2026-09-23 entry set is weekly unless
something on Jack's side of the repository changes, the ninth went on 2026-11-10, and 2026-11-17 is
the date this file's predecessor named as due. It carries the routine question alone — whether the
daily cloud routine should keep firing, given that sixty-two consecutive dates have had no
cloud-capable row to take — since nothing else has changed: the workbook table, `src/` and `tests/`
are all unchanged and the issue and pull request counts are both still zero. The eleventh falls due
on 2026-11-24.

## 2026-11-18 — cloud shift, skipped

No row was taken, which makes this the sixty-third consecutive firing to run and skip. `TEST-STATE.md`
named shift 1B, `TEST-SHIFT.md`'s "Which shifts can run where" lists 1B as local, and
`TEST-WORKBOOK.md` still marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review
half, 2026-09-11 through 2026-09-16 — its table unchanged, confirmed by an empty `git diff --stat
da85a6b HEAD -- TEST-WORKBOOK.md`. The seven outstanding rows are 1B, 3B, 4B, 5A, 5B, 6A and 7B,
plus 7A's flake half, and every one of them is local. The checkout was read only: no install, no
build, no suite run. `src/` and `tests/` are unchanged since `da85a6b` of 2026-09-16, confirmed by
an empty `git diff --stat da85a6b HEAD -- src tests` after `git fetch --unshallow origin main`,
which was needed again because the clone arrived shallow at depth 50; after unshallowing the history
is 97 commits from the root, with `da85a6b` 63 commits back and `3e416c5` 82.

The container image moved. It had held for the five firings of 2026-11-13 through 2026-11-17 at
`pack-4235e996…`, 20,557,875 bytes dated 2026-11-13 02:08:25; this firing arrived with
`pack-ad60b3ff…`, 20,573,546 bytes dated 2026-11-18 02:09:07, which is 15,671 bytes larger. That
earned a nineteenth `FINDINGS/` file at `FINDINGS/2026-11-18-image-moved.md`, because it ends the
five-firing run the previous two files were built on and sets out the lineage of all three images
seen so far. The three image dates are 2026-11-08, 2026-11-13 and 2026-11-18, five days apart
apiece, and the first two each served exactly five firings; two intervals is not a schedule, and no
prediction of the next rebuild is made.

The arrival shape was the gap-0 one, for the second time ever and the first since the top-up
mechanism was understood. Because the image was taken at 2026-11-18 02:09:07 and the remote tip was
still `e920de8` from the 2026-11-17 push, provisioning had nothing to top up: `HEAD` arrived
attached to `main` at the tip, `git rev-list --count main..origin/main` after the fetch read 0,
`.git/objects` held zero loose objects, and `.git/logs/HEAD` held two lines rather than three. The
arrival sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was
a no-op rather than a rescue, as on 2026-11-13. Two things that the previous two findings files
asserted came out as they predict: zero loose objects is the closure of no commits, which is the
fifth value the top-up mechanism has been read at after 1, 2, 3 and 4; and the three
`.git/logs/HEAD` entries of 2026-11-17 decompose into the image's two plus the top-up's one, since
with no top-up there are two. Every entry in all three files under `.git/logs` shares the timestamp
1794967747, the same second as the pack, so expecting a firing's own `.git` writes to reach the next
one stays ruled out on every date from 2026-11-08 to 2026-11-18.

One number in `TEST-STATE.md` was wrong and is corrected: Node is v22.23.5 on this image, not the
v22.23.4 the file has carried since 2026-11-16. `xvfb-run` is still at `/usr/bin/xvfb-run`, and
`node_modules/`, `out/` and `test-results/` are still all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the thirty-eighth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in sixty-three days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred sixty-nine times — six firings taking
a substitute cloud row and sixty-three skipping.

No notification was sent. The condition the 2026-09-23 entry set is weekly unless something on
Jack's side of the repository changes, the tenth went on 2026-11-17, and the eleventh falls due on
2026-11-24. Nothing on his side changed: the workbook table, `src/` and `tests/` are all unchanged
and the issue and pull request counts are both still zero. The image move and the findings file are
this firing's own output and its own reading of its own container, which the 2026-11-06 entry
established does not meet the condition.

## 2026-11-19 — cloud shift, skipped

No row was taken, which makes this the sixty-fourth consecutive firing to run and skip.
`TEST-STATE.md` named shift 1B, `TEST-SHIFT.md`'s "Which shifts can run where" lists 1B as local,
and `TEST-WORKBOOK.md` still marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's
review half, 2026-09-11 through 2026-09-16 — its table unchanged, confirmed by an empty `git diff
--stat da85a6b HEAD -- TEST-WORKBOOK.md`. The seven outstanding rows are 1B, 3B, 4B, 5A, 5B, 6A and
7B, plus 7A's flake half, and every one of them is local. The checkout was read only: no install, no
build, no suite run. `src/` and `tests/` are unchanged since `da85a6b` of 2026-09-16, confirmed by
an empty `git diff --stat da85a6b HEAD -- src tests` after `git fetch --unshallow origin main`,
which was needed again because the clone arrived shallow at depth 50; after unshallowing the history
is 98 commits from the root, with `da85a6b` 64 commits back and `3e416c5` 83.

The container image moved again, one day after the last move. The third image held for one firing
only, 2026-11-18, at `pack-ad60b3ff…`, 20,573,546 bytes dated 2026-11-18 02:09:07; this firing
arrived with `pack-d8aeb08a…`, 20,576,948 bytes dated 2026-11-19 02:08:22, which is 3,402 bytes
larger. That earned a twentieth `FINDINGS/` file at
`FINDINGS/2026-11-19-image-moved-after-one-firing.md`, because the four image dates are now
2026-11-08, 2026-11-13, 2026-11-18 and 2026-11-19 — intervals of five days, five days and one day —
which settles that the two five-day gaps the 2026-11-18 file described were not a cadence. That file
declined to predict the next rebuild and the decline was right; predicting it stays ruled out. The
same file also notes, hedged, that the three byte deltas between consecutive images are 22,307,
15,671 and 3,402 against five, five and one of the routine's commits pushed inside those intervals,
which is consistent with the pack growing by what was pushed rather than by elapsed time.

The arrival shape was the gap-0 one for the third time, after 2026-11-13 and 2026-11-18. The image
was taken at 2026-11-19 02:08:22 and the remote tip was still `a2f1d46` from the 2026-11-18 push, so
provisioning had nothing to top up: `HEAD` arrived attached to `main` at the tip, `git rev-list
--count main..origin/main` after the fetch read 0, `.git/objects` held zero loose objects, and
`.git/logs/HEAD` held two lines. That is the sixth reading of the top-up mechanism of
`FINDINGS/2026-11-14-provisioning-top-up.md` and the third at 0, after 1, 2, 3 and 4. The arrival
sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a no-op
rather than a rescue. Every entry in all three files under `.git/logs` carries 1795054102 or
1795054103, which are 2026-11-19 02:08:22 and 02:08:23, the pack's second and the one after it, so
expecting a firing's own `.git` writes to reach the next one stays ruled out on every date from
2026-11-08 to 2026-11-19.

One limit of the pack reading was noticed on the way and is recorded in the findings file. Today's
pack is dated within a minute of the firing, and a same-minute pack cannot by itself distinguish an
image rebuilt that morning from a clone taken fresh at provisioning. What rules the second
explanation out for this container is the four firings of 2026-11-14 through 2026-11-17, which each
arrived with a pack dated 2026-11-13. A later firing should record the signature and compare it to
the previous one, and not read a build time out of a same-minute date.

Nothing in `TEST-STATE.md` needed correcting this time. Node is v22.23.5, as the file has said since
2026-11-18, `xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/`
are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the thirty-ninth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in sixty-four days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred seventy times — six firings taking a
substitute cloud row and sixty-four skipping. The timing gap is untouched and held for the
sixty-eighth shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The condition the 2026-09-23 entry set is weekly unless something on
Jack's side of the repository changes, the tenth went on 2026-11-17, and the eleventh falls due on
2026-11-24. Nothing on his side changed: the workbook table, `src/` and `tests/` are all unchanged
and the issue and pull request counts are both still zero. The image move and the findings file are
this firing's own output and its own reading of its own container, which the 2026-11-06 entry
established does not meet the condition.

## 2026-11-20 — cloud shift, skipped

No row was taken, which makes this the sixty-fifth consecutive firing to run and skip.
`TEST-STATE.md` named shift 1B, `TEST-SHIFT.md`'s "Which shifts can run where" lists 1B as local,
and `TEST-WORKBOOK.md` still marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's
review half, 2026-09-11 through 2026-09-16 — its table unchanged, confirmed by an empty `git diff
--stat da85a6b HEAD -- TEST-WORKBOOK.md`. The seven outstanding rows are 1B, 3B, 4B, 5A, 5B, 6A and
7B, plus 7A's flake half, and every one of them is local. The checkout was read only: no install, no
build, no suite run. `src/` and `tests/` are unchanged since `da85a6b` of 2026-09-16, confirmed by
an empty `git diff --stat da85a6b HEAD -- src tests` after `git fetch --unshallow origin main`,
which was needed again because the clone arrived shallow at depth 50; after unshallowing the history
is 99 commits from the root, with `da85a6b` 65 commits back and `3e416c5` 84.

The container image did not move. The pack read before unshallowing was
`pack-d8aeb08a8dbe56fd46ae8dde0f86b6bd6b7b1047`, 20,576,948 bytes, dated 2026-11-19 02:08:22 —
byte for byte and second for second the signature 2026-11-19 recorded, so the fourth image has now
served two firings and the one-firing life of the third image did not repeat. The four image dates
stay 2026-11-08, 2026-11-13, 2026-11-18 and 2026-11-19, so no interval changed and nothing here
revives predicting the next rebuild, which stays ruled out. That is two sentences' worth and earned
no findings file; `FINDINGS/` still holds twenty files, the twentieth being
`FINDINGS/2026-11-19-image-moved-after-one-firing.md`. An image holding was already recorded once,
on 2026-11-15, in `FINDINGS/2026-11-15-image-held.md`.

The arrival shape was the detached one — the tenth of the thirteen readings taken since 2026-11-08
to come out that way, the other three being the gap-0 shape, and the second at a gap of 1 after
2026-11-14. The image was taken at 2026-11-19 02:08:22, before the 2026-11-19 push of
`6883ee6`, so provisioning had one commit to top up: the working tree arrived at `6883ee6` with
`HEAD` detached, `git rev-parse --abbrev-ref HEAD` reading `HEAD`, `main` and `origin/main` both
stale at `a2f1d46`, `git status --short` clean, and `git rev-list --count main..origin/main` reading
1 after the fetch and 0 after the merge. `.git/objects` held six loose objects, which is consistent,
hedged, with the closure of that one commit — commit, root tree, `FINDINGS/` tree and the three
blobs it wrote — and so with the share rule of `FINDINGS/2026-11-17-image-fifth-firing.md` rather
than with six per commit. This time the arrival sequence `git fetch origin main`, `git checkout
main`, `git merge --ff-only origin/main` was a rescue and not a no-op: the checkout reverted the
working tree to `a2f1d46` and the merge fast-forwarded it back to `6883ee6`, which is what the
fetch-first ordering is for. That is the seventh reading of the top-up mechanism of
`FINDINGS/2026-11-14-provisioning-top-up.md`, now seen at gaps of 0, 1, 2, 3 and 4.

`.git/logs/HEAD` held three lines rather than two, and the third is this firing's own provisioning,
not the last firing's work. Its first two carry 1795054102, which is 2026-11-19 02:08:22, the pack's
own second; the third carries 1795140558, which is 2026-11-20 02:09:18, about ninety seconds before
this shift's first command, and records the move from `a2f1d46` to `6883ee6`. `.git/logs/refs/heads/
main` and `.git/logs/refs/remotes/origin/main` each hold one line, both stamped 1795054102. Nothing
written inside `.git` by the 2026-11-19 firing, which committed and pushed, is present, so expecting
a firing's own `.git` writes to reach the next one stays ruled out on every date from 2026-11-08 to
2026-11-20.

One thing was confirmed on the way rather than found: reading the image's pack before unshallowing
is what keeps the reading clean. The unshallow wrote a second pack of its own,
`pack-523af819…` at 793,799 bytes dated 2026-11-20 02:10:04, which after the fact is told from the
image's pack by size and date but would be ambiguous to a firing that unshallowed first. Nothing in
`TEST-STATE.md` needed correcting. Node is v22.23.5, `xvfb-run` is at `/usr/bin/xvfb-run`, and
`node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the fortieth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in sixty-five days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred seventy-one times — six firings
taking a substitute cloud row and sixty-five skipping. The timing gap is untouched and held for the
sixty-ninth shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The condition the 2026-09-23 entry set is weekly unless something on
Jack's side of the repository changes, the tenth went on 2026-11-17, and the eleventh falls due on
2026-11-24. Nothing on his side changed: the workbook table, `src/` and `tests/` are all unchanged
and the issue and pull request counts are both still zero. The image holding and the pack-reading
order are this firing's own reading of its own container, which the 2026-11-06 entry established
does not meet the condition.

## 2026-11-21 — cloud shift, skipped

This firing took no row, the sixty-sixth running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md` and the commit:
no install, no build, no suite run. `src/` and `tests/` are also unchanged since `da85a6b` of
2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 100 commits from the root,
with `da85a6b` 66 back and `3e416c5` 85.

The container image held for a second firing running, making three firings served by the fourth
image. The pack read before unshallowing was `pack-d8aeb08a…` at 20,576,948 bytes dated
2026-11-19 02:08:22 — byte for byte and second for second what 2026-11-19 and 2026-11-20 both
recorded. The four known image dates are still 2026-11-08, 2026-11-13, 2026-11-18 and 2026-11-19, so
no interval changed and predicting the next rebuild stays ruled out. That is two sentences' worth and
earned no findings file; `FINDINGS/` still holds twenty files, the twentieth being
`FINDINGS/2026-11-19-image-moved-after-one-firing.md`.

The arrival shape was the detached one — the eleventh of fourteen readings taken since 2026-11-08 to
come out that way, the other three being the gap-0 shape — and the gap was 2, the first 2 since
2026-11-15. The working tree arrived at the remote tip `df8b20c`, `git rev-parse --abbrev-ref HEAD`
read `HEAD`, `main` and `origin/main` were both stale at the image's `a2f1d46`, `git status --short`
was clean, and `git rev-list --count main..origin/main` read 2 after the fetch and 0 after the merge.
The sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a
rescue and not a no-op: the checkout reverted the working tree to `a2f1d46` and the merge
fast-forwarded it back to `df8b20c`, which is what the fetch-first ordering is for. That is the
eighth reading of the top-up mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md`, still seen
only at gaps of 0, 1, 2, 3 and 4.

`.git/objects` held ten loose objects, and the share rule of
`FINDINGS/2026-11-17-image-fifth-firing.md` accounts for all ten: `6883ee6` wrote a findings file, a
log entry and the state file, which is six objects — commit, root tree, `FINDINGS/` tree and three
blobs — and `df8b20c` wrote a log entry and the state file, which is four. Six per commit would have
predicted twelve. This is the first reading at a gap of 2 whose two commits differ in shape, so it is
the first to separate the two rules by arithmetic rather than by a single commit's count, which is
worth one line here and no more. `.git/logs/HEAD` held three lines, the first two stamped 1795054102
for 2026-11-19 02:08:22, the pack's own second, and the third stamped 1795226907 for 2026-11-21
02:08:27, which is this firing's own provisioning and records the move from `a2f1d46` to `df8b20c`.
`.git/logs/refs/heads/main` and `.git/logs/refs/remotes/origin/main` each held one line, both stamped
1795054102, so nothing the 2026-11-20 firing wrote inside `.git` survived into this one, and that
expectation stays ruled out on every date from 2026-11-08 to 2026-11-21.

The pack-reading order of the 2026-11-20 entry held again: the unshallow wrote a second pack of its
own, `pack-25683c89…` at 799,805 bytes dated 2026-11-21 02:09, which a firing that unshallowed first
would have had to tell from the image's pack by size alone. Nothing in `TEST-STATE.md` needed
correcting. Node is v22.23.5, `xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and
`test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the forty-first date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in sixty-six days, the last shift to run a suite
was 7A on 2026-09-16, and shift 1B has now been deferred seventy-two times — six firings taking a
substitute cloud row and sixty-six skipping. The timing gap is untouched and held for the seventieth
shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and
`bookrender` 4.0 against 420.3.

No notification was sent. The condition the 2026-09-23 entry set is weekly unless something on
Jack's side of the repository changes, the tenth went on 2026-11-17, and the eleventh falls due on
2026-11-24. Nothing on his side changed: the workbook table, `src/` and `tests/` are all unchanged
and the issue and pull request counts are both still zero. The image holding and the ten-object
reading are this firing's own reading of its own container, which the 2026-11-06 entry established
does not meet the condition.

## 2026-11-22 — cloud shift, skipped

This firing took no row, the sixty-seventh running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 101 commits from the root,
with `da85a6b` 67 back and `3e416c5` 86 back.

The container image held for a third firing running, making four firings served by the fourth image.
The pack read before unshallowing was `pack-d8aeb08a…` at 20,576,948 bytes dated 2026-11-19
02:08:22 — byte for byte and second for second what 2026-11-19, 2026-11-20 and 2026-11-21 all
recorded. The four known image dates are still 2026-11-08, 2026-11-13, 2026-11-18 and 2026-11-19, so
no interval changed and predicting the next rebuild stays ruled out. The unshallow again wrote a pack
of its own, `pack-c891ce12…` at 801,547 bytes dated 2026-11-22 02:09, which is why the image's pack
is read before unshallowing and not after.

The arrival shape was the detached one — the twelfth of fifteen readings taken since 2026-11-08 to
come out that way, the other three being the gap-0 shape — and the gap was 3, the first 3 since
2026-11-16. The working tree arrived at the remote tip `d51903c`, `git rev-parse --abbrev-ref HEAD`
read `HEAD`, `main` and `origin/main` were both stale at the image's `a2f1d46`, `git status --short`
was clean, and `git rev-list --count main..origin/main` read 3 after the fetch and 0 after the merge.
The sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a
rescue and not a no-op: the checkout reverted the working tree to `a2f1d46` and the merge
fast-forwarded it back to `d51903c`, which is what the fetch-first ordering is for. That is the ninth
reading of the top-up mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md`, still seen only at
gaps of 0, 1, 2, 3 and 4.

`.git/objects` held fourteen loose objects, and this is the first firing to predict that count before
taking it rather than account for it afterwards. The share rule of
`FINDINGS/2026-11-17-image-fifth-firing.md` applied to the three commits in the gap gives 6 for
`6883ee6`, which wrote a findings file, a log entry and the state file, and 4 each for `df8b20c` and
`d51903c`, which wrote a log entry and the state file; 6 plus 4 plus 4 is 14, the reading was 14, and
six per commit would have predicted 18. All fourteen objects are attributed one by one, by type and
path, in `FINDINGS/2026-11-22-object-share-predicted.md`, which also records why the two later
commits cost four and not six: the `FINDINGS` tree `ff98605` and the findings blob `9500aef` are
written once by `6883ee6` and reused unchanged, so a findings file is charged to the commit that adds
it and never again. `.git/logs/HEAD` held three lines, the first two stamped 1795054102 for
2026-11-19 02:08:22, the image pack's own second, and the third stamped 1795313321 for 2026-11-22
02:08:41, which is this firing's own provisioning and records the move from `a2f1d46` to `d51903c`.
`.git/logs/refs/heads/main` and `.git/logs/refs/remotes/origin/main` each held one line, both stamped
1795054102, before this firing's own fetch and merge added a second to each at 1795313349, so nothing
the 2026-11-21 firing wrote inside `.git` survived into this one, and that expectation stays ruled out
on every date from 2026-11-08 to 2026-11-22.

Nothing in `TEST-STATE.md` needed correcting. `FINDINGS/` now holds twenty-one files, the
twenty-first being this firing's. Node is v22.23.5, `xvfb-run` is at `/usr/bin/xvfb-run`, and
`node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the forty-second date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in sixty-seven days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred seventy-three times — six firings
taking a substitute cloud row and sixty-seven skipping. The timing gap is untouched and held for the
seventy-first shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The condition the 2026-09-23 entry set is weekly unless something on
Jack's side of the repository changes, the tenth went on 2026-11-17, and the eleventh falls due on
2026-11-24. Nothing on his side changed: the workbook table, `src/` and `tests/` are all unchanged
and the issue and pull request counts are both still zero. The image holding and the fourteen-object
reading are this firing's own reading of its own container, which the 2026-11-06 entry established
does not meet the condition.

## 2026-11-23 — cloud shift, skipped

This firing took no row, the sixty-eighth running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 102 commits from the root,
with `da85a6b` 68 back and `3e416c5` 87 back.

The container image held for a fourth firing running, making five firings served by the fourth image.
The pack read before unshallowing was `pack-d8aeb08a…` at 20,576,948 bytes dated 2026-11-19
02:08:22 — byte for byte and second for second what 2026-11-19, 2026-11-20, 2026-11-21 and
2026-11-22 all recorded. Five firings matches the longest runs observed, the 2026-11-08 image having
served five and the 2026-11-13 image five while the 2026-11-18 image served one. The four known image
dates are still 2026-11-08, 2026-11-13, 2026-11-18 and 2026-11-19, so no interval changed and
predicting the next rebuild stays ruled out. The unshallow again wrote a pack of its own,
`pack-50dbe235…` at 803,031 bytes dated 2026-11-23 02:09, which is why the image's pack is read
before unshallowing and not after.

The arrival shape was the detached one — the thirteenth of sixteen readings taken since 2026-11-08 to
come out that way, the other three being the gap-0 shape — and the gap was 4, the first 4 since
2026-11-17. The working tree arrived at the remote tip `9d4e624`, `git rev-parse --abbrev-ref HEAD`
read `HEAD`, `main` and `origin/main` were both stale at the image's `a2f1d46`, `git status --short`
was clean, and `git rev-list --count main..origin/main` read 4 after the fetch and 0 after the merge.
One detail is worth a later firing's notice: `git rev-parse --short HEAD main origin/main` in one
invocation failed with `fatal: Needed a single revision` before printing anything, and the refs were
read with `git show-ref` and `git branch -a` instead. The cause is not the detached shape, which is
what this entry first said: `git rev-parse --short` takes exactly one revision and fails on two or
more whatever their values, tested on git 2.43.0 after the push with `main` and `origin/main` both at
`39948f5`, where `git rev-parse --short HEAD main` and `git rev-parse --short=7 HEAD main` both failed
the same way while `git rev-parse HEAD main origin/main` printed three full ids and two separate
`--short` calls printed `39948f5` twice. A firing wanting several short ids should make one call per
revision, or drop `--short` and shorten the output itself. The sequence
`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a rescue and not a
no-op: the checkout reverted the working tree to `a2f1d46` and the merge fast-forwarded it back to
`9d4e624`, which is what the fetch-first ordering is for. That is the tenth reading of the top-up
mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md`, still seen only at gaps of 0, 1, 2, 3 and 4.

`.git/objects` held twenty loose objects, and the share rule of
`FINDINGS/2026-11-17-image-fifth-firing.md` accounts for all twenty: 6 for `6883ee6` and 6 for
`9d4e624`, each of which wrote a findings file, a log entry and the state file, and 4 each for
`df8b20c` and `d51903c`, which wrote a log entry and the state file. Six plus four plus four plus six
is twenty; six per commit would have predicted 24. The count was read before the gap was known, so
this is an accounting and not a prediction, and the one prediction made ahead of a count stands at
2026-11-22. The reading is worth more than the arithmetic because 2026-11-17 was also at a gap of 4
and read 22: same gap, two counts, differing by the one findings file the earlier range held and this
one did not, which separates the share rule from the gap by observation rather than by arithmetic
within a single reading. All twenty objects are attributed one by one, by type and path, in
`FINDINGS/2026-11-23-same-gap-different-count.md`, which also records that this range holds two
`FINDINGS` trees and not one — `6883ee6` writes `ff98605`, `df8b20c` and `d51903c` both reuse it
unchanged, and `9d4e624` writes `44534f0` when it adds the second findings file. `.git/logs/HEAD` held
three lines, the first two stamped 1795054102 for 2026-11-19 02:08:22, the image pack's own second,
and the third stamped 1795399695 for 2026-11-23 02:08:15, which is this firing's own provisioning and
records the move from `a2f1d46` to `9d4e624`. `.git/logs/refs/heads/main` and
`.git/logs/refs/remotes/origin/main` each held one line, both stamped 1795054102, so nothing the
2026-11-22 firing wrote inside `.git` survived into this one, and that expectation stays ruled out on
every date from 2026-11-08 to 2026-11-23.

Nothing in `TEST-STATE.md` needed correcting. `FINDINGS/` now holds twenty-two files, the
twenty-second being this firing's. Node is v22.23.5, `xvfb-run` is at `/usr/bin/xvfb-run`, and
`node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the forty-third date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in sixty-eight days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred seventy-four times — six firings
taking a substitute cloud row and sixty-eight skipping. The timing gap is untouched and held for the
seventy-second shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The condition the 2026-09-23 entry set is weekly unless something on
Jack's side of the repository changes, the tenth went on 2026-11-17, and the eleventh falls due on
2026-11-24, which is the next firing. Nothing on his side changed: the workbook table, `src/` and
`tests/` are all unchanged and the issue and pull request counts are both still zero. The image
holding and the twenty-object reading are this firing's own reading of its own container, which the
2026-11-06 entry established does not meet the condition.

Correction, same shift, after the close commit `39948f5` was pushed: the paragraph above on
`git rev-parse --short` first attributed the failure to `HEAD` being detached from `refs/heads/main`.
That was wrong, and it was the mechanism this file and `TEST-STATE.md` were about to hand the next
firing. It was retested on the reattached checkout and corrected in place in this entry and in
`TEST-STATE.md`'s "What's next" by the follow-up commit; no earlier entry was touched.

## 2026-11-24 — cloud shift, skipped

This firing took no row, the sixty-ninth running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 104 commits from the root,
with `da85a6b` 70 back and `3e416c5` 89 back.

The container image moved, after the fourth served five firings. The pack read before unshallowing is
`pack-2f686ef4…` at 20,592,486 bytes dated 2026-11-24 02:08:58, against the `pack-d8aeb08a…` at
20,576,948 bytes dated 2026-11-19 02:08:22 that 2026-11-19 through 2026-11-23 all recorded. That is a
fifth signature, and the five image dates are 2026-11-08, 2026-11-13, 2026-11-18, 2026-11-19 and
2026-11-24 — intervals of five days, five days, one day and five days, which fit no schedule, so
predicting the next rebuild stays ruled out. The fourth image's five firings equal the first image's
five and the second image's five, and the third's one remains the short run. The byte delta is 15,538
over the six commits pushed since the fourth image was taken, which is fewer bytes for more commits
than the second interval gave, so the per-commit reading offered as consistent-but-unestablished on
2026-11-19 is not carried forward; the four deltas are tabulated in
`FINDINGS/2026-11-24-fifth-image.md` with the reason a per-commit figure was always weak. The
unshallow again wrote a pack of its own, `pack-870c5d69…` at 807,905 bytes dated 2026-11-24 02:09:55,
which is why the image's pack is read before unshallowing and not after.

The arrival shape was the gap-0 one, the fourth such reading in seventeen since 2026-11-08 and the
first since 2026-11-19, the other thirteen being detached. `git rev-parse --abbrev-ref HEAD` read
`main`, `main` and `origin/main` were both at the remote tip `31b7095`, `git status --short` was
clean, `.git/objects` held zero loose objects, `.git/logs/HEAD` held two lines, and one pack was
present. `git rev-list --count main..origin/main` read 0 after the fetch, so the image was already
current and provisioning had nothing to top the working tree up with; the sequence `git fetch origin
main`, `git checkout main`, `git merge --ff-only origin/main` was a no-op, as on the three earlier
gap-0 dates. Zero loose objects is what the share rule of
`FINDINGS/2026-11-17-image-fifth-firing.md` gives at a gap of 0, and the count was read before the
gap was known, so it is an accounting and not a prediction. The refs were read with `git show-ref`
and one `git rev-parse` call per revision, per the correction the 2026-11-23 entry carries.

One new reading is worth a later firing's attention. `.git/logs/refs/remotes/origin/main` held one
line whose message is the command that wrote the pack, `fetch --no-progress --depth 50 origin main:
storing head`, stamped 1795486138 for 2026-11-24 02:08:58 — the same second as the pack — with
`.git/logs/refs/heads/main` holding one line stamped 1795486139 reading `branch: Created from
refs/remotes/origin/main`. No earlier reading quoted the reflog message, only its timestamp. This
does not settle the limit the 2026-11-19 file set, that a pack dated within a minute of the firing
cannot on its own tell a rebuild from a provisioning-time clone, and today's pack is again
same-minute. What it gives is a check that would settle it: the next firing to arrive with a pack
dated days before itself should `cat .git/logs/refs/remotes/origin/main` and see whether that same
depth-50 fetch line is stamped at the pack's second, which would put the clone inside the image
build, or at its own, which would make every pack date a clone time rather than a build time. The
reasoning and both outcomes are in `FINDINGS/2026-11-24-fifth-image.md`. Nothing the 2026-11-23
firing wrote inside `.git` survived into this one, all three files under `.git/logs` carrying only
entries stamped 1795486138 and 1795486139, so that expectation stays ruled out on every date from
2026-11-08 to 2026-11-24.

Nothing in `TEST-STATE.md` needed correcting. `FINDINGS/` now holds twenty-three files, the
twenty-third being this firing's. Node is v22.23.5, `xvfb-run` is at `/usr/bin/xvfb-run`, and
`node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the forty-fourth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in sixty-nine days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred seventy-five times — six firings
taking a substitute cloud row and sixty-nine skipping. The timing gap is untouched and held for the
seventy-third shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

The eleventh notification was sent, carrying the routine question alone: whether the daily cloud
routine should keep firing when a skip entry is the only outcome available to it. It fell due today
under the weekly condition the 2026-09-23 entry set, the tenth having gone on 2026-11-17, and the
twelfth falls due on 2026-12-01. The ten before it, on 2026-09-21, 2026-09-22, 2026-09-29,
2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10 and 2026-11-17, are all
unanswered. The image move and the reflog reading are this firing's own reading of its own container,
which the 2026-11-06 entry established does not meet the condition on its own; they are mentioned in
the notification only because it was going out regardless.

## 2026-11-25 — cloud shift, skipped

This firing took no row, the seventieth running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 105 commits from the root,
with `da85a6b` 71 back and `3e416c5` 90 back.

The question the 2026-11-24 entry left for a later firing is answered, and this firing is the one it
named. The container image held rather than moving, the pack read before unshallowing being the
fifth image's `pack-2f686ef4…` at 20,592,486 bytes unchanged in name and byte count, but its date of
2026-11-24 02:08:57 is now a day old rather than same-minute, which is the condition the check
needed. `.git/logs/refs/remotes/origin/main` holds one line, `fetch --no-progress --depth 50 origin
main: storing head`, stamped 1795486137 — the pack's own second, read as 1795486137 by `stat -c %Y`
as well — and the only `.git` write this firing's provisioning made is the third line of
`.git/logs/HEAD`, stamped 1795572490 for 2026-11-25 02:08:10, moving `HEAD` from `31b7095` to
`deedd80`. The two are 86,353 seconds apart. So the depth-50 clone ran inside the image build and
provisioning does not clone, which settles the limit `FINDINGS/2026-11-19-image-moved-after-one-firing.md`
set: a pack dated in a firing's own minute means the image was built in that minute, and pack date is
build time. The reasoning is in `FINDINGS/2026-11-25-pack-predates-firing.md`. Predicting when the
image next moves stays ruled out — the fifth signature has now served two firings and the four
intervals are still five, five, one and five days.

That file also carries a one-second correction. The 2026-11-24 entry records the `origin/main`
reflog line at 1795486138 and the `heads/main` line at 1795486139; read directly today from the same
image, by pack name and byte count byte-identical, they are 1795486137 and 1795486138. One reading is
off by one second and today's is the direct one, agreeing with the pack's own mtime. The conclusion
holds under both, since both pair the fetch line with the pack's second. Earlier entries are not
edited, so the correction lives there and here.

The arrival shape was the image-behind one, the fourteenth such reading in eighteen since 2026-11-08
against four gap-0 ones, and the first detached arrival since 2026-11-23. `git rev-parse
--abbrev-ref HEAD` read `HEAD`, `git show-ref` put `main` and `origin/main` both at `31b7095` while
`HEAD` stood at the remote tip `deedd80`, `git status --short` was clean, `.git/objects` held six
loose objects, `.git/logs/HEAD` held three lines, and one pack was present. `git rev-list --count
main..origin/main` read 1 after the fetch, and the sequence `git fetch origin main`, `git checkout
main`, `git merge --ff-only origin/main` was a rescue rather than a no-op, the fetch first being what
made the checkout's revert to `31b7095` harmless. The six loose objects were counted at arrival,
before the gap was read, and the share rule of `FINDINGS/2026-11-17-image-fifth-firing.md` accounts
for all six against the single commit `deedd80`: that commit, its root tree `4150051`, the `FINDINGS`
tree `20faeec`, and three blobs for `FINDINGS/2026-11-24-fifth-image.md`, `TEST-LOG.md` and
`TEST-STATE.md`. Six is what the rule gives for one commit writing a findings file. Nothing the
2026-11-24 firing wrote inside `.git` survived into this one, the two reflog lines from the clone
both being the image's, so that expectation stays ruled out on every date from 2026-11-08 to
2026-11-25. The unshallow again wrote a pack of its own, `pack-8df88d40…` at 807,904 bytes dated
2026-11-25 02:09:08, which is why the image's pack is read before unshallowing and not after.

Nothing in `TEST-STATE.md` needed correcting. `FINDINGS/` now holds twenty-four files, the
twenty-fourth being this firing's. Node is v22.23.5, `xvfb-run` is at `/usr/bin/xvfb-run`, and
`node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the forty-fifth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in seventy days, the last shift to run a suite
was 7A on 2026-09-16, and shift 1B has now been deferred seventy-six times — six firings taking a
substitute cloud row and seventy skipping. The timing gap is untouched and held for the
seventy-fourth shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The eleventh went on 2026-11-24 and the twelfth falls due on 2026-12-01
under the weekly condition the 2026-09-23 entry set, and the one thing this firing learned is a
reading of its own container, which the 2026-11-06 entry established does not meet the
send-anyway condition on its own. Nothing reached the repository from outside the routine.

## 2026-11-26 — cloud shift, skipped

This firing took no row, the seventy-first running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 106 commits from the root,
with `da85a6b` 72 back and `3e416c5` 91 back.

The one thing read that was not already known is a second loose-object count at a gap of 2, and it
differs from the first. `.git/objects` held twelve loose objects at arrival, counted before the gap
was read, against the ten read on 2026-11-21 at the same gap. Both counts follow from the share rule
of `FINDINGS/2026-11-17-image-fifth-firing.md`: today's two commits, `deedd80` of 2026-11-24 and
`afc4df7` of 2026-11-25, each added a file under `FINDINGS/` and modified `TEST-LOG.md` and
`TEST-STATE.md`, which is six objects each — commit, root tree, `FINDINGS/` tree and three blobs —
while 2026-11-21's pair differed in shape and gave six plus four. All twelve object names on disk
were matched to the two sets of six with no overlap and nothing left over, which is the fourth
verification of the rule by name rather than by total. This extends
`FINDINGS/2026-11-23-same-gap-different-count.md` from a gap of 4 to a gap of 2, so two of the five
gaps seen are now known not to fix a count. It is also the first reading where the share rule and the
discarded six-per-commit rule agree, both giving 12 for two commits of identical shape, so today's
reading confirms the share rule rather than separating the two; the separating readings remain
2026-11-21, 2026-11-22 and 2026-11-23. The detail is in
`FINDINGS/2026-11-26-gap-two-twelve-objects.md`.

The container image held for a third firing. The pack read before unshallowing is the fifth image's
`pack-2f686ef4…` at 20,592,486 bytes, unchanged in name and byte count, dated 2026-11-24 02:08:57 and
now two days old; under `FINDINGS/2026-11-25-pack-predates-firing.md` that date is a build time, so
the match alone settles that the image did not move and no further check was needed. The fifth
signature has now served three firings and the four intervals between image moves are still five,
five, one and five days, so predicting the next move stays ruled out. `.git/logs/HEAD` held three
lines, the first two stamped 1795486137 and 1795486138 from the image's own depth-50 clone and the
third stamped 1795658943 for 2026-11-26 02:09:03, this firing's only provisioning write, moving
`HEAD` from `31b7095` to `afc4df7` — 172,806 seconds after the clone. `.git/logs/refs/heads/main` and
`.git/logs/refs/remotes/origin/main` each held one line, both from the clone, so nothing the
2026-11-25 firing wrote inside `.git` survived into this one and that expectation stays ruled out on
every date from 2026-11-08 to 2026-11-26. The unshallow again wrote a pack of its own,
`pack-a4e78262…` at 809,498 bytes dated 2026-11-26 02:09:43, which is why the image's pack is read
before unshallowing and not after.

The arrival shape was the image-behind one, the fifteenth such reading in nineteen since 2026-11-08
against four gap-0 ones, and the second detached arrival running. `git rev-parse --abbrev-ref HEAD`
read `HEAD`, `git show-ref` put `main` and `origin/main` both at `31b7095` while `HEAD` stood at the
remote tip `afc4df7`, and `git status --short` was clean. `git rev-list --count main..origin/main`
read 2 after the fetch, and the sequence `git fetch origin main`, `git checkout main`,
`git merge --ff-only origin/main` was a rescue rather than a no-op: the checkout reverted the working
tree to `31b7095` and the merge fast-forwarded it back to `afc4df7`, reporting 4 files changed, 450
insertions and 106 deletions. That is the tenth reading of the top-up mechanism of
`FINDINGS/2026-11-14-provisioning-top-up.md`, still seen only at gaps of 0, 1, 2, 3 and 4.

Nothing in `TEST-STATE.md` needed correcting, and no earlier entry needed a correction this time.
`FINDINGS/` now holds twenty-five files, the twenty-fifth being this firing's. Node is v22.23.5,
`xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the forty-sixth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in seventy-one days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred seventy-seven times — six firings
taking a substitute cloud row and seventy-one skipping. The timing gap is untouched and held for the
seventy-fifth shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The eleventh went on 2026-11-24 and the twelfth falls due on 2026-12-01
under the weekly condition the 2026-09-23 entry set, and the one thing this firing learned is a
reading of its own container, which the 2026-11-06 entry established does not meet the send-anyway
condition on its own. Nothing reached the repository from outside the routine.

## 2026-11-27 — cloud shift, skipped

This firing took no row, the seventy-second running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 107 commits from the root,
with `da85a6b` 73 back and `3e416c5` 92 back.

The one thing read that was not already known is a second loose-object count at a gap of 3, and it
differs from the first. `.git/objects` held eighteen loose objects at arrival, counted before the gap
was read, against the fourteen read on 2026-11-22 at the same gap. Both counts follow from the share
rule of `FINDINGS/2026-11-17-image-fifth-firing.md`: today's three commits, `deedd80` of 2026-11-24,
`afc4df7` of 2026-11-25 and `9ef99c7` of 2026-11-26, each added a file under `FINDINGS/` and modified
`TEST-LOG.md` and `TEST-STATE.md`, which is six objects each — commit, root tree, `FINDINGS/` tree
and three blobs — while 2026-11-22's three differed in shape and gave fourteen. All eighteen object
names on disk were matched to the three sets of six with no overlap and nothing left over, checked by
sorting both lists and diffing them, which is the fifth verification of the rule by name rather than
by total and the first at a gap of 3. This extends
`FINDINGS/2026-11-23-same-gap-different-count.md` from gaps of 4 and 2 to a gap of 3, so three of the
five gaps seen are now known not to fix a count; of the other two, a gap of 0 can only give zero and
a gap of 1 has been read once, at six on 2026-11-25. It is also the second reading where the share
rule and the discarded six-per-commit rule agree, after 2026-11-26, both giving 18 for three commits
of identical shape, so today's reading confirms the share rule rather than separating the two; the
separating readings remain 2026-11-21, 2026-11-22 and 2026-11-23, and what the two agreements have in
common is that every commit in the gap had the same six-object shape, which is the case
six-per-commit was built from and therefore cannot test. The detail is in
`FINDINGS/2026-11-27-gap-three-eighteen-objects.md`.

The container image held for a fourth firing. The pack read before unshallowing is the fifth image's
`pack-2f686ef4…` at 20,592,486 bytes, unchanged in name and byte count, dated 2026-11-24 02:08:57 and
now three days old; under `FINDINGS/2026-11-25-pack-predates-firing.md` that date is a build time, so
the match alone settles that the image did not move and no further check was needed. The fifth
signature has now served four firings and the four intervals between image moves are still five,
five, one and five days, so predicting the next move stays ruled out. `.git/logs/HEAD` held three
lines, the first two stamped 1795486137 and 1795486138 from the image's own depth-50 clone and the
third stamped 1795745315 for 2026-11-27 02:08:35, this firing's only provisioning write, moving
`HEAD` from `31b7095` to `9ef99c7` — 259,178 seconds after the clone, which is one day more than the
172,806 seconds read on 2026-11-26 against the same clone. `.git/logs/refs/heads/main` and
`.git/logs/refs/remotes/origin/main` each held one line, both from the clone, so nothing the
2026-11-26 firing wrote inside `.git` survived into this one and that expectation stays ruled out on
every date from 2026-11-08 to 2026-11-27. The unshallow again wrote a pack of its own,
`pack-e1b4c248…` at 811,021 bytes dated 2026-11-27 02:09:41, which is why the image's pack is read
before unshallowing and not after.

The arrival shape was the image-behind one, the sixteenth such reading in twenty since 2026-11-08
against four gap-0 ones, and the third detached arrival running. `git rev-parse --abbrev-ref HEAD`
read `HEAD`, `git show-ref` put `main` and `origin/main` both at `31b7095` while `HEAD` stood at the
remote tip `9ef99c7`, and `git status --short` was clean. `git rev-list --count main..origin/main`
read 3 after the fetch, and the sequence `git fetch origin main`, `git checkout main`,
`git merge --ff-only origin/main` was a rescue rather than a no-op: the checkout reverted the working
tree to `31b7095` and the merge fast-forwarded it back to `9ef99c7`, reporting 5 files changed, 592
insertions and 105 deletions. That is the eleventh reading of the top-up mechanism of
`FINDINGS/2026-11-14-provisioning-top-up.md`, still seen only at gaps of 0, 1, 2, 3 and 4.

Nothing in `TEST-STATE.md` needed correcting, and no earlier entry needed a correction this time.
`FINDINGS/` now holds twenty-six files, the twenty-sixth being this firing's. Node is v22.23.5,
`xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the forty-seventh date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in seventy-two days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred seventy-eight times — six firings
taking a substitute cloud row and seventy-two skipping. The timing gap is untouched and held for the
seventy-sixth shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The eleventh went on 2026-11-24 and the twelfth falls due on 2026-12-01
under the weekly condition the 2026-09-23 entry set, and the one thing this firing learned is a
reading of its own container, which the 2026-11-06 entry established does not meet the send-anyway
condition on its own. Nothing reached the repository from outside the routine.

## 2026-11-28 — cloud shift, skipped

This firing took no row, the seventy-third running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 108 commits from the root,
with `da85a6b` 74 back and `3e416c5` 93 back.

The one thing read that was not already known is a third loose-object count at a gap of 4, and it
differs from both earlier ones. `.git/objects` held twenty-four loose objects at arrival, counted
before the gap was read, against the 22 of 2026-11-17 and the 20 of 2026-11-23 at the same gap. This
is the first gap read three times and the three counts are three different numbers, so no reading of
the gap alone could have produced all three; `FINDINGS/2026-11-23-same-gap-different-count.md` showed
that by a pair and this makes it a triple. All three counts follow from the share rule of
`FINDINGS/2026-11-17-image-fifth-firing.md`: today's four commits, `deedd80` of 2026-11-24, `afc4df7`
of 2026-11-25, `9ef99c7` of 2026-11-26 and `b562a0d` of 2026-11-27, each added a file under
`FINDINGS/` and modified `TEST-LOG.md` and `TEST-STATE.md`, which is six objects each — commit, root
tree, `FINDINGS/` tree and three blobs — while the 2026-11-17 range held one commit without a
findings file and the 2026-11-23 range held two. All twenty-four names on disk were matched to the
four sets of six, with no overlap in any of the six pairs and nothing left over, and
`git rev-list --objects 31b7095..b562a0d` returned the same twenty-four. That is the sixth
verification of the rule by name rather than by total and the first at a gap of 4.

Twenty-four is also the ceiling a gap of 4 can reach under the rule, so the three readings now span
its full range at this gap, 16 to 24. Setting the three side by side gives the rule a closed form for
the two commit shapes the routine actually produces: with `n` the gap and `k` the number of commits
in it that added a findings file, `objects = 4n + 2k`, since a commit touching only `TEST-LOG.md` and
`TEST-STATE.md` costs four and one adding a findings file costs six. That fits all nine counts
recorded to date — 2026-11-17, 2026-11-21 through 2026-11-28 — and it is a restatement of the share
rule rather than a new rule, worth no more confidence than the rule it restates and holding only
while every commit in the range touches that same set of paths. The discarded six-per-commit rule is
the special case `k = n`, which is why the two agree today as they did on 2026-11-26 and 2026-11-27:
the third agreement by the count the 2026-11-27 entry keeps, the third in a row, and again on a range
whose commits were all of one shape, which is the case six-per-commit was built from and therefore
cannot test. The separating readings remain 2026-11-21, 2026-11-22 and 2026-11-23. The detail is in
`FINDINGS/2026-11-28-gap-four-third-count.md`.

The container image held for a fifth firing. The pack read before unshallowing is the fifth image's
`pack-2f686ef4…` at 20,592,486 bytes, unchanged in name and byte count, dated 2026-11-24 02:08:57 and
now four days old; under `FINDINGS/2026-11-25-pack-predates-firing.md` that date is a build time, so
the match alone settles that the image did not move and no further check was needed. The fifth
signature has now served five firings, matching the 2026-11-08 and 2026-11-13 images at five against
the 2026-11-18 image's one, and the four intervals between image moves are still five, five, one and
five days, so predicting the next move stays ruled out. `.git/logs/HEAD` held three lines, the first
two stamped 1795486137 and 1795486138 from the image's own depth-50 clone and the third stamped
1795831699 for 2026-11-28 02:08:19, this firing's only provisioning write, moving `HEAD` from
`31b7095` to `b562a0d` — 345,562 seconds after the clone, four days less thirty-eight seconds, and
one day more than the 259,178 seconds read on 2026-11-27 against the same clone. All twenty-four
loose objects carry that same second as their mtime. `.git/logs/refs/heads/main` and
`.git/logs/refs/remotes/origin/main` each held one line, both from the clone, so nothing the
2026-11-27 firing wrote inside `.git` survived into this one and that expectation stays ruled out on
every date from 2026-11-08 to 2026-11-28. The unshallow again wrote a pack of its own,
`pack-c169157e…` at 812,543 bytes dated 2026-11-28 02:09:32, which is why the image's pack is read
before unshallowing and not after; it is 1,522 bytes larger than the 811,021 of 2026-11-27 over the
one commit between them, which is smaller than earlier per-commit deltas and is not read as a cost.

The arrival shape was the image-behind one, the seventeenth such reading in twenty-one since
2026-11-08 against four gap-0 ones, and the fourth detached arrival running. `git rev-parse
--abbrev-ref HEAD` read `HEAD`, `git show-ref` put `main` and `origin/main` both at `31b7095` while
`HEAD` stood at the remote tip `b562a0d`, and `git status --short` was clean. `git rev-list --count
main..origin/main` read 4 after the fetch, and the sequence `git fetch origin main`, `git checkout
main`, `git merge --ff-only origin/main` was a rescue rather than a no-op: the checkout reverted the
working tree to `31b7095` and the merge fast-forwarded it back to `b562a0d`, reporting 6 files
changed, 757 insertions and 108 deletions. That is the twelfth reading of the top-up mechanism of
`FINDINGS/2026-11-14-provisioning-top-up.md`, still seen only at gaps of 0, 1, 2, 3 and 4.

Nothing in `TEST-STATE.md` needed correcting, and no earlier entry needed a correction this time.
`FINDINGS/` now holds twenty-seven files, the twenty-seventh being this firing's. Node is v22.23.5,
`xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the forty-eighth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in seventy-three days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred seventy-nine times — six firings
taking a substitute cloud row and seventy-three skipping. The timing gap is untouched and held for
the seventy-seventh shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against
17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The eleventh went on 2026-11-24 and the twelfth falls due on 2026-12-01
under the weekly condition the 2026-09-23 entry set, and the one thing this firing learned is a
reading of its own container, which the 2026-11-06 entry established does not meet the send-anyway
condition on its own. Nothing reached the repository from outside the routine.

## 2026-11-29 — cloud shift, skipped

This firing took no row, the seventy-fourth running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 109 commits from the root,
with `da85a6b` 75 back and `3e416c5` 94 back.

Two things were read that were not already known, and the first is the more useful of the two. The
container image did not move, which makes this the sixth firing the fifth image has served, and no
image had served six before. Every earlier image served five firings or one — 2026-11-08 five,
2026-11-13 five, 2026-11-18 one, 2026-11-19 five — so three of the four completed intervals between
moves were five days, and under that repetition an image taken on a date `D` moved on `D + 5`. The
fifth image was taken on 2026-11-24, so `D + 5` is today, and it did not move: the pack read before
unshallowing is still `pack-2f686ef4…` at 20,592,486 bytes dated 2026-11-24 02:08:57, matching the
recorded signature in name, byte count and date, which under
`FINDINGS/2026-11-25-pack-predates-firing.md` settles the question with no further check. The
interval sequence is now five, five, one, five and a fifth of at least six. This changes no
conclusion — predicting the next move was already ruled out — but it is the first reading that
contradicts the five-day repetition directly rather than by the one-day outlier of 2026-11-18, and it
is recorded so a later firing does not rediscover a five-day rule from the first four intervals.

The second is a loose-object count at a gap of 5, the first gap of 5 recorded and the sixth distinct
gap read. `.git/objects` held thirty loose objects at arrival, counted before the gap was read, and
`git rev-list --count main..origin/main` read 5 after the fetch. All five commits in the range —
`deedd80` of 2026-11-24, `afc4df7` of 2026-11-25, `9ef99c7` of 2026-11-26, `b562a0d` of 2026-11-27
and `49e9ce0` of 2026-11-28 — each added a file under `FINDINGS/` and modified `TEST-LOG.md` and
`TEST-STATE.md`, so `k = 5` at `n = 5` and the closed form `objects = 4n + 2k` of
`FINDINGS/2026-11-28-gap-four-third-count.md` gives thirty, which is what was on disk. The count was
checked by name rather than by total: `git rev-list --objects 31b7095..49e9ce0` returned thirty names
identical to the thirty under `.git/objects`, and each commit's own six were listed with
`git rev-list --objects -1 <c> --not <c>^` — six for each of the five, zero overlap in all ten pairs,
union exactly thirty, nothing over. That is the seventh verification of the share rule by name and
the first at a gap of 5. Thirty is the ceiling a gap of 5 can reach, the rule's range there being 20
to 30, and the rule now fits all ten counts recorded, one at each of the gaps 0, 1, 2, 3 and 5 and
three at 4. Thirty is also what six-per-commit predicts, the fourth agreement after 2026-11-26,
2026-11-27 and 2026-11-28, and like those it fell on a range whose commits were all of the one shape
six-per-commit was built from, so it is evidence for neither rule; the separating readings remain
2026-11-21, 2026-11-22 and 2026-11-23. The detail of both readings is in
`FINDINGS/2026-11-29-sixth-firing-gap-five.md`.

The arrival shape was the image-behind one, the eighteenth such reading in twenty-two since
2026-11-08 against four gap-0 ones, and the fifth detached arrival running. `git rev-parse
--abbrev-ref HEAD` read `HEAD`, `git show-ref` put `main` and `origin/main` both at `31b7095` while
`HEAD` stood at the remote tip `49e9ce0`, and `git status --short` was clean. The sequence
`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a rescue rather
than a no-op: the checkout reverted the working tree to `31b7095` and the merge fast-forwarded it
back to `49e9ce0`, reporting 7 files changed, 980 insertions and 102 deletions. That is the
thirteenth reading of the top-up mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md`, now seen
at gaps of 0, 1, 2, 3, 4 and 5. `.git/logs/HEAD` held three lines, the first two stamped 1795486137
and 1795486138 from the image's own depth-50 clone and the third stamped 1795918099 for 2026-11-29
02:08:19, this firing's only provisioning write, moving `HEAD` from `31b7095` to `49e9ce0` —
431,962 seconds after the clone, five days less thirty-eight seconds, and exactly 86,400 more than
the 345,562 read on 2026-11-28 against the same clone. All thirty loose objects carry mtimes inside
a 32-millisecond window at that same second. `.git/logs/refs/heads/main` and
`.git/logs/refs/remotes/origin/main` each held one line from the clone before this firing's own fetch
and merge appended to them, so nothing the 2026-11-28 firing wrote inside `.git` survived into this
one and that expectation stays ruled out on every date from 2026-11-08 to 2026-11-29. The unshallow
again wrote a pack of its own, `pack-01b6b828…` at 814,167 bytes dated 2026-11-29 02:09:47, which is
why the image's pack is read before unshallowing and not after; it is 1,624 bytes larger than the
812,543 of 2026-11-28 over the one commit between them, and a byte delta is not read as a per-commit
cost.

Nothing in `TEST-STATE.md` needed correcting, and no earlier entry needed a correction this time.
`FINDINGS/` now holds twenty-eight files, the twenty-eighth being this firing's. Node is v22.23.5,
`xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the forty-ninth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in seventy-four days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred eighty times — six firings taking a
substitute cloud row and seventy-four skipping. The timing gap is untouched and held for the
seventy-eighth shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The eleventh went on 2026-11-24 and the twelfth falls due on 2026-12-01
under the weekly condition the 2026-09-23 entry set, and both things this firing learned are readings
of its own container, which the 2026-11-06 entry established do not meet the send-anyway condition on
their own. Nothing reached the repository from outside the routine.

## 2026-11-30 — cloud shift, skipped

This firing took no row, the seventy-fifth running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 110 commits from the root,
with `da85a6b` 76 back and `3e416c5` 95 back.

Two things were read that were not already recorded, and both continue readings already in
`FINDINGS/` rather than opening anything. The container image did not move, which makes this the
seventh firing the fifth image has served and takes the fifth interval between moves to at least
seven days. The pack read before unshallowing is still `pack-2f686ef4…` at 20,592,486 bytes dated
2026-11-24 02:08:57, matching the recorded signature in name, byte count and date, which under
`FINDINGS/2026-11-25-pack-predates-firing.md` settles the question with no further check. The
2026-11-29 firing was the first to read past the `D + 5` that three of the four completed intervals
would have predicted and recorded the five-day repetition as gone; today adds only that the interval
is longer still, and that the fifth image has now served two more firings than any earlier one, so no
upper bound can be taken from the four completed intervals either. The sequence is five, five, one,
five and a fifth of at least seven, and predicting the next move stays ruled out.

The second is a loose-object count at a gap of 6, the first gap of 6 recorded and the seventh
distinct gap read. `.git/objects` held thirty-six loose objects at arrival, counted before the gap
was read, and `git rev-list --count main..origin/main` read 6 after the fetch. All six commits in the
range — `deedd80` of 2026-11-24, `afc4df7` of 2026-11-25, `9ef99c7` of 2026-11-26, `b562a0d` of
2026-11-27, `49e9ce0` of 2026-11-28 and `353d212` of 2026-11-29 — each added a file under `FINDINGS/`
and modified `TEST-LOG.md` and `TEST-STATE.md`, so `k = 6` at `n = 6` and the closed form
`objects = 4n + 2k` of `FINDINGS/2026-11-28-gap-four-third-count.md` gives thirty-six, which is what
was on disk. The count was checked by name rather than by total:
`git rev-list --objects 31b7095..353d212` returned thirty-six names identical to the thirty-six under
`.git/objects`, each commit's own six were listed with `git rev-list --objects -1 <c> --not <c>^` —
six for each of the six, zero overlap in all fifteen pairs, union exactly thirty-six, nothing over —
and the same thirty-six were rebuilt independently from each commit's commit object, root tree,
`FINDINGS` tree and three blobs. That is the eighth verification of the share rule by name and the
first at a gap of 6. Thirty-six is the ceiling a gap of 6 can reach, the rule's range there being 24
to 36, and the rule now fits all eleven counts recorded, one at each of the gaps 0, 1, 2, 3, 5 and 6
and three at 4. Thirty-six is also what six-per-commit predicts, the fifth agreement after
2026-11-26 through 2026-11-29, and like those four it fell on a range whose commits were all of the
one shape six-per-commit was built from, so it is evidence for neither rule; five agreements running
follow from the routine producing one commit shape a day, not from the rules converging, and the
separating readings remain 2026-11-21, 2026-11-22 and 2026-11-23. The detail of both readings is in
`FINDINGS/2026-11-30-gap-six-thirty-six-objects.md`.

The arrival shape was the image-behind one, the nineteenth such reading in twenty-three since
2026-11-08 against four gap-0 ones, and the sixth detached arrival running. `git rev-parse
--abbrev-ref HEAD` read `HEAD`, `git show-ref` put `main` and `origin/main` both at `31b7095` while
`HEAD` stood at the remote tip `353d212`, and `git status --short` was clean. The sequence
`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a rescue rather
than a no-op: the checkout reverted the working tree to `31b7095` and the merge fast-forwarded it
back to `353d212`, reporting 8 files changed, 1,209 insertions and 115 deletions. That is the
fourteenth reading of the top-up mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md`, now seen
at gaps of 0, 1, 2, 3, 4, 5 and 6. `.git/logs/HEAD` held three lines, the first two stamped
1795486137 and 1795486138 from the image's own depth-50 clone and the third stamped 1796004534 for
2026-11-30 02:08:54, this firing's only provisioning write, moving `HEAD` from `31b7095` to
`353d212` — 518,397 seconds after the clone, six days less three seconds, and 86,435 seconds after
the 1795918099 read on 2026-11-29 rather than the 86,400 that the 2026-11-28 to 2026-11-29 pair
happened to differ by, so the firing-to-firing spacing drifts by seconds and that one exact day
should not be read as a fixed schedule. All thirty-six loose objects carry mtimes inside a
40-millisecond window at that same second. `.git/logs/refs/heads/main` and
`.git/logs/refs/remotes/origin/main` each held one line from the clone before this firing's own fetch
and merge appended to them, so nothing the 2026-11-29 firing wrote inside `.git` survived into this
one and that expectation stays ruled out on every date from 2026-11-08 to 2026-11-30. The unshallow
again wrote a pack of its own, `pack-de5066e5…` at 816,091 bytes dated 2026-11-30 02:09:57, which is
why the image's pack is read before unshallowing and not after; it is 1,924 bytes larger than the
814,167 of 2026-11-29 over the one commit between them, and a byte delta is not read as a per-commit
cost.

Nothing in `TEST-STATE.md` needed correcting, and no earlier entry needed a correction this time.
`FINDINGS/` now holds twenty-nine files, the twenty-ninth being this firing's. Node is v22.23.5,
`xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the fiftieth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in seventy-five days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred eighty-one times — six firings taking
a substitute cloud row and seventy-five skipping. The timing gap is untouched and held for the
seventy-ninth shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The eleventh went on 2026-11-24 and the twelfth falls due on 2026-12-01
under the weekly condition the 2026-09-23 entry set, and both things this firing learned are readings
of its own container, which the 2026-11-06 entry established do not meet the send-anyway condition on
their own. Nothing reached the repository from outside the routine.

## 2026-12-01 — cloud shift, skipped

This firing took no row, the seventy-sixth running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 111 commits from the root,
with `da85a6b` 77 back and `3e416c5` 96 back.

Two things were read that were not already recorded, and both continue readings already in
`FINDINGS/` rather than opening anything. The container image did not move, which makes this the
eighth firing the fifth image has served and takes the fifth interval between moves to at least eight
days. The pack read before unshallowing is still `pack-2f686ef4…` at 20,592,486 bytes dated
2026-11-24 02:08:57, matching the recorded signature in name, byte count and date, which under
`FINDINGS/2026-11-25-pack-predates-firing.md` settles the question with no further check. The
sequence of intervals between the five known moves is five, five, one, five and a fifth of at least
eight; 2026-11-29 was the first reading to pass `D + 5` directly rather than as an outlier and this
is the third date past it, so neither the five-day repetition in the first four intervals nor any
upper bound drawn from them may be rediscovered, and predicting the next move stays ruled out.

The second is a loose-object count at a gap of 7, the first gap of 7 recorded and the eighth distinct
gap read. `.git/objects` held forty-two loose objects at arrival, counted before the gap was read,
and `git rev-list --count main..origin/main` read 7 after the fetch. All seven commits in the range —
`deedd80` of 2026-11-24, `afc4df7` of 2026-11-25, `9ef99c7` of 2026-11-26, `b562a0d` of 2026-11-27,
`49e9ce0` of 2026-11-28, `353d212` of 2026-11-29 and `c549e61` of 2026-11-30 — each added a file
under `FINDINGS/` and modified `TEST-LOG.md` and `TEST-STATE.md`, so `k = 7` at `n = 7` and the
closed form `objects = 4n + 2k` of `FINDINGS/2026-11-28-gap-four-third-count.md` gives forty-two,
which is what was on disk. The count was checked by name rather than by total:
`git rev-list --objects 31b7095..c549e61` returned forty-two names identical to the forty-two under
`.git/objects`, each commit's own six were listed with `git rev-list --objects -1 <c> --not <c>^` —
six for each of the seven, zero overlap in all twenty-one pairs, union exactly forty-two, nothing
over — and the same forty-two were rebuilt independently from each commit's commit object, root tree,
`FINDINGS` tree and three blobs. That is the ninth verification of the share rule by name and the
first at a gap of 7. Forty-two is the ceiling a gap of 7 can reach, the rule's range there being 28
to 42, and the rule now fits all twelve counts recorded, one each at the gaps 0, 1, 2, 3, 5, 6 and 7
and three at 4. Forty-two is also what six-per-commit predicts, the sixth agreement after 2026-11-26
through 2026-11-30, and like those five it fell on a range whose commits were all of the one shape
six-per-commit was built from, so it is evidence for neither rule; six agreements running follow from
the routine producing one commit shape a day, not from the rules converging, and the separating
readings remain 2026-11-21, 2026-11-22 and 2026-11-23. The detail of both readings is in
`FINDINGS/2026-12-01-gap-seven-forty-two-objects.md`.

The arrival shape was the image-behind one, the twentieth such reading in twenty-four since
2026-11-08 against four gap-0 ones, and the seventh detached arrival running. `git rev-parse
--abbrev-ref HEAD` read `HEAD`, `git show-ref` put `main` and `origin/main` both at `31b7095` while
`HEAD` stood at the remote tip `c549e61`, and `git status --short` was clean. The sequence
`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a rescue rather
than a no-op: the checkout reverted the working tree to `31b7095` and the merge fast-forwarded it
back to `c549e61`, reporting 9 files changed, 1,435 insertions and 111 deletions. That is the
fifteenth reading of the top-up mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md`, now seen
at gaps of 0, 1, 2, 3, 4, 5, 6 and 7. `.git/logs/HEAD` held three lines, the first two stamped
1795486137 and 1795486138 from the image's own depth-50 clone and the third stamped 1796090941 for
2026-12-01 02:09:01, this firing's only provisioning write, moving `HEAD` from `31b7095` to
`c549e61` — 604,804 seconds after the clone, seven days plus four seconds, and 86,407 seconds after
the 1796004534 read on 2026-11-30, a third distinct value after the 86,400 of the 2026-11-28 to
2026-11-29 pair and the 86,435 of the pair after it, so the firing-to-firing spacing drifts by
seconds and that one exact day stays a coincidence rather than a schedule. All forty-two loose
objects carry mtimes inside a 48-millisecond window at that same second.
`.git/logs/refs/heads/main` and `.git/logs/refs/remotes/origin/main` each held one line from the
clone before this firing's own fetch and merge appended to them, so nothing the 2026-11-30 firing
wrote inside `.git` survived into this one and that expectation stays ruled out on every date from
2026-11-08 to 2026-12-01. The unshallow again wrote a pack of its own, `pack-83f27b81…` at 818,215
bytes dated 2026-12-01 02:10:18, which is why the image's pack is read before unshallowing and not
after; it is 2,124 bytes larger than the 816,091 of 2026-11-30 over the one commit between them, and
a byte delta is not read as a per-commit cost.

Nothing in `TEST-STATE.md` needed correcting, and no earlier entry needed a correction this time.
`FINDINGS/` now holds thirty files, the thirtieth being this firing's. Node is v22.23.5, `xvfb-run`
is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the fifty-first date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in seventy-six days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred eighty-two times — six firings taking
a substitute cloud row and seventy-six skipping. The timing gap is untouched and held for the
eightieth shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and
`bookrender` 4.0 against 420.3.

The twelfth notification was sent, falling due on this date under the weekly condition the
2026-09-23 entry set. It carries the routine question alone — whether the daily cloud routine should
keep firing, now that every date from 2026-09-17 to 2026-12-01 has appended a skip entry and the
seven outstanding rows are all local — since both things this firing learned are readings of its own
container, which the 2026-11-06 entry established do not meet the send-anyway condition on their
own. The eleven before it went on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13,
2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10, 2026-11-17 and 2026-11-24, and none has been
answered. The thirteenth falls due on 2026-12-08.

## 2026-12-02 — cloud shift, skipped

This firing took no row, the seventy-seventh running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md`, one findings
file and the commit: no install, no build, no suite run. `src/` and `tests/` are also unchanged since
`da85a6b` of 2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 112 commits from the root,
with `da85a6b` 78 back and `3e416c5` 97 back.

The container image moved, which closes a number that has been open for three days. The pack read
before unshallowing is `pack-acd193b1…` at 20,632,188 bytes dated 2026-12-02 02:08:31, differing in
name, byte count and date from the recorded `pack-2f686ef4…` at 20,592,486 bytes dated 2026-11-24
02:08:57, so under `FINDINGS/2026-11-25-pack-predates-firing.md` the image moved with no further
check needed. This is the sixth image. The fifth served eight firings, 2026-11-24 through
2026-12-01, so the fifth interval between moves is exactly eight days rather than the "at least
eight" the 2026-12-01 entry had to leave it at, and the six move dates — 2026-11-08, 2026-11-13,
2026-11-18, 2026-11-19, 2026-11-24 and 2026-12-02 — give intervals of five, five, one, five and
eight. Eight is the first interval longer than five and the longest run any image has served, so the
2026-11-29 reading that the five-day repetition in the first four intervals is gone is now settled by
a closed number rather than by a count still running, and predicting the next move stays ruled out.
All six build times fall between 02:08:22 and 02:09:07, which is a regularity about the minute of day
and not about the day. The fifth byte delta is 39,702 bytes over the eight commits `deedd80`,
`afc4df7`, `9ef99c7`, `b562a0d`, `49e9ce0`, `353d212`, `c549e61` and `198d8fe`, which is 4,963 per
commit, the highest of the five and above the 4,461 of the first interval; the 2026-11-24 entry read
that figure as falling at every reading, so the series neither falls nor holds, and reading a byte
delta as a per-commit cost stays ruled out.

The second reading is that every image move so far has arrived with a gap of 0, and that this follows
from a mechanism already recorded rather than being a new rule. The six dates a new pack signature
was read are the six dates the arrival was attached at the tip with a gap of 0, and the nineteen
other readings since 2026-11-08 all found the pack unchanged and the image behind. The top-up
mechanism of `FINDINGS/2026-11-14-provisioning-top-up.md` accounts for it: an image built at about
02:08 carries every commit pushed before it, the routine's own push falls at about 02:13, so an image
built on a date holds that date's tip and provisioning has nothing to top up, while the same image
serving a later date is behind by the commits pushed since. So a firing has a second indicator for an
image move, independent of the pack signature, and the two have agreed twenty-five times out of
twenty-five; its precondition is that the routine's daily push is the only push to `main` and falls
after the build minute, which has held on all twenty-five dates, and the pack signature stays the
primary reading because it does not depend on that precondition. The detail of both readings is in
`FINDINGS/2026-12-02-sixth-image-interval-eight.md`.

The arrival shape was the attached one: `git rev-parse --abbrev-ref HEAD` read `main`, `git show-ref`
put `main` and `origin/main` both at the remote tip `198d8fe`, `git status --short` was clean,
`.git/objects` held zero loose objects counted before the gap was read, `.git/logs/HEAD` held two
lines, and `git rev-list --count main..origin/main` read 0 after the fetch. The sequence
`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a no-op rather
than a rescue, for the first time since 2026-11-24 and after seven detached arrivals running. Zero
loose objects is what the closed form `objects = 4n + 2k` gives at `n = 0`; it is an accounting, not
a prediction, and a gap of 0 can give no other number, so this thirteenth count consistent with the
rule adds nothing to it. The two `.git/logs/HEAD` lines are stamped 1796177311 and 1796177312 for
02:08:31 and 02:08:32, the image build's own depth-50 clone and its branch creation, so this firing's
provisioning wrote nothing inside `.git` at all; the previous firing's only provisioning write was
stamped 1796090941, 86,370 seconds earlier, but a top-up write and a build write are not the same
kind of event, so the spacing series of 86,400, 86,435 and 86,407 seconds gains no fourth value here.
Nothing the 2026-12-01 firing wrote inside `.git` survived into this one, which now holds on every
date from 2026-11-08 to 2026-12-02. The unshallow again wrote a pack of its own, `pack-2d9dd833…` at
798,926 bytes dated 2026-12-02 02:09:26, which is why the image's pack is read before unshallowing
and not after.

One thing in `TEST-STATE.md` needed correcting. Its 2026-12-01 rewrite lists the image-behind
arrivals as "2026-11-08 through 2026-11-12 at `57dcd3f`" and counts four gap-0 readings in
twenty-four, but the 2026-11-08 entry above records that date's own arrival as "a clean tree on
branch `main` at `57dcd3f`, the remote tip, with `origin/main` at the same commit, so no fetch,
checkout or fast-forward was needed before committing", which is the attached shape on all three
criteria that entry recorded. 2026-11-08 therefore belongs with the gap-0 readings, and the four
dates after it found `main` stale at `57dcd3f` because the 2026-11-08 firing's own commit had moved
the tip past it. The four-in-twenty-four tally is not wrong on its own terms, the 2026-11-18 entry
calling that date "the second time ever" and so beginning the shape tally on 2026-11-13 when the
vocabulary was first written down; counted from 2026-11-08, where the pack lineage is counted from,
the figures are six attached and nineteen behind in twenty-five readings. Today's rewrite states both
with their starting dates. No earlier entry is edited.

`FINDINGS/` now holds thirty-one files, the thirty-first being this firing's. Node is v22.23.5,
`xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the fifty-second date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing has
reached this repository from outside the routine in seventy-seven days, the last shift to run a suite
was 7A on 2026-09-16, and shift 1B has now been deferred eighty-three times — six firings taking a
substitute cloud row and seventy-seven skipping. The timing gap is untouched and held for the
eighty-first shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The thirteenth falls due on 2026-12-08 under the weekly condition the
2026-09-23 entry set, and this date is not it; both things this firing learned are readings of its
own container, which the 2026-11-06 entry established do not meet the send-anyway condition on their
own, and the repository-channel check found nothing arriving from outside. The twelve sent so far
went on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27,
2026-11-03, 2026-11-10, 2026-11-17, 2026-11-24 and 2026-12-01, and none has been answered.

## 2026-12-03 — cloud shift, skipped

This firing took no row, the seventy-eighth running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's selection rule
sent the firing to the earliest cloud-capable row not yet done, and there is none: `TEST-WORKBOOK.md`
still marks all six — 2A, 2B, 3A, 4A, 6B and 7A's review half, done 2026-09-11 through 2026-09-16 —
as done, and its table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD --
TEST-WORKBOOK.md`. The checkout was read only apart from this entry, `TEST-STATE.md` and the commit:
no install, no build, no suite run, and no findings file, there being nothing this firing learned
that needs more than two sentences. `src/` and `tests/` are also unchanged since `da85a6b` of
2026-09-16, confirmed by an empty `git diff --stat da85a6b HEAD -- src tests` run after
`git fetch --unshallow origin main`; after unshallowing the history is 113 commits from the root,
with `da85a6b` 79 back and `3e416c5` 98 back.

The container image held. The pack read before unshallowing is
`pack-acd193b18ed577fd357cd67854506c46bfe0509d` at 20,632,188 bytes dated 2026-12-02 02:08:31,
matching the recorded sixth-image signature in name, byte count and date, so under
`FINDINGS/2026-11-25-pack-predates-firing.md` the image held with no further check needed. The sixth
image is now two firings old, 2026-12-02 and 2026-12-03, and the sixth interval between moves is
open at one day or more. The only thing that closes today is that the sixth interval is not a repeat
of the fourth, which was the single one-day interval in the series of five, five, one, five and
eight; no other bound follows, predicting when the image next moves staying ruled out. The pack date
as build time was demonstrated again, the depth-50 fetch line in
`.git/logs/refs/remotes/origin/main` being stamped 1796177311 for 2026-12-02 02:08:31, the pack's own
second, which is the 2026-11-25 reading holding at a one-day-old image as well as at a seven-day-old
one. The unshallow again wrote a pack of its own, `pack-96fc6940…` at 798,921 bytes, which is why
the image's pack is read before unshallowing and not after.

The arrival shape was the image-behind one, the twentieth such reading in twenty-six since
2026-11-08. `git rev-parse --abbrev-ref HEAD` read `HEAD`, `git show-ref` put both `main` and
`origin/main` at the image's commit `198d8fe` while `HEAD` sat detached at the remote tip
`19589c1`, `git status --short` was clean, `.git/objects` held six loose objects counted before any
fetch, and `.git/logs/HEAD` held three lines. The sequence `git fetch origin main`,
`git checkout main`, `git merge --ff-only origin/main` was a rescue rather than a no-op, as on the
seven detached arrivals of 2026-11-25 through 2026-12-01. The gap was one commit, `198d8fe..19589c1`;
it was read from the fetch line and from `git checkout main`'s "behind 'origin/main' by 1 commit"
rather than from `git rev-list --count main..origin/main`, because that command was run after the
fast-forward instead of between the fetch and the merge and so printed 0. The method in
`TEST-STATE.md` is right and the ordering here was not; a later firing should run the count between
the fetch and the merge, where the number is still there to read.

The six loose objects are what the closed form `objects = 4n + 2k` gives at `n = 1` and `k = 1`.
`git diff-tree -r --name-status 19589c1` reads `A FINDINGS/2026-12-02-sixth-image-interval-eight.md`,
`M TEST-LOG.md` and `M TEST-STATE.md`, so the single commit in the range adds a findings file and
`k` is 1. This is the fourteenth count consistent with the rule. It is also the seventh agreement
with six-per-commit, which is the special case `k = n` and holds here because the gap contains one
commit of the one shape the routine produces, so it separates the two rules no better than the six
before it did, per the 2026-11-26 through 2026-12-01 entries.

This firing's provisioning wrote one line inside `.git`, the third in `.git/logs/HEAD`, stamped
1796263717 for 2026-12-03 02:08:37, with the matching fast-forward lines in the two ref logs stamped
1796263742 by this firing's own fetch. It adds no fourth value to the provisioning spacing series of
86,400, 86,435 and 86,407 seconds, because the previous provisioning write was the 2026-12-01
firing's at 1796090941 and the 2026-12-02 firing wrote nothing inside `.git` at a gap of 0; the span
between them is 172,776 seconds across two days, which is not a firing-to-firing pair and must not
be halved into one. Nothing either earlier firing wrote inside `.git` survived into this one, which
now holds on every date from 2026-11-08 to 2026-12-03.

One figure in `TEST-STATE.md` needed correcting, and it is an arithmetic slip rather than a
misreading. Its 2026-12-02 rewrite gives "the shape tally being four gap-0 in twenty-four readings
counted from 2026-11-13 where the vocabulary began and six in twenty-five counted from 2026-11-08".
The second pair is right. The first attaches the wrong starting date to the pre-correction
from-2026-11-08 pair: "four in twenty-four" is what the 2026-12-01 entry recorded counting from
2026-11-08, before that entry's own correction moved 2026-11-08 into the attached column. Counted
from 2026-11-13 the figures through 2026-12-02 are five gap-0 in twenty, the gap-0 dates being
2026-11-13, 2026-11-18, 2026-11-19, 2026-11-24 and 2026-12-02. Counting from 2026-11-08, where the
pack lineage is counted from, today's figures are six gap-0 and twenty behind in twenty-six. No
earlier entry is edited.

`FINDINGS/` still holds thirty-one files, none added today. Node is v22.23.5 on the sixth image as
on the third, fourth and fifth, `xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/`
and `test-results/` are all absent.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the fifty-third date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in seventy-eight days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred eighty-four times — six firings
taking a substitute cloud row and seventy-eight skipping. The timing gap is untouched and held for
the eighty-second shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against
17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The thirteenth falls due on 2026-12-08 under the weekly condition the
2026-09-23 entry set, and this date is not it; the two things this firing learned are a held image
and a tally correction, both readings of its own container or its own earlier writing, which the
2026-11-06 entry established do not meet the send-anyway condition on their own, and the
repository-channel check found nothing arriving from outside. The twelve sent so far went on
2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03,
2026-11-10, 2026-11-17, 2026-11-24 and 2026-12-01, and none has been answered.

## 2026-12-04 — cloud shift, skipped

The seventy-ninth firing to run with no row to take. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md`'s "Which shifts can run where" lists as local, so the cloud section's substitution
rule applied and `TEST-WORKBOOK.md` was checked for the earliest cloud-capable row not yet done. All
six are still done — 2A on 2026-09-11, 2B on 2026-09-12, 3A on 2026-09-13, 4A on 2026-09-14, 6B on
2026-09-15 and 7A's review half on 2026-09-16 — and the table is unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. There is no substitute row, so this firing
appended this entry, rewrote `TEST-STATE.md`, committed and pushed, and ran no install, no build and
no suite.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: an empty
`git diff --stat da85a6b HEAD -- src tests`, run after `git rev-parse --is-shallow-repository`
returned true and `git fetch --unshallow origin main` was needed again, per
`FINDINGS/2026-11-08-shallow-clone-history.md`. After unshallowing the history is 114 commits from
the root, with `da85a6b` 80 back and `3e416c5` 99 back, each one further than the 113, 79 and 98 of
2026-12-03, which is the one commit this routine pushed in between.

The container image moved. The pack read before unshallowing is
`pack-c07eb1e739dfff67e1eceb35d6fb19faee497a35` at 20,642,562 bytes dated 2026-12-04 02:07:44,
against the sixth image's `pack-acd193b18ed577fd357cd67854506c46bfe0509d` at 20,632,188 bytes dated
2026-12-02 02:08:31. Name, byte count and date all differ, so this is the seventh image, and the
sixth interval closes at two days: the sixth image was taken on 2026-12-02 and held once, on
2026-12-03. The six closed intervals are now five, five, one, five, eight and two days, so two is a
fourth distinct value and neither the eight of the fifth interval nor the one of the third bounds the
series. Recorded with the arrival readings in
`FINDINGS/2026-12-04-seventh-image-interval-two.md`.

The arrival was the attached, image-current shape, the seventh such reading in twenty-seven counted
from 2026-11-08 and the sixth in twenty-two counted from 2026-11-13. `git rev-parse --abbrev-ref
HEAD` read `main`, `git show-ref` put `main` and `origin/main` together at `d80eab0`,
`git status --short` was clean, `.git/objects` held zero loose objects counted before any fetch, and
`.git/logs/HEAD` held two lines. `git rev-list --count main..origin/main` printed 0, run between the
fetch and the merge this time rather than after the fast-forward as on 2026-12-03, and
`git merge --ff-only origin/main` answered "Already up to date", so the rescue sequence was a no-op
as on the five earlier gap-0 dates. The gap of 0 agrees with the moved signature, which the two
indicators have now done on all twenty-seven readings.

The loose-object count of 0 is what `objects = 4n + 2k` gives at `n = 0`, and six-per-commit gives
the same as the special case `k = n = 0`. It is the fifteenth count consistent with the rule and an
eighth agreement between the two rules, but a vacuous one: a gap of 0 can only give zero, so it
separates them no better than the seven agreements before it, and only a gap holding commits of at
least two shapes can, per `FINDINGS/2026-11-28-gap-four-third-count.md`.

The pack byte delta over the two commits since the sixth image is 10,374 bytes, or 5,187 bytes a
commit, the highest of the six readings in that series after 4,461, 3,134, 3,402, 2,590 and 4,963.
Reading it as a per-commit cost stays ruled out, and this range is worse evidence than the five
before it because `19589c1` adds a findings file while `d80eab0` touches only `TEST-LOG.md` and
`TEST-STATE.md`, read with `git diff-tree -r --name-status`, so the figure averages two unlike
commits.

This firing adds no fourth value to the provisioning spacing series of 86,400, 86,435 and 86,407
seconds. Both lines in `.git/logs/HEAD` and the lines in the two ref logs are stamped 1796350064,
the pack's own second, so on the reasoning in `FINDINGS/2026-11-25-pack-predates-firing.md` they are
the image build's clone rather than this firing's provisioning write, and at a gap of 0 provisioning
tops nothing up and writes nothing inside `.git`. The 86,347 seconds back to the 2026-12-03 firing's
provisioning write at 1796263717 is a build time against a provisioning write and is not a pair, as
the 2026-12-02 and 2026-12-03 entries say of spans across a gap-0 date. Nothing either earlier
firing wrote inside `.git` survived into this one, which now holds on every date from 2026-11-08 to
2026-12-04.

`FINDINGS/` now holds thirty-two files, one added today. Node is v22.23.5 on the seventh image as on
the third through sixth, `xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and
`test-results/` are all absent, which is what `TEST-STATE.md` predicted for this arrival.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the fifty-fourth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in seventy-nine days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred eighty-five times — six firings
taking a substitute cloud row and seventy-nine skipping. The timing gap is untouched and held for
the eighty-third shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against
17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The thirteenth falls due on 2026-12-08 under the weekly condition the
2026-09-23 entry set, and this date is not it; the one thing this firing learned is a reading of its
own container, which the 2026-11-06 entry established does not meet the send-anyway condition on its
own, and the repository-channel check found nothing arriving from outside. The twelve sent so far
went on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27,
2026-11-03, 2026-11-10, 2026-11-17, 2026-11-24 and 2026-12-01, and none has been answered.

## 2026-12-05 — cloud shift, skipped

This file named shift 1B, which `TEST-SHIFT.md` lists under "Which shifts can run where" as local,
so the cloud section's shift-selection rule applies and the earliest cloud-capable workbook row not
yet marked done had to be taken instead. There is none: `TEST-WORKBOOK.md` still marks 2A, 2B, 3A,
4A, 6B and 7A's review half as done, dated 2026-09-11 through 2026-09-16, and its table is unchanged,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. This is the eightieth
firing to skip, after the seventy-nine of 2026-09-17 through 2026-12-04. The checkout was otherwise
read only: no install, no build, no suite run.

The container image moved. The pack read before unshallowing is
`pack-c960150d879a597e6f102e2e756715e7e5b93de8` at 20,650,247 bytes dated 2026-12-05 02:07:46,
against the seventh image's `pack-c07eb1e739dfff67e1eceb35d6fb19faee497a35` at 20,642,562 bytes dated
2026-12-04 02:07:44. Name, byte count and date all differ, so this is the eighth image, and the
seventh interval closes at one day: the seventh image was taken on 2026-12-04 and held on no date at
all. The seven closed intervals are now five, five, one, five, eight, two and one days, so one is a
second occurrence rather than a fourth distinct value, and two consecutive short intervals are not a
trend. Recorded with the arrival readings in `FINDINGS/2026-12-05-eighth-image-interval-one.md`.

The arrival was the attached, image-current shape, the eighth such reading in twenty-eight counted
from 2026-11-08 and the seventh in twenty-three counted from 2026-11-13. `git rev-parse --abbrev-ref
HEAD` read `main`, `git show-ref` put `main` and `origin/main` together at `83e570a`,
`git status --short` was clean, `.git/objects` held zero loose objects counted before any fetch, and
`.git/logs/HEAD` held two lines. `git rev-list --count main..origin/main` printed 0, run between the
fetch and the merge as on 2026-12-04, and `git merge --ff-only origin/main` answered "Already up to
date", so the rescue sequence was a no-op as on the six earlier gap-0 dates. The gap of 0 agrees with
the moved signature, which the two indicators have now done on all twenty-eight readings.

The loose-object count of 0 is what `objects = 4n + 2k` gives at `n = 0`, and six-per-commit gives
the same as the special case `k = n = 0`. It is the sixteenth count consistent with the rule and a
ninth agreement between the two rules, both vacuous: a gap of 0 can only give zero, so it separates
them no better than the eight agreements before it, and only a gap holding commits of at least two
shapes can, per `FINDINGS/2026-11-28-gap-four-third-count.md`.

The pack byte delta over the one commit since the seventh image is 7,685 bytes. That is a seventh
reading in the series 4,461, 3,134, 3,402, 2,590, 4,963 and 5,187 bytes a commit, and the highest of
the seven by about half again on the sixth. It differs from the sixth in being a single commit of one
shape — `83e570a` adds `FINDINGS/2026-12-04-seventh-image-interval-two.md` alongside `TEST-LOG.md`
and `TEST-STATE.md`, read with `git diff-tree -r --name-status` — rather than an average over unlike
commits, and reading the delta as a per-commit cost stays ruled out either way.

This firing adds no fourth value to the provisioning spacing series of 86,400, 86,435 and 86,407
seconds. Both lines in `.git/logs/HEAD` and the lines in the two ref logs are stamped 1796436466, the
pack's own second, so on the reasoning in `FINDINGS/2026-11-25-pack-predates-firing.md` they are the
image build's clone rather than this firing's provisioning write, and at a gap of 0 provisioning tops
nothing up and writes nothing inside `.git`. The 86,402 seconds between this image's build and the
seventh image's build at 1796350064 is a build-to-build span, not a provisioning pair, and one
reading supports no rule about either; it is written down only so a later firing does not mistake it
for one. Nothing either earlier firing wrote inside `.git` survived into this one, which now holds on
every date from 2026-11-08 to 2026-12-05.

`FINDINGS/` now holds thirty-three files, one added today. Node is v22.23.5 on the eighth image as on
the third through seventh, `xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and
`test-results/` are all absent, which is what `TEST-STATE.md` predicted for this arrival.
`git rev-parse --is-shallow-repository` read true and `git fetch --unshallow origin main` was needed
again before the `da85a6b` comparisons; after it the history is 115 commits from the root, with
`da85a6b` 81 back and `3e416c5` 100.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the fifty-fifth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in eighty days, the last shift to run a suite
was 7A on 2026-09-16, and shift 1B has now been deferred eighty-six times — six firings taking a
substitute cloud row and eighty skipping. The timing gap is untouched and held for the eighty-fourth
shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and
`bookrender` 4.0 against 420.3.

No notification was sent. The thirteenth falls due on 2026-12-08 under the weekly condition the
2026-09-23 entry set, and this date is not it; the one thing this firing learned is a reading of its
own container, which the 2026-11-06 entry established does not meet the send-anyway condition on its
own, and the repository-channel check found nothing arriving from outside. The twelve sent so far
went on 2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27,
2026-11-03, 2026-11-10, 2026-11-17, 2026-11-24 and 2026-12-01, and none has been answered.

## 2026-12-06 — cloud shift, skipped

This file named shift 1B, which `TEST-SHIFT.md` lists under "Which shifts can run where" as local,
so the cloud section's shift-selection rule applies and the earliest cloud-capable workbook row not
yet marked done had to be taken instead. There is none: `TEST-WORKBOOK.md` still marks 2A, 2B, 3A,
4A, 6B and 7A's review half as done, dated 2026-09-11 through 2026-09-16, and its table is unchanged,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. This is the eighty-first
firing to skip, after the eighty of 2026-09-17 through 2026-12-05. The checkout was otherwise read
only: no install, no build, no suite run.

The container image held. The pack read before unshallowing is
`pack-c960150d879a597e6f102e2e756715e7e5b93de8` at 20,650,247 bytes, which is the eighth image's
signature in both name and byte count, so the eighth interval is open and the image has now held on
one date. The seven closed intervals stay five, five, one, five, eight, two and one days, and one
hold after an interval of one is no more a trend toward longer intervals than the two short
intervals before it were a trend toward shorter ones.

The pack's date does not match what was recorded. The 2026-12-05 entry put the eighth image's pack
at 2026-12-05 02:07:46 and its reflog lines at 1796436466; read today, the same pack gives 1796436464
on its `.pack`, `.idx` and `.rev` mtimes and on all four lines the image left in the three files
under `.git/logs`, two seconds earlier, including lines that are file content rather than metadata.
Either the 2026-12-05 entry transcribed the epoch two seconds high, which is the plainer reading, or
the image was rebuilt with a byte-identical pack and an earlier clone second; one container cannot
separate the two. The rule either way is the one `TEST-STATE.md` already states — the image signature
is name and byte count — and a later firing must not read a two-second date difference as a move.
Both readings are in `FINDINGS/2026-12-06-eighth-image-held-pack-date.md`.

The arrival was the detached, image-behind shape, the twenty-first such reading in twenty-nine
counted from 2026-11-08 and the seventeenth in twenty-four counted from 2026-11-13.
`git rev-parse --abbrev-ref HEAD` read `HEAD`, `git show-ref` put `main` and `origin/main` together
at the image's commit `83e570a` while `HEAD` sat detached at `a323b46`, `git status --short` was
clean, `.git/objects` held six loose objects counted before any fetch, and `.git/logs/HEAD` held
three lines: two from the image build at 1796436464 and this firing's provisioning top-up at
1796522869. `git rev-list --count main..origin/main` printed 1, run after the fetch and before the
merge as on 2026-12-04 and 2026-12-05, and `git merge --ff-only origin/main` fast-forwarded `main`
to `a323b46`, so the rescue sequence did work rather than being the no-op it was on the gap-0 dates.
The gap of 1 agrees with the held signature, which the two indicators have now done on all
twenty-nine readings.

The loose-object count of 6 is what `objects = 4n + 2k` gives at `n = 1` and `k = 1`, the one commit
in the range adding `FINDINGS/2026-12-05-eighth-image-interval-one.md` alongside `TEST-LOG.md` and
`TEST-STATE.md`, read with `git diff-tree -r --name-status`. It is the seventeenth count consistent
with the rule and a tenth agreement with six-per-commit, the special case `k = n = 1`, and as
uninformative as the nine before it: the gap holds one commit of one shape, which is the case
six-per-commit was built from, so only a gap holding commits of at least two shapes can separate
them, per `FINDINGS/2026-11-28-gap-four-third-count.md`.

No pack byte delta is available. The image held, so there is no new image pack to difference against
the eighth, and the series of 4,461, 3,134, 3,402, 2,590, 4,963, 5,187 and 7,685 bytes a commit
stands at seven readings. This firing adds no fourth value to the provisioning spacing series of
86,400, 86,435 and 86,407 seconds either: the 86,405 seconds between the image build at 1796436464
and this firing's provisioning write at 1796522869 is a build-to-provisioning span, not a pair,
because 2026-12-04 and 2026-12-05 were both gap-0 dates on which provisioning wrote nothing inside
`.git`, and it must not be halved or read as one. Nothing either earlier firing wrote inside `.git`
survived into this one, which now holds on every date from 2026-11-08 to 2026-12-06.

`FINDINGS/` now holds thirty-four files, one added today. Node is v22.23.5 on the eighth image as on
the third through seventh, `xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and
`test-results/` are all absent, which is what `TEST-STATE.md` predicted for this arrival.
`git rev-parse --is-shallow-repository` read true and `git fetch --unshallow origin main` was needed
again before the `da85a6b` comparisons; after it the history is 116 commits from the root, with
`da85a6b` 82 back and `3e416c5` 101, and the unshallow's own pack is
`pack-a89f2784d7e12c3c367596571c3f307cf83f6431` at 805,553 bytes.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, and zero pull
requests, open, closed or merged. That is the fifty-sixth date it has been made, and no answer to
anything under "What's waiting on Jack" has arrived through the repository on any of them. Nothing
has reached this repository from outside the routine in eighty-one days, the last shift to run a
suite was 7A on 2026-09-16, and shift 1B has now been deferred eighty-seven times — six firings
taking a substitute cloud row and eighty-one skipping. The timing gap is untouched and held for the
eighty-fifth shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0,
and `bookrender` 4.0 against 420.3.

No notification was sent. The thirteenth falls due on 2026-12-08 under the weekly condition the
2026-09-23 entry set, and this date is not it; the two things this firing learned are a held image
and a two-second disagreement in its own earlier record, both readings of its own container, which
the 2026-11-06 entry established does not meet the send-anyway condition on its own, and the
repository-channel check found nothing arriving from outside. The twelve sent so far went on
2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03,
2026-11-10, 2026-11-17, 2026-11-24 and 2026-12-01, and none has been answered.

## 2026-12-07 — cloud shift, skipped

This file named shift 1B, which `TEST-SHIFT.md` lists under "Which shifts can run where" as local,
so the cloud section's shift-selection rule applies and the earliest cloud-capable workbook row not
yet marked done had to be taken instead. There is none: `TEST-WORKBOOK.md` still marks 2A, 2B, 3A,
4A, 6B and 7A's review half as done, dated 2026-09-11 through 2026-09-16, and its table is unchanged,
confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. This is the eighty-second
firing to skip, after the eighty-one of 2026-09-17 through 2026-12-06. The checkout was otherwise
read only: no install, no build, no suite run.

The container image held a second time. The pack read before unshallowing is
`pack-c960150d879a597e6f102e2e756715e7e5b93de8` at 20,650,247 bytes, which is the eighth image's
signature in both name and byte count, so the eighth interval is open and the image has now held on
two dates. The seven closed intervals stay five, five, one, five, eight, two and one days. Two holds
after an interval of one are not a return to longer intervals, and the fact that a close tomorrow
would put this interval at three — a length the series has not shown — is a reason not to expect it
rather than a reason to.

The disagreement the 2026-12-06 entry opened over the eighth image's pack date is not settled, and
a third reading cannot settle it. The same pack gave 1796436464 again today on its `.pack`, `.idx`
and `.rev` mtimes and on all four lines the image left in the three files under `.git/logs`, matching
2026-12-06 and standing two seconds below the 1796436466 the 2026-12-05 entry recorded. Both
explanations predict that: a transcription slip means today's reading agrees trivially, and a rebuild
with a byte-identical pack cloned two seconds earlier means only that the rebuilt image then held,
which the name and byte count already say. What the reading does add is that 1796436464 is stable
across two readings a day apart, so the disagreement is confined to the single 2026-12-05 figure and
there is no drift to explain; the transcription slip stays the plainer reading on simplicity alone,
not on new evidence. The rule is unchanged — the image signature is name and byte count, the date is
not part of it — and the reasoning is in `FINDINGS/2026-12-07-eighth-image-held-twice.md`.

The arrival was the detached, image-behind shape, the twenty-second such reading in thirty counted
from 2026-11-08 and the eighteenth in twenty-five counted from 2026-11-13.
`git rev-parse --abbrev-ref HEAD` read `HEAD`, `git show-ref` put `main` and `origin/main` together
at the image's commit `83e570a` while `HEAD` sat detached at the tip `2a9e94c`, `git status --short`
was clean, `.git/objects` held twelve loose objects counted before any fetch, and `.git/logs/HEAD`
held three lines: two from the image build at 1796436464 and this firing's provisioning top-up at
1796609263. `git rev-list --count main..origin/main` printed 2, run after the fetch and before the
merge as on 2026-12-04 through 2026-12-06, and `git merge --ff-only origin/main` fast-forwarded
`main` to `2a9e94c`, so the rescue sequence did work rather than being the no-op it was on the gap-0
dates. The gap of 2 agrees with the held signature, which the two indicators have now done on all
thirty readings.

The loose-object count of 12 is what `objects = 4n + 2k` gives at `n = 2` and `k = 2`, both commits
in the range adding a findings file — `FINDINGS/2026-12-05-eighth-image-interval-one.md` in
`a323b46` and `FINDINGS/2026-12-06-eighth-image-held-pack-date.md` in `2a9e94c` — alongside
`TEST-LOG.md` and `TEST-STATE.md`, read with `git diff-tree -r --name-status`. It is the eighteenth
count consistent with the rule and an eleventh agreement with six-per-commit, the special case
`k = n = 2`, and as uninformative as the ten before it: the gap holds two commits of one shape, which
is the case six-per-commit was built from, so only a gap holding commits of at least two shapes can
separate them, per `FINDINGS/2026-11-28-gap-four-third-count.md`. Eighty-two consecutive skip commits
of identical shape are why no such gap has appeared.

The provisioning spacing series gains a genuine fourth value, its first since 2026-12-01. This
firing's provisioning write at 1796609263 stands 86,394 seconds after 2026-12-06's at 1796522869,
and that is a pair rather than a span because the two dates are consecutive and both had a gap above
0, so provisioning wrote inside `.git` on each. The four pairs now read 86,400 for 2026-11-28 to
2026-11-29, 86,435 for 2026-11-29 to 2026-11-30, 86,407 for 2026-11-30 to 2026-12-01 and 86,394
here: four distinct values spanning 41 seconds and bracketing 86,400 on both sides, so the first
pair's exact 86,400 was a coincidence and not a floor, which no earlier reading could show because
no value below it had been available. Reading the spacing as fixed stays ruled out and the four
values support no replacement rule either, being neither a drift nor a bound.

No pack byte delta is available. The image held, so there is no new image pack to difference against
the eighth, and the series of 4,461, 3,134, 3,402, 2,590, 4,963, 5,187 and 7,685 bytes a commit
stands at seven readings for the second date running. Nothing either earlier firing wrote inside
`.git` survived into this one, which now holds on every date from 2026-11-08 to 2026-12-07.

`FINDINGS/` now holds thirty-five files, one added today. Node is v22.23.5 on the eighth image as on
the third through seventh, `xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and
`test-results/` are all absent, which is what `TEST-STATE.md` predicted for this arrival.
`git rev-parse --is-shallow-repository` read true and `git fetch --unshallow origin main` was needed
again before the `da85a6b` comparisons; after it the history is 117 commits from the root, with
`da85a6b` 83 back and `3e416c5` 102, and the unshallow's own pack is
`pack-e1259c57923c8075410f3b732eb490aa0d8f9c91` at 838,666 bytes.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, zero pull
requests, open, closed or merged, and `main` the only branch. That is the fifty-seventh date it has
been made, and no answer to anything under "What's waiting on Jack" has arrived through the
repository on any of them. Nothing has reached this repository from outside the routine in
eighty-two days, the last shift to run a suite was 7A on 2026-09-16, and shift 1B has now been
deferred eighty-eight times — six firings taking a substitute cloud row and eighty-two skipping. The
timing gap is untouched and held for the eighty-sixth shift running: `structure` 0.3 seconds against
10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The thirteenth falls due on 2026-12-08 under the weekly condition the
2026-09-23 entry set, and this date is not it; the two things this firing learned are a held image
and a fourth provisioning pair, both readings of its own container, which the 2026-11-06 entry
established does not meet the send-anyway condition on its own, and the repository-channel check
found nothing arriving from outside. The twelve sent so far went on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10, 2026-11-17,
2026-11-24 and 2026-12-01, and none has been answered.

## 2026-12-08 — cloud shift, skipped

`TEST-STATE.md` named shift 1B, which `TEST-SHIFT.md`'s "Which shifts can run where" lists as local,
so this firing could not take it. `TEST-WORKBOOK.md` still marks all six cloud-capable rows done —
2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through 2026-09-16 — and its table is
unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. With no
cloud-capable row outstanding, the cloud section's skip path applies: this entry, a full rewrite of
`TEST-STATE.md`, a commit and a push, with the checkout otherwise read only. That is the
eighty-third consecutive skip. No install, no build and no suite run.

The container image moved overnight and this is the ninth. The pack read before unshallowing is
`pack-2a618904074eabf75d7fb2e31024270d8eb08f2b` at 20,665,259 bytes against the eighth image's
`pack-c960150d879a597e6f102e2e756715e7e5b93de8` at 20,650,247, differing in both name and byte
count, and it sits at the commit `7415f8e`, which is yesterday's push. Its date is 1796695664,
2026-12-08 02:07:44 UTC, seventeen seconds before this firing's first command, so the image was built
this morning as the seventh and eighth were.

The eighth interval therefore closed at three days, the image having been first seen on 2026-12-05
and held on 2026-12-06 and 2026-12-07. The eight closed intervals read 5, 5, 1, 5, 8, 2, 1 and 3.
Three is a length the series had not shown, and `TEST-STATE.md` as rewritten yesterday said in terms
that this made a close today something not to expect. It happened anyway, and the reasoning behind
that sentence leaned the wrong way: a length's absence from eight readings is not evidence against
it. Predicting the next move stays ruled out and this is a further demonstration of why, in
`FINDINGS/2026-12-08-ninth-image-interval-three.md`.

The pack byte delta series gains its eighth reading, its first since 2026-12-05, a held image having
offered nothing to difference on either of the two days since. The ninth image's pack is 15,012 bytes
larger than the eighth's over the three commits `a323b46`, `2a9e94c` and `7415f8e`, all three of one
shape by `git diff-tree -r --name-status` — one added `FINDINGS/` file with `TEST-LOG.md` and
`TEST-STATE.md` modified — which gives 5,004 bytes a commit as an average over the range rather than
a single-commit reading. The series reads 4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685 and 5,004:
the new value is neither the highest nor the lowest and sits near the middle, so it neither continues
the rise to 7,685 nor returns to the low end, and reading the delta as a per-commit cost stays ruled
out. Same file.

The 1796436466 against 1796436464 discrepancy in the eighth image's pack date is now beyond further
reading rather than settled. That image is gone from the containers the routine sees, so no later date
can take a fourth reading of its pack, and the only copy of the 2026-12-05 value remains the sentence
reporting it. The 2026-12-06 and 2026-12-07 files had already ruled out settling it; it is now closed
by the loss of the evidence, with a transcription slip still the plainer reading on simplicity alone.

The build-to-build span from the eighth image's 1796436464 to the ninth's 1796695664 is 259,200
seconds, exactly three times 86,400. That is a span and not a provisioning pair, and it is the second
such span read against the 86,402 seconds from the seventh image's build to the eighth's. Two spans,
one exact and one not, support no rule, and the exactness here is no more a scheduling floor than the
first provisioning pair's exact 86,400 was.

The arrival was the attached, image-current shape: `HEAD` attached on `main`, `main` and
`origin/main` both at `7415f8e`, a clean tree, zero loose objects counted before any fetch, two lines
in `.git/logs/HEAD`, a gap of 0 read with `git rev-list --count main..origin/main` after the fetch and
before the merge, and the rescue sequence a no-op. That is the ninth gap-0 reading in thirty-one since
2026-11-08 and the eighth in twenty-six since 2026-11-13, and the gap agrees with the pack signature
in saying the image is current for the thirty-first reading running. All four lines across the three
files under `.git/logs` are stamped 1796695664, the pack's own second, so they are the image build's
writes and not this firing's.

No fifth provisioning pair value is available, a gap of 0 meaning provisioning wrote nothing inside
`.git` of its own, so that series stands at four readings of 86,400, 86,435, 86,407 and 86,394
seconds. The loose-object count of 0 is what both the share rule `4n + 2k` and six-per-commit predict
at a gap of 0, so it tests neither, as on the eight earlier gap-0 dates.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: `git diff --stat da85a6b
HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed again before that comparison; after it the history is
118 commits from the root, with `da85a6b` 84 back and `3e416c5` 103, and the unshallow's own pack is
`pack-49079412ec317d5dc1fac67aaacac7a97d784e3e` at 810,599 bytes. `FINDINGS/` now holds thirty-six
files, one added today. Node is v22.23.5 on the ninth image as on the third through eighth,
`xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent,
which is what `TEST-STATE.md` predicted for this arrival.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, zero pull
requests, open, closed or merged, and `main` the only branch. That is the fifty-eighth date it has
been made, and no answer to anything under "What's waiting on Jack" has arrived through the
repository on any of them. Nothing has reached this repository from outside the routine in
eighty-three days, the last shift to run a suite was 7A on 2026-09-16, and shift 1B has now been
deferred eighty-nine times — six firings taking a substitute cloud row and eighty-three skipping. The
timing gap is untouched and held for the eighty-seventh shift running: `structure` 0.3 seconds
against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

The thirteenth notification was sent, this date being the one the weekly condition the 2026-09-23
entry set put it on. It carries the routine question alone, as `TEST-STATE.md` said it would: whether
the daily cloud routine should keep firing, given that skipping is the only outcome available to it
until week two is planned or the local rows are run. The twelve before it went on 2026-09-21,
2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10,
2026-11-17, 2026-11-24 and 2026-12-01, and none has been answered. The fourteenth falls due on
2026-12-15.

## 2026-12-09 — cloud shift, skipped

`TEST-STATE.md` named shift 1B, which `TEST-SHIFT.md`'s "Which shifts can run where" lists as local,
so this firing could not take it. `TEST-WORKBOOK.md` still marks all six cloud-capable rows done —
2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through 2026-09-16 — and its table is
unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. With no
cloud-capable row outstanding, the cloud section's skip path applies: this entry, a full rewrite of
`TEST-STATE.md`, a commit and a push, with the checkout otherwise read only. That is the
eighty-fourth consecutive skip. No install, no build and no suite run.

The container image moved overnight and this is the tenth. The pack read before unshallowing is
`pack-193715c07f6f4a88d5810d60da9ba0e6b4519b9f` at 20,652,074 bytes against the ninth image's
`pack-2a618904074eabf75d7fb2e31024270d8eb08f2b` at 20,665,259, differing in both name and byte
count, and it sits at the commit `9dba30b`, which is yesterday's push. Its date is 1796782070,
2026-12-09 02:07:50 UTC, the same second as all four lines across the three files under `.git/logs`,
so the image was built this morning as the seventh through ninth were.

The ninth interval therefore closed at one day, the image having been first seen on 2026-12-08 and
gone by this morning. The nine closed intervals read 5, 5, 1, 5, 8, 2, 1, 3 and 1. One is this
length's third occurrence and three of the nine intervals are now 1 with three at 5, which is a
distribution over nine readings and not a rule; yesterday's file recorded that a length's absence
from the series is not evidence against it, and today adds the matching caution that a recurrence is
not evidence for it. Predicting the next move stays ruled out, in
`FINDINGS/2026-12-09-tenth-image-pack-shrank.md`.

The pack byte delta series gains its ninth reading and its first negative one. The tenth image's
pack is 13,185 bytes **smaller** than the ninth's over the single commit `9dba30b`, whose shape by
`git diff-tree -r --name-status` is the usual one — an added `FINDINGS/` file with `TEST-LOG.md` and
`TEST-STATE.md` modified. The series reads 4,461, 3,134, 3,402, 2,590, 4,963, 5,187, 7,685, 5,004 and
−13,185 bytes a commit. Reading the delta as a per-commit cost was already ruled out on the spread of
the first eight; this reading goes further and says the byte count is not a monotone function of
history length at all, the tenth image's pack sitting 1,827 bytes above the eighth's 20,650,247 while
holding two commits more of history. The consequence for the routine is that a byte count may not be
used to order two images or to tell which holds more history, and that a later reading close to one
already in the table is no evidence the image held — the pack name settles that alone. Same file,
which also offers fresh delta-chain selection on each clone as a reading rather than a finding, the
firing having no way to test it from inside the container.

The build-to-build span from the ninth image's 1796695664 to the tenth's 1796782070 is 86,406
seconds, a third reading against 86,402 from the seventh image's build to the eighth's and 259,200
from the eighth's to the ninth's. Two of the three sit a few seconds above a whole number of days and
one is exact at three times 86,400. Three readings support no rule, and the exact value is no more a
scheduling floor than it was yesterday. These are spans across images and not provisioning pairs, so
they are not halved into pairs or mixed with that series.

The arrival was the attached, image-current shape: `HEAD` attached on `main`, `main` and
`origin/main` both at `9dba30b`, a clean tree, zero loose objects counted before any fetch, two lines
in `.git/logs/HEAD`, a gap of 0 read with `git rev-list --count main..origin/main` after the fetch and
before the merge, and the rescue sequence a no-op. That is the tenth gap-0 reading in thirty-two since
2026-11-08 and the ninth in twenty-seven since 2026-11-13, and the gap agrees with the pack signature
in saying the image is current for the thirty-second reading running.

No fifth provisioning pair value is available, a gap of 0 meaning provisioning wrote nothing inside
`.git` of its own, so that series stands at four readings of 86,400, 86,435, 86,407 and 86,394
seconds. The loose-object count of 0 is what both the share rule `4n + 2k` and six-per-commit predict
at a gap of 0, so it tests neither, as on the nine earlier gap-0 dates.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: `git diff --stat da85a6b
HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed again before that comparison; after it the history is
119 commits from the root, with `da85a6b` 85 back and `3e416c5` 104, and the unshallow's own pack is
`pack-7ef8a1e08ecdabe7871e13da0ad1b76c9e3faef1` at 812,360 bytes. `FINDINGS/` now holds thirty-seven
files, one added today, across twenty-nine dates for the routine's own thirty — a count `TEST-STATE.md`
had one low yesterday at twenty-seven dates, the file figure of twenty-nine having been right. Node is
v22.23.5 on the tenth image as on the third through ninth, `xvfb-run` is at `/usr/bin/xvfb-run`, and
`node_modules/`, `out/` and `test-results/` are all absent, which is what `TEST-STATE.md` predicted
for this arrival.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, zero pull
requests, open, closed or merged, and `main` the only branch. That is the fifty-ninth date it has
been made, and no answer to anything under "What's waiting on Jack" has arrived through the
repository on any of them. Nothing has reached this repository from outside the routine in
eighty-four days, the last shift to run a suite was 7A on 2026-09-16, and shift 1B has now been
deferred ninety times — six firings taking a substitute cloud row and eighty-four skipping. The
timing gap is untouched and held for the eighty-eighth shift running: `structure` 0.3 seconds
against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The weekly condition the 2026-09-23 entry set puts the fourteenth on
2026-12-15, and nothing reached this repository from outside the routine today; a reading of the
firing's own container is the routine's own output and does not meet that condition, which is the
reasoning 2026-11-06 through 2026-12-08 all recorded. The thirteen sent so far went on 2026-09-21,
2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10,
2026-11-17, 2026-11-24, 2026-12-01 and 2026-12-08, and none has been answered.

## 2026-12-10 — cloud shift, skipped

`TEST-STATE.md` named shift 1B, which `TEST-SHIFT.md`'s "Which shifts can run where" lists as local,
so this firing could not take it. `TEST-WORKBOOK.md` still marks all six cloud-capable rows done —
2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through 2026-09-16 — and its table is
unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. With no
cloud-capable row outstanding, the cloud section's skip path applies: this entry, a full rewrite of
`TEST-STATE.md`, a commit and a push, with the checkout otherwise read only. That is the
eighty-fifth consecutive skip. No install, no build and no suite run.

The container image held for the first time since it appeared. The pack read before unshallowing is
`pack-193715c07f6f4a88d5810d60da9ba0e6b4519b9f` at 20,652,074 bytes, matching the tenth image in
both name and byte count, and its date is unchanged at 1796782070. Interval ten is therefore open at
one day or more and the nine closed intervals still read 5, 5, 1, 5, 8, 2, 1, 3 and 1, with nothing
added to them today. An identical byte count under an identical name is what a hold looks like, but
the name is what settles it; yesterday's caution, that a count close to one already recorded is no
evidence of a hold, is untouched by a count that matches exactly. In
`FINDINGS/2026-12-10-tenth-image-held.md`.

The arrival was the detached, image-behind shape: `HEAD` detached at `bdb022a`, `main` and
`origin/main` both stale at `9dba30b`, a clean tree, 6 loose objects counted before any fetch, three
lines in `.git/logs/HEAD`, and a gap of 1 read with `git rev-list --count main..origin/main` after
the fetch and before the merge. The rescue sequence `git fetch origin main`, `git checkout main`,
`git merge --ff-only origin/main` was needed and worked, the working tree reverting to the image's
commit at the checkout and returning at the merge. That is twenty-three readings of this shape in
thirty-three since 2026-11-08, against ten of the attached, image-current shape.

The gap commit `bdb022a` is yesterday's push and has the usual shape by
`git diff-tree -r --name-status`: an added `FINDINGS/` file with `TEST-LOG.md` and `TEST-STATE.md`
modified. So `n` is 1 and `k` is 1, the share rule `4n + 2k` gives 6, and 6 is the count read.
Six-per-commit gives 6 as well, this being the `k = n` case, so this is the fourteenth agreement
between the two rules and separates them no better than the thirteen before it. Eighty-five
consecutive skip commits of one shape is still why no gap has.

One span is new in kind. Only one of the four lines across the three files under `.git/logs` is this
firing's — the third line of `.git/logs/HEAD`, stamped 1796868466 — while the other three carry the
image's second, 1796782070, and `refs/remotes/origin/main` was not updated by provisioning at all.
The difference is 86,396 seconds, four short of a whole day. It is a span from an image's build to a
later firing's provisioning write, has one reading, and is neither a provisioning pair nor a
build-to-build span: the provisioning series stands at four readings of 86,400, 86,435, 86,407 and
86,394 seconds between two provisioning writes, and yesterday's firing made none, the image having
been current. It joins neither series, is not halved into one, and its closeness to 86,400 and to the
86,394 already recorded is not evidence that the two kinds measure the same thing.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: `git diff --stat da85a6b
HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed again before that comparison; after it the history is
120 commits from the root, with `da85a6b` 86 back and `3e416c5` 105, and the unshallow's own pack is
`pack-41ac073e02d7c042a2c1e103ed04be132dc478d2` at 812,361 bytes against yesterday's 812,360 over a
history one commit shorter, which is one byte for one commit and adds nothing to the already-ruled-out
reading of a byte delta as a per-commit cost. `FINDINGS/` now holds thirty-eight files, one added
today, the routine's own thirty-one across thirty dates. Node is v22.23.5 on the tenth image as on
the third through ninth, `xvfb-run` is at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and
`test-results/` are all absent, as `TEST-STATE.md` predicted for this arrival.

A multi-revision `git rev-parse --short HEAD main origin/main` failed again with `fatal: Needed a
single revision` and printed nothing, on git 2.43.0 with `HEAD` attached after the merge, confirming
the 2026-11-23 reading a second time; `git show-ref` served instead.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, zero pull
requests, open, closed or merged, and `main` the only branch. That is the sixtieth date it has been
made, and no answer to anything under "What's waiting on Jack" has arrived through the repository on
any of them. Nothing has reached this repository from outside the routine in eighty-five days, the
last shift to run a suite was 7A on 2026-09-16, and shift 1B has now been deferred ninety-one times —
six firings taking a substitute cloud row and eighty-five skipping. The timing gap is untouched and
held for the eighty-ninth shift running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4
against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The weekly condition the 2026-09-23 entry set puts the fourteenth on
2026-12-15, and nothing reached this repository from outside the routine today; a reading of the
firing's own container is the routine's own output and does not meet that condition, which is the
reasoning 2026-11-06 through 2026-12-09 all recorded. The thirteen sent so far went on 2026-09-21,
2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10,
2026-11-17, 2026-11-24, 2026-12-01 and 2026-12-08, and none has been answered.

## 2026-12-11 — cloud shift, skipped

`TEST-STATE.md` named shift 1B, which `TEST-SHIFT.md`'s "Which shifts can run where" lists as local,
so this firing could not take it. `TEST-WORKBOOK.md` still marks all six cloud-capable rows done —
2A, 2B, 3A, 4A, 6B and 7A's review half, closed 2026-09-11 through 2026-09-16 — and its table is
unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. With no
cloud-capable row outstanding, the cloud section's skip path applies: this entry, a full rewrite of
`TEST-STATE.md`, a commit and a push, with the checkout otherwise read only. That is the
eighty-sixth consecutive skip. No install, no build and no suite run.

The container image held for a second firing. The pack read before unshallowing is
`pack-193715c07f6f4a88d5810d60da9ba0e6b4519b9f` at 20,652,074 bytes, matching the tenth image in
both name and byte count, with its date again unchanged at 1796782070. Interval ten is therefore
open at two days or more, and the nine closed intervals still read 5, 5, 1, 5, 8, 2, 1, 3 and 1 with
nothing added to them. The tenth image is now three firings old, first seen on 2026-12-09.

The arrival was the detached, image-behind shape: `HEAD` detached at `309ffa4`, `main` and
`origin/main` both stale at `9dba30b`, a clean tree, 12 loose objects counted before any fetch,
three lines in `.git/logs/HEAD`, and a gap of 2 read with `git rev-list --count main..origin/main`
after the fetch and before the merge. The rescue sequence `git fetch origin main`,
`git checkout main`, `git merge --ff-only origin/main` was needed and worked. That is twenty-four
readings of this shape in thirty-four since 2026-11-08, against ten of the attached, image-current
shape; counted from 2026-11-13 where the vocabulary began, nine gap-0 in twenty-nine.

The two gap commits are the pushes of 2026-12-09 and 2026-12-10 and both have the usual shape by
`git diff-tree -r --name-status`: an added `FINDINGS/` file with `TEST-LOG.md` and `TEST-STATE.md`
modified. So `n` is 2 and `k` is 2, the share rule `4n + 2k` gives 12, and 12 is the count read.
Six-per-commit gives 12 as well, this again being the `k = n` case, so this is the fifteenth
agreement between the two rules and separates them no better than the fourteen before it.
Eighty-six consecutive skip commits of one shape is still why no gap has.

The one new reading is a span, and it is new in a way that bounds rather than extends. Only the
third line of `.git/logs/HEAD`, stamped 1796954871, is this firing's; the other three lines across
the three files under `.git/logs` carry the image's own 1796782070, and `refs/remotes/origin/main`
was not updated by provisioning. That puts the build-to-provisioning span at 172,801 seconds, a
second reading of the kind first read yesterday at 86,396 seconds. The two are not independent: both
are measured from the same image build, so their difference is the distance between the two
provisioning writes, and 86,396 plus 86,405 equals 172,801 was checked rather than assumed. A
build-to-provisioning series accumulated while an image holds is the provisioning series with one
unmeasured constant added to every term, so that kind still has one reading and cannot gain a second
until the image moves. Written up in `FINDINGS/2026-12-11-build-span-not-independent.md`.

The provisioning series itself gains a genuine fifth reading, today and yesterday being consecutive
dates that both had a non-zero gap and so both wrote a provisioning line: 86,400, 86,435, 86,407,
86,394 and 86,405 seconds. All five are distinct, the minimum is 86,394 and the maximum 86,435, the
span is 41 seconds, and the fifth falls inside the range the first four already had, so no bound
moved. Reading the spacing as fixed stays ruled out and nothing replaces it.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: `git diff --stat da85a6b
HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed again before that comparison; after it the history is
121 commits from the root, with `da85a6b` 87 back and `3e416c5` 106. The unshallow's own pack is
`pack-2be6ad2add0b449dc6e231e4c0e2423657f09a7c` at 853,306 bytes, a different name from yesterday's
`pack-41ac073e02d7c042a2c1e103ed04be132dc478d2` although the image held, because that pack is built
from the tip and the tip moved; its 40,945 bytes over yesterday's 812,361 across a history two
commits longer adds nothing to the already-ruled-out reading of a byte delta as a per-commit cost.
`FINDINGS/` now holds thirty-nine files, one added today, the routine's own thirty-two across
thirty-one dates. Node is v22.23.5 on the tenth image as on the third through ninth, `xvfb-run` is
at `/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` are all absent, as
`TEST-STATE.md` predicted for this arrival.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, zero pull
requests, open, closed or merged, and `main` the only branch. That is the sixty-first date it has
been made, and no answer to anything under "What's waiting on Jack" has arrived through the
repository on any of them. Nothing has reached this repository from outside the routine in
eighty-six days, the last shift to run a suite was 7A on 2026-09-16, and shift 1B has now been
deferred ninety-two times — six firings taking a substitute cloud row and eighty-six skipping. The
timing gap is untouched and held for the ninetieth shift running: `structure` 0.3 seconds against
10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The weekly condition the 2026-09-23 entry set puts the fourteenth on
2026-12-15, and nothing reached this repository from outside the routine today; a reading of the
firing's own container is the routine's own output and does not meet that condition, which is the
reasoning 2026-11-06 through 2026-12-10 all recorded. The thirteen sent so far went on 2026-09-21,
2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10,
2026-11-17, 2026-11-24, 2026-12-01 and 2026-12-08, and none has been answered.

## 2026-12-12 — cloud shift, skipped

`TEST-STATE.md` named shift 1B, which `TEST-SHIFT.md`'s "Which shifts can run where" lists as local.
`TEST-WORKBOOK.md` still marks all six cloud-capable rows done — 2A on 2026-09-11, 2B on 2026-09-12,
3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16 — and its
table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. With no
cloud-capable row left to take, the cloud section's shift-selection rule applies and this firing
skips. That is the eighty-seventh firing to skip, after the eighty-six under 2026-09-17 through
2026-12-11. The checkout was otherwise read only: no install, no build, no suite run.

The container image moved. The pack signature read before any fetch is
`pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` at 20,738,067 bytes, against the tenth image's
`pack-193715c07f6f4a88d5810d60da9ba0e6b4519b9f` at 20,652,074; the names differ, which settles it
alone. The eleventh image is at `f258ffc`, three commits past the tenth image's `9dba30b` — the skip
commits of 2026-12-09, 2026-12-10 and 2026-12-11. Interval ten therefore closes at three days, the
tenth image having been first seen on 2026-12-09 and the eleventh on 2026-12-12, and the ten closed
intervals between the eleven known images read 5, 5, 1, 5, 8, 2, 1, 3, 1 and 3, with interval eleven
open at zero days or more. Three is the second reading of that length and that is no evidence for it;
crediting a length for recurring is the error 2026-12-08 recorded against the third reading of 1.

The arrival was the attached, image-current shape: `HEAD` on `main`, `main` and `origin/main` both at
`f258ffc`, a clean tree, zero loose objects, two lines in `.git/logs/HEAD`, and a gap of 0 from
`git rev-list --count main..origin/main` after the fetch. The rescue sequence
`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was a no-op, as on
the ten earlier gap-0 dates. This is the eleventh gap-0 reading in thirty-five counted from
2026-11-08 and the tenth in thirty counted from 2026-11-13, and a gap of 0 has now agreed with the
pack signature on all thirty-five readings. At a gap of 0 the share rule's closed form `4n + 2k` and
six-per-commit both give 0, and 0 was read, so today tested neither; that is the sixteenth agreement
and the sixteenth to separate nothing.

The one new result is a build-to-build span below a whole number of days. The eleventh image's pack
date of 1797041263 less the tenth's 1796782070 is 259,193 seconds, which is 7 seconds short of
3 × 86,400. The four readings of that kind now run 86,402, 259,200, 86,406 and 259,193 seconds — two
above a whole day, one exact and one below — so the earlier description of them as exact or a few
seconds above was a property of three readings and not of the kind, and no floor at a multiple of
86,400 survives. The exactness of the 259,200 reading now looks like coincidence rather than a
scheduling grid, which is a reading of four numbers and is provisional. Written up in
`FINDINGS/2026-12-12-eleventh-image-span-below-whole-day.md`.

Neither timing series gained a reading. The provisioning series stays at five — 86,400, 86,435,
86,407, 86,394 and 86,405 seconds — because a gap of 0 writes nothing inside `.git` beyond the clone,
so this firing is not half of a pair and the span back to yesterday's provisioning write must not be
halved into one. The build-to-provisioning kind stays at one reading, the 172,801 seconds of
2026-12-11, even though the image moved: at a gap of 0 the pack date is this firing's clone time and
the image's build time at once, so that span is 0 by construction and is not a measurement. That
corrects yesterday's `TEST-STATE.md`, which said the kind could gain a second reading across a change
of image; a change of image is necessary and not sufficient, and an image-behind arrival is what the
kind needs. The fresh-clone finding of 2026-11-25 held again, all three lines across the three files
under `.git/logs` carrying the pack's own second of 1797041263, there being no top-up line at a gap
of 0.

The eleventh image's pack is 85,993 bytes larger than the tenth's over three added commits, about
28,664 bytes a commit. The ten readings of that quotient now run 4,461, 3,134, 3,402, 2,590, 4,963,
5,187, 7,685, 5,004, −13,185 and 28,664 bytes, neither falling nor holding nor keeping a sign, so
reading a pack byte delta as a per-commit cost stays ruled out. The unshallow's own pack is
`pack-3470afd860802fa8b0f10ac79025ce0c070ccaf1` at 852,461 bytes, 845 smaller than yesterday's over a
history one commit longer, which adds nothing to it.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: `git diff --stat da85a6b
HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed again before that comparison; after it the history is
122 commits from the root, with `da85a6b` 88 back and `3e416c5` 107. `FINDINGS/` now holds forty
files, one added today, the routine's own thirty-three across thirty-two dates. Node is v22.23.5 on
the eleventh image as on the third through tenth, `xvfb-run` is at `/usr/bin/xvfb-run`, and
`node_modules/`, `out/` and `test-results/` are all absent, as `TEST-STATE.md` predicted for this
arrival.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, zero pull
requests, open, closed or merged, and `main` the only branch. That is the sixty-second date it has
been made, and no answer to anything under "What's waiting on Jack" has arrived through the
repository on any of them. Nothing has reached this repository from outside the routine in
eighty-seven days, the last shift to run a suite was 7A on 2026-09-16, and shift 1B has now been
deferred ninety-three times — six firings taking a substitute cloud row and eighty-seven skipping.
The timing gap is untouched and held for the ninety-first shift running: `structure` 0.3 seconds
against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The weekly condition the 2026-09-23 entry set puts the fourteenth on
2026-12-15, and nothing reached this repository from outside the routine today; a reading of the
firing's own container is the routine's own output and does not meet that condition, which is the
reasoning 2026-11-06 through 2026-12-11 all recorded. The thirteen sent so far went on 2026-09-21,
2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10,
2026-11-17, 2026-11-24, 2026-12-01 and 2026-12-08, and none has been answered.

## 2026-12-13 — cloud shift, skipped

`TEST-STATE.md` named shift 1B, which `TEST-SHIFT.md`'s "Which shifts can run where" lists as local.
`TEST-WORKBOOK.md` still marks all six cloud-capable rows done — 2A on 2026-09-11, 2B on 2026-09-12,
3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16 — and its
table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. With no
cloud-capable row left to take, the cloud section's shift-selection rule applies and this firing
skips. That is the eighty-eighth firing to skip, after the eighty-seven under 2026-09-17 through
2026-12-12. The checkout was otherwise read only: no install, no build, no suite run.

The container image held. The pack signature read before any fetch is
`pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` at 20,738,067 bytes, matching the eleventh image's
name and byte count exactly, which settles it alone. The eleventh image is therefore two firings old,
still at `f258ffc`, and interval eleven is open at one day or more. The ten closed intervals between
the eleven known images still read 5, 5, 1, 5, 8, 2, 1, 3, 1 and 3, and nothing today bears on
predicting the next, which stays ruled out.

The arrival was the detached, image-behind shape: `HEAD` detached at `779d89f`, the remote tip, with
`refs/heads/main` and `refs/remotes/origin/main` both stale at `f258ffc`, a clean tree, six loose
objects, and three lines in `.git/logs/HEAD` of which only the last, at 1797127665, is this firing's.
The gap read 1 from `git rev-list --count main..origin/main` after the fetch, over the single commit
`779d89f`, yesterday's skip commit. That is the twenty-fifth image-behind reading in thirty-six
counted from 2026-11-08, and a gap above 0 has now agreed with the pack signature on all thirty-six.
The rescue sequence was a rescue rather than a no-op: `git checkout main` reported the branch one
commit behind and reverted the tree to `f258ffc`, which the fetch first made harmless, and
`git merge --ff-only origin/main` fast-forwarded to `779d89f`. Commit `779d89f` adds one findings
file and modifies `TEST-LOG.md` and `TEST-STATE.md`, so `k` is 1, the share rule's closed form
`4n + 2k` gives 6, and 6 was read; six-per-commit gives 6 as well, which is the seventeenth agreement
and the seventeenth to separate nothing, the gap holding one commit of the routine's single shape.

The first of two new results is a correction. The eleventh image's pack date is 1797041264, read as
mtime 2026-12-12 02:07:44.494770094 on a pack still present in the container, and not the 1797041263
that `TEST-STATE.md` and yesterday's entry both record; yesterday also described the `.git/logs`
lines as carrying 1797041263, and those lines read 1797041264. The pack is provably the same file —
same name, which is a hash of its contents, same 20,738,067 bytes, and the same mtime to the
nanosecond on the `.idx` and `.rev` beside it — so a rebuild is not available as an explanation, and
since `stat -c %Y` truncates and the stored value is 0.49 into the second, no truncating reader
returns 1797041263 from it. The reading is a transcription slip one second low, carried consistently
across yesterday's pack date and the log lines it was compared against. The build-to-build span from
the tenth image therefore reads 259,194 seconds rather than 259,193, 6 short of 3 x 86,400 rather
than 7, which leaves yesterday's conclusion that no floor at a multiple of 86,400 survives
untouched and moves only the number. This is also the first pack-date discrepancy of this kind that
could be adjudicated at all; the eighth image's 1796436466 against 1796436464 stays beyond reach,
that pack being gone, and is supported by analogy only, which is not a settling.

The second result accounts for one timing kind and dissolves another, and is written up in
`FINDINGS/2026-12-13-pack-dates-fall-in-firing-second.md`. Converted to UTC, all four pack dates on
record and this firing's own provisioning write fall in a seven-second band from 02:07:43 to
02:07:50 — the eleventh at 02:07:44, the tenth at 02:07:50, the eighth at 02:07:46 or 02:07:44, and
today's top-up at 02:07:45 — against a routine that fires at 02:07 UTC, so an image is built at a
firing rather than between firings, whether caused by the firing or merely sharing its schedule,
which cannot be separated from inside the container. That gives a mechanism for the agreement between
a gap of 0 and a change of image, previously an observation across thirty-five readings: a rebuild
clones at the firing it lands on, so its pack is current and the gap is 0, and with no rebuild the
pack keeps its date and the gap is the commits pushed since. It also accounts for the build-to-build
kind in full, the four spans of 86,402, 259,200, 86,406 and 259,194 seconds being intervals of 1, 3,
1 and 3 days times 86,400 plus firing-second differences of +2, 0, +6 and -6, all inside the band, so
yesterday's span below a whole day needs no explanation of its own and is the firing second drifting
from :50 on 2026-12-09 to :44 on 2026-12-12. It says nothing about which day a rebuild lands on, so
predicting when the image next moves stays ruled out.

The build-to-provisioning kind now has no independent readings rather than one. This firing's span is
1797127665 less 1797041264, or 86,401 seconds, which is one firing interval from 2026-12-12 02:07:44
to 2026-12-13 02:07:45, the eleventh image having been built at the 2026-12-12 firing; and the
172,801 seconds of 2026-12-11 is two firing intervals and a second on the same reading. That is
stronger than 2026-12-11, which ruled out only accumulating spans while an image holds: no arrival
can give the kind an independent reading while every image is built at a firing, so an image-behind
arrival is not sufficient either and yesterday's correction to the necessity claim is itself too
weak. The provisioning series stays at five readings — 86,400, 86,435, 86,407, 86,394 and 86,405
seconds — because this firing's 86,401 spans a gap-0 date and must not be halved into a pair. Taken
together the three kinds are one measurement, the firing interval, and the series' 41-second spread
and the band's seven seconds are two views of one wobble, so the nearness of any of these numbers to
a multiple of 86,400 carries no information beyond the routine firing daily. All of that rests on
four pack dates, one disputed by the correction above, plus five provisioning readings and one span
of this firing's, and is provisional.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: `git diff --stat da85a6b
HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed again before that comparison; after it the history is
123 commits from the root, with `da85a6b` 89 back and `3e416c5` 108. The unshallow's own pack is
`pack-e2eb52f2ce771dfce9f0762c0e05f8026668ff75` at 857,136 bytes, 4,675 larger than 2026-12-11's over
a history one commit longer, which is expected of a pack built from the tip and adds nothing to the
per-commit question. `FINDINGS/` now holds forty-one files, one added today, the routine's own
thirty-four across thirty-three dates.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, zero pull
requests, open, closed or merged, and `main` the only branch. That is the sixty-third date it has
been made, and no answer to anything under "What's waiting on Jack" has arrived through the
repository on any of them. Nothing has reached this repository from outside the routine in
eighty-eight days, the last shift to run a suite was 7A on 2026-09-16, and shift 1B has now been
deferred ninety-four times — six firings taking a substitute cloud row and eighty-eight skipping.
The timing gap is untouched and held for the ninety-second shift running: `structure` 0.3 seconds
against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The weekly condition the 2026-09-23 entry set puts the fourteenth on
2026-12-15, and nothing reached this repository from outside the routine today; a reading of the
firing's own container is the routine's own output and does not meet that condition, which is the
reasoning 2026-11-06 through 2026-12-12 all recorded. The thirteen sent so far went on 2026-09-21,
2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10,
2026-11-17, 2026-11-24, 2026-12-01 and 2026-12-08, and none has been answered.

## 2026-12-14 — cloud shift, skipped

`TEST-STATE.md` named shift 1B, which `TEST-SHIFT.md`'s "Which shifts can run where" lists as local.
`TEST-WORKBOOK.md` still marks all six cloud-capable rows done — 2A on 2026-09-11, 2B on 2026-09-12,
3A on 2026-09-13, 4A on 2026-09-14, 6B on 2026-09-15 and 7A's review half on 2026-09-16 — and its
table is unchanged, confirmed by an empty `git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. With no
cloud-capable row left to take, the cloud section's shift-selection rule applies and this firing
skips. That is the eighty-ninth firing to skip, after the eighty-eight under 2026-09-17 through
2026-12-13. The checkout was otherwise read only: no install, no build, no suite run.

The container image held. The pack signature read before any fetch is
`pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` at 20,738,067 bytes, matching the eleventh image's
name and byte count exactly, which settles it alone. The eleventh image is therefore three firings
old, still at `f258ffc`, and interval eleven is open at two days or more. The ten closed intervals
between the eleven known images still read 5, 5, 1, 5, 8, 2, 1, 3, 1 and 3 days, and nothing today
bears on predicting the next, which stays ruled out.

The arrival was the detached, image-behind shape: `HEAD` detached at `1ab8548`, the remote tip, with
`refs/heads/main` and `refs/remotes/origin/main` both stale at `f258ffc`, a clean tree, twelve loose
objects, and three lines in `.git/logs/HEAD` of which only the last, at 1797214067, is this firing's.
The gap read 2 from `git rev-list --count main..origin/main` after the fetch, over `779d89f` and
`1ab8548`, the skip commits of 2026-12-12 and 2026-12-13. That is the twenty-sixth image-behind
reading in thirty-seven counted from 2026-11-08, and a gap above 0 has now agreed with the pack
signature on all thirty-seven. The rescue sequence was a rescue rather than a no-op: `git checkout
main` reported the branch two commits behind and reverted the tree to `f258ffc`, which the fetch
first made harmless, and `git merge --ff-only origin/main` fast-forwarded to `1ab8548`. Each of the
two commits adds one findings file and modifies `TEST-LOG.md` and `TEST-STATE.md`, so `k` is 2, the
share rule's closed form `4n + 2k` gives 12, and 12 was read; that is the twenty-third count it fits.
Six-per-commit gives 12 as well, which is the eighteenth agreement and the eighteenth to separate
nothing, the gap holding two commits of the routine's single shape.

Today's substantive result is that 2026-12-13's reading of all three timing kinds as one
measurement of the firing interval got its first test and held, written up in
`FINDINGS/2026-12-14-firing-interval-reading-first-test.md`. Three readings bear on it. The
eleventh image's pack date re-reads as 1797041264 from a third container built from the same image,
identical to 2026-12-13's table to the nanosecond, which removes the one objection available to that
correction — that the correcting firing might itself have mis-transcribed — and settles the
2026-12-12 reading of 1797041263 as a slip one second low rather than a disagreement of equal
weight; the eighth image's 1796436466 against 1796436464 stays beyond reach. This firing's own
provisioning write at 1797214067, or 02:07:47 UTC, is the sixth reading to fall inside the
02:07:43 to 02:07:50 band and the first taken after the band was stated, so the band's edges and
its seven-second width are unchanged and this is a prediction rather than one of the readings it was
fitted to. And because 2026-12-13 and 2026-12-14 both arrived image-behind, their two writes are a
consecutive pair rather than a span across a gap-0 date, giving the provisioning series a sixth
reading of 86,402 seconds; the series now reads 86,400, 86,435, 86,407, 86,394, 86,405 and 86,402,
with the spread unchanged at 41 seconds and 86,402 interior to it. One confirming arrival is weak
confirmation of a wide band and the reading stays provisional.

The build-to-provisioning kind takes a third number and still has no independent reading: 1797214067
less 1797041264 is 172,803 seconds, which is two firing intervals and three seconds from 2026-12-12
02:07:44 to 2026-12-14 02:07:47, the eleventh image having been built at the 2026-12-12 firing. It
sits beside the 86,401 of 2026-12-13 and the 172,801 of 2026-12-11, and the two-second difference
between the two two-interval numbers is the same wobble the band and the series show rather than a
quantity of its own. Nothing here revives predicting when the image next moves.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: `git diff --stat da85a6b
HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed again before that comparison; after it the history is
124 commits from the root, with `da85a6b` 90 back and `3e416c5` 109. The unshallow's own pack is
`pack-68dfd727c18263d19ccb0bfd60b0acb500dde073` at 854,074 bytes, 3,062 smaller than 2026-12-13's
over a history one commit longer, which is the second instance on record of a tip-built pack
shrinking as history grows, after the tenth image's; it adds nothing to the per-commit question,
which is ruled out, and is recorded only as a second instance. `FINDINGS/` now holds forty-two
files, one added today, the routine's own thirty-five across thirty-four dates.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, zero pull
requests, open, closed or merged, and `main` the only branch. That is the sixty-fourth date it has
been made, and no answer to anything under "What's waiting on Jack" has arrived through the
repository on any of them. Nothing has reached this repository from outside the routine in
eighty-nine days, the last shift to run a suite was 7A on 2026-09-16, and shift 1B has now been
deferred ninety-five times — six firings taking a substitute cloud row and eighty-nine skipping.
The timing gap is untouched and held for the ninety-third shift running: `structure` 0.3 seconds
against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The weekly condition the 2026-09-23 entry set puts the fourteenth on
2026-12-15, tomorrow, and nothing reached this repository from outside the routine today; a reading
of the firing's own container is the routine's own output and does not meet that condition, which is
the reasoning 2026-11-06 through 2026-12-13 all recorded. The thirteen sent so far went on
2026-09-21, 2026-09-22, 2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03,
2026-11-10, 2026-11-17, 2026-11-24, 2026-12-01 and 2026-12-08, and none has been answered.

## 2026-12-15 — cloud shift, skipped

No row was taken, the ninetieth firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11
through 2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. So the cloud section's shift-selection rule
leaves nothing to take. No install, no build and no suite run; the checkout was otherwise read
only. Shift 1B has now been deferred ninety-six times — six firings taking a substitute cloud row
and ninety skipping — and the last shift to run a suite was 7A on 2026-09-16.

The image moved, which is the substantive result. The pack signature read before any fetch is
`pack-75204c9cef4921d28f98e93fa728f7f492b2f50a` at 20,757,842 bytes, against the eleventh image's
`pack-c557a46bce7299db60312bca01d5c1d58d5ddfcb` at 20,738,067, so this is the twelfth image, at
`7aebe7d` and one firing old. Interval eleven, open at two days or more on 2026-12-14, closes at
three days, the eleventh image having been first seen on 2026-12-12; the eleven closed intervals
read 5, 5, 1, 5, 8, 2, 1, 3, 1, 3 and 3 days. That is the third reading of 3 and the second
consecutive one, and neither is evidence of anything — crediting a length for recurring is the
error already recorded against the third reading of 1, and predicting when the image next moves
stays ruled out. The pack is 19,775 bytes larger over three commits, about 6,592 a commit, an
eleventh reading in a series that neither holds nor keeps a sign.

The twelfth image's pack date is 1797300461, or 2026-12-15 02:07:41, taken with `stat -c '%y'` to
the nanosecond at 02:07:41.471639142 and agreeing with `stat -c %Y`. It falls two seconds below the
lower edge of the 02:07:43 to 02:07:50 band, the first reading on record to fall outside it, and
the second taken after 2026-12-13 stated the band. The band was the minimum and maximum of five
readings rather than a quantity derived from anything, so one reading outside it shows it was an
envelope and not a bound; its edges are recorded as readings and are not re-fitted to 02:07:41 and
02:07:50, which would repeat the mistake one reading later. What survives is that all seven
readings fall inside the 02:07 minute against a 02:07 UTC firing, so an image is built at a firing.
What does not survive is the seven-second width, the 02:07:43 edge, and 2026-12-14's reading of
02:07:47 as the band's first successful prediction; its second prediction failed, which is the more
informative of the two tests. The state file's reading of the band's seven seconds and the
provisioning series' 41-second spread as two views of one wobble is also not helped: a 41-second
spread between consecutive differences implies a wander of something nearer twenty seconds either
side, which neither a seven- nor a nine-second band holds, so the two agree in direction and not in
size. That is an observation about two numbers and not a new quantity, and it is traced with the
rest in `FINDINGS/2026-12-15-twelfth-image-pack-date-below-band.md`.

The gap read 0, so provisioning wrote nothing inside `.git` beyond the clone the image carries and
both lines in `.git/logs/HEAD` carry the pack's own second of 1797300461. The provisioning series
therefore stays at six readings — 86,400, 86,435, 86,407, 86,394, 86,405 and 86,402 seconds, spread
41 — and the build-to-provisioning kind stays at three numbers and no independent readings, both
being the gap-0 behaviour the state file already records. The build-to-build span takes a fifth
reading of 259,197 seconds, three days less three seconds from 2026-12-12 02:07:44 to 2026-12-15
02:07:41; the five spans read 86,402, 259,200, 86,406, 259,194 and 259,197, or intervals of 1, 3,
1, 3 and 3 days plus firing-second differences of +2, 0, +6, −6 and −3.

The arrival was the attached gap-0 shape, the twelfth in thirty-eight readings counted from
2026-11-08 and the eleventh in thirty-three from 2026-11-13: `HEAD` on `main` at `7aebe7d`, both
`refs/heads/main` and `refs/remotes/origin/main` at `7aebe7d`, a clean tree, two lines in
`.git/logs/HEAD` of which neither is this firing's, and zero loose objects. Refs were read with
`git show-ref` rather than one `git rev-parse --short` over three revisions, which fails on git
2.43.0. The rescue sequence was a no-op on all three steps. Zero loose objects is what both the
share rule `4n + 2k` and six-per-commit give at a gap of 0, making it the twenty-fourth count the
rule fits, the nineteenth agreement and the nineteenth to separate nothing. A gap of 0 arriving
with a moved image is the expected pairing rather than a disagreement: a gap of 0 means the image
sits at the remote tip, which is where an image is immediately after a rebuild, and on that reading
the two indicators have agreed on all thirty-eight readings, 2026-12-12 having been the same shape.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: `git diff --stat
da85a6b HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed again before that comparison; after it the history
is 125 commits from the root, with `da85a6b` 91 back and `3e416c5` 110. The unshallow's own pack is
`pack-f6f192ef748f6f2a811db2e53474bd2cbd0f613e` at 860,328 bytes, 6,254 larger than 2026-12-14's
over a history one commit longer; three consecutive readings of a tip-built pack now go +4,675,
−3,062 and +6,254 bytes over one added commit each, which adds nothing to the per-commit question.
`FINDINGS/` now holds forty-three files, one added today, the routine's own thirty-six across
thirty-five dates.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, zero pull
requests, open, closed or merged, and `main` the only branch. That is the sixty-fifth date it has
been made, and no answer to anything under "What's waiting on Jack" has arrived through the
repository on any of them. Nothing has reached this repository from outside the routine in ninety
days. The timing gap is untouched and held for the ninety-fourth shift running: `structure`
0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

The fourteenth notification was sent, carrying the routine question alone, under the weekly
condition the 2026-09-23 entry set. The thirteen before it went on 2026-09-21, 2026-09-22,
2026-09-29, 2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10, 2026-11-17,
2026-11-24, 2026-12-01 and 2026-12-08, and none has been answered; the fifteenth falls due on
2026-12-22. Today's container reading is the routine's own output and would not have met the
condition on its own, which is the reasoning 2026-11-06 through 2026-12-14 all recorded.

## 2026-12-16 — cloud shift, skipped

No row was taken, the ninety-first firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11
through 2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. So the cloud section's shift-selection rule
leaves nothing to take. No install, no build and no suite run; the checkout was otherwise read
only. Shift 1B has now been deferred ninety-seven times — six firings taking a substitute cloud row
and ninety-one skipping — and the last shift to run a suite was 7A on 2026-09-16.

The image held by its signature and did not hold by its date, which is the substantive result. The
pack read before any fetch is `pack-75204c9cef4921d28f98e93fa728f7f492b2f50a` at 20,757,842 bytes,
with its `.idx` at 20,364 and its `.rev` at 2,808, all four numbers matching the twelfth image as
2026-12-15 recorded it. All three files read 2026-12-15 02:07:42.834733938 here against the
02:07:41.471639142 recorded yesterday, a difference of 1.363094796 seconds on a pack whose name is a
hash of its own contents and whose three files share an mtime to the nanosecond within each reading.
Truncation is excluded, both readings having been taken with `stat -c '%y'` and `%Y` having agreed
with `%y` in each container, so no reader returns two sub-second values from one stored mtime;
transcription is excluded, the 2026-12-12 slip having been a second-field digit written one low
rather than an invented nine-digit fraction carried across three rows; and freshening inside either
container is excluded, both readings being pre-fetch and a freshening there having stamped that
container's own date rather than the 02:07 minute of 2026-12-15 in both. The difference is therefore
taken as real, and it is the first same-signature pack-date difference on record that cannot be read
as a slip.

At least one of two banked claims is false and nothing inside the container separates them: either a
pack inside an image is written once and keeps its mtime, in which case the two containers were
served by two different builds both cloning `7aebe7d` and a signature identifies the commit carried
rather than the build; or a signature identifies one build, in which case a pack's mtime is set
somewhere between build and container and a pack date is not a build time at all, which would take
out the build-to-build series entirely. The first is the smaller claim and rearranges nothing else
in the record, so it is carried forward as a preference between two accounts and not as a result.
Under it `TEST-STATE.md`'s "a matching pack meaning the image held, no further check needed" is too
strong: a match means the commit held, and a rebuild at an unchanged commit is invisible to the
signature. What survives either way is that the pack date is not a function of the pack's identity.
Traced in `FINDINGS/2026-12-16-one-signature-two-pack-dates.md`.

What this leaves standing is that all nine readings fall inside the 02:07 minute against a 02:07 UTC
firing — today adding this pack's second date at 02:07:42 and this firing's own top-up write at
02:07:47 — so an image is built at a firing; that the image intervals of 5, 5, 1, 5, 8, 2, 1, 3, 1,
3 and 3 days, with interval twelve open at one day or more, are intervals between changes of
signature and so, under the reading carried forward, between changes of the commit an image carries
rather than between builds; and that a gap of 0 and a change of signature still agree, on a
thirty-ninth reading, the gap having read 1 today with the signature unchanged. What it takes away
is the seconds on top of the build-to-build spans: the five readings of 86,402, 259,200, 86,406,
259,194 and 259,197 are whole days plus differences of +2, 0, +6, −6 and −3, and those deviations
are the size of the 1.363-second disagreement between two readings of one pack, so they sit at the
noise of the measurement. It also reopens the eighth image's disputed pair, 1796436466 as read on
2026-12-05 against 1796436464 on 2026-12-06 and 2026-12-07, which is the same shape as today's
across containers on one signature; 2026-12-13 supported the transcription-slip reading of it by
analogy to the 2026-12-12 slip and called that weak, and the analogy now runs the other way, to a
case that cannot be a slip. The pair stays unadjudicable, its pack gone. The build-to-provisioning
kind, already ruled out as non-independent, gains a second reason it cannot be read: its first term
is ambiguous by about a second, today's span from pack date to reflog write being 86,406 seconds
from the date read here and 86,407 from the one read yesterday, for the same pack.

The arrival was the image-behind shape, leaving twelve gap-0 in thirty-nine readings counted from
2026-11-08 and eleven in thirty-four from 2026-11-13: `HEAD` detached at `b9fa2eb`, both
`refs/heads/main` and `refs/remotes/origin/main` stale at `7aebe7d`, a clean tree, three lines in
`.git/logs/HEAD` of which the last is this firing's, and six loose objects. Refs were read with
`git show-ref`. The gap read 1 from `git rev-list --count main..origin/main` after
`git fetch origin main` and before the merge, the one commit being `b9fa2eb`, which adds one
findings file and modifies `TEST-LOG.md` and `TEST-STATE.md`, so `n = 1` and `k = 1` and the share
rule `4n + 2k` gives 6 against the six counted — the twenty-fifth count it fits and the twentieth
agreement with six-per-commit, which gives 6 as well because `k = n` here, a gap of one commit of a
single shape separating the two rules no better than a gap of 0 does. The rescue sequence
`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` was needed and
fast-forwarded one commit. This firing's top-up wrote its loose objects at 1797386867.9028949200
through 1797386867.9148949200 and its reflog line at 1797386868, the write having crossed a second
boundary between the two. The provisioning series takes no new reading: 2026-12-15 was a gap-0 date
and wrote nothing inside `.git`, so the 172,801 seconds from 2026-12-14's write to today's spans two
firing intervals and is not a pair, leaving the series at six readings of 86,400, 86,435, 86,407,
86,394, 86,405 and 86,402 seconds.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: `git diff --stat
da85a6b HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed again before that comparison; after it the history is
126 commits from the root, with `da85a6b` 92 back and `3e416c5` 111. The unshallow's own pack is
`pack-f05ecde07dee8ba7b9cbe633f1c96c082c2bf63d` at 865,158 bytes, 4,830 larger than 2026-12-15's
over a history one commit longer; four consecutive readings of a tip-built pack now go +4,675,
−3,062, +6,254 and +4,830 bytes over one added commit each, which adds nothing to the per-commit
question. `FINDINGS/` now holds forty-four files, one added today, the routine's own thirty-seven
across thirty-six dates.

The repository-channel check of 2026-10-12 was repeated: zero issues, open or closed, zero pull
requests, open, closed or merged, and `main` the only branch, local and remote. That is the
sixty-sixth date it has been made, and no answer to anything under "What's waiting on Jack" has
arrived through the repository on any of them. Nothing has reached this repository from outside the
routine in ninety-one days. The timing gap is untouched and held for the ninety-fifth shift running:
`structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against
420.3.

No notification was sent. The fourteenth went on 2026-12-15 and the fifteenth falls due on
2026-12-22 under the weekly condition the 2026-09-23 entry set; today's pack-date reading is the
routine's own output and does not meet the condition on its own, which is the reasoning 2026-11-06
through 2026-12-15 all recorded. The fourteen sent so far, on 2026-09-21, 2026-09-22, 2026-09-29,
2026-10-06, 2026-10-13, 2026-10-20, 2026-10-27, 2026-11-03, 2026-11-10, 2026-11-17, 2026-11-24,
2026-12-01, 2026-12-08 and 2026-12-15, are all unanswered.

## 2026-12-17 — cloud shift, skipped

No row was taken, the ninety-second firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. So the cloud section's shift-selection rule
leaves nothing to take. No install, no build and no suite run; the checkout was otherwise read only.
Shift 1B has now been deferred ninety-eight times — six firings taking a substitute cloud row and
ninety-two skipping — and the last shift to run a suite was 7A on 2026-09-16.

The image moved, and its date is the substantive result. The pack read before any fetch is
`pack-7815e19dd2a046cf25e355f0cd862d70b8349817` at 20,775,886 bytes, with its `.idx` at 20,476 and
its `.rev` at 2,824, against the twelfth image's `pack-75204c9cef4921d28f98e93fa728f7f492b2f50a` at
20,757,842, 20,364 and 2,808; the commit carried is `9d1d983`, two past the twelfth image's
`7aebe7d`. This is the thirteenth image, and interval twelve closes at two days, the closed intervals
now reading 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3 and 2 days with interval thirteen open — the second
reading of 2 is not a pattern and no length is credited for recurring, which is the ruling that
covered the third reading of 1 and the third of 3. The pack is 18,044 bytes larger over two added
commits, a twelfth reading in a series that carries no order and no per-commit cost. The `.rev` sits
4 ms after the other two files at 02:07:57.020861084 against 02:07:57.016861084, where the twelfth
image's three files shared a date to the nanosecond; that is 4 ms inside one clone and is recorded
only so it is not later read as a second write.

The pack date reads 2026-12-17 02:07:57.016861084, which is 15.545221942 seconds after the twelfth
image's 02:07:41.471639142 as read on 2026-12-15, or 14.182127146 after the 02:07:42.834733938 read
on 2026-12-16. The span is therefore 172,815.545221942 seconds on the first reading and
172,814.182127146 on the second, two days plus fourteen or fifteen seconds either way. Yesterday's
entry dismissed the seconds on top of the build-to-build spans because the five deviations of +2, 0,
+6, −6 and −3 were the size of the 1.363094796-second disagreement between two readings of one pack;
a deviation above fourteen seconds is about eleven times that, so the dismissal was right in its
conclusion and wrong in its reason. The six deviations now run from −6 to +15.5 seconds, a spread of
about 21.5 seconds, and that is the magnitude 2026-12-16 left doubtful: it read the provisioning
series' 41-second spread and the withdrawn band's nine seconds as agreeing in direction and not in
magnitude, with the 41-second spread implying a wander nearer twenty seconds either side than nine,
and a 21.5-second spread measured in the other series is that larger figure. The two series agree in
magnitude once the nine-second figure is dropped, which it already was. The spans are still not
readable to the second — six deviations spanning 21.5 seconds bound the wobble and are not a
quantity to accumulate or predict from — and the reading is conditional on the account carried
forward from 2026-12-16, that a pack inside an image is written once and keeps its mtime; under the
other account this is not a build-to-build span at all. Nothing today separates the two accounts.
Traced in `FINDINGS/2026-12-17-thirteenth-image-second-deviation-above-noise.md`.

02:07:57 falls outside the withdrawn 02:07:43 to 02:07:50 band and outside the 02:07:41 to 02:07:50
re-fit that 2026-12-15 ruled out as the same mistake one reading later; re-fitting now to 02:07:41
through 02:07:57 would be that mistake a third time. Two readings have fallen outside an envelope
drawn over five, which is why the envelope was never a bound. What holds is the minute and nothing
narrower: ten readings now fall inside 02:07 against a 02:07 UTC firing, so an image is built at a
firing.

The arrival was the gap-0 shape, leaving thirteen gap-0 in forty readings counted from 2026-11-08 and
twelve in thirty-five from 2026-11-13: `HEAD` attached at `main`, both `refs/heads/main` and
`refs/remotes/origin/main` current at `9d1d983`, a clean tree, two lines in `.git/logs/HEAD` neither
of them this firing's, and zero loose objects. Refs were read with `git show-ref`. The gap read 0
from `git rev-list --count main..origin/main` after `git fetch origin main` and before the merge, so
the share rule `4n + 2k` at `n = 0` gives 0 against the zero counted, the twenty-sixth count it fits
and the twenty-first agreement with six-per-commit, which a gap of 0 separates no better than it ever
has. The rescue sequence `git fetch origin main`, `git checkout main`, `git merge --ff-only
origin/main` was a no-op, the thirteenth time on a gap-0 date. A gap of 0 arriving with a changed
signature is the rebuild pairing, the image sitting at the remote tip, which is where it is
immediately after a rebuild, so the two indicators agree on a fortieth reading. Both reflog lines
carry 1797473277, the pack's own second, so nothing inside `.git` was written after the clone the
image carries; 2026-12-15, the other gap-0 date on which a new image arrived, read the same way at
1797300461, which makes this the second instance of that correspondence and means a gap-0 date gives
one write and not two readings. The provisioning series therefore takes no reading and stays at six —
86,400, 86,435, 86,407, 86,394, 86,405 and 86,402 seconds — and the 86,409 seconds from 2026-12-16's
provisioning write at 1797386868 to this pack's second is not a pair, its second term being a build
write.

Nothing under `src/` or `tests/` has changed since `da85a6b` of 2026-09-16: `git diff --stat
da85a6b HEAD -- src tests` was empty. `git rev-parse --is-shallow-repository` read true and
`git fetch --unshallow origin main` was needed again before that comparison; after it the history is
127 commits from the root, with `da85a6b` 93 back and `3e416c5` 112. The unshallow's own pack is
`pack-fbe0c6e82f09b5ef7a3118350d2c2041dddd2366` at 864,545 bytes over 127 commits, 613 smaller than
2026-12-16's 865,158 over 126, a fifth consecutive tip-built reading after +4,675, −3,062, +6,254 and
+4,830 bytes over one added commit each.

The repository-channel check of 2026-10-12 was repeated for the sixty-seventh date: zero issues open
or closed, zero pull requests open, closed or merged, and `main` the only branch, local and remote.
Nothing has reached this repository from outside the routine in ninety-two days. No notification was
sent; the fifteenth falls due on 2026-12-22 under the weekly condition the 2026-09-23 entry set, and
a reading of this firing's own container is the routine's own output and does not meet the condition
for sending one off-schedule. Nothing was added to "What's waiting on Jack", the forty-second date
running that nothing was.

## 2026-12-18 — cloud shift, skipped

No row was taken, the ninety-third firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md`. So the cloud section's shift-selection rule
leaves nothing to take. No install, no build and no suite run; the checkout was otherwise read only.
Shift 1B has now been deferred ninety-nine times — six firings taking a substitute cloud row and
ninety-three skipping — and the last shift to run a suite was 7A on 2026-09-16.

The image held. The pack read before any fetch is `pack-7815e19dd2a046cf25e355f0cd862d70b8349817` at
20,775,886 bytes, with its `.idx` at 20,476 and its `.rev` at 2,824, every number matching the
thirteenth image as read on 2026-12-17, and the commit carried is still `9d1d983`. Interval thirteen
is open at two days or more; the twelve closed intervals still read 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3
and 2 days, and nothing today revives predicting when the image next moves.

The substantive result is a disagreement in a number that cannot disagree. `.git/logs/HEAD` arrived
with three lines, the first two being the image's own clone writes and the two lines 2026-12-17 read.
Both carry 1797473276, which is 2026-12-17 02:07:56 UTC. Yesterday's entry and
`FINDINGS/2026-12-17-thirteenth-image-second-deviation-above-noise.md` both record those same two
lines at 1797473277, a second later, and yesterday's file states it twice, once in its arrival table
and once as "Both reflog lines carry 1797473277, the pack's own second". A reflog line's seconds
field is a literal integer in a text file, written once when the clone ran; it is content and not an
mtime, so it cannot be re-materialised at another value the way a file date can, and two readings
giving 1797473276 and 1797473277 cannot both be readings of one file. Two accounts fit and this
container separates neither: one build read twice with one transcription derived from the pack rather
than read, or two builds of the thirteenth image about a third of a second apart straddling
02:07:57.0, which would share a pack name and byte count and so be invisible to the signature, the
blind spot 2026-12-16 named. Each container is internally consistent — today's reflog second and
today's truncated pack second are both 02:07:56, yesterday's were both 02:07:57 — so both readings
report the correspondence and differ only in where the pair sits, which makes the correspondence weak
evidence and not strong.

Three things follow. The reflog second is read from the file and transcribed as its own number, never
written as the pack's second. The 1.363094796-second figure from 2026-12-16 is no longer established
as noise in the measurement, since under the second account it is two real writes, so yesterday's
reasoning that a deviation of about 15.5 seconds is about eleven times the noise loses its
denominator while its conclusion survives by the weaker route that 15.5 seconds exceeds any
disagreement yet seen between two readings of one pack. And the first term of a build-to-provisioning
span is ambiguous by a whole second rather than a fraction, the second instance after 2026-12-16's
86,406 against 86,407, that kind staying ruled out entirely.

The pack itself read 2026-12-17 02:07:56.691539721, which is 0.325321363 seconds before yesterday's
02:07:57.016861084 for the same three files, the 4 ms offset of the `.rev` reproducing exactly. That
is the second pair of same-pack readings on record, both under two seconds. With two readings of the
twelfth image's pack and now two of the thirteenth's, the interval-twelve span has four values —
172,815.545221942, 172,814.182127146, 172,815.219900579 and 172,813.856805783 seconds — one span
spread over 1.688416159 seconds and in every case two days plus thirteen to sixteen seconds, so
yesterday's conclusion holds and its exact figure does not. The six build-to-build deviations run
+2, 0, +6, −6, −3 and somewhere in +13.9 to +15.5 seconds, about 21.5 seconds of spread that bounds
the wobble without being a quantity. 02:07:56 falls outside the withdrawn 02:07:43 to 02:07:50 band
as 02:07:57 did, and re-fitting the band to new extremes would be the third attempt at one mistake;
eleven readings now fall inside the 02:07 minute against a 02:07 UTC firing and nothing narrower
holds.

The unshallow pack contradicted the account carried in the state file. `git fetch --unshallow origin
main` wrote `pack-fbe0c6e82f09b5ef7a3118350d2c2041dddd2366` at 864,545 bytes over a history of 128
commits, the same name and the same byte count as yesterday's over 127; a pack's name is the SHA of
its content, so the two fetches transferred the same object set. Five consecutive readings before
this one changed name over one added commit each, which is what "built from the tip" rested on, and
the sixth did not, so that account is withdrawn. Neither replacement fits both pairs: building from
the shallow boundary explains today, `ca5766d` having been local before the unshallow, but not
2026-12-15 against 2026-12-16 where the image held and the pack changed; building from the client's
`have` set explains that pair but then today's should have differed too. Reading the unshallow
pack's name or byte count as a series tracking history length is ruled out, and the five deltas of
+4,675, −3,062, +6,254, +4,830 and −613 bytes are not a series with a sixth term of 0.

The arrival was the image-behind shape, the twenty-eighth in forty-one readings counted from
2026-11-08 and the twenty-fourth in thirty-six from 2026-11-13, leaving the gap-0 counts at thirteen
and twelve: `HEAD` detached at `ca5766d`, both `refs/heads/main` and `refs/remotes/origin/main` at
the image's `9d1d983`, a clean tree, three lines in `.git/logs/HEAD` of which only the last at
1797559666 is this firing's, and 6 loose objects. Refs were read with `git show-ref`. The gap read 1
from `git rev-list --count main..origin/main` after `git fetch origin main` and before the merge, and
`git diff-tree -r --name-status ca5766d` gives one added findings file and two modified documents, so
`k = 1` and the share rule `4n + 2k` gives 6 against the 6 counted, the twenty-seventh count it fits.
Six-per-commit gives 6 as well, `k` equalling `n`, so this is the twenty-second agreement and
separates the rules no better than the twenty-one before it. The sequence `git fetch origin main`,
`git checkout main`, `git merge --ff-only origin/main` fast-forwarded one commit, 3 files changed,
372 insertions and 140 deletions. The provisioning write at 1797559666 is 2026-12-18 02:07:46 UTC and
adds no reading to the provisioning series, which stays at six, because 2026-12-17 was a gap-0 date
that wrote nothing inside `.git` beyond the clone, so 2026-12-16 and today are not consecutive
image-behind dates and the span between them must not be halved into one firing interval.

The container read Node v22.23.5 as on the third through twelfth images, `xvfb-run` at
`/usr/bin/xvfb-run`, and `node_modules/`, `out/` and `test-results/` all absent.
`git rev-parse --is-shallow-repository` read true and the unshallow was needed again before any
comparison to `da85a6b`; after it the history is 128 commits from the root, with `da85a6b` 94 back
and `3e416c5` 113. `git diff --stat da85a6b HEAD -- src tests` is empty, so nothing under `src/` or
`tests/` has changed since 2026-09-16. The 2026-10-12 check ran for the sixty-eighth date and found
zero issues, zero pull requests and `main` as the only branch.

No notification was sent; the fifteenth falls due on 2026-12-22 under the weekly condition the
2026-09-23 entry set, and nothing changed in the repository from outside the routine. Traced in
`FINDINGS/2026-12-18-thirteenth-image-held-reflog-second-disagrees.md`, which `FINDINGS/` now holds
as its forty-sixth file.

## 2026-12-20 — cloud shift, skipped

No row was taken, the ninety-fourth firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` and by reading the table. So the cloud section's
shift-selection rule leaves nothing to take. No install, no build and no suite run; the checkout was
otherwise read only. Shift 1B has now been deferred a hundred times — six firings taking a substitute
cloud row and ninety-four skipping — and the last shift to run a suite was 7A on 2026-09-16.

There is no entry for 2026-12-19. The headings in this file run 2026-09-17 through 2026-12-18 with
no date missing, ninety-three in a row, and today is the first break. No commit is dated 2026-12-19,
`TEST-STATE.md` arrived reading "Last updated: 2026-12-18", and the tip on arrival was `4637def` of
2026-12-18 02:16:22 with the history 129 commits from the root against 128 yesterday. All
ninety-three firings committed, so one that ran to its close would have left a commit; either
2026-12-19 did not fire or it died before writing anything, and this container cannot say which,
`get_trigger` returning only the last run and trigger-fired sessions not appearing in the default
`list_sessions` page. The routine itself is enabled and unedited.

The substantive result is that the firing minute moved and is not a property of the routine. This
firing was dispatched at 02:01:47.439578 UTC against the 02:07 minute that eleven pack dates from
2026-11-08 onward all fell inside, and the next firing is scheduled for 2026-12-21 02:07:24.906360,
so the minute moves by minutes between firings; the trigger's `updated_at` equals its `created_at` of
2026-09-10T17:27:00.432349Z, so nothing was edited. What this retires is the surviving half of the
withdrawn 02:07:43 to 02:07:50 band — that a pack date falls inside the 02:07 minute against an 02:07
firing — and the reading of the six build-to-build deviations of +2, 0, +6, −6, −3 and about +13.9 to
+15.5 seconds as a container-build wobble bounded at about 21.5 seconds. They were at least partly
scheduler jitter and that jitter has no bound at tens of seconds: the span from the thirteenth
image's pack to the fourteenth's reads 258,833.471671198 seconds from 2026-12-18's reading and
258,833.146349835 from 2026-12-17's, which is −366.528328802 or −366.853650165 against three days,
the six-minute move and not a quantity to accumulate.

In its place the pack date has an anchor that is not a container reading. The fourteenth image's pack
was written 2.723632812 seconds after the trigger's `last_fired_at` and 2.757782936 seconds after
`last_run.fired_at`, the pack at 1797732110.163210919 against a firing at 1797732107.439578, and both
clone lines in `.git/logs/HEAD` read 1797732110, the pack's own truncated second, so this container
is internally consistent in the way 2026-12-17's was and 2026-12-18's was not. One pair is not a
series and the figure is not a measurement until a second firing reads both numbers. It does settle
the direction of the account: on a gap-0 date whose signature has changed, the container was built at
that firing rather than carried from an earlier night.

The image moved. The pack read before any fetch is `pack-2ac8365c5a679bd95247db44dc554fc1d99e4659`
at 20,795,284 bytes with its `.idx` at 20,588 and its `.rev` at 2,840, against the thirteenth image's
`pack-7815e19dd2a046cf25e355f0cd862d70b8349817` at 20,775,886, so this is the fourteenth image, at
the commit `4637def`. The pack is 19,398 bytes larger over two added commits, which orders nothing.
Interval thirteen closed at two days or three and the container cannot say which, there having been
no reading on 2026-12-19, so it is not entered in the series; the twelve closed intervals still read
5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3 and 2 days, and nothing today revives predicting when the image moves.

The arrival was the gap-0 shape, fourteenth in forty-two readings from 2026-11-08: `main` attached, a
clean `git status --short`, `HEAD` and `origin/main` both `4637def`, zero loose objects before and
after the fetch, two lines in `.git/logs/HEAD`, and a gap of 0 from
`git rev-list --count main..origin/main`. A moved image arriving with a gap of 0 is the two
indicators agreeing, a gap of 0 meaning the image sits at the remote tip, which is where an image is
immediately after a build — forty-two readings, no disagreement. As a gap-0 date it adds nothing to
the provisioning series, which stays at 86,400, 86,435, 86,407, 86,394, 86,405 and 86,402 seconds.
The unshallow pack came back as `pack-1c9f33587a6a5df8a958953e417412e3bcbb04af` at 868,354 bytes over
129 commits, a new name and 3,809 bytes more than 2026-12-18's over a history one commit longer,
which is not read as a series after 2026-12-18 withdrew the account the earlier deltas rested on.

`git diff --stat da85a6b HEAD -- src tests` is empty, run after `git fetch --unshallow origin main`,
with `da85a6b` 95 commits back and `3e416c5` 114. The 2026-10-12 check was repeated for the
sixty-ninth date: zero open issues, zero open pull requests and `main` as the only branch. The timing
gap held for the ninety-eighth shift running: `structure` 0.3 seconds against 10.1, `compilestore`
0.4 against 17.0, and `bookrender` 4.0 against 420.3.

The fifteenth notification was sent today, four days before the 2026-12-22 date the weekly condition
the 2026-09-23 entry set would have put it on, because a scheduled date produced no entry for the
first time in ninety-three and that is a fact about the routine rather than its usual output. It
carried the missing date, the moved firing minute and the standing routine question. Traced in
`FINDINGS/2026-12-20-firing-minute-moved-and-a-date-missing.md`, which `FINDINGS/` now holds as its
forty-seventh file.

## 2026-12-21 — cloud shift, skipped

No row was taken, the ninety-fifth firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` and by reading the table. So the cloud section's
shift-selection rule leaves nothing to take. No install, no build and no suite run; the checkout was
otherwise read only. Shift 1B has now been deferred a hundred and one times — six firings taking a
substitute cloud row and ninety-five skipping — and the last shift to run a suite was 7A on
2026-09-16.

The daily series resumed. There is an entry for 2026-12-20 and this firing is 2026-12-21, so
2026-12-19 stays the only missing date in `TEST-LOG.md` since 2026-09-17, and nothing today says
whether it fired and died or never fired; that question remains on Jack's list where 2026-12-20 put
it.

The substantive result is a second reading of the firing second, this time against the instant the
scheduler itself planned. `last_fired_at` is 2026-12-21T02:07:41.532666Z and `last_run.fired_at`
02:07:41.493211Z, so the firing returned to the 02:07 minute after 2026-12-20's 02:01:47.439578, and
the minute moves in both directions. Yesterday's container read `next_run_at` as
2026-12-21T02:07:24.906360Z and today's reads 2026-12-22T02:07:24.906360Z, the same second and
sub-second with only the date advancing, so this firing landed 16.626306 seconds after its planned
instant by `last_fired_at` and 16.586851 by `last_run.fired_at`; taking that same sub-second for
2026-12-20, which no container read, puts that firing 337.466782 seconds early, a reconstructed
figure and recorded as one. The stored `cron_expression` is `0 2 * * *`, naming 02:00, and neither
firing fell in that minute, the scheduler's planned instant sitting 7 minutes 24.906360 seconds after
it; three quantities are in hand and no two agree, so nothing is fitted across them and no band is
drawn. The firing-to-firing span is 86,754.093088 seconds, +354.093088 against a whole day, which is
the minute moving back and not a quantity to accumulate. `updated_at` still equals `created_at` of
2026-09-10T17:27:00.432349Z.

The fourteenth image held for a second firing: `pack-2ac8365c5a679bd95247db44dc554fc1d99e4659` at
20,795,284 bytes with its `.idx` at 20,588 and `.rev` at 2,840, matching 2026-12-20 exactly, at the
commit `4637def`, so interval fourteen is open at one day. Because the pack is the same file, a third
pair of mtime readings exists and the sign reversed again: 1797732110.455287118 today against
1797732110.163210919 yesterday, +0.292076199 seconds, where the twelfth image's pair read
+1.363094796 and the thirteenth's −0.325321363. No order is read into the three magnitudes; what they
establish is that an unchanged pack's mtime is not stable to the sub-second across containers, which
is why the date is not part of the signature.

The arrival was the image-behind shape, twenty-ninth in forty-three readings from 2026-11-08, leaving
the gap-0 tally at fourteen in forty-three: `HEAD` detached at `eaae1ab` with `main` stale at
`4637def`, a clean `git status --short`, a gap of 1 from `git rev-list --count main..origin/main`
after the fetch, and three lines in `.git/logs/HEAD`, the first two at 1797732110 and the third —
this firing's provisioning write — at 1797818864, which is 2.467334 seconds or more after the firing,
the reflog second being truncated. That is firing to provisioning write, a different kind from
2026-12-20's 2.723632812 seconds from firing to pack write, and the two are not merged. The six loose
objects are `4n + 2k` for a gap of 1 with one commit adding a findings file, the twenty-eighth count
that rule has fitted, and with `k` equal to `n` this gap separates it from six-per-commit no better
than the ninety-four before it. The unshallow pack came back as
`pack-6ee44c5f3e260aa292712618826e45f3a1a8711b` at 873,110 bytes over 130 commits, 4,756 bytes more
than 2026-12-20's over a history one commit longer, still not read as a series.

`git diff --stat da85a6b HEAD -- src tests` is empty, run after `git fetch --unshallow origin main`,
with `da85a6b` 96 commits back and `3e416c5` 115. The 2026-10-12 check was repeated for the
seventieth date: zero open issues, zero open pull requests and `main` as the only branch. The image
carries Node v22.23.5 and `xvfb-run` at `/usr/bin/xvfb-run`, with `node_modules/`, `out/` and
`test-results/` absent. The timing gap held for the ninety-ninth shift running: `structure`
0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The sixteenth falls due on 2026-12-27, seven days after the fifteenth went
early on 2026-12-20 for the missing date, and the conditions for sending early were not met: nothing
changed in the repository from outside the routine and no date was missed. Traced in
`FINDINGS/2026-12-21-firing-second-against-its-schedule.md`, which `FINDINGS/` now holds as its
forty-eighth file.

## 2026-12-22 — cloud shift, skipped

No row was taken, the ninety-sixth firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` and by reading the table. So the cloud section's
shift-selection rule leaves nothing to take. No install, no build and no suite run; the checkout was
otherwise read only. Shift 1B has now been deferred a hundred and two times — six firings taking a
substitute cloud row and ninety-six skipping — and the last shift to run a suite was 7A on
2026-09-16.

The daily series is unbroken since 2026-12-20. There is an entry for 2026-12-21 and this firing is
2026-12-22, so 2026-12-19 stays the only missing date in `TEST-LOG.md` since 2026-09-17, and nothing
today says whether it fired and died or never fired; that question remains on Jack's list.

The substantive result is a fact of a kind this series has not carried before: the image's Node
version moved. `node --version` returns `v22.24.0` on the fifteenth image, where the third through
fourteenth all returned `v22.23.5`. It is a property of the image and not of the repository, nothing
under `src/`, `tests/` or `package.json` having changed, and its worth is bounded — no suite has run
on a cloud runner since 2026-09-16, so the 1,197-of-1,201 figure was taken under the older runtime
and no number in hand was produced under either. The next cloud shift to run a suite runs it on a
Node the baseline did not use, which is one candidate cause among others should its results differ.
It is not evidence that anything is broken and it does not earn a test.

The fifteenth image arrived, closing interval fourteen at two days.
`pack-b3489c060729ed2fc00ed18d11e251907c1a7081` at 20,812,145 bytes with its `.idx` at 20,700 and
`.rev` at 2,856, at the commit `63bfe91`, against the fourteenth image's
`pack-2ac8365c5a679bd95247db44dc554fc1d99e4659` at 20,795,284 at `4637def`, first seen 2026-12-20 and
held 2026-12-21. The thirteen closed readings are 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2 and 2, with
interval thirteen still not among them for want of a container on 2026-12-19 and interval fifteen
open at zero; this third reading of 2 is credited with nothing for recurring. The pack grew 16,861
bytes over two commits, about 8,430.5 a commit and the fourteenth such reading, a set that neither
rises nor holds nor keeps a sign.

The firing second was read from the trigger: `last_fired_at` 2026-12-22T02:07:49.473352Z and
`last_run.fired_at` 02:07:49.434191Z, the two differing by 0.039161 seconds where yesterday they
differed by 0.039455. `next_run_at` reads 02:07:24.906360 for a third consecutive date with only the
date advancing, to 2026-12-23, so the instant it named for today puts this firing 24.566992 seconds
after it by `last_fired_at`; the three figures against that instant are now about −337.466782
reconstructed for 2026-12-20, +16.626306 for 2026-12-21 and +24.566992 for today, and two late
readings in a row are not a direction, so nothing is fitted and no band is drawn. The stored
`cron_expression` is still `0 2 * * *`, naming a minute no firing has fallen in, and `updated_at`
still equals `created_at` of 2026-09-10T17:27:00.432349Z. The firing-to-firing span is 86,407.940686
seconds, +7.940686 against a whole day, which is the minute wandering and is not accumulated.

The arrival was the gap-0 shape, fifteenth in forty-four readings from 2026-11-08: `main` attached at
`63bfe91`, a clean `git status --short`, a gap of 0 from `git rev-list --count main..origin/main`
after the fetch, zero loose objects and two lines in `.git/logs/HEAD` at 1797905272 and 1797905273.
A gap of 0 arriving with a moved image is the two indicators agreeing for the forty-fourth time, the
image having been built at the 2026-12-21 close. Because the image moved, the pack is this
container's own and the pair exists: the pack mtime of 1797905272.826562882 is 3.353210882 seconds
after the firing, the second reading of that kind after 2026-12-20's 2.723632812, and it is not
merged with 2026-12-21's firing-to-provisioning figure. Both reflog seconds were transcribed from the
file; the clone line's 1797905272 equals the pack's truncated second today, which is one match and
not corroboration. The unshallow pack came back as
`pack-c72ea9ce62c9efab7ab657098dad41a8cf01d62c` at 872,593 bytes over 131 commits, a new name and 517
bytes fewer than 2026-12-21's over a history one commit longer, still not read as a series.

`git diff --stat da85a6b HEAD -- src tests` is empty, run after `git fetch --unshallow origin main`,
with `da85a6b` 97 commits back and `3e416c5` 116. The 2026-10-12 check was repeated for the
seventy-first date: zero open issues, zero open pull requests and `main` as the only branch.
`xvfb-run` is at `/usr/bin/xvfb-run`, with `node_modules/`, `out/` and `test-results/` absent. The
timing gap held for the hundredth shift running: `structure` 0.3 seconds against 10.1, `compilestore`
0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The sixteenth falls due on 2026-12-27 and the conditions for sending early
were not met: nothing changed in the repository from outside the routine and no date was missed. The
Node version change is a property of the container image rather than of the repository and does not
meet that condition either. Traced in
`FINDINGS/2026-12-22-fifteenth-image-and-a-node-version-change.md`, which `FINDINGS/` now holds as
its forty-ninth file.

## 2026-12-23 — cloud shift, skipped

No row was taken, the ninety-seventh firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` and by reading the table. The cloud section's
shift-selection rule therefore leaves nothing to take. No install, no build and no suite run; the
checkout was otherwise read only. Shift 1B has now been deferred a hundred and three times — six
firings taking a substitute cloud row and ninety-seven skipping — and the last shift to run a suite
was 7A on 2026-09-16.

The daily series is unbroken since 2026-12-20. There are entries for 2026-12-21 and 2026-12-22 and
this firing is 2026-12-23, so 2026-12-19 stays the only missing date in `TEST-LOG.md` since
2026-09-17; that question remains on Jack's list.

The substantive result is that a reading taken yesterday does not reproduce today, on an image that
held. The fifteenth image's signature is unchanged —
`pack-b3489c060729ed2fc00ed18d11e251907c1a7081` at 20,812,145 bytes with its `.idx` at 20,700 and
`.rev` at 2,856, at the commit `63bfe91` — so the commit and the pack content held and interval
fifteen is open at one day, the thirteen closed readings still 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2
and 2. But the two reflog lines the image carries both read 1797905272 today, where the 2026-12-22
entry records them as 1797905272 and 1797905273. A literal integer in a text file cannot
re-materialise at another value, so either the file differs between the two containers, which a held
signature cannot rule out and which nothing else today supports, or one transcription is wrong; the
second is the more economical account and cannot be settled from here, yesterday's container being
gone. This is the second instance of the kind first recorded on 2026-12-18, when the thirteenth
image's clone lines read 1797473276 against the 1797473277 recorded twice the day before, and it
reinforces the standing ruling that a reflog second is transcribed as its own number and does not
corroborate a pack second.

The same pack's sub-second also differs: 1797905272.500188302 today against the 1797905272.826562882
recorded yesterday, a difference of −0.326374580 seconds and the fourth same-image pair of the kind
in `FINDINGS/2026-12-16-one-signature-two-pack-dates.md`. The four differences are +1.363094796,
−0.325321363, +0.292076199 and −0.326374580, and the two reflog disagreements fall on the two
negative ones, whose magnitudes are 0.001053217 apart. Reading that two-and-two split as a rule is
declined: four pairs split evenly is a common result of chance, reading these magnitudes as a series
is already ruled out, and the ruling is not weakened by the fourth landing near the second. No band
is drawn around −0.325 and −0.326.

The firing second was read from the trigger: `last_fired_at` 2026-12-23T02:07:46.769907Z and
`last_run.fired_at` 02:07:46.721752Z, the two differing by 0.048155 seconds against 0.039161 and
0.039455 on the two dates before, which is three readings and no constant. `next_run_at` reads
02:07:24.906360 for a fourth consecutive date with only the date advancing, to 2026-12-24, so the
instant it named for today puts this firing 21.863547 seconds after it; the four figures against
that instant are about −337.466782 reconstructed for 2026-12-20, +16.626306 for 2026-12-21,
+24.566992 for 2026-12-22 and +21.863547 for today. The third late reading is smaller than the
second, so the two-in-a-row declined as a direction yesterday is not one now, and nothing is fitted
across the four. The stored `cron_expression` is still `0 2 * * *`, naming a minute no firing has
fallen in, and `updated_at` still equals `created_at` of 2026-09-10T17:27:00.432349Z. The
firing-to-firing span is 86,397.296555 seconds, 2.703445 short of a whole day where the previous two
ran 354.093088 and 7.940686 long, so the sign changed; it is the minute wandering and is not
accumulated.

The arrival was the image-behind shape, the thirtieth reading against fifteen gap-0 and forty-five
in all from 2026-11-08: `HEAD` detached at the tip `0dab4cc`, `refs/heads/main` and
`refs/remotes/origin/main` both stale at `63bfe91`, a clean `git status --short`, and three lines in
`.git/logs/HEAD` of which only the third is the firing's. `git rev-list --count main..origin/main`
after the fetch gave 1, and the one commit `0dab4cc` adds a findings file and modifies `TEST-LOG.md`
and `TEST-STATE.md`, so `n = 1` and `k = 1` and `4n + 2k` gives 6 against the 6 loose objects found,
the thirtieth count the share rule fits. Six-per-commit gives 6 as well, this being the `k = n`
case, so the two rules agree for the twenty-sixth time and today separates them no better than the
twenty-five before. Provisioning wrote four loose objects at 1797991669.225106059 and two at
.233106059, which is 2.455199059 seconds after the firing for the first, a second reading of the
provisioning kind after 2026-12-21's 2.467334 or more and still not merged with the pack-write
kind's 2.723632812 and 3.353210882. The firing's reflog line reads 1797991669, equal to the loose
objects' truncated second, which is one match and not corroboration. The rescue sequence
`git fetch origin main`, `git checkout main`, `git merge --ff-only origin/main` ran in order.

`git diff --stat da85a6b HEAD -- src tests` is empty, run after `git fetch --unshallow origin main`,
with 132 commits from the root, `da85a6b` 98 back and `3e416c5` 117. The unshallow pack came back as
`pack-b3d83925536875ff93f1019ad7bb26d38394ca8e` at 877,473 bytes over 132 commits, 4,880 more than
2026-12-22's over one commit more, a ninth delta that leaves the set no more a series than before.
The 2026-10-12 check was repeated for the seventy-second date: zero issues, zero pull requests and
`main` as the only branch. `node --version` returns `v22.24.0`, a second reading on this image, so
yesterday's single reading was not a misread and the version is a property the image carries;
`xvfb-run` is at `/usr/bin/xvfb-run`, with `node_modules/`, `out/` and `test-results/` absent. The
timing gap held for the hundred-and-first shift running: `structure` 0.3 seconds against 10.1,
`compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The sixteenth falls due on 2026-12-27 and the conditions for sending early
were not met: nothing changed in the repository from outside the routine and no date was missed. A
reading of the container's own furniture failing to reproduce is the routine's own output and does
not meet that condition. Traced in
`FINDINGS/2026-12-23-fifteenth-image-held-reflog-disagrees-again.md`, which `FINDINGS/` now holds as
its fiftieth file.

## 2026-12-24 — cloud shift, skipped

No row was taken, the ninety-eighth firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` and by reading the table. The cloud section's
shift-selection rule therefore leaves nothing to take. No install, no build and no suite run; the
checkout was otherwise read only. Shift 1B has now been deferred a hundred and four times — six
firings taking a substitute cloud row and ninety-eight skipping — and the last shift to run a suite
was 7A on 2026-09-16.

The daily series is unbroken since 2026-12-20. There are entries for 2026-12-21, 2026-12-22 and
2026-12-23 and this firing is 2026-12-24, so 2026-12-19 stays the only missing date in `TEST-LOG.md`
since 2026-09-17; that question remains on Jack's list.

The substantive result is the reverse of yesterday's: a reading that did not reproduce then
reproduced today, to the nanosecond. The fifteenth image's signature is unchanged —
`pack-b3489c060729ed2fc00ed18d11e251907c1a7081` at 20,812,145 bytes with its `.idx` at 20,700 and
`.rev` at 2,856, at the commit `63bfe91` — so the commit and the pack content held for a second
consecutive firing and interval fifteen is open at two days, the thirteen closed readings still 5, 5,
1, 5, 8, 2, 1, 3, 1, 3, 3, 2 and 2. The pack's mtime reads 1797905272.500188302 today against the
1797905272.500188302 recorded yesterday, a difference of exactly 0.000000000 seconds and the fifth
same-image pair of the kind in `FINDINGS/2026-12-16-one-signature-two-pack-dates.md`, after
+1.363094796, −0.325321363, +0.292076199 and −0.326374580. It is also the first pair taken across an
image's second hold rather than its first. The zero establishes that a pack mtime can reproduce
across containers to the nanosecond, which none of the first four pairs showed and which the
per-container-attribute account would not have predicted; it does not establish that it must, one
reading of zero being one reading. Reading the five magnitudes as a series stays ruled out and a set
holding a zero makes that plainer, while the two-and-two sign split declined yesterday is not revived
by a fifth term with no sign.

The two reflog lines the image carries both read 1797905272 today, which is yesterday's reading and
2026-12-22's for line one only, that date having recorded line two as 1797905273. Three readings of
the same two lines now exist, two agreeing and one not, and the container that disagrees is the odd
one out on a second field as well, the pack sub-second, while the containers of 2026-12-23 and
2026-12-24 agree with each other on both. That co-occurrence strengthens yesterday's suggestion that
1797905273 was a digit carried across from the .826562882 that also failed to reproduce, but it does
not settle it: one container disagreeing with two on two fields is an economical account of a mistake
and not a demonstration of one, the container is gone, and an image whose files genuinely differed
between builds at one commit would read the same way. The standing ruling is unchanged. One match
recorded yesterday did not reproduce: the firing's own reflog line reads 1798078074 against
provisioning's first write at 1798078073.964296679, one greater than its truncation rather than equal
to it, the two straddling a second boundary, so yesterday's equality was one match and not a rule.

The firing second was read from the trigger: `last_fired_at` 2026-12-24T02:07:51.018436Z and
`last_run.fired_at` 02:07:50.978218Z, the two differing by 0.040218 seconds against 0.039161,
0.039455 and 0.048155 on the three dates before, four readings spanning 0.009 seconds and no
constant. `next_run_at` reads 02:07:24.906360 for a fifth consecutive date with only the date
advancing, to 2026-12-25, so the instant it named for today puts this firing 26.112076 seconds after
it; the five figures against that instant are about −337.466782 reconstructed for 2026-12-20,
+16.626306 for 2026-12-21, +24.566992 for 2026-12-22, +21.863547 for 2026-12-23 and +26.112076 for
today. Four consecutive late readings run 16.6, 24.6, 21.9 and 26.1, the third smaller than the
second and the fourth larger than the third, so there is no direction and nothing is fitted across
them. The stored `cron_expression` is still `0 2 * * *`, naming a minute no firing has fallen in, and
`updated_at` still equals `created_at` of 2026-09-10T17:27:00.432349Z. The firing-to-firing span is
86,404.248529 seconds, 4.248529 long of a whole day where the previous three ran 354.093088 long,
7.940686 long and 2.703445 short, so the sign has changed twice; it is the minute wandering and is
not accumulated.

The arrival was the image-behind shape, the thirty-first reading against fifteen gap-0 and forty-six
in all from 2026-11-08: `HEAD` detached at the tip `8d1091e`, `refs/heads/main` and
`refs/remotes/origin/main` both stale at `63bfe91`, a clean `git status --short`, and three lines in
`.git/logs/HEAD` of which only the third is the firing's. `git rev-list --count main..origin/main`
after the fetch gave 2, and the two commits `0dab4cc` and `8d1091e` each add a findings file and
modify `TEST-LOG.md` and `TEST-STATE.md`, so `n = 2` and `k = 2` and `4n + 2k` gives 12 against the
12 loose objects found, the thirty-first count the share rule fits. Six-per-commit gives 12 as well,
this being the `k = n` case, so the two rules agree for the twenty-seventh time and today separates
them no better than the twenty-six before. Provisioning wrote its twelve objects in four groups,
three at 1798078073.964296679, five at .968296679, one at .980296680 and three at .992296680, the
first being 2.945860679 seconds after the firing and a third reading of the provisioning kind after
2026-12-21's 2.467334 or more and 2026-12-23's 2.455199059, still not merged with the pack-write
kind's 2.723632812 and 3.353210882. The rescue sequence `git fetch origin main`, `git checkout main`,
`git merge --ff-only origin/main` ran in order and fast-forwarded `main` two commits.

`git diff --stat da85a6b HEAD -- src tests` is empty, run after `git fetch --unshallow origin main`,
with 133 commits from the root, `da85a6b` 99 back and `3e416c5` 118. The unshallow pack came back as
`pack-1fa3ea9972253ddb7418b8c066b19028d7806ffc` at 874,106 bytes over 133 commits, 3,367 bytes
smaller than 2026-12-23's over one commit more, a tenth delta that leaves the set no more a series
than before. The 2026-10-12 check was repeated for the seventy-third date: zero issues, zero pull
requests and `main` as the only branch. `node --version` returns `v22.24.0`, a third reading on this
image; `xvfb-run` is at `/usr/bin/xvfb-run`, with `node_modules/`, `out/` and `test-results/` absent.
The timing gap held for the hundred-and-second shift running: `structure` 0.3 seconds against 10.1,
`compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The sixteenth falls due on 2026-12-27 and the conditions for sending early
were not met: nothing changed in the repository from outside the routine and no date was missed. A
reading of the container's own furniture reproducing is the routine's own output and does not meet
that condition any more than one failing to reproduce did. Traced in
`FINDINGS/2026-12-24-fifteenth-image-second-hold-pack-second-reproduces.md`, which `FINDINGS/` now
holds as its fifty-first file.

## 2026-12-25 — cloud shift, skipped

No row was taken, the ninety-ninth firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` and by reading the table. The cloud section's
shift-selection rule therefore leaves nothing to take. No install, no build and no suite run; the
checkout was otherwise read only. Shift 1B has now been deferred a hundred and five times — six
firings taking a substitute cloud row and ninety-nine skipping — and the last shift to run a suite
was 7A on 2026-09-16.

The daily series is unbroken since 2026-12-20. There are entries for 2026-12-21 through 2026-12-24
and this firing is 2026-12-25, so 2026-12-19 stays the only missing date in `TEST-LOG.md` since
2026-09-17; that question remains on Jack's list.

The substantive result is that the image moved. The signature is
`pack-90e851c4e09007d0137ea78124f5e1d212176fb6` at 20,834,353 bytes, with its `.idx` at 20,840 and
`.rev` at 2,876, at the commit `8710759`, against the fifteenth image's
`pack-b3489c060729ed2fc00ed18d11e251907c1a7081` at 20,812,145 bytes at `63bfe91`. A new name means
the commit moved, so a sixteenth image is here and interval fifteen closes at three days, the
fifteenth having been first seen on 2026-12-22 and held on 2026-12-23 and 2026-12-24. The fourteen
closed readings are now 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2, 2 and 3, and a fourth reading of 3 is
credited with nothing: no length is credited for recurring, which is the error the third reading of
1, the second and third readings of 3 and the second and third readings of 2 each invited before it.
Interval sixteen opens today at zero days. The pack grew 22,208 bytes over the three commits
`0dab4cc`, `8d1091e` and `8710759`, about 7,402.7 bytes a commit as an arithmetic mean and not a
cost, a fifteenth such reading that leaves the set no more a series than the fourteen before it.

The arrival was the gap-0 shape, the sixteenth reading of it against thirty-one image-behind and
forty-seven in all from 2026-11-08: `HEAD` attached at `main`, `refs/heads/main` and
`refs/remotes/origin/main` both at the tip `8710759`, a clean `git status --short`, zero loose
objects and two lines in `.git/logs/HEAD`. `git rev-list --count main..origin/main` after the fetch
gave 0, so both the share rule `4n + 2k` and six-per-commit can only give zero and the twenty-eighth
agreement between them separates them no better than the twenty-seven before. A gap of 0 arriving
with a moved image is agreement and not disagreement, an image sitting at the remote tip being where
an image is immediately after a build, so the two indicators have agreed on all forty-seven
readings. The rescue sequence `git fetch origin main`, `git checkout main`,
`git merge --ff-only origin/main` ran in order and was a no-op, the merge reporting
`Already up to date.`

The pack's mtime reads 1798164472.341853926, which is 3.294882926 seconds after the firing's
`last_fired_at` of 02:07:49.046971 and a third reading of the pack-write kind after 2.723632812 on
2026-12-20 and 3.353210882 on 2026-12-22, all three being dates on which a new image arrived; the
provisioning kind still holds its three separate readings and the two are not merged. Both lines in
`.git/logs/HEAD` read 1798164472, transcribed line by line, equal to the truncated pack second,
which per the standing ruling is one match and not corroboration — the same equality held on
2026-12-23 and was withdrawn as a rule on 2026-12-24. No same-image pack pair was available today,
the image having moved, so the five differences of +1.363094796, −0.325321363, +0.292076199,
−0.326374580 and 0.000000000 gain no sixth term.

The firing second was read from the trigger: `last_fired_at` 2026-12-25T02:07:49.046971Z and
`last_run.fired_at` 02:07:49.007405Z, the two differing by 0.039566 seconds against 0.039161,
0.039455, 0.048155 and 0.040218 before, five readings spanning 0.008994 seconds and no constant.
`next_run_at` reads 02:07:24.906360 for a sixth consecutive date with only the date advancing, to
2026-12-26, so the instant it named for today puts this firing 24.140611 seconds after it; the six
figures against that instant are about −337.466782 reconstructed for 2026-12-20, +16.626306,
+24.566992, +21.863547, +26.112076 and +24.140611. The five late readings run 16.6, 24.6, 21.9, 26.1
and 24.1 — up, down, up, down — so there is still no direction and nothing is fitted across them.
The stored `cron_expression` is still `0 2 * * *`, naming a minute no firing has fallen in, and
`updated_at` still equals `created_at` of 2026-09-10T17:27:00.432349Z. The firing-to-firing span is
86,398.028535 seconds, 1.971465 short of a whole day where the previous four ran 354.093088 long,
7.940686 long, 2.703445 short and 4.248529 long, so the sign has changed three times; it is the
minute wandering and is not accumulated.

`which xvfb-run` returns `/usr/local/bin/xvfb-run`, where every reading up to and including
2026-12-24 recorded `/usr/bin/xvfb-run`. The binary is present and on `PATH`, so nothing is blocked
by this and `TEST-SHIFT.md`'s rule to run Electron-hosted suites under `xvfb-run -a` when available
still applies; it is recorded so a later shift does not read the old path's emptiness as the tool
being missing. It arrived with the sixteenth image and is a fact about the image, one reading
establishing the new path and nothing about whether it holds.

`git diff --stat da85a6b HEAD -- src tests` is empty, run after `git fetch --unshallow origin main`,
with 134 commits from the root, `da85a6b` 100 back and `3e416c5` 119. The unshallow pack came back
as `pack-f798527a03e2a95b3caff88081bd9aac46b75708` at 883,098 bytes over 134 commits, 8,992 bytes
larger than 2026-12-24's over one commit more, an eleventh delta that leaves the set no more a
series than before. The 2026-10-12 check was repeated for the seventy-fourth date: zero issues, zero
pull requests and `main` as the only branch. `node --version` returns `v22.24.0`, the first reading
on this image and the fourth overall, with `node_modules/`, `out/` and `test-results/` absent. The
timing gap held for the hundred-and-third shift running: `structure` 0.3 seconds against 10.1,
`compilestore` 0.4 against 17.0, and `bookrender` 4.0 against 420.3.

No notification was sent. The sixteenth falls due on 2026-12-27 and the conditions for sending early
were not met: nothing changed in the repository from outside the routine and no date was missed. A
new image, a closed interval and a moved `xvfb-run` are the routine's own furniture and do not meet
that condition any more than 2026-12-22's Node version change did. Traced in
`FINDINGS/2026-12-25-sixteenth-image-interval-three-and-xvfb-path.md`, which `FINDINGS/` now holds
as its fifty-second file.

## 2026-12-26 — cloud shift, skipped

No row was taken, the hundredth firing running to skip. `TEST-STATE.md` named shift 1B, which
`TEST-SHIFT.md` lists under "Which shifts can run where" as local, and `TEST-WORKBOOK.md` still
marks all six cloud-capable rows done — 2A, 2B, 3A, 4A, 6B and 7A's review half, 2026-09-11 through
2026-09-16 — its table unchanged, confirmed by an empty
`git diff --stat da85a6b HEAD -- TEST-WORKBOOK.md` and by reading the table. The cloud section's
shift-selection rule therefore leaves nothing to take. No install, no build and no suite run; the
checkout was otherwise read only. Shift 1B has now been deferred a hundred and six times — six
firings taking a substitute cloud row and a hundred skipping — and the last shift to run a suite was
7A on 2026-09-16.

The daily series is unbroken since 2026-12-20. There are entries for 2026-12-21 through 2026-12-25
and this firing is 2026-12-26, so 2026-12-19 stays the only missing date in `TEST-LOG.md` since
2026-09-17; that question remains on Jack's list.

The image moved again, after one day. The signature is
`pack-9fbc6d25ed2c27c469b99b8329543217c71119c1` at 20,839,143 bytes, with its `.idx` at 20,868 and
`.rev` at 2,880, at the commit `9dd8370`, against the sixteenth image's
`pack-90e851c4e09007d0137ea78124f5e1d212176fb6` at 20,834,353 bytes at `8710759`. A new name means
the commit moved, so a seventeenth image is here and interval sixteen closes at one day, the
sixteenth having been first seen on 2026-12-25 and not held at all. The fifteen closed readings are
now 5, 5, 1, 5, 8, 2, 1, 3, 1, 3, 3, 2, 2, 3 and 1, and a fourth reading of 1 is credited with
nothing, nor is the three-then-one pairing: no length is credited for recurring and no sequence is
read across two intervals. Interval seventeen opens today at zero days. The pack grew 4,790 bytes
over the one commit `9dd8370`, a sixteenth per-commit reading that is no more a cost than the
fifteen before it.

The substantive result is a pack-write gap above the three before it. The pack's mtime reads
1798250880.897120392, which is 4.852020392 seconds after the firing's `last_fired_at` of
02:07:56.045100 — a fourth reading of the pack-write kind after 2.723632812 on 2026-12-20,
3.353210882 on 2026-12-22 and 3.294882926 on 2026-12-25, all four on dates a new image arrived. It
sits about 1.5 seconds above the highest of the three, widening the kind's spread to 2.129 seconds
across four readings; it is not read as a trend and the build-to-provisioning kind keeps its own
three readings separate. The two lines in `.git/logs/HEAD` read 1798250880 and 1798250881,
transcribed line by line: the first equals the truncated pack second, which is one match and not
corroboration, and the second stands one above it, the same shape as 2026-12-24's firing line. No
same-image pack pair was available, the image having moved, so the five differences of
+1.363094796, −0.325321363, +0.292076199, −0.326374580 and 0.000000000 gain no sixth term.

The arrival was the gap-0 shape, the seventeenth reading of it against thirty-one image-behind and
forty-eight in all from 2026-11-08: `HEAD` attached at `main`, `refs/heads/main` and
`refs/remotes/origin/main` both at the tip `9dd8370`, a clean `git status --short`, zero loose
objects and two lines in `.git/logs/HEAD`. `git rev-list --count main..origin/main` after the fetch
gave 0, so both the share rule `4n + 2k` and six-per-commit can only give zero and the twenty-ninth
agreement between them separates them no better than the twenty-eight before. A gap of 0 arriving
with a moved image is agreement and not disagreement, so the two indicators have agreed on all
forty-eight readings. The rescue sequence `git fetch origin main`, `git checkout main`,
`git merge --ff-only origin/main` ran in order and was a no-op, the merge reporting
`Already up to date.`

The firing second was read from the trigger: `last_fired_at` 2026-12-26T02:07:56.045100Z and
`last_run.fired_at` 02:07:56.002275Z, the two differing by 0.042825 seconds against 0.039161,
0.039455, 0.048155, 0.040218 and 0.039566 before, six readings spanning 0.008994 seconds and no
constant. `next_run_at` reads 02:07:24.906360 for a seventh consecutive date with only the date
advancing, to 2026-12-27, so the instant it named for today puts this firing 31.138740 seconds after
it; the seven figures against that instant are about −337.466782 reconstructed for 2026-12-20,
+16.626306, +24.566992, +21.863547, +26.112076, +24.140611 and +31.138740. The six late readings run
16.6, 24.6, 21.9, 26.1, 24.1 and 31.1 — up, down, up, down, up — so there is still no direction,
and today's figure standing 5.0 seconds above the previous high is the sixth reading of a quantity
with no established spread and not a band being widened. The stored `cron_expression` is still
`0 2 * * *`, naming a minute no firing has fallen in, and `updated_at` still equals `created_at` of
2026-09-10T17:27:00.432349Z. The firing-to-firing span is 86,406.998129 seconds, 6.998129 long where
the previous five ran 354.093088 long, 7.940686 long, 2.703445 short, 4.248529 long and 1.971465
short, the sign having changed four times; it is the minute wandering and is not accumulated.

`which xvfb-run` returns `/usr/local/bin/xvfb-run`, a second reading on that path after 2026-12-25's
first. Two readings establish that the path held across one image change and not that it is fixed,
the old `/usr/bin/xvfb-run` having looked fixed across twelve images. `node --version` returns
`v22.24.0`, a fifth reading and the first on this image, with `node_modules/`, `out/` and
`test-results/` absent.

`git diff --stat da85a6b HEAD -- src tests` is empty, run after `git fetch --unshallow origin main`,
with 135 commits from the root, `da85a6b` 101 back and `3e416c5` 120. The unshallow pack came back
as `pack-36f2f522ce912af8286d8aace2c5e8c3478236c0` at 890,462 bytes over 135 commits, 7,364 bytes
larger than 2026-12-25's over one commit more, a twelfth delta that leaves the set no more a series
than before. The 2026-10-12 check was repeated for the seventy-fifth date: zero issues, zero pull
requests and `main` as the only branch. The timing gap held for the hundred-and-fourth shift
running: `structure` 0.3 seconds against 10.1, `compilestore` 0.4 against 17.0, and `bookrender` 4.0
against 420.3.

No notification was sent. The sixteenth falls due on 2026-12-27 and the conditions for sending early
were not met: nothing changed in the repository from outside the routine and no date was missed. A
new image, a closed interval and a longer pack-write gap are the routine's own furniture and do not
meet that condition any more than 2026-12-25's new image did. Traced in
`FINDINGS/2026-12-26-seventeenth-image-interval-one-and-a-longer-pack-gap.md`, which `FINDINGS/` now
holds as its fifty-third file.
