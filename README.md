# 🌈 Aurora Vale — Open World

[![make.fun bounty](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Haodandan123/aurora-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Haodandan123/aurora-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

An entry for the [make.fun](https://make.fun) bounty
**[Make the best open world game](https://make.fun/bounty/best-open-world-game-20261224-0000)**
(`best-open-world-game-20261224-0000`).

A complete, original open-world micro-adventure in **one static HTML file**.
No build step, no network, no assets: every building, tree, wave and sound is
generated in code (Canvas 2D + WebAudio). Open `game/index.html` in any
desktop browser — it works fully offline.

## The world

A hand-laid-out valley (3600 × 2600) you can cross on foot or by car:

- **Aurora town** — plaza with fountain, market stalls, town hall with festival
  lanterns, smoking chimneys, glowing windows at dusk
- **9 named landmarks** — Emberlight Lighthouse (rotating beam), Gullwing
  Harbor, Sunpetal Market, Vale Central Station (with train), Shrine of First
  Snow (ring the bell!), Honeywind Farm & windmill, Starfall Observatory,
  Moonpearl Beach, Aurora Town Hall
- Coast, river, lake, snow-capped mountains, pine forests, golden farm fields
- **12 named NPCs** who wander their neighbourhoods and chat (press **E**)
- A drivable little red runabout, parked cars, day/night cycle with sunset,
  stars and aurora ribbons, passing rain showers, drifting petals/fireflies

## Quests (a 5-chapter chain)

1. **A Parcel for the Light** — fetch Mayor Wren's parcel, deliver it to the lighthouse
2. **Star Shards of the Vale** — collect 5 glowing shards scattered valley-wide
3. **The 6:10 to the Capital** — reach Vale Central Station
4. **A Wish at First Snow** — ring the shrine bell
5. **Lantern Festival** — return home for the finale, then free-roam

Coins, a live quest card with target distance, a pink dotted route in the
world **and** on the minimap, plus a compass arrow keep you oriented.

## Controls

| Input | Action |
|---|---|
| WASD / Arrow keys | Walk · drive (W/S throttle, A/D steer) |
| Shift | Run |
| E | Talk to NPC · get in/out of car · ring shrine bell · inspect landmark |
| Mouse click | Set a custom waypoint (gold route) |
| N | Route to current quest target |
| M | Toggle sound (synthesized chimes, bell, engine) |

## Design highlights

- **Screenshot-first composition**: quest HUD, labelled minimap with roads /
  landmarks / route, compass, status chips — the whole game state reads at a glance
- Depth-sorted rendering, soft shadows, gradient roofs, animated water,
  lighthouse beam, market awnings, chimney smoke, cherry-blossom drift
- Deterministic seeded world — identical layout on every run
- `?scene=town|drive|quest|landmark` URL presets jump to showcase moments
  (used for the screenshots in `screenshots/`)

## Build / verify

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts   # Node 22+
```

`main.ts` validates the game is fully offline, copies `game/` and
`screenshots/` into the output directory and writes `dossier.json` with the
vendored make.fun library (`vendor/makefun-game.ts`, copied unchanged from
the competition kit), as the bounty requires. Then open
`out/game/index.html` (or `game/index.html` directly) in a browser.

Repository layout: `main.ts` (hand-in program), `game/index.html` (the whole
game), `screenshots/` (4 JPEG renders, first by name is the cover),
`vendor/makefun-game.ts` (kit library, unchanged), `LICENSE` (MIT).

## License

MIT — see `LICENSE`. All names, places and art are original.
