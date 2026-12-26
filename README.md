# Aurora Isles — Open World Treasure Run

An original, complete open-world game that plays **offline in a desktop browser** from its own static files. No network requests, no downloads, no build step.

![Aurora Isles](screenshots/01-aurora-isles.png)

## Play

Open `game/index.html` in Chrome (double-click works), then press **START EXPLORING**.

A neon archipelago went viral overnight — and its 12 Aurora Shards scattered across a volcano, a crystal cave, a sky tower and a palm lagoon. Cross the whole world on foot or by hover-scooter, follow the golden route, meet the islanders, and light the Aurora Lighthouse before the festival ends.

## Controls

| Key | Action |
|---|---|
| WASD / Arrow keys | Move |
| Shift | Sprint (turbo on the scooter) |
| E | Ride / leave the hover-scooter |
| Mouse click | Set a route waypoint (dotted line) |
| M | World map |
| R | Restart the run |

## The world

- **8 named landmarks:** Sunrise Harbour ⚓, Neon Bay City 🌆, Crystal Cave 💎, Ember Volcano 🌋, Sky Tower 🗼, Palm Lagoon 🌴, Aurora Lighthouse 🔦, Old Windmill 🌾
- **A real route network:** golden roads link every landmark; the dotted quest route, compass arrow + distance, and live minimap always show where to go
- **A character with a task:** a 5-quest story arc — meet Maya the Mayor → collect 6 shards → collect all 12 → deliver them to the lighthouse → return to the harbour for the festival finale, timed and scored
- **Crossable on foot or by vehicle:** walk/sprint anywhere on land, or grab the hover-scooter (E) and turbo the roads; water is the natural boundary
- **Living world:** animated sea, aurora ribbons, smoking volcano, rotating windmill, sweeping lighthouse beam, bobbing shards, 4 named NPC islanders, ~900 trees, a procedurally built neon city, and sound effects via WebAudio

## Tech

Single self-contained HTML file (`game/index.html`, ~26 KB): Canvas 2D, vanilla JavaScript, zero dependencies, zero external requests. Deterministic screenshot poses are built in for capture: `game/index.html?shot=1` … `?shot=4` (city start / volcano shard hunt / scooter run to the lighthouse / world map).

## License

MIT — see `LICENSE`.

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) [![rank](https://make.fun/badge/best-open-world-game-20261224-0000/ferozajantan94-byte/-aurora-isles-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) [![reward](https://make.fun/badge/best-open-world-game-20261224-0000/ferozajantan94-byte/-aurora-isles-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
