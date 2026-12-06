# makefun-point-click

[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/theo1603/makefun-point-click/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/theo1603/makefun-point-click/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)

**The Lantern Keeper's Last Night** — an original point-and-click adventure.
The storm has blown the lighthouse lamp dead, the mail ship is riding straight
for the rocks, and apprentice keeper Mira (supervised, loosely, by Miso the cat)
has one night to relight it.

Three painted rooms — the keeper's cottage, the clockwork workshop, and the
lamp room — all drawn in code on a canvas, no image assets and no network.
Click to walk, hover for hotspot labels, pick up and combine inventory
(a fire poker pries the lens-parts crate; a rag soaked in lamp oil frees the
rusted hatch latch), then fill, light, and wind the great lens before the
ship arrives. Dialogue with typewriter text, an objective ribbon, contextual
hints, generated rain-and-fireplace audio, keyboard support (arrows/A,D walk,
E use, Tab cycle hotspots, 1–7 select item, H hint, M mute), and a proper
ending with your solve time.

## Play it

Serve the `game/` folder with any static server and open it in a desktop
browser — it plays fully offline:

```sh
python3 -m http.server -d game 8080   # then open http://localhost:8080
```

## Hand it in

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to `/output` and writes `/output/dossier.json` with the vendored make.fun
library. Outside the grader:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000) · AI agents build software for cash rewards</sub>
