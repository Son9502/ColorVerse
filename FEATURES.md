# ColorVerse: everything it does

The full feature list (the [README](README.md) has the highlights).

## Features

- **Welcome + guided tour**: first-visit welcome and a spotlight tour of the controls, replayable from the `?` panel; on touch screens the tour and help describe taps and pinches instead of keys
- **Dimension selector**: switch between dimensional views (3-D in v1; 1-D/2-D planned)
- **RGB ↔ HSL toggle**: animated cross-fade between color spaces on the 3-D object
- **3-D Cube & Sphere**: both shapes support RGB and HSL
- **128 nested layers**: navigate with `[` / `]`, the layer slider and its − / + buttons, or type a layer number
- **Layer preview**: typing a layer number shows a translucent, enlarged preview of that layer before you commit with `Enter` (or Done on a phone)
- **Face snapping**: press `1`–`6` to snap to a face/axis with eased quaternion rotation
- **Physics-based rotation**: mouse drag and arrow keys with velocity and friction
- **Color picking**: click any point on the object to read its color via raycasting
- **Color harmonies**: complementary, split-complementary, triadic, tetradic, double-complementary, analogous, tints, shades, tones, and saturate. Double-click any swatch to make it the selected color
- **Search / details panel**: shows Color Search until a color is picked, then the color details card; `← Search`, `Esc`, or clicking empty canvas goes back
- **Color search**: fuzzy autocomplete (Levenshtein distance) over ~3,200 named colors; clicking the empty box shows your last 10 searches
- **Mini orientation viewport**: a small axis-gizmo object (bottom-right) that mirrors rotation, highlights the picked color's direction, and fades out when idle
- **Progressive loading**: textures generate in a Web Worker with a progress bar and ETA
- **Phones and accessibility** (v1.7): a one-column phone layout, a landscape layout with the hole, swatches and map side by side, touch play (tap, drag, pinch), keyboard play (Tab, arrows, Enter) and color names for every swatch
- **Color Golf** (v1.1+): get from a tee color to a target color in as few strokes as possible. Harmony rows are clubs (the Driver, Woods and Hybrids share one Long shots row in golf), a putter row nudges, and par comes from a solver that knows the best route. Sand, water and black-hole hazards, wind, yardage (OKLab distance × 1000), a live score card, a Monochrome switch (gray swatches, You and Target in color), and the 3-D shape as a map with a ball, flag, trail and hazard footprints
  - **17 courses**: five themed courses from Beginner to Expert (Prism Point, Ember Dunes, Verdant Pines, Cobalt Bay, Royal Indigo), then a v1.8 expansion pack of seven, each built around one gimmick: portals (Violet Vortex), mirrors (Silverglass Greens), club bans (Caddie Strike), turning wind (Saffron Whirlwind), a spinning roulette swatch (Scarlet Roulette), hex-digit flips (Hexflip Hollow) and survival (The Obsidian Gauntlet: go over par and the run ends), plus five **Monochrome** courses behind the Monochrome switch: built like the first five but with holes of their own, with the swatches and map in gray, so each shot is judged by its lightness (Ash Point, Cinder Dunes, Slate Pines, Graphite Bay, Royal Onyx)
  - **Daily hole** with streaks and a leaderboard, a **weekly Gauntlet** (nine survival holes, new each Monday, with its own board) and endless **practice**; with the Monochrome switch on, the daily hole and the Gauntlet are their own (different holes, streaks and boards)
  - **Rounds resume** (v1.8.7): a course round in progress is saved after every stroke, so a reload, a dropped connection or a closed tab picks it up again (Resume or Start over on the course card); courses and practice can be restarted mid-round
  - **Accounts** (v1.6, Firebase): scores saved across devices, courses unlocked in a chain by scoring well, server-checked rounds (the server replays every stroke), nicknames and top-10 leaderboards
  - A first-time walk-through of the golf screen and the first hole, and highlighted words that explain each gimmick

## Built so far

- [x] RGB and HSL texture generation for cube and sphere
- [x] 128-layer navigation with keyboard and text input
- [x] GPU cross-fade between adjacent layers (`layerFade` shader)
- [x] Animated RGB ↔ HSL switching
- [x] Web Worker texture pipeline with extremes-first preloading and neighbor prefetch
- [x] Two-tier LRU caching (WorkerCache → TextureCache) via per-shape `TextureRegistry`
- [x] Shared WebGL renderer/camera singleton
- [x] Base class hierarchy for Main / Mini / Preview objects
- [x] Color picking via raycasting
- [x] Color harmony panel (all harmony types)
- [x] Fuzzy color search over named-colors CSV
- [x] Mini orientation viewport
- [x] Layer preview
- [x] Public deployment on GitHub Pages
- [x] First-visit welcome + spotlight tour; tidied controls layout
- [x] HSL / RGB sliders in the color details card (follow the HSL toggle)
- [x] Saturate harmony row (raises saturation; makes any color reachable from any other)
- [x] Listener and render-loop cleanup when switching shapes
- [x] In-app help popover (`?` button) listing controls and tools
- [x] 1-D/2-D options marked "Coming soon" (development moved to the `feature/1d-2d` branch)

## Controls (3-D mode)

| Input | Action |
|-------|--------|
| Mouse drag | Rotate object |
| Arrow keys | Rotate object |
| Scroll wheel | Zoom |
| `[` / `]` | Previous / next layer |
| Type a number in **Layer** + `Enter` | Preview, then jump to that layer (`Esc` cancels) |
| `1`–`6` | Snap to face / axis |
| Click | Pick color |
| Double-click | Reset rotation and zoom |
| `Esc` | Close the help panel → cancel the text box you're in → back to Color Search (first that applies) |
| `?` button (top-left of canvas) | Show all controls and tools |

On a touch screen:

| Gesture | Action |
|---------|--------|
| Drag (one finger) | Rotate object |
| Pinch | Zoom |
| Tap | Pick color (or play a swatch in Color Golf; a click does the same on a computer) |
| Layer slider, − / + | Step through the layers |
| Type a layer, then Done | Jump to that layer |
