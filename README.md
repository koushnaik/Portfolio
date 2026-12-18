# Koushik Naik | Engineering Portfolio

A responsive personal portfolio showcasing my work in software engineering, AI/ML, full-stack development and problem solving.

**[Visit the live portfolio](https://koushnaik.github.io/Portfolio/)** · [GitHub profile](https://github.com/koushnaik)

## Public repository directory

- [GeoFlood AI](https://github.com/koushnaik/Geospatial-AI) — research-oriented geospatial flood susceptibility analysis.
- [ReturnIQ](https://github.com/koushnaik/returnIQ) — product returns and warranty claim workflows.
- [Personal Health Score](https://github.com/koushnaik/Personalheathscore) — educational C++ input-processing calculator.

- [MovieFlix](https://github.com/koushnaik/MOVIEFLIX) — React movie discovery and favorites.
- [Task Management System](https://github.com/koushnaik/SIPASSIGNMENT) — task editing, filters, local storage and themes.
- [Namma Karwar](https://github.com/koushnaik/tourism) — regional travel guide demo.
- [GitHub Profile Dashboard](https://github.com/koushnaik/koushnaik) — automated public activity and repository language charts.
- [Developer Portfolio](https://github.com/koushnaik/Portfolio) — this project.

## Features

- Responsive layout with persistent light and dark themes
- Filterable cards for all eight public repositories and a technical toolkit
- Real GitHub contribution, streak and repository language charts; daily refreshes come from my profile workflow, with bundled snapshots as a fallback
- Direct contact and source links
- Static GitHub Pages deployment; no backend, packages or API keys required

## Run locally on macOS

```bash
git clone https://github.com/koushnaik/Portfolio.git
cd Portfolio
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). The current site is in `index.html` with embedded CSS, JavaScript and backup activity graphics. Original pages and assets are retained in the repository.

## Deployment

GitHub Pages builds the site from the `main` branch. The portfolio reads public GitHub metrics from the `koushnaik/koushnaik` profile repository.
