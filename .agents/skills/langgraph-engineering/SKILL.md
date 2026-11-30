---
name: langgraph-engineering
description: Design or change LangGraph audit orchestration, typed state, deterministic routing, local SQLite checkpoints, replay, or interrupt and resume from exported human reviews.
---

# LangGraph Engineering

## Procedure

1. Compile an explicit graph from validated workflow configuration and trusted node names. Keep routing predicates deterministic. Define typed state updates and reducers only where multiple nodes write the same channel.
2. Persist run identity, workflow and criteria revisions, a configuration fingerprint, stage outcomes, and stable artifact references. Use a durable local SQLite checkpointer with a stable thread ID for each run. Keep durable files in that run's scoped workspace. Compare compatibility before resuming and fail with recovery guidance when a stored run cannot be read safely.
3. Publish the preliminary report and review packet before reaching the review interrupt. Use a dedicated interrupt node with a small serializable pending-review payload. On resume, load and validate the returned review against the pending thread and packet revision before sending the supported resume command. Read the resumed value inside the graph and apply decisions through the review contract.
4. Put external writes and provider calls behind replay-safe boundaries. Publish files atomically, use stable operation IDs where supported, and account for failure between a side effect and its checkpoint. Serialize writers per run or reject a concurrent resume. Retry only transient failures within a fixed budget.

## Constraints

Use explicit state transitions and a persistent backend for resumable runs. Keep credentials, provider clients, and large documents out of checkpoint state. Code before an interrupt may execute again on resume. Keep interrupt order stable and let the runtime handle its interrupt signal.

## Verification

Run a minimal graph to the review interrupt, close the process, and resume from the persisted checkpoint in a fresh process using temporary storage. Cover stale, wrong-run, repeated, and invalid review submissions, graph-version mismatch, and failure around artifact publication. Assert that replay yields one logical artifact and the expected final state.

## References

- [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
- [LangGraph checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers)
- [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
