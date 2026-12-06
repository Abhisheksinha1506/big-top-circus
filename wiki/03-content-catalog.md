# Content Catalog

Everything below is recovered from `dvddata/Circus/` path strings —
presence of an asset implies an implemented feature, but tuning,
objectives, and rules are not recoverable.

## Playable characters (4)

| Character | Act variants found |
|---|---|
| Clown | HumanCannon, Juggling, TightRope, Trampoline, TugoWar |
| Lee | HumanCannon, Juggling, TightRope, Trampoline |
| Suzi | HumanCannon, Juggling, TightRope, Trampoline, TugoWar |
| Tod | HumanCannon, Juggling, TightRope, Trampoline |

## Acts (10)

Elephant, Fire Ring, Human Cannon, Juggling, Panda, Rope (tightrope),
Seal, Trampoline, Tug-of-War, Turtle. Each act has its own
`Config/<act>.conf`, `Layouts/HUD/hud_<act>.arc`, and
`Layouts/HTP/htp_<act>.arc` how-to-play panel — strong evidence each
was a distinct minigame with bespoke UI.

## Animals (6)

ElephantObstacleAnimal, FireRingTiger, Panda (+ PandaPlayerPanda),
Seal, TugoWarSlon (tug-of-war "slon"/lion), Turtle.

## Scenes (4)

Paris, NewYork, Backyard, Warehouse — likely venue/backdrop variants
for the same acts, matching the "big top" touring-circus framing.

## UI surfaces (51 layouts)

Three main menus, per-act HUD + HTP pairs (with `_nb` no-banner
variants for animal acts), elephant "steps" HUD, end-game screen,
loading screen, and a `3_2_1_go` countdown layout — indicating a
"3, 2, 1, go!" act-start ritual.
