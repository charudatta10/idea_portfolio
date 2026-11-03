# Architecture

## Design

The portfolio is a static, local-first site.

- `index.html` contains markup, styles and client-side logic.
- `data/ideas.json` is the canonical idea seed.
- `data/projects.json` defines umbrella initiatives.
- Browser `localStorage` stores user edits on the current browser.
- JSON export/import provides portable backups.

There is no server, build system, telemetry, remote font, CDN or runtime dependency.

## Data flow

On first load, the page reads embedded seed data. If a saved browser state exists, it overlays status, priority, progress, notes and next action by stable idea ID. Export produces a complete JSON backup. Import validates the expected top-level arrays and replaces the browser state after confirmation.

To publish local changes to Git, export a backup and update `data/ideas.json` and/or `data/projects.json` in the repository.
