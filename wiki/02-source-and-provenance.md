# Source & Provenance

## Archive contents

The `Big-Top-Circus.zip` contains five generated analysis documents
(about 220 KB total) under `Documentation/`. No executable, disc
image, or `.rpf` payload survives in this zip.

## Recovered package structure

String analysis of `Big_Top_Circus/BTC0.2.2380.rpf` recovered 214
file paths. The top-level layout:

- `dvddata/Circus/Animals/` — ElephantObstacleAnimal, FireRingTiger,
  Panda(+PlayerPanda), Seal, TugoWarSlon, Turtle
- `dvddata/Circus/Announcers/` — Backyard, Paris announcers
- `dvddata/Circus/CameraPaths/` — Path_01..04 `.C4DL` cinematic paths
- `dvddata/Circus/Characters/` — Clown, Lee, Suzi, Tod × act variants
- `dvddata/Circus/Config/` — per-act `.conf` files + ButtonsEnumeration
- `dvddata/Circus/Layouts/` — 51 UI layouts (main menus, HUDs,
  how-to-play panels, end game, loading screen)
- `dvddata/Circus/Scenes/` — Backyard, NewYork, Paris, Warehouse `.brres`

## Engine strings

The package references NW4R-era Wii middleware strings, consistent
with a GameCube/Wii-era build. SVN provenance strings indicate an
internal development tree; exact revision identifiers are preserved
in the source docx files.

## Version history

Two older `.wad` prototype builds are referenced by the documentation
but are corrupted and unreadable. `BTC0.2.2380` is the only build with
recovered structure.

## Confidence

Title, developer, build number, and asset tree: **high** (directly
quoted in generated docs). Gameplay rules, level layout, unlock
order: **unknown** — they live inside `.brres`/`.C4DL` binaries that
were catalogued but not decoded.
