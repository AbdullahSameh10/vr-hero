# NEXT GEN — Virtual Reality hero

A single hero section rebuilt from the Figma frame `VR Marketing Web Design (Community)`, node `30-763`.

## Run it
Open `index.html` directly, or serve the folder with any static server. No build step, no external requests: fonts and artwork are local.

## How it is put together
- `index.html` — nav, headline, paragraph, button.
- `styles.css` — everything is sized in `rem` where `1rem = 10px` at the design width of 1395px (`html { font-size: calc(100vw / 139.5) }`), so the whole composition scales proportionally with the viewport. Below 820px it switches to a stacked layout with a scrim.
- `assets/hero-bg.jpg` — the frame's own artwork at 2x (glow, grid, the man, the headset logo), with the type removed.
- `assets/fonts/` — Poppins 300/400/500/600/700, self-hosted.

## Notes
- The artwork is a 2x export so the hero stays sharp on retina displays.
- The nav links are placeholders (`href="#"`).
