# Quickstart — Architect Portfolio

## What you have

```
portfolio/
├── index.html          ← Public portfolio
├── admin.html          ← Editor (visit admin.html in your browser)
├── assets/
│   ├── Aditya_Badagandi_CV.pdf
│   └── docs/           ← Upload case studies here via admin
└── projects/           ← Optional subpages for individual projects
```

## Five-minute path to live

1. **Try it locally** — double-click `index.html`. You see the portfolio. Double-click `admin.html`. You see the editor.

2. **Edit your content** in `admin.html`. Click through the sections. Everything auto-saves to your browser.

3. **Click "⬇ Export site"** (top-right of admin). You get `portfolio-export.zip`.

4. **Drag the unzipped folder** onto [app.netlify.com/drop](https://app.netlify.com/drop). You get a live URL in 15 seconds.

5. **Put that URL** on your LinkedIn profile, CV header, and every job application.

## How to update later

Visit `yoursite.com/admin.html` → make changes → export → re-upload. Your old edits stay (they're stored in your browser).

## Design choices made for you

- **Voice:** factual, restrained. No "I build / I ship / I deliver."
- **Hero:** just name, degree, year, location. Aesthetic does the heavy lifting.
- **Stat band:** removed (felt like a pitch).
- **About:** short academic-style bio.
- **Writing section:** hidden by default. Adds itself when you publish your first post.
- **Live clock + grid background:** subtle "this person cares about details" signal.

## What's not here yet

The **"Ask my portfolio"** interactive RAG demo is a placeholder. It looks good as a section but doesn't function until you wire up a backend. That's Phase 2 — once you've shipped a real RAG project, we connect it as the centerpiece.

## Need a custom domain?

Buy `adityabadagandi.com` for ~€10/year at [namecheap.com](https://namecheap.com) or [porkbun.com](https://porkbun.com), then point it at Netlify in their domain settings panel.
