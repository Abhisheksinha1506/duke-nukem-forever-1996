# Duke Nukem Forever (1996) — Tribute

![Concept art: Side-scrolling mayhem: the hero leaps between jungle girders, shotgun blazing at a robot walker and turret.](docs/concept-art.svg)

## Overview

Before Duke Nukem Forever became the famous 3D first-person
shooter, it began life as a 2D side-scrolling run-and-gun
platformer in 1996. The preservation group x0r_jmp released four
dated builds from that era — 100896 (September 10), 102196,
102496, and 110896 — together with roughly 186 level maps, sprite
archives, animation data, sound archives, and the period's
development tools including the EDDUKE map editor and SETD. The
executables are DOS and 16-bit Windows binaries, patched to run
under DOSBox Staging and OTVDM on modern systems, and the earliest
build preserves a full set of internal D4*.TXT design notes covering
story, weapons, vehicles, goodies, HUD, interface, sound,
environments, and four planned episodes.

This project is a fan tribute that rebuilds the side-scrolling
loop as an original, self-contained HTML5 platformer. The original
game data is not distributed; every mechanic, enemy, and level
below is invented around the documented evidence.

## Features

- **Three episodes** — jungle road, fortress, and nukem hq, each
  ending at a glowing EXIT door; completing all three wins the game.
- **Run-and-gun platforming** — run, jump across platforms, and
  shoot in eight directions with the mouse.
- **Three weapons** — pistol (unlimited), shotgun (five-pellet
  spread), and chaingun, cycled with Q.
- **Duke-style defense** — armor absorbs damage before health,
  shown as separate HP and armor bars.
- **Three enemy types** — walkers and heavies that patrol and
  chase, plus turrets that fire aimed three-round bursts when the
  player enters range.
- **Pickups** — medkits, armor, and ammo dropped by enemies and
  placed through the levels.
- **Fall damage** — dropping below the world costs health and
  returns you to the episode start.
- **Score and kill tracking** — points persist across episodes.

## How to Play / Controls

- **A/D or arrow keys** — move left/right
- **SPACE, W, or arrow up** — jump
- **Mouse** — aim (faint aim line shows firing direction)
- **Left click or J** — fire
- **Q** — cycle weapons
- **ENTER** — start or restart

## Getting Started

Open `game/index.html` in a modern browser — no build step, no
dependencies, no network access. The simulation core is DOM-free:
`node game/tests/smoke.js` runs the full 14-check suite including
movement, jumping, shooting, a complete three-episode winning run,
and a lethal death path.

## Game Content

Episode 1 (the jungle road) teaches movement and shooting with
walkers and one turret. Episode 2 (the fortress) adds heavies and
denser turret coverage across taller platforms. Episode 3 (nukem
hq) combines everything across the longest level. Turrets sit on
pillars and platforms — some require a jump shot, rewarding the
platforming the genre demands. Weapon ammo is limited for the
shotgun and chaingun, so pickups matter on the longer episodes.

## Project Structure

```
game/
  index.html        — canvas shell
  js/data.js        — player, weapons, enemies, 3 episode layouts
  js/sim.js         — headless sim: physics, combat, AI, pickups
  js/render.js      — parallax side-scroller renderer + HUD
  js/game.js        — input, menus
  tests/smoke.js    — 14-check headless suite
docs/               — build plan, known issues, playtest notes
wiki/               — design documentation pages
```

## Roadmap / Known Issues

Known gaps: the original is a DOS/Win16 sprite game — this tribute
uses canvas vector art. Vehicles (the D4VEHICL.TXT design note),
the full four-episode plan, and the HUD/interface specs survive
only as filenames and are not reproduced. Level layouts are
invented; only the episode count and map naming conventions are
evidenced. Future work could add a fourth episode, drivable
vehicles, destructible consoles (the CONSOLES.Z00 archive hints at
them), and the D4GOODYS pickup variety.

## Background

Duke Nukem Forever's 1996 side-scroller incarnation is one of the
most fascinating what-ifs in Duke Nukem history — the franchise's
mascot reimagined as a platformer years before the 3D shooter that
shipped. The preserved builds, tools, and design notes make this
release a rare complete snapshot of a game's pre-pivot state.

## Credits

Fan tribute created by the game-factory pipeline. Duke Nukem,
Duke Nukem Forever, and all related marks remain the property of
their respective owners. No original assets are distributed.

## Disclaimer

This is an unofficial fan-made tribute for preservation and
educational purposes. It is not affiliated with 3D Realms or its
licensees. All trademarks belong to their owners.

## License

MIT License — see LICENSE.
