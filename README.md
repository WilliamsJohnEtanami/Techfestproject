# Tech Fest Projects — repo README

This repository is a minimal, static single-page site split into HTML, CSS and JS for easy local preview and editing.

Quick start
- Open the project folder in your editor (VS Code recommended).
- Preview locally using Live Server or a minimal static server. From PowerShell in the repo root you can run:

```powershell
python -m http.server 8000
# then open http://localhost:8000/ in your browser
```

Files you care about
- `index.html` — the site entry (open this; Live Server will serve it automatically).
- `css/styles.css` — extracted styles and CSS variables.
- `js/script.js` — small vanilla JS for the mobile drawer, search dialog, year auto-update, and focus outlines.
- `.github/copilot-instructions.md` — guidance for contributors and AI agents (keeps patterns and hooks documented).

Editing conventions
- Keep styles in `css/styles.css`. The project uses CSS variables in `:root` — reuse them (e.g. `var(--accent)` for primary blue).
- Follow existing class names and patterns: `.hero`, `.section`, `.grid`, `.product`, `.card`, `.pill`, `.logo-pill`.
- Interactive code relies on DOM IDs in `index.html`: `openMenu`, `closeMenu`, `mobileNav`, `searchBtn`, `searchDialog`, `q`, and `year`. If you change these IDs, update `js/script.js` accordingly.
- Preserve accessibility attributes (`aria-*`, `role`, `dialog`) and keyboard focus helpers when editing.

Adding content
- To add a new section, follow the pattern in `index.html`: create `<section class="section" id="your-id">` and use `.grid` or `.card` components for layout.

What I removed
- `main.html` (the original single-file copy) has been removed to avoid confusion when opening the project. If you want it retained as a backup, tell me and I will add `main.backup.html` or restore it.

If something looks off
- Open `index.html` in a browser. If any behavior seems broken, check `js/script.js` for missing element IDs and `css/styles.css` for any style assumptions.

