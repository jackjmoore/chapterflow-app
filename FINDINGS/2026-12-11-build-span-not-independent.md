# The build-to-provisioning span is the provisioning pair plus the first reading

2026-12-11, cloud firing, no row taken. Follows
`FINDINGS/2026-12-10-tenth-image-held.md`, which recorded the first reading of a
build-to-provisioning span and said it supported no rule on one reading. A second reading
arrived today. It is not independent of the first, and the reason it cannot be is arithmetic
rather than empirical.

## The three timestamps

The container image's pack carries one date, and each firing whose gap is non-zero writes one
line into `.git/logs/HEAD` when provisioning tops the working tree up to the remote tip. Three
numbers are therefore in hand across two consecutive firings on the same image.

| Reading | Unix seconds | Source |
|---|---|---|
| Tenth image's pack date | 1796782070 | `pack-193715c07f6f4a88d5810d60da9ba0e6b4519b9f`, unchanged |
| 2026-12-10 provisioning write | 1796868466 | third line of `.git/logs/HEAD`, recorded in yesterday's findings file |
| 2026-12-11 provisioning write | 1796954871 | third line of `.git/logs/HEAD`, read today |

## The three spans

    build -> 2026-12-10 provisioning     86,396 s
    build -> 2026-12-11 provisioning    172,801 s
    2026-12-10 -> 2026-12-11            86,405 s

The first two are build-to-provisioning spans; the third is a provisioning pair. The first plus
the third equals the second exactly, which was checked and not assumed.

## Why the second build span says nothing the pair does not

Both build spans are measured from the same left endpoint, because the image held. Their
difference is therefore the distance between their right endpoints, which is the provisioning
pair itself. The second reading carries no information the pair does not already carry, and
would not carry any however many further readings arrived, so long as the image holds. A
build-to-provisioning series accumulated on a held image is the provisioning series with a
constant added to every term.

That constant is not known independently. The first build span, 86,396 seconds, is the only
thing standing in for it, and it has one reading. So the kind cannot be checked against itself
at all while an image holds: it can only be checked across a change of image, where the left
endpoint moves by an amount nobody here can measure. One reading is still what this kind has,
and the second reading does not make two.

This does not weaken the first reading. It narrows what later readings of the same kind can be
worth, which is the opposite of the usual direction and is why it is written down.

## The provisioning series after today

Today's pair is a valid one: 2026-12-10 and 2026-12-11 are consecutive dates, both had a
non-zero gap, and both therefore wrote a provisioning line. The series gains a fifth reading.

    86,400   86,435   86,407   86,394   86,405

Five readings, all distinct, minimum 86,394 and maximum 86,435, span 41 seconds. The fifth
reading falls inside the range the four already had, so the span did not grow and no bound
moved. Reading the spacing as fixed stays ruled out, and nothing here replaces it with another
rule. That 86,405 sits nine seconds above a whole day, as 86,400 sat on one and 86,394 six
below, is a description of five numbers and not a floor, a target or a drift.

## What is not claimed

- Not that 172,801 seconds being one second above two whole days means anything. The first
  build span was four seconds short of one whole day, and the difference between the two is the
  provisioning pair, so the nearness of either to a multiple of 86,400 is the nearness of the
  pair to 86,400 and is already in the series above.
- Not that the two kinds measure the same thing. Yesterday's file declined that on one reading,
  and today's arithmetic gives no reason to revisit it.
- Not that the provisioning pair is converging on anything. Five readings, one rule already
  ruled out, no replacement.
