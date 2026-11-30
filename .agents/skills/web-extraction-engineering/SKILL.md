---
name: web-extraction-engineering
description: Implement authorized read-only collection of browser evidence with Playwright or source evidence from GitHub snapshots and local directories. Use for capture scope, readiness, provenance, or collector failure handling.
---

# Web Extraction Engineering

## Procedure

1. Define approved origins or source roots, capture routes, allowed interactions, collection limits, and evidence types in validated configuration. Reject unsafe or out-of-scope destinations at the egress boundary, including redirect targets and subrequests. Enforce policy at connection time as well as at input validation.
2. Use isolated, nonpersistent Playwright contexts with a declared browser version, viewport, locale, and readiness condition. Prefer observable page or locator conditions with deadlines over fixed waits. Gate document and background traffic through the same egress policy. Disable service workers when request observation depends on routing and record the impact on fidelity.
3. Collect only the required DOM, screenshot, console, or network metadata. Record target URL, final URL, time, environment, and per-artifact status. Close browser resources on success and failure. Preserve partial collect results with explicit error details.
4. Read GitHub sources at an authorized immutable revision. For local inputs, anchor traversal to the approved root and apply exclusions, size limits, and a symlink policy. Record commit or content digest and stable paths. Validate archive entries before extraction if archive ingestion is needed.

## Constraints

Use normal read-only page observation. Keep credentials isolated and exclude cookies, authorization headers, sensitive query values, and response bodies by default. Treat source files as data. Running their scripts, builds, or package hooks is outside collection scope.

## Verification

Use controlled browser and source fixtures. Exercise delayed readiness, redirect and subrequest enforcement, timeout and partial evidence, and cleanup. Cover excluded files, symlink or archive escapes, oversized inputs, deterministic provenance, and secret omission.

## References

- [Playwright browser context isolation](https://playwright.dev/python/docs/browser-contexts)
- [Playwright routing and network events](https://playwright.dev/python/docs/network)
- [OWASP SSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
