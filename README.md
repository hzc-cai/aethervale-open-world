[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/hzc-cai/aethervale-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/hzc-cai/aethervale-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Entered in make.fun's [Make the best open world game](https://make.fun/bounty/best-open-world-game-20261224-0000) bounty.

# Aethervale — An Open World in One File

A procedurally generated open-world exploration game that lives in a **single
`game/index.html`** (~83 KB). No assets, no images, no fonts, no libraries, no CDN —
every tree, wave, rooftop and sunset is drawn with code at runtime.
Just open the file in a browser and wander.

## The island

A seeded value-noise FBM heightfield, shaped by a radial falloff into one
continent, is classified by **elevation × moisture** into eight biomes:
deep sea, shallows, sandy coast, grassland, pine forest, desert, rocky
highlands and snowfields. Dirt paths stitch the landmarks together, so the
world reads as one connected place rather than scattered set pieces.

Five hand-built landmarks anchor exploration:

- **Emberbrook Village** — nine timber cottages with smoking chimneys, a well,
  a striped market stall, lantern posts and six named villagers to talk to
- **The Sunwatch Tower** — a stone watchtower with battlements, ivy and a
  pennant that ripples in the wind
- **Ruins of Old Vael** — broken marble columns, a fallen architrave and a
  still reflecting pool
- **Gullspire Light** — a striped lighthouse whose beam rotates through
  night and fog
- **Shrine of First Snow** — a vermilion gate, stone lanterns and a levitating
  sky-crystal in the high snow

## Systems

- **Living sky** — a 5-minute day/night cycle with dawn/dusk colour grading,
  sun-angle shadows that swing and lengthen, stars, fireflies, drifting cloud
  shadows, and windows/lanterns that glow after dark
- **Weather** — a clear → rain/fog → clear state machine: rain streaks and
  grey light, rolling fog banks, trees that sway harder in the wet
- **Wildlife** — deer, rabbits, foxes and mountain goats wander, graze and
  bolt when startled; birds cross the island trailing ground shadows
- **Quests & progression** — a 7-step quest chain (gather sky-crystals, meet
  the village, climb to the tower, loot chests, reach the lighthouse and the
  shrine), XP, levels, stamina, gold, discovery toasts and a golden objective
  marker with an off-screen edge arrow and distance readout
- **Collectibles** — 26 glowing sky-crystals and 18 treasure chests hidden
  near landmarks and lonely shores
- **HUD** — quest card with progress bar, clock + weather, counters, XP/stamina
  meters, compass, and a pre-rendered minimap with landmark and objective pins
- **Sound** — tiny WebAudio chimes for pickups, chests, discoveries and
  level-ups (synthesised, no audio files)

## Controls

| Input | Action |
|---|---|
| `W A S D` / arrow keys | Move |
| `Shift` | Sprint (uses stamina) |
| `E` | Talk · open chests |
| Mouse wheel | Zoom |
| `P` | Photo mode (hide UI) |
| `H` / `Esc` | Help panel |
| Touch | Virtual joystick + ACT button |

Deep water and the highest peaks block movement (axis-separated collision, so
you slide along shores and walls); shallows splash, sand and desert kick up
dust, and your lantern comes out at night.

## Technical notes

- **Deterministic world** — a mulberry32 seeded RNG + hash-based value noise
  means every player gets the same island, and the spawn is chosen for a
  scenic first frame (grassland with forest and water in view)
- **Renderer** — Canvas 2D with a y-sorted painter's algorithm for true depth
  (walk behind trees, houses and peaks), view-culling for ~1,900 scattered
  decorations, and a screen-space atmosphere pass (warmth, night grade, stars,
  additive light glows, rain, fog, vignette)
- **Performance** — biome grid and minimap are pre-rendered once; per-frame
  work is limited to visible cells/entities; device-pixel-ratio is capped
  for smooth frame rates on high-DPI screens
- **Structure** — the script is organised in numbered, commented sections
  (RNG/noise → world gen → scatter → state → palette → ground → entities →
  atmosphere → minimap → HUD/audio → input → interaction → simulation → boot),
  so the source outline reads as a guided tour

## Run it

Open `game/index.html` in any modern browser, or run `node serve.ts` and
visit http://localhost:8080. That's all — it works offline, with no build
step and no network requests.
