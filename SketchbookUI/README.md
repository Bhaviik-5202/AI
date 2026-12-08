# Meng To Sketchbook

An interactive, standalone Singapore sketchbook landing page featuring realistic curved 3D page turns, a draggable optical brass loupe, subtle pointer-driven perspective tilt, and zoom controls — built with zero runtime dependencies using vanilla HTML, CSS, and JavaScript.

## Features

- **Curved 3D Page-Turn Physics**: Turning pages bend along an arc using an 18-strip nested CSS 3D mesh (`N = 18`) with spring physics, dynamic per-strip lighting, gutter shadows, and layered cast shadows.
- **Draggable Optical Loupe**: A `2.3x` brass-and-glass magnifier you can pick up and drag across any spread. It fades smoothly off the paper edges, nudges itself aside when a page turns beneath it, and can be toggled on or off from the toolbar (automatically hidden on coarse-pointer / touch devices).
- **Perspective Tilt & Zoom**: Subtle pointer-tracking 3D tilt (`±4.5°` X, `±7°` Y) alongside toolbar zoom controls (`90%`–`150%`) and double-click to reset to `100%`.
- **Opening Riffle Intro**: On desktop, the sketchbook opens with a quick motion-blurred riffle through the spreads before settling on *Marina Bay Skyline* (respects `prefers-reduced-motion`).
- **Multiple Ways to Navigate**: Drag or click the left/right page halves, use the side arrows, press `ArrowLeft` / `ArrowRight`, or jump directly to any spread from the **Plates** index.
- **Self-Contained Assets**: All artwork textures and fonts (`Instrument Serif` and `Newsreader`) are bundled locally with no external runtime CDN dependencies.

## Sketchbook Plates

| # | Title | Location | Asset |
| --- | --- | --- | --- |
| 01 | Marina Bay Sands | Bayfront | `marina-bay-sands.png` |
| 02 | Gardens by the Bay | Supertree Grove | `gardens-by-the-bay.png` |
| 03 | The Merlion | Merlion Park | `merlion.png` |
| 04 | Buddha Tooth Relic Temple | Chinatown | `buddha-tooth.png` |
| 05 | Joo Chiat Shophouses | Katong | `joo-chiat.png` |
| 06 | Lau Pa Sat | Raffles Quay | `lau-pa-sat.png` |
| 07 | Marina Bay Skyline | The Bay | `marina-bay-skyline.png` |
| 08 | Singapore River | Boat Quay | `singapore-river.png` |
| 09 | Botanic Gardens | Tanglin | `botanic-gardens.png` |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended) and `npm`

### Run Locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (by default `http://localhost:5173/`). You can also open:

- Standalone page directly: `http://localhost:5173/landing-pages/meng-to-sketchbook.html`
- SPA fallback route: `http://localhost:5173/landing-pages/meng-to-sketchbook-landing-page`

### Build & Preview

```bash
npm run build
npm run preview
```

`npm run build` outputs the production bundle to `dist/`.

## Controls & URL Parameters

### Interactions

| Input | Action |
| --- | --- |
| Drag or click left/right half of book | Turn to previous / next spread |
| Side `<` / `>` buttons or `ArrowLeft` / `ArrowRight` | Step to previous / next spread |
| Drag brass loupe | Inspect spread details at `2.3x` magnification |
| Toolbar `+` / `-` buttons | Zoom spread between `90%` and `150%` |
| Double-click stage | Reset zoom to `100%` |
| Toolbar magnifier button | Toggle the loupe on or off |
| Click any row in **Plates** | Jump to that spread and scroll back to the book |

### Query Parameters

When opening `/landing-pages/meng-to-sketchbook.html` directly, the following URL parameters are supported:

- `?nointro` — Skip the opening riffle animation and land directly on *Marina Bay Skyline*.
- `?shot=<0-8>` — Open immediately on a specific spread index (e.g., `?shot=0` for *Marina Bay Sands*) without running the intro animation.
- `?shot=<0-8>&t=<0..1>&dir=next|prev` — Render a spread mid-turn at progress `t` for inspection or screenshots.

## Project Structure

```text
.
├── index.html                                  # Full-viewport iframe shell
├── package.json                                # Vite scripts & dev dependency
├── public/
│   └── landing-pages/
│       ├── meng-to-sketchbook.html             # Standalone sketchbook page (HTML, CSS, JS)
│       └── meng-to-sketchbook/                 # Local spreads, textures, and WOFF2 fonts
│           ├── bg-wash.jpg
│           ├── bloom.png
│           ├── botany-left.png / botany-right.png
│           ├── divider.png
│           ├── instrument-serif.woff2 / instrument-serif-italic.woff2
│           ├── newsreader.woff2
│           └── *.png                           # 9 transparent sketchbook spread plates
├── LICENSE                                     # MIT License
├── ASSET-LICENSES.md                           # Image and texture license details
├── FONT-LICENSES.md                            # SIL Open Font License 1.1 for bundled fonts
└── THIRD_PARTY_NOTICES.md                      # Vite and font attributions
```

## Licenses

- **Code & Authored Assets**: Licensed under the [MIT License](LICENSE). See [ASSET-LICENSES.md](ASSET-LICENSES.md) for asset details.
- **Bundled Fonts**: `Instrument Serif` and `Newsreader` are licensed under the SIL Open Font License 1.1. See [FONT-LICENSES.md](FONT-LICENSES.md).
- **Third-Party Tools**: Built with [Vite](https://vite.dev/) (MIT). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
