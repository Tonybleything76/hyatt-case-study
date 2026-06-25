# The Hero's Journey — HuminLoop AI Case Study

An interactive, single-file HTML slide deck telling the story of how a global
hospitality leader turned a runaway enterprise AI rollout into a governed,
self-sustaining program its own people now run. Framed as a six-act hero's
journey.

**Live deck:** `index.html` — open in any browser, navigate with ← / → arrow keys.

## Contents

| File | Description |
|------|-------------|
| `index.html` | The deployable, self-contained deck (all fonts, logo, and scripts inlined). This is what gets served. |
| `preview.png` | 1200×630 Open Graph preview image (shows as the link card on LinkedIn, email, etc.). |
| `src/Hero's Journey.dc.html` | Editable source of the deck. |
| `src/assets/huminloop-logo.png` | Logo asset used by the source. |

## Deploying

This is a static site — `index.html` is the entry point.

### GitHub Pages (free, permanent URL)
1. Push this repo to GitHub (see below).
2. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`. Save.
4. Your deck will be live at `https://tonybleything76.github.io/hyatt-case-study/`.

The Open Graph tags in `index.html` reference `preview.png` so the link shows a
branded preview card when shared.

### Netlify (alternative)
Drag this folder onto https://app.netlify.com/drop for an instant URL.

## Pushing this repo (initial commit)

```bash
cd repo
git init
git add .
git commit -m "Initial commit: HuminLoop hero's journey case study"
git branch -M main
git remote add origin https://github.com/Tonybleything76/hyatt-case-study.git
git push -u origin main
```

---
© HuminLoop AI — Confidential. Do not distribute without permission.
