# Starline Weaver

Connect-the-dots constellation game. Click the glowing gold star, then keep
connecting pulsing stars in order to redraw 10 real constellations
(Cassiopeia, Lyra, Ursa Major, Orion, Cygnus, Corona Borealis, Scorpius,
Aquila, Pegasus, Leo) before the 90-second clock runs out.

Made for Micro Jam 072 (Theme: Constellations, Prerequisite: Connect the
Dots). Single-file HTML5 canvas game — open `index.html` to play. No build
step, no dependencies, no external assets; art is canvas, sound is WebAudio
synth, all in one file.

![Cover](cover.png)

## How to play
- Click / tap the **pulsing gold star**, then each next star in order. The
  dashed line hints the shape; decoy stars and out-of-order stars break your
  combo and cost **3 seconds**.
- Each star scores **10 × combo** (combo grows to ×9). Finishing a
  constellation: **+100**, a leftover-time bonus, and **+12 seconds**.
- Chimes climb a pentatonic scale as your combo grows — you can hear a good
  streak.

## Controls
- **Mouse / touch** — click or tap stars (hovering the next star makes it swell)
- **Arrow keys / WASD + Enter or Space** — move the cursor ring and click
- **P / Esc** — pause · **M** — mute · **?** button — help overlay

## Features
- Nebula clouds, twinkling two-tone starfield, shooting stars, glowing moon,
  hill silhouette, travelling sparkles along woven lines, particle bursts,
  click ripples, floating score text, screen-shake on mistakes
- HUD pills with pop feedback, draining time bar (pulses red under 10s with
  countdown ticks), per-constellation progress bar, best score in
  `localStorage` (mute preference saved too)
- Synthesized sound with echo: combo chimes, wrong-star buzz, completion
  arpeggio, end jingle
- Responsive / HiDPI canvas (progress survives resize), keyboard play,
  ARIA labels + polite live announcements, `prefers-reduced-motion` respected

## Files
- `index.html` — the whole game
- `starline-weaver.zip` — itch.io upload
- `cover.png` — cover art
- `shot1.png`, `shot2.png` — screenshots

![Screenshot 1](shot1.png)
![Screenshot 2](shot2.png)
