# Sheet Happens — Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/guixuanzhuang-netizen/sheet-happens-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/guixuanzhuang-netizen/sheet-happens-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete curling match in one self-contained `game/index.html` (canvas,
no libraries, no network): you (red) against the CPU (blue) over 3 ends,
4 stones each per end, proper house scoring — only the side with the stone
closest to the button scores, one point per stone closer than the
opponent's best.

## How to play

- **Drag** right from the hack to set direction and power (a dotted preview
  shows the predicted path, curl included), **release** to throw.
- **Q / E** or the Curl buttons set the spin; the stone curls more as it
  slows down, just like real ice.
- **Hold Space**, hold the Sweep button, or scrub the mouse to sweep:
  friction drops and the stone stretches farther, but the sweep-energy
  meter drains, so timing matters.
- Stones collide with real momentum exchange — draws, raises and takeouts
  all work. Stones that sail past the back line are removed.
- The CPU draws to the button and takes out your best stone when it is
  sitting pretty; it sweeps its own light stones, too.
- WebAudio stone clicks and delivery whoosh, mutable, started on first
  interaction so nothing autoplays.

## Run it

- Play locally: `node serve.ts`, then open http://localhost:8080
  (or just open `game/index.html` in a browser).
- Hand-in build: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
  copies `game/` and `screenshots/` to the output directory and writes
  `dossier.json` via the vendored make.fun library.
- Screenshot scenes: `?shot=start|play|end&seed=1` (see `shots.json`).
