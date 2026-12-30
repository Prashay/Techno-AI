# Techno AI

A static, self-contained AI Engineering curriculum, reference manual reader, project guide, and interview preparation web app.

## Pages & Features

- `ai-interview.html` — AI Interview home hub
- `aii-curriculum.html` — Full AI Engineering curriculum
- `aii-learning-paths.html` — Guided AI learning paths
- `aii-roadmap.html` — Visual AI engineering roadmap
- `aii-projects.html` — Hands-on AI engineering projects
- `aii-practice.html` & `aii-mock-practice.html` — Practice questions & mock drills
- `aii-certifications.html` — Certification preparation tracks
- `aii-manuals.html` & `aii-manual-reader.html` — Technical manuals & interactive reader
- `aii-cheatsheets.html` — Quick reference cheatsheets
- `aii-skills.html` — Core AI skills breakdown
- `aii-landscape.html` — AI ecosystem landscape
- **Light / Dark theme & skins** persisted in `localStorage`.

## Project Structure

```text
Techno-AI/
├── index.html                  # Redirects to ai-interview.html
├── ai-interview.html           # AI Interview home
├── aii-*.html                  # 12 dedicated AI learning & prep pages
├── css/                        # Stylesheets (techno, ai-interview, skins)
├── js/                         # Client-side scripts (techno, sprite, ai-interview, aii-resources, aii-manual-reader)
├── data/ai-interview-content/  # Curriculum, manuals, phases, skills, projects, certifications
├── images/
│   ├── company-logos/          # Company SVG logos used in AI resources
│   └── favicon.svg             # Brand logo (#8b5cf6 → #06b6d4 Violet/Cyan), icons, site.webmanifest
└── .github/workflows/deploy.yml
```

## Run Locally

Serve the folder with any static HTTP server:

```bash
# Python 3
python -m http.server 8000

# or Node.js
npx serve .
```

Then open `http://localhost:8000` (automatically redirects to `ai-interview.html`).

## Deployment (GitHub Pages)

This repository includes `.github/workflows/deploy.yml` configured to deploy on every push to `main` or `master`:

1. Push this folder as its own GitHub repository.
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to **GitHub Actions**.
4. Push to `main` or `master` to trigger the deployment and get the live URL.
