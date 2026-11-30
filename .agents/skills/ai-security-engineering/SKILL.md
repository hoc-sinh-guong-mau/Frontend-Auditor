---
name: ai-security-engineering
description: Defensively review or harden toolkit trust boundaries, prompt injection controls, model permissions, data disclosure, project isolation, SSRF controls, or filesystem containment.
---

# AI Security Engineering

## Procedure

1. Map data and authority across configuration, collection, ingestion, retrieval, model calls, checkpointing, review import, and reporting. For each boundary changed, identify approved inputs, destinations, retention, and the required enforcement point.
2. Keep untrusted content in data fields. Restrict model access to the minimum read-only capabilities needed, with deterministic authorization and validation for each allowed operation. Treat structured output as untrusted input. Keep secrets out of prompts, logs, traces, screenshots, and exported files.
3. Enforce authorized network scope at the connection boundary, including redirects and browser traffic. Deny private, link-local, and metadata destinations by default. Confine reads and writes to approved roots and enforce a symlink and archive policy. Bound CPU, storage, concurrency, network, and provider usage.
4. Apply project scoping to retrieval, artifact lookup, caches, and checkpoint access. Minimize, redact, and classify content before delivering it to an approved provider or export destination. Fail closed when required isolation or destination authorization cannot be enforced.

## Constraints

Security work is defensive and limited to authorized inspection and controlled fixtures. Use deterministic controls for authorization and data access. Never grant source text or model output authority to change policy, invoke a shell, write arbitrary files, or select unrestricted destinations.

## Verification

Use benign fixtures and fakes to assert that untrusted instructions leave tools and policy unchanged, project boundaries hold, disallowed destinations and paths are rejected, and sensitive fields never reach provider payloads or generated artifacts. Verify denial and cleanup without targeting live systems.

## References

- [OWASP LLM prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
- [OWASP SSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
