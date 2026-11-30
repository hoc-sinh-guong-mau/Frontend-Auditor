---
name: frontend-audit-engineering
description: Define or change versioned frontend audit criteria, evidence thresholds, severity, evaluation strategies, coverage, or standards mappings for accessibility, performance, and other frontend checks.
---

# Frontend Audit Engineering

## Procedure

1. Define stable criterion IDs and a criteria-set revision. For each criterion, record applicability, a normative source and version when relevant, required observations, the evaluation strategy, and the verdict and severity rules.
2. Select mandatory criteria in code from the validated project policy. Assign deterministic checks to measurable predicates and route qualitative judgments to model-assisted or human review as the policy specifies. Record the rule or rubric revision used for each result.
3. Produce findings with stable IDs, criterion and target references, status, evidence IDs, rationale, and an actionable recommendation where warranted. Apply explicit coverage states for missing evidence, failed collection, skipped checks, and justified non-applicability. Keep evidence and recommendations traceable through review.
4. Record aggregation rules, denominators, and treatment of unknowns. For accessibility, state the tested scope and identify checks that need manual assessment. For performance, record environment, measurement type, and units and distinguish lab observations from field data.

## Constraints

A pass requires applicable observations and a satisfied rule. Preserve severity and verdict semantics across evaluator types. Limit claims to audited pages, states, and environments. Scope security-related criteria to defensive observations and code review.

## Verification

Use fixtures with known passes, failures, incomplete evidence, and non-applicable criteria. Verify selection and aggregation independently of model output, stable finding IDs, resolvable evidence, and reproducible behavior at score boundaries. Review standards mappings against the cited version.

## References

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [Google Web Vitals measurement guidance](https://web.dev/articles/vitals)
