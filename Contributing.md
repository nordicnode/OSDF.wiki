# Contributing

OSDF aims for 1:1 parity with genuine *Dwarf Fortress* 0.47.05. That makes
contributing different from most projects: the original game is the spec, and
"better than the original" is a bug here. Genuine quirks are replicated, not
silently repaired.

## Reporting a difference

The most useful report names:

1. The screen or system, and what genuine 0.47.05 does.
2. What OSDF does instead.
3. Exact strings, positions, colours or values where you can get them.
4. Screenshots of both at the same grid size and window size if it is visual.

A visible difference is a defect to fix, not debt to announce. If something
is Partial or unsure, it gets researched, staged in a genuine scene, and
fixed, not left sitting in a pile.

## The bar for a change

- **Visual**: genuine and OSDF captured at the same grid size, window size
  and scale, inspected element by element (title, every string, placement,
  colours, glyphs, footer, empty space). A gate that passes over a visible
  difference is a broken gate; strengthen it to assert exact strings,
  positions and colours.
- **Mechanical**: drift fixed at the root cause, with exact measured values
  from a staged genuine scene. See [[Evidence-Standards]] and [[Scenarios]].
- **Honest labels**: Partial until proven exact visually and mechanically,
  wired live, verification discharged. Full is earned, never assumed.
- **Performance**: the public web build must stay fast. Profile before and
  after; no visual or behaviour change versus genuine as a side effect.
- **Assets**: no Bay 12 Games assets, ever. Audio never ships. Font, atlases,
  intro frames and configuration in the repo are remade for OSDF.

## Research sources

Unknowns are researched, not guessed: Bay 12 dev logs and release notes, the
DF wiki's 0.47-version pages and history, DFHack docs/source and
df-structures, and Bay 12 forum science threads. Record the source, date and
version applicability, and whether a fact is measured or anecdote. Never
assume a v50+ fact held in 0.47.05.

## Licence

Code is MIT. By contributing you agree your contribution is MIT licensed too.
