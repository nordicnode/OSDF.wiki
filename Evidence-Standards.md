# Evidence Standards

OSDF does not guess how genuine 0.47.05 behaves. Every claim that matters is
proven in a staged genuine scene or labelled blocked. This page is the short
version of the standard; [[Scenarios]] shows it applied.

## The rules

1. **Genuine evidence or blocked.** If a behaviour cannot be observed or
   measured in genuine 0.47.05, it stays blocked and unimplemented rather
   than invented. Unobservable internals stay honestly Partial.
2. **Exact values.** Gates assert exact strings, positions, colours, glyphs,
   ticks and counts, not approximations. A gate that passes while a visible
   or mechanical difference exists is a broken gate and gets strengthened.
3. **Same geometry.** Visual comparisons capture genuine and OSDF at the same
   grid size, window size and scale, side by side, inspected element by
   element, with a cell/pixel census or diff where feasible.
4. **Long enough runs.** Timing claims need enough samples to see the whole
   cycle. Example: dwarf flashing was measured over 2,000+ ticks; an interim
   200-tick model was wrong and was not implemented.
5. **Player-live where it counts.** Setup that a player would do is done the
   player way (embark profiles, labours, workshop settings) so the proof
   covers the real path. DFHack is used for staging, inspection and dumps,
   with every intervention recorded; it is never used to force a pass.
6. **Fixtures are pinned.** A scene records its fixture, tick, unit/item/job
   counts, script hashes and capture hashes, and stops on mismatch instead
   of substituting a different save.
7. **Sources are cited.** External research records source, date, version
   applicability, and measured-versus-anecdote. v50+ facts are never assumed
   to hold in 0.47.05.
8. **Partial is honest.** Implemented but unproven, unwired, or blocked work
   is labelled Partial with the blocker named. Full requires proven exact
   visual and mechanical parity, verification discharged on quoted genuine
   evidence, live wiring, and an exact-value gate. Currently 0 prompts are
   Full, and that is the correct number until the evidence says otherwise.
