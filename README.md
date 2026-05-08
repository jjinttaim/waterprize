# NEON DRIFT

A stylish twin-stick neon shooter. One HTML file, no dependencies, runs anywhere.

> Geometry-Wars-flavored arcade survival with glow, particles, screen shake, combo multipliers, and a synthesized chiptune SFX engine — all in pure `<canvas>` + JS.

![neon drift](https://img.shields.io/badge/build-canvas%20only-00f0ff) ![](https://img.shields.io/badge/deps-zero-ff2bd6)

## Play

Just open `index.html` in any modern browser, or visit the GitHub Pages URL once enabled.

## Controls

| Key            | Action       |
| -------------- | ------------ |
| `WASD` / arrows| move         |
| Mouse          | aim          |
| Click / hold   | fire         |
| `Space`        | dash (i-frames) |
| `P`            | pause        |

## Features

- **Twin-stick** movement + aim
- **4 enemy archetypes** — chaser (diamond), shooter (hex), splitter (triangle), dasher (square)
- **Combo multiplier** that decays — chain kills for big scores
- **Dash** with i-frames and cooldown ring
- **Shield pickups** drop from kills (5% chance)
- **Wave system** — composition scales with wave number
- **Synth SFX** via Web Audio (no asset files)
- **Visuals** — neon glow, motion-blur trail, screen shake, scanlines, vignette, animated grid
- **Persistent high score** in `localStorage`

## Stack

Vanilla `<canvas>` 2D context. No frameworks, no build, no assets — single HTML file.

## Deploy on GitHub Pages

1. Settings → Pages → Source: `Deploy from a branch`.
2. Branch: this branch (`claude/new-game-project-OF1BJ`) or `main`, folder: `/ (root)`.
3. Save → wait 1–2 minutes → live at `https://<user>.github.io/<repo>/`.
