# AGENTS

## Mandatory Development Checklist

- [ ] Lint: `uv run ruff check .`
- [ ] Build/Sync: `uv sync`
- [ ] Test: `uv run pytest -q`

## Quick Start

- Python `3.13+` is required.
- Run app: `uv run uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload`

## Code Map

- `app/main.py`: FastAPI routes and HTMX endpoints
- `app/game_service.py` + `app/game_logic.py`: gameplay/session logic
- `app/templates/` + `app/static/`: UI templates and assets
- `tests/`: API and game-logic tests

## Conventions

- Use `uv` for install/run/test/lint commands.
- Keep business logic out of route handlers.
- HTMX routes should return component templates (partial updates).
- Keep CSS changes consistent with utilities in `app/static/css/app.css`.
- Do not use VS Code Simple Browser to verify app behavior.

## References

- [README.md](README.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [workshop/GUIDE.md](workshop/GUIDE.md)
- [.github/instructions/](.github/instructions/)
- [.github/agents/](.github/agents/)
