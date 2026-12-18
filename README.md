# Magnet Simulation

A magnet sandbox and maglev parkour game that runs in your browser, built with [p5.js](https://p5js.org/).

**Play it:** https://harryli1371.github.io/magnet-simulation/

## Features

- Bar magnets with live field lines that you can drag, rotate, pin and flip
- Electromagnets you can switch on and off
- Solid rails that magnets collide with (+ Rail)
- Gravity, physics and guide rails toggles
- A maglev train preset driven by a linear motor, on an endless track
- 15 parkour levels with best times
- An online leaderboard for each level

## Sandbox controls

| Action | Control |
| --- | --- |
| Move a magnet | Drag it |
| Rotate | Drag the yellow handle (physics off), or ← → |
| Change strength | ↑ ↓, or the + and − buttons |
| Flip poles | F |
| Pin in place | L |
| Electromagnet power | E |
| Copy / paste | Ctrl+C, Ctrl+V (⌘ on a Mac) |
| Delete | Backspace |
| Physics on/off | P |
| Gravity on/off | G |
| Field lines | T |
| Hide the toolbar | H |

In the **Maglev Preset**, use ← → to drive, ↓ to brake and Space to boost.

## Parkour controls

| Action | Control |
| --- | --- |
| Drive | ← → or A D |
| Jump | ↑, W or Space (hold for a higher jump) |
| Brake | ↓ or S |
| Restart level | R |
| Field lines | T |
| Back to the level menu | Esc |

On touch screens, use the on-screen arrow and jump buttons.

## Leaderboard

Scores are stored by a small Cloudflare Worker with a KV namespace. Each player's best time per level is kept, and the top times are shown. No sign-in is needed. Times are reported by the browser, so treat the board as friendly competition.

## Running it yourself

The whole game is in `index.html`. Open it in a browser (an internet connection is needed to load p5.js).

To use your own leaderboard, deploy a Worker, bind a KV namespace named `SCORES`, and change `LB_API` in `index.html`.
