# METRO RUSH: NEON ESCAPE

An original 3D endless runner built with **Three.js (WebGL)**, vanilla JS, Web Audio and localStorage.
Everything — the runner *Nova*, trains, obstacles, city, sounds and music — is generated procedurally in code.
No image, audio or model files are used.

## Play

Open `index.html` through any static web server (a `file://` double-click also works in most browsers):

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

Three.js r170 is loaded from a CDN (jsDelivr, with unpkg as fallback), so an internet connection is needed.
For fully offline use, drop `three.module.js` (r170, from `three/build/`) next to `index.html`; it is the last fallback.

## Static hosting

It is a single self-contained `index.html`: upload it to GitHub Pages, Netlify, Cloudflare Pages, S3, etc.

## Controls

| Action | Keys |
| --- | --- |
| Lane left / right | `←` `A` / `→` `D` |
| Jump | `↑` `W` `Space` |
| Slide | `↓` `S` |
| Pause / resume | `Esc` `P` |
| Restart after Game Over | `R` |
| How to Play | `H` |
| Confirm menu item | `Enter` (menus also navigate with ↑ ↓) |
| Skip tutorial | `K` or the on-screen button |

Touch: swipe left/right (lane), up (jump), down (slide). Portrait phones get a "rotate your device" screen.

## Features

* Interactive 6-step tutorial (real actions required; no damage while learning; skippable / replayable).
* Three districts — **Sunrise Central**, **Neon Market**, **Night Express** — that blend by distance and then cycle forever.
* Obstacles: low barriers, overhead gates, maintenance crates, energy barriers, stationary trains, moving trains.
* Power-ups: **Magnet**, **Shield** (absorbs one hit), **Jetpack** (flight with sky-coin trail, lands in an open lane), **Score ×2**.
* 3 hearts, invulnerability after a hit, Easy / Normal difficulty, best score / furthest run / lifetime coins in `localStorage`.
* Progressive speed (14 → 30 m/s on Normal; 12 → 22 on Easy), speed lines and FOV kick.

## How fairness is guaranteed

The generator builds obstacle rows on a fixed 22 m grid. Before anything is spawned, a dynamic-programming search
proves that a safe route exists, taking into account lane-change time, jump (≈0.9 s) and slide (≈0.75 s) recovery,
train zones and the current speed (+ margin). Patterns that fail the check are re-rolled. Moving trains are planned
on the row where they *meet* the player and get an empty sweep corridor. Coin trails are laid along the proven route.

## Code map (all in `index.html`)

1. UI/CSS · 2. core (renderer, geometry builder, textures, materials) · 3. Nova rig + animation ·
4. world (sky, districts, track, buildings, trains, background traffic) · 5. obstacles / generator / coins / pickups / particles ·
6. audio, game state, tutorial, collisions, power-ups, camera, main loop · 7. input & boot.
`window.__mr` exposes debug hooks used by the automated tests.
