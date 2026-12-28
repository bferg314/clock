# Clock

A minimal, self-hosted web clock with analog and digital modes. No frameworks, no external dependencies at runtime — just a small nginx container serving static assets.

Live at **<https://clock.tinyibex.com>**.

---

## Features

### Modes
- **Analog** — ten distinct SVG clock faces
- **Digital** — fourteen bundled fonts, no CDN required

### Analog styles

| Style | Description |
|-------|-------------|
| Classic | Cream face, Arabic numerals, filled hands, drop shadow |
| Minimal | No numerals, four dot markers, hairline hands (Bauhaus inspired) |
| Retro | Dark amber face, Roman numerals, CRT scanline overlay |
| Skeleton | Transparent face, outline hands, gear motif at center |
| Neon | Dark face, glowing cyan/magenta tubing, no numerals |
| Nautical | Dive watch — navy dial, count-up bezel, lume pips, sword hands |
| Deco | Art Deco glamour — black dial, gold sunburst rays, blade hands |
| Chalkboard | Wood-framed slate dial, hand-drawn chalk numerals and hands |
| Blueprint | Deep-blue drafting paper, cyan graph grid, monospace numerals, open outline hands |
| Mondrian | De Stijl white dial, thick black grid, primary-color blocks, bar hands |

### Digital fonts (all bundled, offline-capable)

| Font | Character |
|------|-----------|
| Orbitron | Tech / space |
| Share Tech Mono | Mono tech |
| VT323 | Retro pixel |
| Press Start 2P | 8-bit game |
| Audiowide | Sci-fi |
| Oxanium | Geometric tech |
| Chakra Petch | Angular |
| Syncopate | Bold minimal |
| Major Mono Display | Artistic mono |
| Space Mono | Typewriter |
| Roboto Mono | Neutral |
| Rajdhani | Geometric |
| Nova Mono | Elegant mono |
| Exo 2 | Modern |

### Style and font cycling
- **Random on load** — a new style or font is chosen randomly on each page visit
- **Timer** — cycles through all options sequentially on a configurable interval (default: 5 minutes)
- **Pinned** — lock to a specific style or font

Analog and digital cycle independently.

### Other settings
- **Size** — S (200 px), M (300 px), L (400 px), XL (550 px), Fill (`100vmin`, the default)
- **Timezone** — auto-detected from the browser; override with any IANA timezone (type to filter ~600 options)
- **12 / 24-hour format** — digital mode toggle
- All settings are persisted to `localStorage`

### Wall display / kiosk
- The settings button and mouse cursor hide after 3 seconds without input and come back when the pointer moves
- Press **F** or double-click the clock to toggle fullscreen; **Esc** closes the settings panel

### URL parameters
Settings can be set in the page URL, which is handy for a wall display or for running several screens with
different setups from one deployment. URL values apply to that page only and are never saved; changing a
setting in the panel replaces the URL value for that setting. Unrecognized values are ignored.

| Parameter | Values | Example |
|-----------|--------|---------|
| `mode` | `analog`, `digital` | `?mode=digital` |
| `style` | an analog style name, or `cycle` | `?style=nautical` |
| `font` | a digital font name, or `cycle` | `?font=share-tech-mono` |
| `size` | `small`, `medium`, `large`, `xl`, `fill` | `?size=xl` |
| `tz` | an IANA timezone, or `auto` | `?tz=Europe/London` |
| `hour12` | `1` / `0` (also `true` / `false`) | `?hour12=1` |

Style and font names ignore case, spaces and dashes. Combine parameters with `&`:
`http://clock.local/?mode=digital&font=vt323&tz=Asia/Tokyo`.

---

## Development

**Requirements:** Node.js 20.19+ or 22.12+ (Vite 8 requirement). `.nvmrc` pins Node 24, which is what CI and the Docker image build on.

```bash
npm install
npm run dev       # dev server at http://localhost:5173
npm run build     # production build → dist/
npm run preview   # preview the production build locally
npm test          # headless test suite (Vitest + jsdom)
```

Every pull request runs the test suite and a production build via [GitHub Actions](.github/workflows/ci.yml).

---

## Deployment

See [DOCKER.md](DOCKER.md) for full Docker, Compose, and GitHub Actions instructions.

Quick start with Docker Compose:

```bash
docker compose up -d
# open http://localhost:8080
```

---

## Tech stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Frontend | Vanilla JS + Vite | Single widget, no component lifecycle needed |
| Fonts | `@fontsource/*` npm packages | Bundled into the image — no CDN, fully offline |
| SVG clocks | Programmatic DOM | No libraries, precise control, ~60 fps via `requestAnimationFrame` |
| Server | nginx:stable-alpine | ~25 MB final image, zero Node.js at runtime |
| Container | Docker + Compose | Single-service, label-based Watchtower opt-in |
| Registry | ghcr.io | Free for public repos, integrated with `GITHUB_TOKEN` |
| CI | GitHub Actions | Builds `linux/amd64` + `linux/arm64` on tag push; the Vite build runs once natively, not once per architecture |
