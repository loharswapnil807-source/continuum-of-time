# The Continuum of Time

> **Swiss heritage. Indian spirit.** A cinematic, scroll-driven exploration of mechanical watchmaking.

[![Verify and build](https://github.com/loharswapnil807-source/continuum-of-time/actions/workflows/site.yml/badge.svg)](https://github.com/loharswapnil807-source/continuum-of-time/actions/workflows/site.yml)
[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://loharswapnil807-source.github.io/continuum-of-time/)
[![Three.js](https://img.shields.io/badge/Three.js-3D%20Watch-2b2b2b?logo=three.js&logoColor=white)](package.json)
[![Vite](https://img.shields.io/badge/Vite-Build-646cff?logo=vite&logoColor=white)](vite.config.js)

<p align="center">
  <img src="docs/readme/hero.jpg" alt="The Continuum of Time opening scene with procedural 3D watch" width="900">
</p>

<p align="center">
  <img src="docs/readme/mechanics.jpg" alt="Exploded view of the procedural watch movement" width="420">
  <img src="docs/readme/timeline.jpg" alt="Keyboard-accessible horology timeline" width="420">
</p>

<details>
<summary><b>Watch the real scroll choreography (GIF)</b></summary>

<p align="center">
  <img src="docs/readme/preview.gif" alt="Scroll-driven watch disassembly and reassembly" width="900">
</p>

</details>

A research-led exploration of Swiss watchmaking heritage, India's mechanical legacy (HMT), and the contemporary Indian brand [Argos Watches](https://www.argoswatch.in/). Inspired by the immersive experience architecture of [Edolus](https://edolus.com), with an original visual design and a procedural 3D watch built locally in Three.js.

**[Explore the live experience](https://loharswapnil807-source.github.io/continuum-of-time/)**

## The experience

- An aperture-style opening sequence with loading progress and a skip control.
- A locally generated Three.js watch: steel bracelet, applied indices, sunburst dial, crown, hands, jewel bearings, gears, winding rotor, and case.
- A pinned scroll sequence that separates the crystal, bezel, hands, dial, movement, case, and caseback, pauses in an exploded view, and reassembles them. Scrolling backwards reverses the sequence.
- An explicit disassemble/reassemble control, also usable without scrolling.
- Keyboard-accessible historical timeline tabs.
- Swiss history, HMT's Indian legacy, and Argos's contemporary story with source references.
- Official outbound Argos collection links; the experience itself does not process payments.
- Opt-in synthesized mechanical ticking. No audio plays until the visitor enables it.
- Responsive navigation, a focus-managed mobile menu, skip link, reduced-motion support, and a locally drawn CSS fallback when WebGL is unavailable.
- Off-screen rendering suspension, lower mobile pixel density, mobile frame limiting, and a code-split 3D engine.
- Locally hosted fonts and imagery; no external network request is needed to explore the site.

## Run locally

Requires **Node.js 20.19+ or 22.12+**.

```sh
npm ci
npm run dev
```

The development server prints its local URL. Create and preview a production build with:

```sh
npm run build
npm run preview
```

## Project structure

```text
index.html                 Semantic content and archival references
src/main.js                Loading, navigation, timeline, scroll orchestration
src/story.js               Historical milestones and scroll choreography
src/watch-model.js         Original procedural watch geometry
src/watch-scene.js         Rendering, lighting, and viewport lifecycle
src/ambience.js            User-initiated Web Audio synthesis
src/style.css              Responsive editorial design
src/watch-fallback.css     Non-WebGL watch illustration
public/images/credits.json Image sources and ownership
public/fonts/              Locally hosted, SIL OFL licensed fonts
tests/experience.spec.js   Browser-level behavior verification
docs/readme/               README screenshots and real capture GIF
```

The 3D watch is a conceptual illustration, not a replica of a commercial Argos model or a manufacturing diagram. Historical Swiss watchmaking is presented as context, not a claim that Argos watches are Swiss Made. Argos describes Indian design and assembly with selected globally sourced components. The founding year is attributed to external reporting; the website does not assert an unverified full founder list.

## Verification

```sh
npx playwright install chromium
npm run build
npm test
```

The Playwright browser suite checks opening behavior, reversible scroll choreography, timeline keyboard interaction, manual assembly control, mobile navigation and layout, product links, and reduced-motion/non-WebGL fallbacks.

## Deployment

`npm run build` creates `dist/`, suitable for any static host. Vite uses relative asset paths, so the output can also be served under a repository subpath (for example `/Watch/`) if you deploy to a custom Pages site.

The GitHub Actions workflow **Verify and build** (`.github/workflows/site.yml`) runs the browser checks and publishes a build artifact on pushes and pull requests to `main`. To deploy to GitHub Pages, set the repository's Pages source to **GitHub Actions** and run the workflow; the live site is currently at `https://loharswapnil807-source.github.io/continuum-of-time/`.

## Research and credits

- [Federation of the Swiss Watch Industry — Our history](https://www.fhs.swiss/eng/who-we-are/fhhistory)
- [Federation of the Swiss Watch Industry — Swiss Made](https://fhs.swiss/eng/swiss-made)
- [HMT Watches](https://www.hmtwatches.in/)
- [Argos Watches — About](https://www.argoswatch.in/pages/about-us)
- [Argos Watches — FAQs](https://www.argoswatch.in/pages/faqs)
- [Argos — Indian watchmaking editorial](https://www.argoswatch.in/blogs/news/why-india-was-once-the-worlds-largest-timepiece-consumer)
- [Inc42 — Argos company profile](https://inc42.com/company/argos-watches/)
- [Edolus — Immersive UX reference](https://edolus.com)

Argos product photography, names, and trademarks belong to Argos Watches. The alpine image is illustrative and sourced from Unsplash. Exact image URLs are recorded in `public/images/credits.json`. All watch geometry and dial textures in this project are generated locally.

## License

Released under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).

---

Built by [Swapnil Lohar](https://github.com/loharswapnil807-source) · [More projects](https://github.com/loharswapnil807-source?tab=repositories)
