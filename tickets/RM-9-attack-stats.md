# RM-9 · Use your Attack and Sp. Atk, and the target's defences

**Status:** Done · **Type:** Feature · **Area:** Loadout, calculation, data

## Problem
Everything is measured in move power, so a 90-power physical move and a 90-power special move look
identical even on a Pokémon with 150 Attack and 50 Sp. Atk. Defending Pokémon are treated as having
no defences at all, so Blissey (10 Defense, 135 Sp. Def) looks as easy to hit specially as
physically.

## Goal
Add **Attack** and **Sp. Atk** fields for your Pokémon, use the target's **Defense** / **Sp. Def**,
and rank by real damage instead of raw power.

## Formula (Gen 9)
```
base = ((2 × Level ÷ 5 + 2) × Power × A ÷ D) ÷ 50 + 2
damage = base × STAB × type effectiveness × crit × item × ability × hits
```
- A = your Attack for physical moves, Sp. Atk for special ones.
- D = the target's Defense or Sp. Def.
- Everything RM-3, RM-4 and RM-6 already do carries over unchanged.
- The random 85–100% spread is ignored, as elsewhere, so this is the maximum roll.

## Data
pokemondb's `/pokedex/all` table already carries every form's base HP, Attack, Defense, Sp. Atk,
Sp. Def and Speed — we currently keep only the types. Re-pull it and store base Defense, Sp. Def
and HP per form in `pokemon_raw.txt`.

## Behavior
- Two number fields next to "Your Pokémon": **Attack** and **Sp. Atk**, plus a **Level** field
  (default 50 or 100 — see question 2). Leave them empty and the page works exactly as it does
  today, in pure power.
- The four headline stats become damage-based when stats are filled in, so the ≥120 and <60
  thresholds need rethinking — see question 1.
- Stats are saved in the share link (`atk=`, `spa=`, `lvl=`).
- The evaluator (RM-5) and best-moves widget (RM-7) use the same numbers automatically.

## Decisions (from Jason)
1. **Keep the power stats and thresholds, and show damage alongside them.** Average, median, ≥120
   and <60 stay exactly as they are; damage gets its own columns and tiles (average damage, and
   damage as a share of the target's HP where that's useful), so nothing you already read changes
   meaning.
2. **Level 50 for both sides.** Target stats are calculated properly from base stats at level 50
   with 31 IVs, 0 EVs and a neutral nature, not used raw.
3. Stats are **opt-in**: empty Attack / Sp. Atk fields leave the page exactly as it is today.

## Out of scope
Stat stages, screens, weather, abilities that change defences (Fur Coat, Thick Fat), items that
change defences (Eviolite, Assault Vest), and the 85–100% damage roll.

## Acceptance criteria
- [x] With Attack 150 and Sp. Atk 50, physical moves outrank special ones of the same power.
- [x] Blissey takes far more from physical moves than from special ones of the same power.
- [x] Empty stat fields reproduce today's numbers exactly.
- [x] A share link restores the stats.
- [x] The best-moves widget stays under ~300 ms with damage calculations.

## Resolution
- **Data:** `pokemon_raw.txt` now carries each form's base HP, Defense and Sp. Def, re-pulled from
  pokemondb.net/pokedex/all. The re-pull also picked up **9 new forms** pokemondb has added since
  the first pull (Mega Clefable, Mega Meganium, Mega Feraligatr, Mega Staraptor, Mega Chimecho,
  Mega Absol Z, Mega Garchomp Z, Mega Barbaracle, Mega Golisopod), so the Pokémon count went from
  1,122 to 1,131 and the power figures shifted slightly (the Pikachu example is now
  169.8 / 150 / 889 / 0).
- **Fields:** Attack, Sp. Atk and Level sit under the Ability picker. Empty Attack and Sp. Atk
  keep the page in pure-power mode; filling either one switches damage on and the panel says what
  is being assumed.
- **Formula:** `((2·L/5 + 2) · Power · A / D) / 50 + 2`, then hits, STAB, always-crit, type
  effectiveness, item and ability — so everything RM-3, RM-4 and RM-6 do carries over. A is your
  Attack for physical moves and Sp. Atk for special ones; D is the target's Defense or Sp. Def at
  the same level, from its base stat with 31 IVs, 0 EVs and a neutral nature.
- **Which move is "best" now follows damage** when stats are on, everywhere: the tiles, the table,
  the evaluator and the best-moves widget. This is the part that makes physical and special
  differ.
- **Reporting:** the four power figures and their thresholds are untouched. Two damage tiles
  (average damage, one-hit KOs) appear below them, and the big table gains Damage and % HP
  columns, sorted by damage when it is on. The "hardest to hit" list shows % HP under the power.
- Stats ride in the share link (`atk=`, `spa=`, `lvl=`), and "Clear all" resets them.

## Verified (headless Chromium)
- **Formula, by hand:** Pikachu, Sp. Atk 150, Thunderbolt against Blissey — Blissey's Sp. Def at
  level 50 is 155, so ((2·50/5+2)·90·150/155)/50 + 2 = 40.3, ×1.5 STAB = **60.5**, which is what
  the page shows, as 18% of Blissey's 330 HP. Chansey likewise: hand 74.28, page **74.3**.
- **Physical vs special actually flips the choice:** with Earthquake and Surf in the loadout,
  Attack 150 / Sp. Atk 50 picks Earthquake against Snorlax (79.7 damage); flipping to 50 / 150
  picks Surf (47.7).
- **Defences matter:** against Blissey (10 Defense) a physical attacker's best hit is 334 damage,
  101% of its HP; against Shuckle (230 Defense) the same loadout manages 56.8, or 60%.
- **Off is off:** clearing both fields returns the figures to exactly the power-mode values and
  hides the damage tiles and columns.
- A share link with `atk=150&spa=50` restores and shows average damage 97.1.
- The best-moves widget still ranks in ~140–175 ms with damage on.

## Still not modelled
Stat stages, screens, weather, abilities and items that change defences (Fur Coat, Thick Fat,
Eviolite, Assault Vest), and the 85–100% damage roll — these figures are the maximum roll.
The score that ranks swaps still uses the power figures plus RM-8's tag points, so recommendations
are ordered by power even when damage is displayed; moving the ranking onto damage would mean
recalibrating those weights and is worth its own ticket.
