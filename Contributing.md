# Contributing

## Development Setup

```bash
git clone https://github.com/menottim/splintarr.git
cd splintarr
poetry install
bash scripts/generate-secrets.sh
```

## Running Tests

```bash
# All tests with coverage (80% minimum enforced)
poetry run pytest

# Unit tests only (fast)
poetry run pytest tests/unit/ --no-cov

# Single test file
poetry run pytest tests/unit/test_scoring.py --no-cov -v

# Pattern match
poetry run pytest -k "test_recency" --no-cov
```

If `poetry` is not on PATH, use `.venv/bin/python -m pytest` instead.

## Linting & Formatting

```bash
poetry run ruff check src/          # Lint
poetry run ruff check src/ --fix    # Auto-fix
poetry run ruff format src/         # Format
poetry run mypy src/                # Type check (strict mode)
poetry run bandit -r src/ -c pyproject.toml  # Security lint
```

## Code Conventions

- **Python 3.13**, line length 100 characters
- **Ruff** for linting and formatting
- **structlog** for all logging (JSON-structured, no print statements)
- **Async**: httpx for external HTTP, APScheduler for background jobs, sync SQLAlchemy sessions
- **Tests**: pytest-asyncio with `asyncio_mode = "auto"`

## Logging Standard

Every module: `logger = structlog.get_logger()` at module level.

| Level | When |
|-------|------|
| INFO | Operation start/complete, significant state changes |
| DEBUG | Per-item details, query results, intermediate steps |
| WARNING | Non-fatal issues, degraded functionality |
| ERROR | Failures requiring attention |

Event names: `snake_case`, domain-prefixed (`search_queue_*`, `instance_health_*`), past tense (`_started`, `_completed`, `_failed`).

## PR Process

- One feature per PR
- Tests required for all new code
- Run lint + format before pushing
- Describe what changed and why in PR description
