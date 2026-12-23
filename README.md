[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Saki434/dumpling-dash-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Saki434/dumpling-dash-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
# Dumpling Dash GP 🥟🏁

An original top-down kart racer that plays offline in a desktop browser.
Eight karts, three laps of the Steamer Circuit, one winner.

## Play

Open `game/index.html` in Chrome (or any current desktop browser) — no
server, no network, no build step.

- **Enter / click** — start the race
- **WASD / arrow keys** — drive
- **Shift** — drift; release after charging for a boost
- **Space / click** — use the item you are holding
- **P** pause · **R** restart · **M** mute

Drive through the golden **? boxes** to pick up an item:

- 🌶️ **Chili** — a burst of boost speed
- 🍲 **Soup** — drops a slippery puddle behind you
- 🛡️ **Steamer lid** — a shield that blocks one puddle

Grass is slow, curbs are fine, and the seven rival karts (Miso, Pepper,
Basil, Plum, Ginger, Sesame, Tofu) change lanes, drift, and use items too.
The HUD shows your position, lap, race time, speed, held item, the live
race order, and a minimap. Cross the checkered line first after 3 laps to
take the crown.

## Layout

- `game/index.html` — the whole game (canvas, physics, AI, sound) in one file
- `screenshots/` — real renders of the game running
- `main.ts` — Node 22+ entrypoint that copies `game/` and `screenshots/` to
  the output directory and writes `dossier.json` via `vendor/makefun-game.ts`
  (copied unchanged from the make.fun kit)

Run it with:

```sh
node main.ts
```

MIT licensed; all art is drawn in code, all sound is synthesized.
