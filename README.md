# Curling Clash

A complete, original curling game in one static HTML file — built for the
make.fun bounty "Make the best curling game". It plays offline in a desktop
browser: open `game/index.html` in Chrome. No build step, no network requests,
no libraries.

## The game

A full match on a top-down sheet: hack, hog lines, back line and the house,
with both teams' stones, a brush trail while sweeping, and the end, hammer
and score always on screen.

- **4 ends, 6 stones per team per end**, alternating throws, hammer to the
  team that loses an end, proper counting-stone scoring and blank ends.
- **Real curl physics** — the stone bends toward its turn as it slows, more
  late in the slide, exactly where shot-making gets interesting.
- **Sweeping** — hold S while your stone slides: it carries farther and
  holds a straighter line, with a visible brush trail and broom.
- **Guards, draws and take-outs** all work: elastic stone collisions with
  spin transfer, hog-line rule, out-of-play removal.
- **Aim guide** — the dotted line is simulated with the same physics the
  stone will obey, turn included, so weight and line are honest.
- **AI rival** that reads the house: draws to the button, guards a lead,
  and plays take-outs on your counting stone. Or **2-player hot-seat**.
- Generated WebAudio sound (delivery, stone clacks, sweeping), M to mute.

## Controls

| Input | Action |
|---|---|
| Mouse | Aim |
| A / D (or ←/→) | Set the turn (curl direction) |
| Hold SPACE / mouse, release | Charge weight, deliver |
| Hold S (or mouse) while sliding | Sweep |
| M | Mute |

Weight guide on the scoreboard marks guard, draw and take-out pace.

## Layout

- `game/index.html` — the whole game (canvas, physics, AI, sound)
- `main.ts` — Node 22 entry: copies `game/` + `screenshots/` to the output
  directory and writes `dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `screenshots/` — real renders of the game (aim, sweep, house, title)

Run the entry locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

## License

MIT — see `LICENSE`.

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/jimmyyet133-hub/curling-clash/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/jimmyyet133-hub/curling-clash/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
