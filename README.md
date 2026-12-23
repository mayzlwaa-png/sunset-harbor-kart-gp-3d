# Sunset Harbor Kart GP — 3D

A true-3D kart racer (Three.js r170, inlined) on a golden-hour harbor
circuit. Single-file, offline: open `game/index.html` in a desktop browser
(double-click works, `file://` included) and press **Enter**. No CDN, no
network requests, no external assets — every texture is canvas-painted and
all sound is WebAudio-synthesized.

## The race

- 8 karts on a starting grid, you start last in the wine-red kart, against
  7 named rubber-banded AI rivals.
- 3 laps: harbor sweep, lighthouse point, hairpin, waterfront straights,
  with dynamic shadows, sea glitter, a rotating lighthouse beam, cranes,
  containers and sailboats.
- Item crates grant Turbo boost, Bubble shield, or Slick drop (Space to
  use). Boost pads, Shift-drift mini-turbo, off-road slowdown, kart bumps,
  boost flames, drift smoke, speed-sensitive FOV.
- Live position, lap counter, timer and best lap, standings, minimap,
  speedometer, item slot; chequered finish with confetti and a full results
  table.

## Controls

WASD / arrow keys drive and steer (A left, D right), Shift drift,
Space item, mouse hold + move steers, P/Esc pause, R restart, M mute,
Enter start.

## Layout

- `game/index.html` — the whole game in one file (Three.js + game code)
- `screenshots/` — 4 real renders, 1280×720 JPG
- `main.ts` + `vendor/makefun-game.ts` — make.fun dossier entry (Node 22)

MIT licensed (see `LICENSE`). Three.js is © Three.js Authors, MIT.
