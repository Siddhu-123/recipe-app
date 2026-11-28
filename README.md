<a id="readme-top"></a>

<div align="center">

<h1>Amma's Table — The Living Telugu Recipe Catalog</h1>

<p><b>A static, searchable gallery of 24 Telugu family recipe posters with an interactive step-by-step cook mode.</b><br/>
Browse recipes in Telugu or English. No build step, no framework and no backend.</p>

<p>
  <a href="https://siddhu-123.github.io/recipe-app/"><b>Live gallery</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&amp;logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&amp;logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&amp;logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/GitHub_Pages-22272E?logo=githubpages&amp;logoColor=white" alt="GitHub Pages" />
  <img src="https://img.shields.io/badge/status-active-brightgreen" alt="Status: active" />
  <img src="https://img.shields.io/badge/license-MIT-brightgreen" alt="License: MIT" />
</p>

</div>

<p align="center"><img src="docs/screenshots/gallery.png" alt="Amma's Table recipe poster gallery" width="900" /></p>

## Highlights

- **No build step.** Plain HTML, CSS and JavaScript ES modules served as static files; the catalogue is a precompiled `assets/data/recipes.json`.
- **Multilingual discovery.** Typo-tolerant search uses Levenshtein distance over Telugu script, Romanized Telugu and English synonyms, plus natural-language craving queries such as "something sour with rice".
- **Cook mode built for the kitchen.** Full-screen steps, ingredient checklist, 1×/2×/4× servings scaler and a simmer timer with a synthesized bell.
- **Persistent presentation state.** Three lighting themes, starred recipes and the sound toggle live in `localStorage`; particles and sound respect reduced-motion settings and start muted.
- **Fast images.** WebP thumbnails and display images for the gallery, with original 1536×1024 PNG posters kept for download.

## Features

- 24 recipe entries loaded from a precompiled `assets/data/recipes.json`, with Telugu titles and English names.
- Typo-tolerant search using Levenshtein distance, with Telugu script, Romanized Telugu and English synonyms.
- Natural-language craving queries (for example "something sour with rice"), plus category, flavour and dietary filters.
- Full-screen cook mode with step navigation, ingredient checklist, 1x/2x/4x servings scaler and a simmer timer with a synthesized bell.
- Three lighting themes (Golden Hour, Midnight Kitchen, Festival of Lights) and starred recipes, both stored in `localStorage`.
- Recipe deep links through the URL hash, such as `#vankaya-kura`.
- "Spice Dabba" picker that suggests a dish at random.
- WebP thumbnails and display images for the gallery; original 1536×1024 PNG posters kept for download.
- Ambient canvas particles, 3D card tilt and browser-synthesized sound effects, muted by default.

<table>
  <tr>
    <td colspan="2" align="center"><b>Mobile layout</b><br/><img src="docs/screenshots/mobile.png" alt="Mobile view of Amma's Table" width="420" /></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
  A["recipes.json catalogue"] --> B["app.js state and rendering"]
  B --> C["Category ribbon and gallery"]
  B --> D["search.js fuzzy and craving engine"]
  D --> C
  C --> E["URL hash deep link"]
  C --> F["cook-mode.js overlay"]
  F --> G["Checklist, scaler and simmer timer"]
  H["localStorage themes and bookmarks"] --> B
  B --> I["magical-fx.js particles and Web Audio"]
```

`app.js` loads `recipes.json`, renders the category ribbon and catalogue, and keeps the active recipe in the URL hash. `search.js` builds a search haystack per recipe and scores queries with synonyms, fuzzy matching and craving terms. `cook-mode.js` drives the full-screen overlay, checklist, servings scaling and timer. `magical-fx.js` draws the ambient particles and synthesizes sound effects with the Web Audio API; `components.css` handles the card tilt and themed styling.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| 24-poster catalogue and recipe data | ✅ Done | `assets/data/recipes.json` holds one entry per poster |
| Search, filters and category ribbon | ✅ Done | Fuzzy matching and multilingual synonyms in `assets/js/search.js` |
| Cook mode, checklist and simmer timer | ✅ Done | `assets/js/cook-mode.js`, with keyboard navigation |
| Themes, bookmarks, particles and audio | ✅ Done | Preferences persist in `localStorage`; effects honor reduced motion |
| GitHub Pages deployment | ✅ Done | Push to `main` runs `.github/workflows/pages.yml` |
| Audit recipe text against the source recordings | 🚧 In progress | Existing README says the set has not been fully audited |
| Fix the two mismatched "Why you'll love" panels | ⏳ Planned | `tomato-dal` and `tomato-mixed-vegetable-curry` describe plantain dishes |
| Verify estimated quantities, timings and nutrition figures | ⏳ Planned | Some values are not stated in the recordings |

## Quick start

Prerequisites: a browser and any static file server. No install or build step is needed; the page fetches JSON with `fetch`, so serve the folder over HTTP rather than opening the file directly.

1. From the repository root, run `python3 -m http.server 4173` (or `npx serve .`).
2. Open http://localhost:4173 in a browser.
3. Select a poster from the gallery, or open a direct link such as http://localhost:4173/#vankaya-kura.
4. Publish by pushing to `main`; the Pages workflow uploads the repository root, so Pages must be set to Source: GitHub Actions.

<details>
<summary><b>Project structure</b></summary>

```text
recipe-app/
├── index.html                 # Accessible page shell and UI markup
├── assets/
│   ├── css/                   # Design tokens, themes and components
│   ├── js/                    # App state, search, effects and cook mode
│   ├── data/
│   │   ├── recipes.json       # Precompiled recipe catalogue
│   │   └── archive/           # Preserved raw poster prompt source
│   └── images/
│       ├── posters/           # Original PNG posters for download
│       └── webp/              # Display and thumbnail WebP images
├── docs/screenshots/          # Gallery and mobile screenshots
└── .github/workflows/         # GitHub Pages deployment workflow
```

</details>

## Configuration

- Themes, starred recipes and the sound toggle are stored in `localStorage` under `amma_theme`, `amma_bookmarks` and `amma_magic_sound`.
- The recipes come from spoken Telugu recordings, transcribed and turned into posters. Each poster marks web-based supplements that are not in the source recording.
- The recipe set has not been fully audited against the transcripts: two posters (`tomato-dal`, `tomato-mixed-vegetable-curry`) show a "Why you'll love" panel describing plantain dishes, and some quantities, timings and nutrition figures are estimates absent from the recordings.

## Tech stack

| Layer | Technology |
|---|---|
| Markup and styles | Plain HTML5 and CSS (three stylesheets), no framework or bundler |
| Logic | Vanilla JavaScript ES modules for the app, search, cook mode and visual effects |
| Effects | Web Audio API for procedurally generated sounds; canvas for ambient particles |
| Hosting | Static hosting through GitHub Pages; Google Fonts for display and Telugu text |

## License

Site code is released under the [MIT License](LICENSE). The recipes, recordings and poster artwork belong to the author's family and are shared for viewing only; they are not covered by the MIT licence, so ask before reusing them.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
