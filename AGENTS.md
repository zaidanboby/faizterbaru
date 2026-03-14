# AGENTS.md

## Cursor Cloud specific instructions

This is a simple static HTML/CSS personal profile website. There are no build tools, package managers, or runtime dependencies.

### Project structure

- `nama.html` — Main profile page (Indonesian language)
- `style.css` — Stylesheet
- `melukis1.jpg`, `melukis2.jpg` — Image assets
- `.github/workflows/static.yml` — GitHub Actions workflow for GitHub Pages deployment

### Development server

Serve static files locally using Python's built-in HTTP server:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/nama.html` in a browser.

### Linting

HTML linting via `htmlhint` (installed globally with npm):

```
htmlhint nama.html
```

### Deployment

The site deploys automatically to GitHub Pages via GitHub Actions on push to `main`. No build step is required.
