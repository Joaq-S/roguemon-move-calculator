# RM-6 · Ability picker

**Status:** Done · **Type:** Feature · **Area:** Loadout, calculation, data

## Goal
Add an **Ability** picker next to "Your Pokémon" and "Held item". The chosen ability changes the
power of qualifying moves, e.g. Pure Power doubles physical moves, Sharpness takes X-Scissor
from 80 to 120 (×1.5), Adaptability turns STAB into ×2.

## Scope
Abilities on pokemondb.net/ability that change how hard the user's moves hit. Anything that only
affects speed, accuracy, switching, berries, allies or the like is ignored. Grouped by what the
calculator needs to know about each move:

### A. Need nothing beyond what we already store (recommended for this ticket)
| Ability | Effect |
|---|---|
| Huge Power, Pure Power | ×2 on physical moves (they double Attack) |
| Adaptability | STAB becomes ×2 instead of ×1.5 |
| Technician | ×1.5 on moves of 60 base power or less |
| Tinted Lens | ×2 when the move is not very effective |
| Neuroforce | ×1.25 when the move is super effective |
| Transistor (Electric), Dragon's Maw (Dragon), Rocky Payload (Rock), Steelworker (Steel) | ×1.5 on that type |
| Water Bubble | ×2 on Water moves |
| Overgrow, Blaze, Torrent, Swarm | ×1.5 on their type (only at low HP — see question 2) |
| Aerilate, Pixilate, Refrigerate, Galvanize, Normalize | Normal moves become another type at ×1.2 (Normalize: everything becomes Normal, ×1.2) |
| Skill Link | 2–5 hit moves always hit 5 times (changes RM-4's 3.1 to 5) |
| Sniper | ×1.5 on the always-crit moves (they're guaranteed crits) |
| Sniper | ×1.5 on always-crit moves |

### B. Need a hand-written list of move flags (bigger job)
| Ability | Effect | Flag needed |
|---|---|---|
| Sharpness | ×1.5 | slicing (~30 moves) |
| Iron Fist | ×1.2 | punching (~25) |
| Strong Jaw | ×1.5 | biting (~10) |
| Mega Launcher | ×1.5 | pulse/aura (~8) |
| Punk Rock | ×1.3 | sound (~20) |
| Reckless | ×1.2 | recoil (~12) |
| Tough Claws | ×1.3 | contact (~300, very large) |
| Sheer Force | ×1.3 | has a secondary effect (~150, and judgement calls) |

pokemondb doesn't publish these flags, so each list has to be written by hand into
`data/moveflags.txt` and kept with the other data files.

### C. Out of scope
- **Situational abilities:** Analytic, Stakeout, Flare Boost, Toxic Boost, Guts, Solar Power,
  Sand Force, weather and terrain abilities, Parental Bond (it changes hit counts in a way the
  simple model doesn't cover), Beast Boost and other knock-out boosts.
- **Defending Pokémon's abilities:** Levitate, Flash Fire, Water Absorb, Thick Fat, Wonder Guard,
  Filter. These would need each of the 1,122 Pokémon's abilities, which is a separate data pull
  from pokemondb, and they'd change the "every Pokémon" numbers a lot. See question 3.

## Behavior
- Searchable picker like the held item, defaulting to "No ability".
- Each move's detail line shows the ability's effect when it applies, e.g. "Sharpness ×1.5".
- Formula: base power × hits × type effectiveness × STAB × always-crit × item × ability.
- Abilities that change a move's type (the -ate ones) change effectiveness and STAB too.
- The ability is saved in the share link (`ability=`).
- Data lives in `data/abilities.txt` (name, effect kind, argument, multiplier, description from
  pokemondb) and is merged by `build_data.py`.
- The list isn't filtered to what the Pokémon can legally have, since Roguemon randomizes
  abilities. See question 1.

## Decisions (from Jason)
1. **List every ability in the picker**, not just the ones the chosen Pokémon can legally have,
   since Roguemon randomizes abilities.
2. **Pinch abilities always apply** (Overgrow, Blaze, Torrent, Swarm at ×1.5). The picker labels
   them "assumes below ⅓ HP" so it's clear what's being assumed.
3. **Include the flag-based abilities** (group B) in this ticket: Sharpness, Iron Fist, Strong
   Jaw, Mega Launcher, Punk Rock and Reckless, each with a hand-written move list in
   `data/moveflags.txt`. **Tough Claws and Sheer Force stay out** — contact (~300 moves) and
   "has a secondary effect" (~150, with judgement calls) are too big and too fuzzy to hand-write
   reliably. They can be a later ticket.

## Acceptance criteria
- [x] Pure Power doubles every physical move's power and leaves special moves alone.
- [x] Sharpness takes X-Scissor from 80 to 120 and doesn't touch Flamethrower (if B is included).
- [x] Adaptability makes Pikachu's Thunderbolt 90 → 180 instead of 135.
- [x] Technician boosts Quick Attack (40) but not Thunderbolt (90).
- [x] "No ability" gives exactly today's numbers.
- [x] A share link with `ability=` restores the ability.

## Resolution
- `data/abilities.txt` holds 29 abilities (names and effect text from pokemondb.net/ability, Gen 9
  multipliers added by hand). `data/moveflags.txt` holds the six hand-written flag lists:
  slicing 25, punching 23, biting 11, pulse 6, sound 19, recoil 16 moves. `build_data.py` merges
  both into `data.js` and fails loudly if a flagged move name doesn't exist, or if an ability asks
  for a flag list that's missing.
- **Ability** picker added under "Held item", using the shared dropdown and showing the full list
  on focus. Each entry shows what it does ("×1.5 at ≤60 BP").
- `prep()` applies the ability to a move before anything else, since it can change the move's
  **type** (the -ate abilities, Normalize), its **power**, its **hit count** (Skill Link) and its
  **STAB** (Adaptability). Tinted Lens and Neuroforce depend on the target, so they're applied per
  Pokémon. Formula: base power × hits × ability × STAB × always-crit × type effectiveness × item.
- The -ate abilities change effectiveness and STAB as well, so Pixilate makes Body Slam a Fairy
  move that hits Dragons for double.
- Move details show every multiplier that applied; the ability is saved in the share link
  (`ability=`) and cleared by "Clear all".

## Verified (headless Chromium, no attacker or item unless stated)
| Check | Result |
|---|---|
| Sharpness + X-Scissor | 80 → **120**; Flamethrower stays 90 |
| Pure Power | Earthquake 100 → **200**; Surf (special) stays 90 |
| Adaptability, Pikachu | Thunderbolt **180** instead of 135 |
| Technician | Quick Attack 40 → **60**; Thunderbolt unchanged |
| Skill Link | Rock Blast 25 ×3.1 → ×5 = **125** |
| Pixilate | Body Slam becomes Fairy, 85 → 102, and **204** against Dratini |
| Tinted Lens | Thunderbolt vs Dratini (×0.5) 45 → **90**; vs Gyarados (×2) unchanged |
| Neuroforce | vs Gyarados 180 → **225**; vs Dratini unchanged |
| No ability | Pikachu example still 169.7 / 150 / 881 / 0 |
| Share link `ability=Transistor` | restores, and gives 224.6 / 202.5 / 881 / 0 |

## Simplifications worth knowing
- **Technician** checks the move's base power, before any -ate boost. In game the check happens
  after that boost, so Normalize + Technician on a 55 BP move differs slightly.
- **Huge Power / Pure Power** double the Attack stat, not move power. Since the calculator works
  in power, they're modelled as ×2 on physical moves, which is the same relative change.
- **Steely Spirit** boosts allies in game; here it boosts your own Steel moves.
- Left out, as agreed: Tough Claws and Sheer Force (flag lists too large and fuzzy), the Aura
  abilities, and every situational ability (weather, terrain, HP or status based).
