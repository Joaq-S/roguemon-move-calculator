# RM-8 · Score the upside and downside of a move, not just its power

**Status:** Done · **Type:** Feature · **Area:** Scoring, data

## Problem
The score only knows about damage, so the "Best moves available" widget recommends moves no one
would actually run. For the Pikachu example the top 5 is Explosion (the user faints), Blast Burn
(recharge turn), Eruption (power falls with your HP), Shell Trap and Focus Punch (both only work
under conditions). Meanwhile a draining or stat-boosting move of the same power scores identically
to a plain one.

## Goal
Give each move a **quality adjustment** from what it does besides damage, and fold that into the
score used by the evaluator (RM-5) and the best-moves widget (RM-7).

### Upsides
| Tag | Examples | Note |
|---|---|---|
| drain | Giga Drain, Drain Punch, Horn Leech, Draining Kiss | heals half the damage dealt |
| boost-attack | Power-Up Punch, Meteor Mash, Charge Beam, Fiery Dance | raises Attack or Sp. Atk |
| boost-speed | Flame Charge, Trailblaze | raises Speed |
| boost-other | Ancient Power, Silver Wind, Scale Shot (mixed) | defensive or mixed boosts |
| debuff | Icy Wind, Snarl, Breaking Swipe, Lunge | lowers the target's stats |
| priority | Quick Attack, Aqua Jet, Sucker Punch, Extreme Speed | moves first |
| pivot | U-turn, Volt Switch, Flip Turn | switch out after hitting |
| status-chance | Scald, Fire Fang, Body Slam | burn / paralyse / freeze chance |

### Downsides
| Tag | Examples | Note |
|---|---|---|
| self-ko | Explosion, Self-Destruct, Misty Explosion, Final Gambit | user faints |
| recoil | Flare Blitz, Brave Bird, Double-Edge, Wood Hammer | reuses the RM-6 recoil list |
| recharge | Hyper Beam, Giga Impact, Blast Burn, Roar of Time | loses the next turn |
| charge | Solar Beam, Sky Attack, Meteor Beam, Freeze Shock | loses the first turn |
| conditional | Focus Punch, Shell Trap, Payback, Avalanche, Last Resort | only works in some situations |
| hp-scaling | Eruption, Water Spout | power drops as your HP does |
| self-debuff | Overheat, Leaf Storm, Close Combat, Superpower | lowers the user's stats |
| inaccurate | accuracy below 100: Focus Blast 70, Hydro Pump 80, Fire Blast 85 | from pokemondb's accuracy column |
| one-use-ish | Last Resort, First Impression, Fake Out | only usable in narrow windows |

## Behavior
- Each tag carries a point value. The score becomes
  `damage score (today's formula) + Σ tag points`, with the tag points shown per move.
- The scoring-weights panel gains the tag values so they can be tuned, saved like the current
  weights, and reset.
- Move details and the best-moves rows show the tags that applied, e.g. "drain +8", "self-KO −40".
- The four headline stats (average, median, ≥120, <60) stay **pure damage** — see question 1.

## Data
`data/movetags.txt`: one line per tagged move, hand-written from pokemondb's effect text, which
has to be re-pulled since `moves.txt` currently drops it. Accuracy comes from the same table and
is worth storing in `moves.txt` for the `inaccurate` tag (and for RM-4's expected-hits math, which
currently hard-codes 90%).

## Decisions (from Jason)
1. **Tags affect the ranking score only.** Average, median, ≥120 and <60 stay pure damage figures,
   so the headline numbers keep meaning what they mean today.
2. **No-contact is dropped.** The remaining eight upsides and nine downsides all come from effect
   text or the accuracy column, so no contact list is needed.
3. Point values start at the table below and are editable in the weights panel:
   self-KO −150, recharge −25, charge −20, conditional −12, hp-scaling −10, recoil −8,
   self-debuff −6, inaccurate −(100 − accuracy)/4; drain +10, boost-attack +8, boost-speed +6,
   priority +6, pivot +5, debuff +4, status-chance +3, boost-other +3.
   (self-KO, recharge and charge were raised from the ticket's first guesses during testing — see
   Calibration below.)

## Acceptance criteria
- [x] Explosion no longer tops the best-moves list for a normal loadout.
- [x] Of two moves with the same damage, the draining or boosting one ranks higher.
- [x] Every tag's point value is editable in the weights panel and saved between visits.
- [x] Move details show which tags applied and what they were worth.
- [x] Setting every tag to 0 reproduces today's ranking exactly.

## Resolution
- **Data, all re-pulled from pokemondb.net/move/all and classified by hand:**
  - `data/movetags.txt` — 15 tag lists covering 328 of the 551 damaging moves.
  - `data/accuracy.txt` — the 155 moves below 100% accuracy; anything absent is 100% or never
    misses.
  - `data/tagpoints.txt` — each tag's default points and a one-line description, which becomes the
    tooltip on the page.
  - `build_data.py` fails loudly on a move name that doesn't exist, a tag with no point value, or a
    point value for a tag with no move list.
- **Scoring:** `score = A×average + M×median + H×%≥120 − L×%<60 + Σ tag points of the loadout's
  four moves`. Swapping a move in adds its points and removes the old move's. The four headline
  figures are untouched.
- **UI:** the weights panel gained a point box per tag (with the description as a tooltip) and
  saves them alongside the four weights; "Reset weights" restores both. Move details show each
  tag that applied and what it was worth; best-moves rows show the move's net points; the
  evaluator adds a "Side effects" line comparing the new move's tags with the forgotten move's.

## Calibration
The first guesses were too small to matter: with self-KO at −40, Explosion still topped the
best-moves list, because its raw damage gain on the Pikachu example is about +132 score points.
The three drawbacks that end or halve a turn were raised to match what they actually cost:
self-KO −150 (a self-KO move should never be recommended unless it roughly doubles your damage),
recharge −25 and charge −20 (each costs you about half your damage over two turns). Everything
else kept its original value. All of them are editable on the page.

## Verified (headless Chromium, Pikachu example)
- **Explosion** is out of the top 5 entirely, and the evaluator now says **"Don't teach
  Explosion"**, explaining that no swap improves the score.
- **Hyper Beam** also flipped to "Don't teach" (recharge −25 against a small damage gain).
- **Equal moves, different upside:** Leech Life and X-Scissor are both Bug, 80 power, and produce
  identical damage (average 178.0, 958 at ≥120) — Leech Life scores 306.4 against X-Scissor's
  296.4, exactly the +10 drain bonus.
- **Setting every tag to 0** reproduces the old ranking exactly (Explosion first at 416.1), and
  "Reset weights" restores the new one.
- The headline figures are unchanged at 169.7 / 150 / 881 / 0, and the widget still ranks in
  ~145 ms.

## Worth a look
- The tag lists are hand-classified, so a move you expect to be tagged may be missing;
  `data/movetags.txt` is one line per tag and easy to edit.
- Moves with drawbacks that have no tag yet still rank on damage alone — for example Burn Up
  (the user loses its Fire type) sits in the current top 5.
