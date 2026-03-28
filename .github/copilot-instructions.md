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
├── models.py        # Pydantic models (GameState, BingoSquareData, BingoLine)
├── game_logic.py    # Board generation & bingo detection (functional style)
├── game_service.py  # Session management (GameSession dataclass)
├── data.py          # Question bank (QUESTIONS list)
└── main.py          # FastAPI routes & HTMX endpoints
tests/
├── test_api.py      # API endpoint tests (httpx + TestClient)
└── test_game_logic.py  # Game logic unit tests
```

## Key Commands

```bash
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000  # Run dev server
uv run pytest                                       # Run tests
uv run ruff check .                                 # Lint
```

## HTMX Patterns

Use HTMX for partial page updates targeting the game container:

```html
<button
    hx-post="/start"
    hx-target="#game-container"
    hx-swap="outerHTML"
    class="...">
    Start Game
</button>
```

All game interactions update the entire `#game-container` div.

## State Management

- `GameSession` manages game state server-side (in-memory)
- State persisted via signed cookies (itsdangerous + Starlette sessions)
- Sessions keyed by UUID stored in request.session["session_id"]

## Styling

Uses custom CSS utility classes (Tailwind-like) in `app/static/css/app.css`:
- Layout: `.flex`, `.grid`, `.items-center`
- Spacing: `.p-4`, `.mb-2`, `.mx-auto`
- Colors: `.bg-accent`, `.bg-marked`, `.text-gray-700`
- Always add new utilities to `app.css` following existing patterns

## Data Flow

1. User clicks → HTMX POST to FastAPI endpoint
2. Endpoint calls `GameSession` methods to update state
3. Returns partial HTML template with updated state
4. HTMX swaps content into `#game-container`

## Testing Patterns

- API tests use `TestClient` to simulate HTMX requests
- Game logic tests are pure unit tests (no FastAPI/TestClient)
- Test board generation with `_make_board()` helper for controlled test data

## Component Structure

Templates use Jinja2 includes for modularity:
- `home.html` includes `start_screen.html` or `game_screen.html`
- `game_screen.html` includes `bingo_board.html` and conditionally `bingo_modal.html`

## Immutable Data

- `BingoSquareData` and `BingoLine` are frozen Pydantic models
- `game_logic.py` functions return new lists/boards (functional style)
- Avoid mutating existing game state objects</content>
<parameter name="filePath">c:\Users\LENOVO\OneDrive\Desktop\Github Dev Days\Python Lab\github-dev-day-python\.github\copilot-instructions.md