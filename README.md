# Roguemon Move Calculator

Pick your Pokémon and up to four moves. Against every Pokémon, the page takes your
hardest-hitting move and reports:

- average best-move power
- median best-move power
- how many Pokémon take power ≥ 120
- how many Pokémon take power < 60

**Effective power** = base power × hits (multi-hit moves: fixed count, 3.1 average for 2–5 hits,
expected hits for Population Bomb / Triple Kick / Triple Axel; see `data/multihit.txt`) × type effectiveness × 1.5 (STAB, if the move matches your
Pokémon's type) × 2 (if the move always lands a critical hit: Flower Trick, Frost Breath,
Storm Throw, Surging Strikes, Wicked Blow, Zippy Zap) × held-item boost (optional; Gen 9 values:
type items, Plates and incenses ×1.2, Life Orb ×1.3, Expert Belt ×1.2 on super-effective hits,
Muscle Band / Wise Glasses ×1.1 on physical / special moves) × ability (optional; 29 power-changing
abilities, see `data/abilities.txt` — some change a move's type, hit count or STAB rather than just
its power).

Special cases handled: Freeze-Dry (super effective on Water), Flying Press (Fighting + Flying),
Thousand Arrows (hits Flying types). Not counted: abilities, items, weather, and moves
with variable or fixed damage (Low Kick, Seismic Toss, etc.). Alternate forms are listed
once per distinct typing.

## Attack stats and real damage

Fill in Attack, Sp. Atk and Level and the page adds real damage next to move power:
`((2·L/5 + 2) · Power · A / D) / 50 + 2`, then hits, STAB, crit, item and ability. Targets use
their base Defense / Sp. Def at that level (31 IVs, 0 EVs, neutral nature). With stats filled in,
the "best move" against each Pokémon is chosen by damage, so physical and special moves differ.
Leave the fields empty to stay in pure-power mode.

## Evaluate a new move

Pick a move you're being offered, and the page tries it in place of each current move (or in an
empty slot). It recommends whether to teach it and which move to forget, with the reasons and a
comparison table. Swaps are ranked by a score you can adjust:
`1 × average + 0.5 × median + 0.5 × %≥120 − 2 × %<60`.

## Best moves available

A panel ranks every move by how much it would improve your loadout and lists the top 5 (or 25),
with the move it would replace and buttons to evaluate or apply it. Z-moves and signature moves
of legendaries are hidden by default; the list lives in `data/restricted.txt` and a toggle shows
them. Ranking also counts what a move does besides damage (see below).

## Move upsides and downsides

Each move carries tags — drain, stat boosts, priority, pivot, status chances; fainting, recoil,
recharge, charge-up, conditional, HP-scaling, self-debuffs, low accuracy — worth points that are
added to the **ranking score only**. The average, median, ≥120 and <60 figures stay pure damage.
Tags live in `data/movetags.txt`, their point values in `data/tagpoints.txt`, and every value is
editable under "Scoring weights" on the page.

## Files

| File | What it is |
|---|---|
| `index.html` | The page |
| `data.js` | Move + Pokémon data used by the page (generated) |
| `data/moves.txt`, `data/pokemon_raw.txt` (types + base HP/Def/Sp. Def), `data/items.txt`, `data/multihit.txt`, `data/abilities.txt`, `data/moveflags.txt`, `data/restricted.txt`, `data/movetags.txt`, `data/tagpoints.txt`, `data/accuracy.txt` | Raw extracts from pokemondb.net (`/move/all`, `/pokedex/all`, `/item/all`, `/ability`) plus hand-added multipliers and move flags |
| `data/build_data.py` | Rebuilds `data.js` from the raw extracts: `python3 data/build_data.py` |

## Publish on GitHub Pages

1. Create an empty repo on GitHub, e.g. `roguemon-move-calculator`.
2. From this folder:
   ```sh
   git init -b main
   git add .
   git commit -m "Roguemon Move Calculator"
   git remote add origin https://github.com/<you>/roguemon-move-calculator.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save.
4. After a minute the site is live at `https://<you>.github.io/roguemon-move-calculator/`.

The URL remembers your loadout (e.g. `#mon=Pikachu&item=Magnet&moves=Thunderbolt|Iron Tail|...`), so
"Copy share link" gives a link to the exact setup.

## Tickets

Work items live in [`tickets/`](tickets/README.md).
