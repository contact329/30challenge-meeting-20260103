# CLAUDE.md — 30日Challenge事業 議事録図解

## Overview

This repository is a **static HTML/CSS single-page site** that visualizes meeting minutes (議事録図解) for the "30日Challenge" (30-day diet challenge) service. It is deployed via **GitHub Pages** and contains no build tools, frameworks, or JavaScript.

## Repository Structure

```
.
├── index.html       # Main page — meeting minutes for 2026-01-03
├── styles.css       # All styling for index.html
├── README.md        # Setup instructions (Japanese)
└── .nojekyll        # Disables Jekyll processing on GitHub Pages
```

## Technology Stack

- **Pure HTML5 + CSS3** — no JavaScript, no build system, no package manager
- **GitHub Pages** — static hosting; the repository root is the web root
- **No dependencies** — zero npm/pip/gem packages; nothing to install

## Development Workflow

### Making Changes

1. Edit `index.html` or `styles.css` directly.
2. Preview by opening `index.html` in a browser (file:// works fine — no server needed).
3. Commit and push to the appropriate branch.

There is no test suite, linter, or CI pipeline. Validation is visual.

### Deployment

The site is published via GitHub Pages from the `main` branch, repository root. After merging to `main`, changes go live automatically at:

```
https://<username>.github.io/<repo-name>/
```

`.nojekyll` ensures GitHub Pages serves files as-is without Jekyll processing.

## Content Structure (index.html)

The page is divided into four `<section>` elements, each preceded by an `<h2>` heading:

| Section | Class | Purpose |
|---------|-------|---------|
| サマリー | `.summary` | High-level meeting summary (3 items) |
| 意思決定したこと | `.decisions` | Decision cards in a responsive grid |
| アクションプラン | `.action-plan` | Task table with owners and deadlines |
| 次回会議に向けて | `.next-meeting` | Next meeting date and carry-over agenda |

### Decision Cards

Cards live inside `.cards-grid` and use a priority system reflected in the card header color:

| Class | Color | Meaning |
|-------|-------|---------|
| `.priority-high` | Pink/Red gradient | High priority |
| `.priority-medium` | Blue/Cyan gradient | Medium priority |
| `.priority-low` | Green/Teal gradient | Lower priority |

### Assignee Badges

Each team member has a dedicated CSS class for their color-coded badge:

| Member | Class |
|--------|-------|
| 高階星弥 | `.assignee-seiya` (Pink/Red gradient) |
| Atsuki Honda | `.assignee-atsuki` (Blue/Cyan gradient) |
| 本田紘基 | `.assignee-hiroki` (Green/Teal gradient) |

## CSS Conventions

- **Brand color**: `#667eea` (indigo) — used for borders, headings, table headers, and the header/info-card gradients.
- **Section background alternation**: `.summary` and `.action-plan` use `#f8f9fa`; `.decisions` and `.next-meeting` use `white`.
- **Responsive breakpoints**:
  - `≤768px`: stacked layout, smaller headings, reduced padding
  - `≤480px`: further font/padding reduction
- **Print styles**: included at the bottom of `styles.css` — preserve color via `print-color-adjust: exact`.
- **Font stack**: system fonts first, then Japanese fonts (`Hiragino Kaku Gothic ProN`, `Hiragino Sans`, `Meiryo`).

## Key Conventions for AI Assistants

1. **Language**: All user-visible content is in Japanese. Keep it that way unless explicitly asked to change.
2. **No JavaScript**: Do not introduce JS unless asked. All interactivity should be achieved with CSS alone (e.g., `:hover` transitions).
3. **No build tooling**: Do not add `package.json`, bundlers, or preprocessors. Keep the project dependency-free.
4. **Semantic HTML**: Use appropriate elements (`<section>`, `<header>`, `<table>`, `<ul>`) rather than generic `<div>` spam.
5. **Inline styles**: Avoid them. All styles belong in `styles.css`.
6. **Priority classes**: When adding new decision cards or table rows, use `.priority-high / -medium / -low` consistently with the color scheme above.
7. **Assignee badges**: New team members need both an HTML `<span class="assignee assignee-<name>">` and a corresponding CSS gradient rule in `styles.css`.
8. **Card hover effect**: The `.card:hover` `translateY(-5px)` animation is intentional — preserve it on any new card variants.
9. **GitHub Pages compatibility**: All asset paths must be relative (e.g., `href="styles.css"`, not `/styles.css`), or the site breaks on sub-path deployments.

## Meeting Context (2026-01-03)

- **Participants**: 高階星弥, Atsuki Honda, 本田紘基
- **Duration**: ~71 minutes (16:42 start)
- **Key topic**: Service name decision ("30日ダイエット" — final decision deferred to 2026-01-04)
- **Next meeting**: 2026-01-04 16:00
