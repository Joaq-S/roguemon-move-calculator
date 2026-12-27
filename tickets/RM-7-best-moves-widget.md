# RM-7 · "Best moves available" widget

**Status:** Done · **Type:** Feature · **Area:** Results

## Goal
A panel that answers "what are the best moves I could have right now?" — the top 5 moves, scored
against your current Pokémon, item, ability and the other moves you're keeping.

## Behavior
- Ranks **every move in the data** (551, minus the ones you already know) the same way RM-5 ranks
  a single offered move: for each candidate, try it in each slot, keep its best swap, and score
  the result with the RM-5 weights.
- Shows the top 5 as a table: move, type, base power (with hit factor), which move it would
  replace, the resulting average / ≥120 / <60, and the score gain.
- Each row has an "Evaluate" action that drops the move into the RM-5 evaluator for the full
  reasoning, and an "Apply" action for the swap.
- Updates whenever the Pokémon, item, ability, moves or weights change.
- A note that this ranks every move in the game, not the moves your Pokémon can actually learn.

## Performance
Scoring 551 candidates × up to 4 slots × 1,122 Pokémon is about 2.5M power calculations, which is
too slow done naively on every change. Plan:
- Precompute each move's power against all 1,122 Pokémon once per loadout context (Pokémon, item,
  ability) into a typed array: 551 × 1,122 ≈ 618k values, a few hundred ms at worst, cached.
- For each candidate and slot, combine that row with the max of the kept moves' rows.
- Target: under 300 ms to refresh, and it must not block typing. If it's slower, compute it in a
  `requestIdleCallback` or a Web Worker and show a "calculating" state.

## Decisions (from Jason)
1. **Rank by best score after the swap**, using the same scoring and weights as RM-5, so the list
   accounts for the moves you're keeping.
2. **Filter out signature and unobtainable moves.** Z-moves (Catastropika, Oceanic Operetta,
   Light That Burns the Sky, …) and one-Pokémon signature moves (Psystrike, Behemoth Blade,
   Prismatic Laser, …) would otherwise fill the whole list. The list is hand-written into
   `data/restricted.txt`, since pokemondb has no "is a signature move" field, so it's a judgement
   call per move and easy to adjust later. A **"Show restricted moves" toggle** reveals them for
   anyone who wants the raw ranking.
3. **Show 5 by default**, with a "Show more" for 25.

## Acceptance criteria
- [x] The panel lists 5 moves with their best swap and the score gain, highest first.
- [x] Moves already in the loadout never appear.
- [x] The top row matches what RM-5 says for that move, checked by hand.
- [x] Restricted moves are hidden by default and come back with the toggle.
- [x] It refreshes on any loadout or weight change without making typing laggy.

## Resolution
- New **Best moves available** panel under the evaluator. It ranks every move (minus the ones you
  already know and, by default, the restricted ones) by the best score it reaches after replacing
  one of your moves, with the RM-5 weights, your Pokémon, item and ability all applied.
- Columns: rank, move with type and base power, which move it replaces, resulting average and
  count under 60, score and gain. Each row has **Evaluate** (loads it into the evaluator and
  scrolls there) and **Apply** (makes the swap).
- **Show 25 / Show top 5** toggle, and a **"Show signature & Z-moves"** checkbox. Restricted rows
  carry a "signature" tag when shown.
- `data/restricted.txt` holds 85 hand-listed moves: Z-moves, the Let's Go partner moves, and
  moves exclusive to legendary, mythical, Paradox or one-off-form Pokémon. The rule and the
  reasoning are written at the top of the file; moves belonging to ordinary evolved Pokémon
  (Tachyon Cutter, Matcha Gotcha, Gigaton Hammer) are deliberately not restricted.
- **How it's kept fast:** each move's power against all 1,122 Pokémon goes into a `Float64Array`,
  the kept moves are pre-combined per slot, and one reused buffer is sorted for the median. The
  run is scheduled on a timer after the main render, so typing is never blocked.

## Verified (headless Chromium, Pikachu example)
- 462 unrestricted moves ranked in **109–156 ms**; typing stays at ~1 ms per keystroke.
- Top row (Explosion, replacing Quick Attack, score 416.1, +132.1) matches exactly what the RM-5
  evaluator reports for Explosion, including the recommended slot.
- **Apply** puts Explosion in slot 3 and the page updates to 242.0 / 250 / 1101 / 0.
- **Evaluate** loads the move into the evaluator.
- Moves already in the loadout never appear; the toggle brings restricted moves back (Catastropika
  tops the list then, tagged "signature").

## Follow-up worth considering
The ranking only knows about power, so **moves with big drawbacks top the list**: Explosion
(faints the user), Blast Burn / Eruption / Shell Trap and Focus Punch all appear in the top 5
purely on base power. A later ticket could tag drawback moves (self-KO, recharge, charge-up,
conditional power) and either penalise or label them.
