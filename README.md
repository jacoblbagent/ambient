# Ambient

A fullscreen visual for a second monitor: a quiet, slow animation on a dark screen, with one barely visible control in the top-left corner.

**Live:** https://jacoblbagent.github.io/ambient/
**Local:** http://localhost:5282/

## Use

Open the page on the monitor, press `F` (or pick Fullscreen from the menu) to fill the screen. The chrome hides itself after a few seconds of no mouse movement; move the pointer to bring it back.

The small button in the top-left corner opens a popover that switches the animation:

- **Ripples** — slow concentric rings on dark water (default)
- **Aurora** section:
  - **Aurora** — soft vertical rays hanging from a drifting band, steady teal
  - **Aurora Rose** — slow magenta drift, violet sky
  - **Aurora Ember** — warm amber rays over rust
  - **Aurora Ice** — thin pale cyan bands, nearly still
  - **Aurora Storm** — fast violet curtains over cold blue
- **Caustics** section:
  - **Caustics** — thin wavering light filaments, cool blue-teal
  - **Caustics Amber** — gold filaments over dark umber
  - **Caustics Jade** — green filaments, tighter weave
  - **Caustics Dusk** — slow violet-magenta filaments
  - **Caustics Tide** — coarse, slow swell of blue filaments
- **Mist** — warm light shafts fanning through drifting fog
- **Bloom** — luminous ink plumes spreading through water
- **Plankton** — slow drifting points of bioluminescence

The choice is stored in `localStorage`. `prefers-reduced-motion` holds a single still frame instead of animating, and opens/closes the menu without motion.

The popover is pulled out of the trigger like a drop of water: an SVG goo filter (`#goo`) fuses a blob and the trigger drop while an anime.js timeline (v4.5.0, vendored in `vendor/anime.umd.min.js`) stretches a tongue out to the card footprint, drains the source, inflates the blob into the card and cross-fades to the real menu. Closing runs the same liquid back into the button. Append `?slow=8` to slow the timeline down for frame-by-frame inspection.

## Performance

Single file, no dependencies, one WebGL fragment shader. The canvas renders below device resolution and adjusts its render scale between 0.35x and 1x based on measured frame time, so it stays smooth on weak GPUs and on large displays. The context requests `low-power`. The liquid menu animation is the only script dependency: anime.js v4 is vendored locally (`vendor/anime.umd.min.js`, MIT) and only runs during menu open/close; the goo filter is detached (`filter:none`) at rest.

## Run

```bash
python3 -m http.server 5282 --bind 127.0.0.1
```

Served in the Hermes web UI by `scripts/project-start-scripts/start-ambient.sh` (tailnet :5282).
