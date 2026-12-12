# Big Top Circus

![Concept art: Under a striped big top a human cannonball soars past a tightrope walker and a ring of fire.](docs/concept-art.svg)

A fan-made browser tribute to **Big Top Circus**, the unreleased Wii
circus party game by Frontline Studios / Tradewest Games (build
0.2.2380, ~April 2009). This project recreates the documented
concept — a touring circus show of skill acts judged by a crowd — as
an original browser game. It is not affiliated with the original
developers and contains no original code or assets.

## Overview

Big Top Circus survives only as documentation: five generated analysis
documents quoting 214 recovered file paths from the `BTC0.2.2380.rpf`
package. Those paths reveal four playable characters (Clown, Lee,
Suzi, Tod), ten acts (juggling, tightrope, human cannon, trampoline,
fire ring, elephant, seal, tug-of-war, panda, turtle), four scenes
(Paris, New York, Backyard, Warehouse), per-act configs, and 51 UI
layouts including per-act HUDs, how-to-play panels, and a 3-2-1-GO
countdown.

This remake implements the show-flow that evidence implies: pick a
performer, run five acts, let the crowd judge each one, and earn an
overall show rating. Every mechanic is an original interpretation —
the original binaries were catalogued but never decoded.

## Features

- **Four playable characters** — Clown, Lee, Suzi, and Tod, each with
  a distinct perk (wider juggle window, cannon power, tug-of-war pull,
  tightrope stability).
- **Five skill acts** — Juggling (timed tosses), Tightrope
  (balance against gusts), Human Cannon (angle and power ballistics),
  Tug of War (alternating mashing against an AI pull), and Fire Ring
  (jump timing through flaming hoops).
- **Crowd judging** — a live crowd meter per act plus a final show
  rating: SHOWSTOPPER, CROWD FAVORITE, POLITE APPLAUSE, or BOMBED.
- **Headless-testable sim** — the entire game logic lives in a pure
  JavaScript simulation core with no DOM dependencies.
- **Zero dependencies** — plain HTML5 canvas and vanilla JS; no build
  step, no frameworks, no network calls.

## How to play / controls

Open `game/index.html` directly in any modern browser — no server
required. Alternatively serve the `game/` folder with any static file
server.

| Screen | Controls |
|---|---|
| Character select | ←/→ or A/D to choose, SPACE to start |
| Juggling | SPACE to toss each falling ball |
| Tightrope | ←/→ to counterbalance gusts |
| Human cannon | ←/→ adjust angle, hold SPACE to charge, release to fire |
| Tug of war | alternate ← and → rapidly |
| Fire ring | SPACE to jump through each ring |
| End of show | R or SPACE to return to character select |

## Getting started

1. Clone or download this repository.
2. Open `game/index.html` in a browser, or run
   `python3 -m http.server` inside `game/` and visit
   `http://localhost:8000`.
3. Choose a performer and start the show.

To verify the simulation without a browser:

```
node game/tests/smoke.js
```

To lint all JavaScript:

```
for f in game/js/*.js game/tests/*.js; do node --check "$f"; done
```

## Game content

The show consists of five acts in a fixed order:

1. **Juggling** — 30 seconds of cascade juggling; SPACE tosses balls
   as they fall toward the catch line.
2. **Tightrope** — 40 seconds balancing along a rope while random
   gusts push the performer off-line; three falls end the act early.
3. **Human cannon** — three attempts to land a human projectile on a
   target by adjusting angle and charge power.
4. **Tug of war** — 30 seconds of alternating ←/→ mashing to pull the
   rope meter past the AI team's side.
5. **Fire ring** — five flaming hoops; jump (SPACE) through each one
   as it crosses the performer.

Each act's raw score is normalized against a par value into a 0–100
crowd meter. The final rating compares the total to the sum of pars.
The five acts were selected from the ten catalogued in the recovered
asset tree; the omitted acts are listed in `TODO.md`.

## Project structure

```
game/            Playable browser game (static site)
  index.html     Entry point
  css/style.css  Page styling
  js/data.js     Characters, acts, tunables
  js/sim.js      Pure simulation core (GF_SIM.step)
  js/render.js   Canvas renderer (GF_RENDER)
  js/game.js     Input handling and main loop
  tests/smoke.js Headless Node smoke test
wiki/            Documentation wiki (open wiki/index.html)
  01-overview.md … 05-faq.md
docs/            Build plan, playtest notes, known issues
TITLE.txt        Canonical game title
DESCRIPTION.txt  One-line repo description
TOPICS.txt       GitHub topics
LICENSE          MIT license
TODO.md          Future work
BUILD_COMMANDS.txt  Lint/smoke commands used by the build gate
```

## Roadmap / known issues

See `docs/KNOWN_ISSUES.md` and `TODO.md`. Highlights: only five of the
ten catalogued acts are implemented, character perks are invented
stand-ins for unrecoverable tuning, and there is no save persistence.

## Background / history

Big Top Circus was in development at Frontline Studios for the
Nintendo Wii alongside its stereoscopic sibling Anaglyph 3D (processed
separately in this project). The build analyzed here is 0.2.2380 from
around April 2009. Two older `.wad` prototypes are referenced but
corrupted; the package itself is absent from this archive, so all
structural facts come from recovered path strings. See
`wiki/02-source-and-provenance.md` for the full provenance.

## Credits

- Fan remake, wiki, and documentation: game-factory contributors.
- Source research: Hidden Palace archive records and the generated
  `Documentation/*.docx` analysis files in the source zip.
- Original game concept and assets: Frontline Studios / Tradewest
  Games (unreleased; not affiliated with this project).

## Disclaimer / no affiliation

This is an unofficial fan project created for documentation and
educational purposes. It is not affiliated with, endorsed by, or
connected to Frontline Studios, Tradewest Games, Nintendo, or Hidden
Palace. All code, art, and text in `game/` and `wiki/` are original
works. No original game code, assets, or binaries are distributed.

## License

MIT — see `LICENSE`.
