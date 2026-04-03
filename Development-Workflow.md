# Development Workflow

---

## Local Development

```bash
cd brainmoove-react
npm run dev
```

The app runs at `http://localhost:5174` (or next available port).

| URL | Purpose |
|---|---|
| `http://localhost:5174/` | Main prototype |
| `http://localhost:5174/?section=children` | Start at a specific section |
| `http://localhost:5174/assets` | Asset Manager |

> **Note:** `localhost` cannot be used as a Framer embed URL — Framer's servers can't reach it. Use the Netlify URL for testing in Framer.

---

## Deploying

The project uses a **GitHub → Netlify auto-deploy** pipeline.

1. Make changes locally
2. Commit: `git add . && git commit -m "description"`
3. Push: `git push`
4. Netlify detects the push and rebuilds automatically (typically under 1 minute)
5. Changes are live at the Netlify URL — Framer picks them up on next page load

---

## Asset Manager

The Asset Manager at `/assets` allows replacing images without editing code.

### Image Slots

| Slot Key | Used In |
|---|---|
| `logo` | Banner, intro screen, Treatment Finder |
| `children-bg` | Programme Enfants background |
| `adults-bg` | Programme Adultes background |
| `seniors-bg` | Programme Seniors background |
| `interview-bg` | Video panel placeholder |

### How It Works

- Upload via the `/assets` page in local dev
- Images are saved to `public/uploads/`
- Slot→URL mapping is saved to `public/asset-config.json`
- **Commit and push** `public/uploads/` and `public/asset-config.json` to deploy to Netlify

---

## Fonts

- **Montserrat** — headings, buttons, labels, all UI text
- **Inter** — body/paragraph text only (`<p>` elements)

Both loaded from Google Fonts in `index.html`.
