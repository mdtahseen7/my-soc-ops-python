# Copilot Workspace Instructions

## Development Checklist

Before committing any changes, ensure:

- [ ] `uv run ruff check .` passes with no errors
- [ ] `uv run pytest` passes
- [ ] Code follows Python conventions (snake_case, type hints)
- [ ] No unused variables or imports

## Project Overview

**Soc Ops** is a Social Bingo game built with Python (FastAPI + Jinja2 + HTMX). Players find people who match questions to mark squares and get 5 in a row.

## Architecture

```
app/
├── templates/       # Jinja2 HTML templates
│   ├── base.html
│   ├── home.html
│   └── components/  # bingo_board, bingo_modal, game_screen, start_screen
├── static/          # CSS & JS assets
├── models.py        # Pydantic models (GameState, BingoSquare)
├── game_logic.py    # Board generation & bingo detection
├── game_service.py  # Session management (GameSession)
├── data.py          # Question bank
└── main.py          # FastAPI routes & HTMX endpoints
tests/
├── test_api.py      # API endpoint tests (httpx + TestClient)
└── test_game_logic.py  # Game logic unit tests
```

## Design Guide

When implementing or updating UI in this project, follow these principles:

- Keep interfaces minimal: clear hierarchy, simple copy, and intentional spacing.
- Preserve playful tone: use warm accents, subtle motion, and friendly microcopy.
- Prioritize board readability: maintain clear square states (default, marked, winning, free space).
- Preserve interaction flow: do not break HTMX targets/swaps or server-rendered component boundaries.
- Keep mobile-first layouts: ensure controls and board remain usable on small screens.
- Use semantic class naming for new styles; avoid over-expanding one-off utility classes.
- Maintain visible focus states and adequate contrast for accessibility.
- Prefer small, incremental visual changes over broad rewrites unless explicitly requested.

For design changes, edit these files first:

- `app/static/css/app.css` for tokens, components, and layout styles
- `app/templates/components/start_screen.html` for entry experience
- `app/templates/components/game_screen.html` for gameplay structure
- `app/templates/components/bingo_board.html` for square states and board behavior
- `app/templates/components/bingo_modal.html` for win feedback UI

## Key Commands

```bash
uv run uvicorn app.main:app --reload --port 8000  # Run dev server
uv run pytest                                       # Run tests
uv run ruff check .                                 # Lint
```

## Styling

Uses custom CSS utility classes (Tailwind-like) in `app/static/css/app.css`:
- Layout: `.flex`, `.grid`, `.items-center`
- Spacing: `.p-4`, `.mb-2`, `.mx-auto`
- Colors: `.bg-accent`, `.bg-marked`, `.text-gray-700`

## State Management

- `GameSession` manages game state server-side
- State persisted via signed cookies (itsdangerous)
- HTMX handles partial page updates without full reloads
