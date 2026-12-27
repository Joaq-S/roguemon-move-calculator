# RM-9 · Use your Attack and Sp. Atk, and the target's defences

**Status:** Open · **Type:** Feature · **Area:** Loadout, calculation, data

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
- [ ] With Attack 150 and Sp. Atk 50, physical moves outrank special ones of the same power.
- [ ] Blissey takes far more from physical moves than from special ones of the same power.
- [ ] Empty stat fields reproduce today's numbers exactly.
- [ ] A share link restores the stats.
- [ ] The best-moves widget stays under ~300 ms with damage calculations.
