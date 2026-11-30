---
name: software-quality-engineering
description: Design or run verification for toolkit behavior changes. Use for regression tests, fixture design, failure-path coverage, lint and typing gates, CLI smoke checks, or a code-quality review.
---

# Software Quality Engineering

## Procedure

1. Identify the public contract and the highest-risk failure path before choosing a test level. Cover deterministic rule and config logic with unit tests, persistence and adapters with integration tests, and changed CLI entry points with smoke tests.
2. Use small checked-in fixtures without company data, temporary storage, deterministic model doubles, and controlled network fixtures. Exercise real framework behavior at failure-prone boundaries such as checkpoint reload or Playwright lifecycle. Keep paid providers and live sites out of default test runs.
3. When orchestration changes, verify observable transitions and artifacts across interruption, restart, duplicate retry, and partial failure. When contracts change, include fixtures for supported earlier schemas or document deliberate rejection and recovery behavior.
4. Inspect the diff for unintended behavior and unrelated edits. Run applicable `uv run --locked ruff check src tests`, `uv run --locked ruff format --check src tests`, and `uv run --locked pytest` with an appropriate test selection. Run mypy only when configured. For instruction-only changes, validate metadata and routing.

## Constraints

Keep assertions on public behavior and resource cleanup. A skipped test, a missing tool, or an empty test suite must be reported distinctly from a passing check. Investigate failures without weakening coverage.

## Verification

Report commands and outcomes, the changed contracts exercised, and any specific gaps. For earlier failures, confirm the regression test fails for the intended reason against the affected behavior and passes with the change when feasible.

## References

- [pytest integration practices](https://docs.pytest.org/en/stable/explanation/goodpractices.html)
- [Ruff documentation](https://docs.astral.sh/ruff/)
