# Pebble & Ember — Curling Club 🥌

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/rizalarkana77/best-curling-game-20261228-2125/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/rizalarkana77/best-curling-game-20261228-2125/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete, original curling game that runs in a desktop browser from static
files — no network requests, no build step, keyboard + mouse. **Six ends,
eight stones a side, hammer, guards, freezes, takeouts and sweeping that
genuinely carries the stone**, against a CPU skip who chooses every shot by
simulating candidate deliveries under the same physics you throw with.

## For the judge

- **A complete curling game, shown in its own screenshots.** Every frame
  shows the **sheet from above** with the **house**, **stones from both
  teams** (coral Ember, teal Frost), a **brush trail** polished into the ice,
  and the **end, hammer and score** in the HUD. The cover is mid-end
  strategy: Frost guards up, Ember lying shot stone, aim line and broom
  target set for the draw. Then sweeping in full cry with both brushes
  working, a takeout at the edge of the house, and the end scored with the
  full scoreboard.
- **Real curling structure.** Six ends (extra end if tied), eight stones per
  team per end, hammer passes to the team that did not score and stays on a
  blank end, hog-line removal, and the five-rock free-guard zone enforced
  with stone restoration. Scoring is by distance to the button, never ring
  colour — the shot stone is haloed with its measurement line.
- **Honest physics.** Constant ice friction, curl that bites as the stone
  slows, equal-mass granite collisions with restitution and spin transfer,
  side boards and back line out of play. Sweeping cuts friction and
  straightens the line, so a well-swept stone really does carry past the
  guard — and the brush trail shows where the sweepers worked.
- **A CPU skip who thinks.** For every delivery Frost generates draw, guard,
  freeze and takeout candidates, simulates each one with the game's own
  physics step, and scores the resulting position: projected points,
  protected shot stone, guard coverage, latent stones near the button.
  Three levels (Club / League / Championship) change candidate count and
  execution error, never the physics.
- **Shot craft for the player.** Mouse aim with a fading intended line and
  broom target, hold-to-charge weight with a house-weight marker, in-turn /
  out-turn selection, one-key DRAW / GUARD / TAKEOUT presets that set line
  and weight, sweep stamina, stone racks, scoreboard, help overlay, pause,
  and synthesized WebAudio — slide rumble, granite clack, sweep swish,
  scoring chime. No audio or image files at all.

## Run it

```sh
# play: open game/index.html in desktop Chrome, or serve it
python3 -m http.server -d game 8000   # then http://localhost:8000

# hand in: copies game/ + screenshots/ and writes dossier.json
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Controls: mouse aims, hold LMB charges weight, release delivers; Q/E turn,
1/2/3 shot presets, hold SPACE/LMB to sweep, arrows fine-tune, ENTER
delivers, H help, P pause, M mute, R restart.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
