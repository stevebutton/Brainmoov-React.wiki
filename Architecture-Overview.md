# Architecture Overview

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 (Vite) |
| Styling | Tailwind CSS |
| Icons | Lucide React |
| Fonts | Montserrat, Inter (Google Fonts) |
| Hosting | Netlify (auto-deploy from GitHub) |
| Asset storage | `public/uploads/` committed to git |

---

## Canvas Size

The app renders at a fixed **1280 × 720px** (16:9). This is set in `src/index.css` on `#root`. There is no responsive layout — the app is designed exclusively for this canvas size for use as a Framer embed.

---

## Key Files

```
src/
  App.jsx                          — Root component, all navigation state
  main.jsx                         — Entry point, route detection (/, /assets, /treatment-finder)
  index.css                        — Global styles, animations, font assignments
  context/
    AssetContext.jsx               — Global asset URL provider (fetches asset-config.json)
  pages/
    AudienceSection.jsx            — Children / Adults / Seniors programme sections
    IntroPage.jsx                  — Opening screen
    AboutSection.jsx               — About landing
    AboutPhilosophySection.jsx
    AboutObjectivesSection.jsx
    AboutTeamSection.jsx
    AboutInfrastructureSection.jsx
    AboutHistorySection.jsx
    WhoDetailSection.jsx
    WhatDetailSection.jsx
    ProcessDetailSection.jsx
    AssetManager.jsx               — Image upload interface (/assets)
  components/
    Banner.jsx                     — Top navigation bar (100px, white)
    TreatmentFinder/               — Questionnaire + personalised journey carousel
    AboutPrototype.jsx             — "About this prototype" modal
  data/
    index.js                       — technicalServices data
public/
  asset-config.json                — Committed slot→URL mapping for images
  uploads/                         — Uploaded images (committed to git for Netlify)
```

---

## Navigation Model

Navigation state lives entirely in `App.jsx` (`currentView`). There is no URL router — sections are rendered by conditionally mounting components over the intro screen using CSS animations (`slideUpFromBottom`, `slideDownToBottom`, `dissolveIn/Out`).

External navigation (from Framer) uses either:
- `?section=<id>` URL param read on mount
- `postMessage` with `type: 'brainmoove:navigate'`

See [Framer Integration](Framer-Integration) for full protocol.

---

## Asset System

1. `AssetContext` fetches `/asset-config.json` on mount (cache-busted with timestamp)
2. Falls back to hardcoded defaults if the file is missing
3. All components read asset URLs via `useAssets()` hook — no hardcoded image URLs in components
4. The Asset Manager (`/assets`) writes to `asset-config.json` via a Vite dev-server middleware (local only; no-op on Netlify)
