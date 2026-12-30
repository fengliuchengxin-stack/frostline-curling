# Frostline — Curling strategy, carved into the ice

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/fengliuchengxin-stack/frostline-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/fengliuchengxin-stack/frostline-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

A complete, single-file curling game with satisfying stone physics, tactical draws and takeouts, and a softly lit top-down sheet. Play offline in desktop Chrome against Aurora AI or challenge a friend on the same screen.

## How to play

Start a match, choose your side and delivery. Each team throws four stones in each of four ends. The closest stone to the button scores; additional stones from that team score when they are closer than the opposing team's best stone. Hammer changes hands according to the end result.

## Controls

- **Aim and throw:** drag back from the stone at the hack, then release. Drag farther for more weight. The dotted line previews curl and direction.
- **Spin:** select left curl, straight, or right curl before delivery.
- **Sweep:** hold the sweep button or **Space** while a stone is moving. Sweeping reduces friction and curl and leaves a visible brush trail.
- **Pause/resume:** click **Pause**, or press **P** / **Escape**.
- **Continue an end:** click the ice after the score is announced.
- **Restart / sound:** use the panel buttons to restart or mute generated WebAudio effects.
- **Modes:** play Aurora AI at Club, Pro, or Champion difficulty, or select local two-player mode. The delivery controls work with a mouse or trackpad.

## Features

- Top-down curling sheet, nested house rings, hog and back lines, ice pebble texture, stone shadows, and polished team handles.
- Drag-to-deliver trajectory preview, three spin settings, sweep physics, and visible bristle/mist trail.
- Friction, spin curl, elastic collisions, takeouts, and out-of-bounds removal.
- Four ends, four stones per side, closest-to-centre scoring, and alternating hammer.
- AI opponent with three difficulty levels and tactical draws, guards, and takeouts; local two-player mode.
- Title/start screen, final match screen, pause/restart, and generated slide, collision, sweep, and score sounds with mute.
- Entire game is one self-contained HTML file with no network requests or external assets.

## File layout

```text
game/index.html   Complete offline game
main.ts           Node 22 packaging script
README.md         Project overview and controls
LICENSE           MIT license
screenshots/      Four 1280x960 JPEG screenshots (01.jpg is the cover)
vendor/           makefun-game.ts, copied verbatim from the official make.fun kit
```

Run the packager from this directory with `node main.ts`. It copies `game/` and `screenshots/` to `/output` and writes `/output/dossier.json` with the vendored make.fun library. Outside the grader's container, `MAKEFUN_OUTPUT_DIR=out node main.ts` writes to `out/` instead.
