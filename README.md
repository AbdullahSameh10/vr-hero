# NEXT GEN — Virtual Reality hero

A single hero section rebuilt from the Figma frame `VR Marketing Web Design (Community)`, node `30-763`.

Live: https://abdullahsameh10.github.io/vr-hero/

## Run it
Open `index.html` directly, or serve the folder with any static server. No build step and no external requests.

## How it is put together
- `index.html` — nav, headline, paragraph, button.
- `styles.css` — layout, type and artwork. Everything is sized in `rem` where `1rem = 10px` at the design width of 1395px (`html { font-size: calc(100vw / 139.5) }`), so the composition scales proportionally with the viewport. Below 820px it switches to a stacked layout with a scrim.
- The artwork (glow, grid, the man, the headset logo) and the Poppins webfonts are embedded in `styles.css` as data URIs, so the repo is three files and the page is a single request.

## Notes
- Nav links are placeholders (`href="#"`).
