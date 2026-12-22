# Tracker

The development tracker lives at
**https://nordicnode.github.io/OSDF/tracker.html**, with charts at
https://nordicnode.github.io/OSDF/stats.html and definitions at
https://nordicnode.github.io/OSDF/about.html.

## What it is

Development is driven by a written spec of 21,310 prompts, each describing one
piece of genuine 0.47.05 behaviour to recreate. The tracker shows every
prompt, its state, and for implemented prompts a plain-English summary, the
mechanical and visual comparison notes, a comparison image, the commit, and
the token cost of implementing it.

Prompts are implemented earliest-gap-first, including decimal inserts added
behind the current position by later spec rounds, so early gaps never sit
unimplemented while work moves forward. Verification-discharge batches are
interleaved roughly every 10 implemented prompts.

## Reading the states

- **Implemented, Partial (solid)**: code landed and connected live, but not
  yet proven exact. See [[Status]] for the Partial/Full definitions.
- **Implemented, Partial, not wired in (diagonal amber/green stripes)**: the
  owner code exists and is gated, but no live system consumes it yet. It still
  counts as implemented Partial, not as remaining and not as Full.
- **Remaining**: active prompt, not implemented yet.
- **Pruned**: decided duplicate or synthetic form-layer restatement; excluded
  from the active denominator, with concrete sub-checks staged under the
  retained core prompt.
- **Full**: proven exact visually and mechanically on genuine evidence,
  wired live, gate asserting exact values. Currently 0.

"Not wired in" and "no live consumer" are separate tiers and are never
merged. Partial minus not-wired means only "not labelled not-wired"; it does
not prove a prompt is wired.

## The percentage

The headline percentage is prompt-count coverage only: implemented active
prompts divided by active prompts. It is not a measure of how finished or
playable the game is. The stats page shows the underlying counts so the
denominator can always be checked.
