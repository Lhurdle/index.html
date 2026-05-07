# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a single-file static HTML web application (`mslawyerlady_60day_calendar_v2.index.html`) — a 60-Day Social Media Content Calendar. There is no build system, no package manager, no backend, and no external dependencies beyond two Google Fonts loaded via CDN.

### Running the app

Serve the file with any static HTTP server:

```
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/mslawyerlady_60day_calendar_v2.index.html` in a browser.

### Lint / Test / Build

- **Lint**: No linter is configured. You can optionally validate the HTML with an external tool, but there is no project-level lint command.
- **Tests**: No automated test suite exists.
- **Build**: No build step — the HTML file is the final artifact.

### Key features to verify when making changes

- Phase navigation buttons (All Days, Phase 1/2/3) filter content cards
- Content cards expand on click to show hook, platform directions, caption, CTA, hashtags
- "Copy" buttons (Hook, Caption, Tags, Brief) copy text to clipboard
- CSV Export and Print/PDF buttons in the toolbar
- Search bar filters posts by text content
- Share mode activates via `?share=1` query parameter (hides editing controls)
