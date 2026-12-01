# Idea Portfolio

A personal portfolio project for showcasing ideas, projects, skills, and contact information in a clean and modern format.

## Overview

This repository is a local-first, static portfolio/wiki for tracking ideas, projects, dependencies, and next actions. It links idea records to GitHub repositories from [chaito10](https://github.com/chaito10) and [charudatta10](https://github.com/charudatta10).

## Features

- Searchable idea wiki with status, priority, and progress
- Umbrella projects with linked repositories
- GTD Kanban board by phase
- Next steps / timeline view
- Connection diagram for idea dependencies
- Local browser edits with JSON export/import backup

## Documentation

- [GTD Board](docs/board.md) — Area → Project → Idea → Phase → Task view with next actions
- [Taxonomy](docs/taxonomy.md), [Architecture](docs/architecture.md), [Decisions](docs/decisions.md)

## Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/charudatta10/idea_portfolio.git
   cd idea_portfolio
   ```
2. Open `index.html` directly, or preview locally with a simple static server:
   ```bash
   python -m http.server 8000
   ```
3. Visit `http://localhost:8000` in your browser.

## Project Structure

```text
idea_portfolio/
├── README.md
├── index.html
├── data/
│   ├── ideas.json
│   └── projects.json
├── docs/
│   ├── board.md
│   ├── architecture.md
│   ├── decisions.md
│   └── taxonomy.md
└── ideas/
```

## Data Workflow

- Edit content in the UI for quick local iteration.
- Export a backup from the UI before moving browsers/devices.
- Commit canonical changes to `data/ideas.json` and `data/projects.json`.
- Keep `index.html` seed data aligned with the JSON files when publishing.

## Linked GitHub Profiles

- [chaito10](https://github.com/chaito10)
- [charudatta10](https://github.com/charudatta10)

## Deployment

This project can be deployed to any static hosting service such as GitHub Pages, Netlify, Vercel, or Firebase Hosting.

## License

This project is provided as a starting point for your own portfolio. You can modify and distribute it freely for personal or professional use.
