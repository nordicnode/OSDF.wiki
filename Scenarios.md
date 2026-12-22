# Scenarios

Staged scenarios are repeatable test scenes built in genuine *Dwarf Fortress*
0.47.05 (via DFHack) and in OSDF, so behaviour can be compared directly
instead of argued about. The catalogue is at
**https://nordicnode.github.io/OSDF/scenarios.html**; each scenario has its own
detail page with several screenshots across its stages, not one.

## What a scenario contains

- A setup that stages the scene (trading, caravan arrival, lava, strange
  moods, invasions, flooding, fires, and so on).
- Assertions on exact values: ticks, counts, strings, positions, colours.
- Readbacks from both games, cleanup, and a catalogue entry.
- Screenshots at each stage, genuine and OSDF at the same grid size, window
  size and scale.

## Current state

Snapshot 2026-12-22: 250 scenarios, genuine 250 passing, OSDF 169 passing,
75 blocked. Blocked means OSDF cannot run that scene yet; it is reported as
blocked, never folded into the pass count. The scenarios page is the live
source.

## Why scenarios matter

A claim about genuine behaviour ("stressed dwarves flash like this", "this
profile band admits these workers") is only as good as the staged scene that
proves it. Scenarios are how verification items get discharged: stage the
genuine scene, measure exact values over a long enough run, diff OSDF against
it, fix drift at the root cause, and strengthen the gate to assert the exact
measured values. See [[Evidence-Standards]].
