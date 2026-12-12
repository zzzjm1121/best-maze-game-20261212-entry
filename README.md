[![Competition](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/competitions/best-maze-game-20261212-1200)
[![Rank](https://make.fun/badge/best-maze-game-20261212-1200/zzzjm1121/best-maze-game-20261212-entry/rank.svg)](https://make.fun/competitions/best-maze-game-20261212-1200)
[![Reward](https://make.fun/badge/best-maze-game-20261212-1200/zzzjm1121/best-maze-game-20261212-entry/reward.svg)](https://make.fun/competitions/best-maze-game-20261212-1200)

# Lantern Labyrinth

A seeded maze game for make.fun's "Make the best maze game" bounty. Every
seed grows a different labyrinth; your lantern only lights so far, and the
exit gate stays barred until you have found every golden key.

## How to play

- Move with the arrow keys or WASD, the on-screen touch pad, or by swiping
  on the maze. Movement is smooth and you slide along walls.
- Collect **every golden key** to open the exit gate, then step into the
  glowing EXIT. Keys are placed a real detour from spawn, never next to it.
- **Torches** widen your lantern's light. The **compass** unlocks a minimap
  (toggle with `M`) that fills in as you explore.
- **Gems** are worth 100 points each and love hiding in dead ends.
- From level 2, blue **wisps** hunt you through the maze with real BFS
  pathfinding. They are slower than you, but they never get lost. A touch
  costs one of your three hearts and banishes that wisp to its lair.
- Each level is scored against a true par: the shortest route from the
  start through every key to the gate, computed exactly. Beat par time and
  par moves for a three-star escape.
- Levels keep growing: bigger mazes, up to three keys, up to four faster
  wisps. Finishing a level restores one heart.

Controls: `F` lantern fog on/off · `M` minimap · `P` pause · `R` restart
level · `N` new random maze · `Enter` start / next level. Optional synth
sound effects live behind the Sound button (off by default).

## How it works

- Mazes are carved with a recursive backtracker driven by a seeded PRNG
  (mulberry32), then "braided": some dead ends are knocked through so
  there is rarely one forced route and wisp chases stay interesting.
- The exit is the farthest cell from the start by BFS distance; keys, the
  compass, torches, gems and wisp lairs are all placed by BFS distance
  bands, so every level is solvable by construction.
- Same seed, same labyrinth: append `?seed=1234` to the URL to replay or
  share a maze. `?shot=start|play|end&seed=1` stages the screenshot scenes.
- One self-contained `game/index.html` — no libraries, no network, no
  external assets. Canvas rendering with a following camera, explored-tile
  memory under the fog, and a hand-drawn lantern keeper.

## Run it

```sh
node serve.ts        # serves game/ at http://localhost:8080
node main.ts         # hands the entry in: copies game/ + screenshots/ to
                     # /output (or $MAKEFUN_OUTPUT_DIR) with dossier.json
```

Requires Node 22+ for the two scripts; the game itself runs in any modern
browser, including straight from the file.

## Notes

- Screenshots in `screenshots/` are real frames of the game, staged with
  `?shot=start|play|end&seed=1` in headless Chromium — the play frame walks
  the true BFS route toward the first key, so it shows a genuine mid-level
  state (fog, minimap, a wisp at the edge of the light).
- Changelog: v1 — seeded braided mazes, lantern fog with explored-tile
  memory, key-barred exit gate, torches, compass minimap, gems, wisp
  hunters, exact par scoring with stars, touch pad + swipe, optional
  synth sound, best-score persistence.
