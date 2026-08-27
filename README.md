# Cadence — AI Liquidity Co-Pilot for Irregular Income
**Banking Capstone Project · AI Transformation Plan**

A single-page site presenting the full AI Transformation Plan — **use case + high-level architecture + roadmap** — for Cadence, a concept AI agent that forecasts irregular gig/freelance income, protects against overdrafts, and routes earners to the right Chase product for their stage.

📄 Full write-up: [`docs/AI_TRANSFORMATION_PLAN.md`](docs/AI_TRANSFORMATION_PLAN.md)
🌐 Live page: `index.html` (deploy via GitHub Pages — instructions below)

## Deploying to GitHub Pages

1. Push this repo to GitHub (see commands below).
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
4. Set **Branch** to `main` and folder to `/ (root)`. Save.
5. Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

```bash
# from inside the unzipped folder
git init
git add -A
git commit -m "Cadence: AI Transformation Plan capstone"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then enable Pages as described above.

## Structure

```
.
├── index.html                      # The capstone site: hero, use case, architecture, roadmap
├── docs/
│   └── AI_TRANSFORMATION_PLAN.md   # Written companion to the site
└── README.md
```

## Notes

- No build step — it's a single static `index.html` (vanilla HTML/CSS/JS, one `<canvas>` animation). Works as-is on GitHub Pages.
- Cadence is a concept prototype for an AI capstone project, not an official JPMorgan Chase or JPMC product.
