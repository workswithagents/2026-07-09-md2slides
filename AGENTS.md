# Agent Guide: md2slides

## Summary
Convert markdown files to self-contained HTML slide decks in one command — zero JS framework, zero npm.

## Issue
There is exactly one open issue (#1) in this repo. Implement it.

## Implementation notes
Single Python script that reads CommonMark input, splits slides on `---` or `<!-- slide -->` separators, and renders a single self-contained HTML file with embedded CSS theming. Support code block syntax highlighting (via Pygments or client-side highlight.js), inline images, speaker notes in HTML comments, and a presenter mode with arrow-key navigation and fullscreen. Optional `--watch` flag for live-reload during editing. No build step, no npm install, no JavaScript framework — just python3 md2slides.py talk.md > talk.html. Dependencies: Python 3.10+, Pygments (optional, for server-side highlighting). Output must pass the 'open in browser and use arrow keys' acceptance test.

## Conventions
- Branch naming: `feat/description`
- Commits: Conventional Commits (`feat:`, `fix:`, `docs:`)
- PR must close `#1`
- Squash merge on approval
