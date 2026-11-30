---
name: python-framework-engineering
description: Design or change this toolkit's Python package boundaries, CLI entry points, typed configuration, or component wiring. Use when adding a CLI command, evolving a config schema, or making a collector, evaluator, retriever, or reporter replaceable.
---

# Python Framework Engineering

## Procedure

1. Trace the change from the installed CLI and module entry points through `cli.py` into `pipeline.py` or the existing use case. Keep argument parsing, exit status, and user messages at the CLI boundary. Keep audit decisions in testable Python functions.
2. Model project, target, criteria selection, workflow, and component options at the relevant Pydantic boundaries. Define explicit defaults and precedence when multiple input sources exist. Resolve relative paths against a documented base. Reject unknown fields, incompatible versions, duplicate IDs, and unresolved references where the schema owns those invariants.
3. Resolve configured component names through an explicit registry of trusted factories. Construct dependencies at the composition boundary and inject typed interfaces into consumers. Preserve library-independent domain contracts across adapters.
4. Translate expected boundary failures into actionable CLI errors. Specify any breaking configuration change and how earlier configurations remain readable or fail with migration guidance.

## Constraints

Keep one local package and grow modules around implemented responsibilities. Use safe parsing for any YAML that is introduced. Configuration may select an explicitly supported component and its options. Arbitrary imports, callable paths, and executable configuration are outside the contract.

## Verification

Exercise both CLI entry points when their behavior changes. Test valid configuration, invalid types and keys, unresolved or duplicate IDs, path resolution outside the repository working directory, and any affected earlier schema version. Use a substitute component to check that swapping adapters preserves the use case.

## References

- [Pydantic model validation](https://pydantic.dev/docs/validation/latest/concepts/models/)
- [uv project locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/)
