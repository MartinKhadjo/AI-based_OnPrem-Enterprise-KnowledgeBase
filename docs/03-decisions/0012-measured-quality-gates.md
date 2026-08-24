# ADR 0012: Measured quality gates instead of asserted quality

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [0005](0005-cross-encoder-reranking.md), [0010](0010-abstention-over-unsupported-answers.md), [evaluation methodology](../06-quality/evaluation-methodology.md)

## Context

RAG quality does not fail loudly. A retrieval regression does not raise an
exception; it returns slightly worse passages, and the answers become slightly
less useful. Nothing in the logs indicates a problem.

This system demonstrated the failure directly: a misconfigured reranker acted as
a **no-op** for a period. Every service was healthy, no error was logged, and
answers were measurably worse. It was found by evaluation metrics, not by
monitoring — and it would not have been found at all without them.

Manual spot-checking cannot substitute. Ten familiar questions after a change is
selection bias with a sample size too small to detect a five-point recall
regression.

## Decision

Maintain a **fixed evaluation set generated from the real corpus**, with
`relevant_doc_ids` correct by construction rather than by human labelling. It
includes paraphrases, both languages, multiple document formats, and curated
**unanswerable probes** that must produce abstentions.

Score retrieval quality, abstention accuracy, citation-resolution rate,
answer-term recall and latency percentiles. Commit thresholds as a **CI gate**:
the build replays a committed response snapshot offline and fails on any
violation.

Changing a gate follows a discipline: capture at least two runs before lowering
anything, record the reasoning for every recalibration in the thresholds file
itself, and raise gates toward new measurements after an improvement.

## Consequences

**Positive**

- Silent quality regressions become build failures.
- Claims about quality come with numbers and a method.
- Configuration trade-offs are decidable with evidence — the full-precision
  versus half-precision reranker question in
  [ADR 0009](0009-serialized-gpu-initialization.md) was settled by measurement,
  not preference.
- The unanswerable probes make [ADR 0010](0010-abstention-over-unsupported-answers.md)
  enforceable rather than aspirational.
- Offline replay means CI needs no GPU and no model server.

**Negative**

- The evaluation set is corpus-specific. It measures this system on this corpus,
  not general RAG quality.
- Gates need recalibration when the corpus or configuration changes, and every
  recalibration is a chance to quietly lower the bar — the reasoning requirement
  exists to make that visible.
- Generation has genuine run-to-run variance, so gates must sit below measured
  values by a real margin, which reduces sensitivity.
- Capturing responses requires a running stack; only the scoring is offline.

## Alternatives considered

**Manual spot-checking.** Rejected: too small a sample, and biased toward
questions already known to work.

**LLM-as-judge for answer quality.** Considered and used only as a local trend
metric for faithfulness, deliberately not as a CI gate — it would make build
outcomes depend on a model's variance.

**No gates, monitor in production.** Rejected: production feedback on answer
quality arrives as users quietly losing trust, which is both slow and
unrecoverable.
