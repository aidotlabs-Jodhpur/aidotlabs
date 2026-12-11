# AI.LABS — Powered by RoboAI Hub

Static website for **AI.LABS** (Powered by RoboAI Hub), showcasing school AI & robotics labs, curriculum, student projects, lab packages, and an interactive demo booking flow.

## Pages

- **`index.html`** — Main landing page covering the hero showcase, featured projects carousel, learning transformation, AI lab ecosystem, student builds, lab packages (`#our-labs`), about section, RoboAI Hub & trusted institutions, and contact details (`#contact`).
- **`projects.html`** — Dedicated showcase of AI.LABS work and projects.
- **`student-work.html`** — Student-built AI, robotics, and computer vision projects.
- **`about.html`** — Mission, vision, founder story, and partner/trusted institutions.
- **`book-demo.html`** — Interactive multi-step demo booking form.

## Project Structure

```text
.
├── index.html
├── projects.html
├── student-work.html
├── about.html
├── book-demo.html
├── css/
│   ├── style.css
│   └── book-demo.css
├── js/
│   ├── script.js
│   └── book-demo.js
├── images/
├── google-apps-script/
│   └── Code.gs
├── GOOGLE_SHEETS_SETUP.md
├── package.json
└── .nojekyll
```

## Local Development

Run a local static server using the scripts in `package.json`:

```bash
npm start
# or
npm run dev
```

This runs `npx serve -s . -l 5500`. You can also open the folder in VS Code and use **Live Server** (preconfigured in `.vscode/settings.json`).

## Demo Booking Form Setup (Google Sheets)

The interactive form on `book-demo.html` connects to Google Sheets and email notifications via Google Apps Script (`google-apps-script/Code.gs`).

1. Follow the step-by-step instructions in [`GOOGLE_SHEETS_SETUP.md`](GOOGLE_SHEETS_SETUP.md).
2. Update `DEMO_CONFIG.APPS_SCRIPT_URL` in `js/book-demo.js` with your deployed Google Apps Script Web App URL.

## Deployment

This repository is a static HTML/CSS/JS site and includes `.nojekyll` for direct hosting on GitHub Pages.
