# Status

Snapshot: 2026-12-22. These numbers move daily; the
[tracker](https://nordicnode.github.io/OSDF/tracker.html) and
[stats page](https://nordicnode.github.io/OSDF/stats.html) are the live source
of truth. This page explains what the numbers mean.

## The headline numbers

- **865 prompts implemented** out of 21,310 written prompts.
- **750 of those are Partial** and active in the queue count; **0 are Full**.
- **153 implemented prompts are not wired in yet**: the code exists and is
  gated, but no live game system consumes it yet. They count as implemented
  Partial, never as remaining and never as Full.
- **5,938 prompts are excluded** from the active denominator, mostly synthetic
  form-layer prompts that were pruned as duplicates of real systems. 115 of
  the excluded prompts were implemented before pruning.
- **14,622 active prompts remain** unimplemented.
- Visual match: 2. Mechanical match: 0.

The headline percentage is prompt-count coverage only. It is not live,
proven, or breadth-weighted coverage, and it should not be read as "the game
is X% done".

## What Partial and Full mean

- **Partial**: implemented, but not yet proven exact against genuine 0.47.05
  visually and mechanically, or not yet wired into the live game. Partial is
  the honest default; most of OSDF is Partial.
- **Full**: proven exact visually and mechanically, verification items
  discharged on quoted genuine evidence, wired live, and the gate asserts
  exact strings, positions, colours and values. Nothing is Full yet, and
  nothing gets called Full on a gate pass alone.
- **Pruned**: a written prompt decided to be a duplicate or synthetic
  form-layer restatement of a real system. Concrete sub-checks from pruned
  prompts are staged under the retained core prompt, so pruning shrinks the
  queue without dropping real behaviour.

## Scenarios

250 staged scenarios run against genuine 0.47.05 and all 250 pass there.
Against OSDF, 169 pass and 75 are blocked, meaning OSDF cannot yet run that
scene. Blocked is reported as blocked, never as a pass. See [[Scenarios]].

## Wiring

8 blocked systems (profiles, egg laying, squads, skills, holdings, offsite,
standing, trade) each have a first ungated slice landed and gated Partial:
records and save shape first, behaviour only where genuine evidence exists.
Genuine evidence for their gated behaviour is still 0 of 51 items, so that
behaviour stays blocked rather than guessed.
