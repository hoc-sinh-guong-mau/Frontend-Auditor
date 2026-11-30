# Frontend Auditor

- Use Python 3.12 and `uv`. Keep project metadata and dependencies in `pyproject.toml` and resolve dependency changes through `uv` so `uv.lock` stays in sync.
- Place package code in `src/frontend_auditor/`. Keep command-line handling in `cli.py` and audit orchestration in `pipeline.py`.
- Place tests in `tests/`, configuration in `config/`, and project documentation in `docs/`. Write generated audit artifacts to `output/`.
- Run `uv run ruff check src tests` and the relevant tests with `uv run pytest` when tests exist. Verify both command-line entry points for CLI changes.
