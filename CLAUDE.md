# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spendly — a Flask expense tracker built as a step-by-step teaching project. Currently only the landing, login/register, terms and privacy pages render; everything else is scaffolding to be filled in step by step.

## Commands

```
python -m venv venv && venv\Scripts\activate    # Windows (venv/ is gitignored)
pip install -r requirements.txt                 # flask, werkzeug, pytest, pytest-flask
python app.py                                   # dev server with debug on http://localhost:5001
pytest                                          # run tests (none exist yet)
pytest path/to/test_file.py::test_name          # run a single test
```

No linter or build step is configured.

## Architecture

- `app.py` — the single Flask app; all routes live here. Real routes (`/`, `/register`, `/login`, `/terms`, `/privacy`) only call `render_template`; the `/register` and `/login` forms have no POST handling yet. The remaining routes (`/logout`, `/profile`, `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`) are placeholders returning strings, labelled with the tutorial step (3–9) that should implement them.
- `database/db.py` — comment-only stub. Per its header it should provide `get_db()` (SQLite connection with `row_factory` and foreign keys on), `init_db()` (`CREATE TABLE IF NOT EXISTS`), and `seed_db()`. The SQLite file `expense_tracker.db` is gitignored.
- `templates/base.html` — layout shared by all pages (navbar, footer, Google Fonts, `style.css`, `main.js`). Child templates fill the `title`, `head`, `content` and `scripts` blocks. Navbar links always show "Sign in / Get started" — no auth-aware state yet.
- `static/css/style.css` — one stylesheet for the whole site; `static/js/main.js` is an empty placeholder. Page-specific JS (e.g. the "how it works" video modal on the landing page) is inlined in the template's `scripts` block.

Use `url_for(...)` for links and static assets, as the existing templates do.
