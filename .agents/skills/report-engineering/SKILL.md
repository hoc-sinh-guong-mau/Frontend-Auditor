---
name: report-engineering
description: Build the toolkit's preliminary and final reports, exported human-review packets, or validated review imports. Use for review identifiers, artifact contracts, merge behavior, templates, or rendering.
---

# Report Engineering

## Procedure

1. Generate reports from validated findings and evidence references. Include target and scope, criteria revision, coverage and limitations, verdicts, citations, and prioritized recommendations. Order findings deterministically with a stable tie-breaker.
2. Use a versioned review-packet contract with run ID, packet revision, and stable finding IDs. Export enough evidence and scope for review, along with decision options and explicit editable fields. Provide machine-readable decision data or a constrained structured table for return to the CLI. Apply an official document, PDF, or spreadsheet skill when producing that format.
3. Treat the returned file as untrusted. Validate format, size, identifiers, supported decisions, field lengths, and duplicate rows against the pending packet. Reject stale or wrong-run submissions. Preserve source findings and append review decisions with reviewer attribution and time. Document whether partial submissions keep the workflow paused.
4. Generate the final report from original findings and accepted decisions. Indicate overrides, unresolved reviews, and missing evidence. Use trusted templates and explicit escaping. Stage files and publish complete artifacts atomically to the run directory.

## Constraints

Keep report rendering independent of audit and graph decisions. Render only authorized excerpts and safe links. Escape by output context, including HTML and spreadsheet formula cells when relevant. The document format carries decisions through the validated import contract and never controls execution.

## Verification

Round-trip a packet using the selected file format. Verify stable IDs, wrong-run and stale rejection, duplicate handling, preserved baseline findings, and partial review behavior. Inspect representative rendered artifacts for readable tables, working safe citations, and correct display of untrusted text. Check that export failures leave no partial report.

## References

- [Jinja autoescaping configuration](https://jinja.palletsprojects.com/en/stable/api/#autoescaping)
