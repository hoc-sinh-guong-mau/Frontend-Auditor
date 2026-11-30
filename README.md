# Frontend-Auditor

## Getting started

Install the project dependencies with `uv sync`, then run either command:

```sh
uv run frontend-auditor
uv run python -m frontend_auditor
```

Both commands currently print a greeting.

## Project layout

| Path | Purpose |
| --- | --- |
| `src/frontend_auditor/` | Python package, CLI entry points, and audit workflow |
| `tests/` | Automated tests |
| `config/` | Project configuration |
| `docs/` | Project documentation |
| `output/` | Generated audit artifacts, ignored by Git |
