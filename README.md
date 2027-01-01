# Ambient

A fullscreen visual for a second monitor: a quiet, slow animation on a dark screen, with one barely visible control in the top-left corner.

**Live:** https://jacoblbagent.github.io/ambient/
**Local:** http://localhost:5282/

## Use

Open the page on the monitor, press `F` (or pick Fullscreen from the menu) to fill the screen. The chrome hides itself after a few seconds of no mouse movement; move the pointer to bring it back.

The small button in the top-left corner opens a popover that switches the animation:

- **Ripples** — slow concentric rings on dark water (default)
- **Aurora** section:
  - **Aurora** — vertical rays rising from a bright green hem, fading into violet starry sky, steady drift
  - **Aurora Rose** — slow magenta drift, violet sky
  - **Aurora Ember** — warm amber rays over rust
  - **Aurora Ice** — thin pale cyan curtains, nearly still
  - **Aurora Storm** — fast violet curtains over cold blue
- **Caustics** section:
  - **Caustics** — thin wavering light filaments, cool blue-teal
  - **Caustics Amber** — gold filaments over dark umber
  - **Caustics Jade** — green filaments, tighter weave
  - **Caustics Dusk** — slow violet-magenta filaments
  - **Caustics Tide** — coarse, slow swell of blue filaments
- **Bloom** section:
  - **Bloom** — luminous blue-teal ink plumes with violet depth
  - **Bloom Rose** — slow magenta ink with a pale rose rim
  - **Bloom Ember** — amber ink over rust
  - **Bloom Jade** — green ink, tight swirl
- **Mist** section:
  - **Mist** — warm light shafts fanning through drifting fog
  - **Mist Dusk** — slow violet haze, light from the left
  - **Mist Dawn** — low rose-gold sun inside the frame
  - **Mist Sea** — quick cool-blue sea fog
- **Plankton** — slow drifting points of bioluminescence

The choice is stored in `localStorage`. `prefers-reduced-motion` holds a single still frame instead of animating.

The popover opens and closes instantly, with no animation.

## Performance

Single file, no dependencies, one WebGL fragment shader. The canvas renders below device resolution and adjusts its render scale between 0.35x and 1x based on measured frame time, so it stays smooth on weak GPUs and on large displays. The context requests `low-power`.

## Run

```bash
python3 -m http.server 5282 --bind 127.0.0.1
```

Served in the Hermes web UI by `scripts/project-start-scripts/start-ambient.sh` (tailnet :5282).
