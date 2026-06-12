# Brač & Blue Lagoon — Poster Studio

A single-file, offline-capable HTML app for making a **1080×1080** promo poster for the
*Brač & Blue Lagoon* boat excursion. Open `index.html` in any browser — no install, no build step.

![preview](preview.png)

## Features
- **8 layout styles** — Classic, Corners, Split, Triptych, Showcase, Cascade, Portholes, Filmstrip.
- **Editable text** — title, script line, sub-line, badge, date, departure, photo captions, footer offer.
- **Editable colours** — title, script, sub-line, badge fill & text, captions, pills, icons, footer bar.
- **Swap any image** — background, main boat, and both excursion photos (your uploads stay in the browser).
- **Download PNG** — exports a pixel-exact 1080×1080 image, ready to post.

Default photos are embedded in the file, so it works fully offline (an internet connection is only
needed the first time, to load the web fonts).

## Use
1. Open `index.html`.
2. Pick a layout, edit text/colours, replace photos as needed.
3. Click **Download PNG**.

## Deploy to Vercel
The app is a single static `index.html` at the repo root — Vercel deploys it with **zero config**.

**Option A — from GitHub (recommended):** push this repo, then on [vercel.com](https://vercel.com)
→ *Add New… → Project* → import `izradaobj`. Leave Framework Preset as **Other**, Build Command
empty, Output Directory empty → **Deploy**. It goes live at `https://izradaobj.vercel.app`.

**Option B — Vercel CLI (deploy straight from this folder):**
```bash
npm i -g vercel
cd izradaobj
vercel        # preview deploy
vercel --prod # production deploy
```

## GitHub Pages
Also works on GitHub Pages — enable Pages (branch `main`, root) and the studio
will be live at `https://<user>.github.io/izradaobj/`.

---
Built with HTML + Canvas. Fonts: Hanken Grotesk & Sacramento (Google Fonts).
