# button-and-brush-curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/Diamondpeter/button-and-brush-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/Diamondpeter/button-and-brush-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

**Button & Brush — Aurora Curling Club.** A complete top-down curling game in one static page:
four ends against an AI skip, six stones each per end. Drag back and release to deliver with a
live curl prediction, pick your turn (in-turn, straight, out-turn) so the stone bends late, and
sweep with Space or the mouse to polish the ice ahead of it — less friction, straighter line, a
visible brush trail. Real rules are in: elastic stone collisions, hog-line removal, the free
guard zone, hammer passing to the team scored against, blank ends, and an extra end if tied.
The AI skip calls draws, guards and takeouts at three difficulties, and every sound (stone clack,
brush, scoring chime) is synthesised in the browser. No network requests, no libraries.

## Run it

```sh
python3 -m http.server 8080 --directory game
# then open http://localhost:8080
```

Handing the entry in (copies `game/` and `screenshots/` to the output and writes the dossier):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=h68hpwev&utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
