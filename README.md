# ColorVerse

[![Deploy to GitHub Pages](https://github.com/Son9502/ColorVerse/actions/workflows/deploy.yml/badge.svg)](https://github.com/Son9502/ColorVerse/actions/workflows/deploy.yml)

**Color as a shape you can hold.** ColorVerse turns RGB and HSL into a 3-D cube or sphere
you rotate, peel apart layer by layer, and pick colors from, plus **Color Golf**, a game
about getting from one color to another in as few strokes as possible.

### ▶ [Try it: son9502.github.io/ColorVerse](https://son9502.github.io/ColorVerse/)

<!-- Screenshot: add docs/screenshot.png (the 3-D sphere with a color picked) and uncomment:
![ColorVerse: the HSL sphere with a color picked and its harmonies](docs/screenshot.png) -->

## Highlights

- **A color space you can explore in 3-D:** RGB and HSL as a cube or a sphere, 128 nested
  layers you step through (cross-faded on the GPU), click anywhere to pick a color.
- **Color tools:** harmonies (complementary, triadic, tints, shades…), fuzzy search over
  ~3,200 named colors, a mini orientation map.
- **Color Golf:** reach a target color in the fewest strokes, using harmonies as clubs.
  17 courses with hazards, wind and gimmicks, a par solver, a daily hole, a weekly
  Gauntlet, and server-checked leaderboards (the server replays every stroke).
- **Works on phones and with a keyboard:** touch play, a landscape layout, color names for
  every swatch.
- **Fast:** textures are generated off the main thread in a Web Worker, with two-level
  caching and progressive loading.

Everything it does: [FEATURES.md](FEATURES.md).

## How it works

The 3-D solid is **128 nested shells**, like an onion. Layer 0 is the outer surface
covering the full channel range (0–255); each layer inward trims a step off both ends, down
to a near-gray core at layer 127.

| Shape | RGB | HSL |
|-------|-----|-----|
| Cube | Each face plots two channels, the third fixed at that layer's min or max | 4 side faces each span 90° of hue × lightness; top and bottom are hue × saturation discs |
| Sphere | Surface direction (x, y, z) maps to (R, G, B) | Azimuth → hue, radius → saturation, height → lightness |

Architecture in [ARCHITECTURE.md](ARCHITECTURE.md); scope and plans in [MVP.md](MVP.md);
every change in [DEVLOG.md](DEVLOG.md).

## Tech stack

JavaScript (ES modules, no framework) · **Three.js** + custom **GLSL** shaders ·
**Web Workers** · **Vite** · **Firebase** (Auth, Firestore, Cloud Functions as the score
server) · GitHub Actions → GitHub Pages · a one-off Python scraper
(`resources/colorTable.py`) built the named-colors list

## Running it

```bash
npm install
npm run dev        # http://localhost:5173
```

| Command | What it does |
|---------|--------------|
| `npm run dev:unlocked` | Every course open, nothing sent to an account (test mode) |
| `npm run emulators` + `npm run dev:cloud` | Firebase emulators, so accounts and scores work without the real project |
| `npm run courses` · `daily` · `weekly` · `practice` | Regenerate Color Golf's courses, daily holes, weekly Gauntlets, practice pool |
| `npm run simulate -- report` | Simulated players: pass rates for every unlock by skill level |
| `npm run check:resume` | Check a saved round restores exactly at every stroke of every course |

**Deploying:** pushing to `main` deploys the site to GitHub Pages
([deploy.yml](.github/workflows/deploy.yml)). The score server, Firestore rules and indexes
deploy separately with `npm run deploy:cloud` (Firebase project `colorverse-9efa3`;
`npm run firebase -- login` first), whenever course holes change (the server
refuses rounds whose course version differs from its own). `npm run build && npm run
preview` tests the production build locally.

## Roadmap

Done through **v1.8.7** (3-D mode, Color Golf with accounts, phones and accessibility,
the expansion pack, resumable rounds). Next:

- **v2.0** 1-D and 2-D modes (a channel as a line; two channels as a square or circle)
- **v2.1** Color Golf on a 2-D map
- **v2.2** More 3-D shapes: HSL cylinder, HSV cone
- **v3.0** Perceptual color spaces (OKLab/OKLCH, CIELAB) and gamut views

Details and later ideas (a palette studio, image colors, a course editor) in
[MVP.md](MVP.md#roadmap-post-v1).
