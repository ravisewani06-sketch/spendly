# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Spendly** — a personal expense tracker web app (Indian Rupee ₹ focused) built with Flask + SQLite. This is a step-by-step student project; many features are stubs waiting to be implemented.

## Commands

```bash
# Activate virtual environment (Windows)
venv\Scripts\activate

# Run the dev server (port 5001)
python app.py

# Run all tests
pytest

# Run a single test file
pytest tests/test_auth.py

# Run a single test
pytest tests/test_auth.py::test_login
```

## Architecture

```
app.py           — Flask app, all routes defined here
database/
  db.py          — SQLite helpers: get_db(), init_db(), seed_db() (to be implemented)
templates/
  base.html      — Shared layout: navbar, footer, font/CSS links
  landing.html   — Public marketing page
  login.html     — Auth form
  register.html  — Auth form
static/
  css/style.css  — All styles; uses CSS custom properties (--accent, --ink, etc.)
  js/main.js     — Minimal; JS added per feature step
```

**Database:** SQLite file `expense_tracker.db` (gitignored). Connection is managed per-request via `get_db()` in `database/db.py` with `row_factory` and foreign keys enabled.

**Request flow:** All routes live in `app.py`. The `database` package is imported for DB access. Jinja2 templates extend `base.html`.

## Implementation Steps (project roadmap)

| Step | Feature |
|------|---------|
| 1 | `database/db.py` — `get_db()`, `init_db()`, `seed_db()` |
| 2 | Register (hash password, insert user) |
| 3 | Login / Logout (session management) |
| 4 | User profile page |
| 7 | Add expense |
| 8 | Edit expense |
| 9 | Delete expense |

## Key Conventions

- Flask `session` will be used for auth — import `session` from flask when implementing Steps 2–3.
- `get_db()` should use `sqlite3.Row` as `row_factory` and `PRAGMA foreign_keys = ON`.
- `init_db()` uses `CREATE TABLE IF NOT EXISTS` — safe to call on every startup.
- CSS variables are defined in `style.css` `:root` — use them (`--accent`, `--danger`, etc.) rather than hardcoding colors in new styles.
