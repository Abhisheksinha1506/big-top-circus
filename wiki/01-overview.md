# Big Top Circus — Overview

**Big Top Circus** is an unreleased Wii circus party/minigame title by
Frontline Studios and Tradewest Games, archived by Hidden Palace as
build **0.2.2380** (~April 2009). It is the sibling project of
*Anaglyph 3D* — the same circus content rendered in stereoscopic 3D.

This page summarizes what the surviving documentation establishes and
what remains unknown. The original `.rpf` package is not in this
archive; all structural detail comes from recovered file-path strings
and generated analysis documents.

## Provenance

- Publisher/developer names, build number, and date come from the
  generated `Documentation/*.docx` files in the source zip.
- Asset paths come from `dvddata/Circus/...` strings recovered from
  the build reference `Big_Top_Circus/BTC0.2.2380.rpf`.
- Hidden Palace catalog metadata identifies the archive entry.

## The game at a glance

A party-style circus show: players perform a sequence of acts in front
of a crowd, and each act is scored. Four playable characters —
**Clown, Lee, Suzi, and Tod** — each have act-specific variants
(`Characters/<name>/<Act>.brres`). Ten acts are catalogued, four
scenes (Paris, New York, Backyard, Warehouse) provide backdrops, and a
full UI layout set (51 `.arc` layouts) covers menus, HUDs, how-to-play
panels, and an end-game screen.

## What this fan remake does

The browser remake in `game/` implements a representative slice of
the documented design: character select (all four recovered
characters, each with a distinct perk), five acts chosen from the
recovered ten (juggling, tightrope, human cannon, tug-of-war, fire
ring), crowd-meter scoring per act, and an overall show rating.
