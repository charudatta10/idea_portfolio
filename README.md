# Idea Portfolio

A local-first, open-source registry for capturing, connecting, prioritizing and progressing research, software, product and engineering ideas.

## Start here

Open `index.html` directly in a modern browser. The wiki works without a build step, server, backend or external dependency. It stores progress in browser local storage and supports JSON export/import.

## Contents

- `index.html` — single-page searchable wiki and progress dashboard.
- `data/ideas.json` — canonical idea catalogue.
- `data/projects.json` — five strategic umbrella initiatives.
- `PROGRESS.md` — human-readable progress snapshot and operating rules.
- `ROADMAP.md` — staged portfolio roadmap.
- `IDEAS.md` — catalogue index.
- `ideas/` — category summaries.
- `docs/` — architecture, taxonomy and decision principles.

## Run

Double-click `index.html`, or serve the directory with any static file server. No npm, Node or package installation is required.

## Editing and persistence

The page lets you update each idea's status, priority, progress percentage, next action and notes. Changes are saved in local storage for that browser. Use **Export backup** regularly. Use **Import backup** to restore a JSON export on another device. The page never silently writes changes back to the repository; commit updated JSON files when you want to publish changes.

## Status lifecycle

`Captured → Exploring → Researching → Designed → Building → Validating → Released`

`Paused` and `Archived` are allowed side states. Status is a workflow label, not a claim that the idea is technically validated.

## Progress interpretation

Progress percentages are manually maintained planning estimates, not automatically inferred completion metrics. A captured idea starts at 0%. Set progress based on completed, reviewable milestones.

## Repository conventions

- Stable IDs: category prefix plus sequence (for example `AI-003`).
- Keep ideas atomic; use projects to group related ideas.
- Record dependencies by idea ID.
- Separate validated facts from hypotheses in notes.
- Prefer a small, testable next action over broad intentions.

## Suggested workflow

1. Capture a new idea with a stable ID.
2. Write the problem before choosing a technology.
3. Link it to an umbrella project where appropriate.
4. Choose one next action.
5. Update status and progress when evidence changes.
6. Review the portfolio monthly and archive ideas deliberately.

## License

MIT. See `LICENSE`.
