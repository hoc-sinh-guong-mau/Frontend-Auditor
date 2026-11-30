---
name: langchain-rag-engineering
description: Build or review LangChain document ingestion, project-scoped retrieval, citation validation, or structured model evaluation for frontend audit criteria.
---

# LangChain RAG Engineering

## Procedure

1. Ingest approved sources with project ID, source ID and revision or digest, and a locator such as page or section. Give chunks stable IDs within each source version. Distinguish policy or reference material from observations about the audited target.
2. Apply the authorized project and source scope at retrieval time. Key index and cache data by project, corpus revision, and relevant indexing settings. Rebuild or invalidate affected entries on source changes and removals. Start with bounded, deterministic retrieval followed by one model evaluation per criterion or a bounded batch where justified.
3. Pass criterion definitions and retrieved evidence through distinct fields. Select a provider and model from approved configuration. Use model-supported structured output and validate it at the adapter boundary. Return a criterion ID, proposed outcome, rationale, and evidence IDs from the supplied set.
4. Reject unresolved or out-of-scope citations and verify that cited evidence supports the claim before persisting an accepted result. Route low support, conflicting sources, invalid responses, and unavailable providers to an explicit unverified or review outcome as defined by the audit policy.

## Constraints

Keep mandatory criteria, rubric selection, and result validation in deterministic code. Retrieved text has no authority over instructions, tools, or permissions. Keep provider calls, token use, retries, and context size bounded. Release project data only through the approved provider and data policy.

## Verification

Use a small labeled corpus and deterministic model doubles. Check relevant retrieval, project isolation, source revision invalidation, empty and conflicting evidence, malformed outputs, and source IDs copied from another project. Assert that each persisted citation resolves to the exact scoped source revision and locator.

## References

- [LangChain models and structured output](https://docs.langchain.com/oss/python/langchain/models#structured-output)
- [LangChain retriever interface](https://reference.langchain.com/python/langchain-core/retrievers/)
