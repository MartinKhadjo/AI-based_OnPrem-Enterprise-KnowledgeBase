# ADR 0005: Cross-encoder reranking as a separate stage

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [0004](0004-hybrid-retrieval-with-rank-fusion.md), [0009](0009-serialized-gpu-initialization.md)

## Context

Retrieval channels are recall-oriented: they cast wide so the right passage is
somewhere in the candidate set. But the generation step can only be given a
handful of passages — context is finite, and irrelevant passages actively
degrade answers by giving the model plausible material to answer from.

Something has to cut the candidate set down, and rank position from a similarity
search is a weak signal for that: it compares two independently produced vectors
and never examines query and passage together.

## Decision

Add a cross-encoder reranking stage between retrieval and prompt construction. It
scores each candidate **jointly with the query** and reorders accordingly. It
runs on the fused candidate set only, and only after access filtering.

## Consequences

**Positive**

- Substantially better precision at the top of the list, which is the only part
  that reaches the model.
- Recall and precision become separately tunable: channels widen, the reranker
  narrows.
- Filtering before reranking means the expensive pass never runs on content the
  caller may not see.

**Negative**

- A second model on the GPU, competing for memory with the inference server.
  This is a direct cause of [ADR 0009](0009-serialized-gpu-initialization.md).
- Added latency per query, bounded by the candidate-set size.
- Half-precision inference is disabled on the reference hardware: the
  half-precision *load* raced concurrent GPU activity. Full precision measures
  slightly worse but starts reliably, and reliability won.
- A silent failure mode discovered in production: a misconfigured reranker acted
  as a no-op, and answer quality degraded without any error. Evaluation metrics
  caught it, not logs — one of the reasons for
  [ADR 0012](0012-measured-quality-gates.md).

## Alternatives considered

**Trust fusion ranking, skip reranking.** Rejected: measurably worse. The
no-op incident above is the natural experiment — the system ran that way for a
period, and the metrics show the difference.

**Rerank with the generation model.** Rejected: far more expensive per
candidate, and it couples reranking quality to whichever model is currently
active, which conflicts with [ADR 0006](0006-model-agnostic-inference-contract.md).

**Rerank before access filtering.** Rejected: burns the most expensive stage in
the pipeline on passages that will then be discarded.
