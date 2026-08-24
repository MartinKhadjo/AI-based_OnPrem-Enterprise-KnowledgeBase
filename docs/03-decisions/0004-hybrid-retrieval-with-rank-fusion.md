# ADR 0004: Hybrid retrieval with unweighted rank fusion

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [0005](0005-cross-encoder-reranking.md), [retrieval pipeline](../02-architecture/retrieval-pipeline.md)

## Context

The MVP retrieved with dense embeddings alone. It failed in a specific,
reproducible way: questions containing exact identifiers — part numbers, error
codes, standard designations — returned topically related passages instead of
the passage that contained the identifier. An identifier that never appeared
during embedding training has no meaningful position in embedding space, so
similarity search cannot find it.

Pure lexical search has the mirror failure: it cannot match a paraphrase, and it
cannot answer a German question against English documentation.

Both failures matter for a technical corpus, where a single question routinely
mixes an exact designation with a conceptual query.

## Decision

Run three retrieval channels in parallel and fuse them by **rank**, not by
score:

1. **Lexical** — full-text search, BM25-ranked.
2. **Dense** — embedding similarity.
3. **Learned sparse** — opt-in, term weights learned rather than counted.

Fusion uses Reciprocal Rank Fusion, unweighted.

## Consequences

**Positive**

- The failure modes cancel: exact tokens are found lexically, paraphrase and
  cross-language matches are found densely.
- Rank fusion needs no per-channel weights, so there is no tuning that silently
  becomes wrong on a different corpus.
- Channels are independently replaceable and independently measurable.
- Measured effect on the evaluation set is substantial, not marginal.

**Negative**

- Three retrieval passes per query instead of one.
- The vector index must hold a named-vector layout to support the sparse
  channel. Enabling it over a dense-only index requires **one full rebuild** —
  a real operational cost, which is why it is opt-in rather than default.
- Fusion hides which channel contributed a result, unless the pipeline exposes
  it for debugging.

## Alternatives considered

**Weighted score fusion.** Rejected: the channels produce scores on
incomparable scales — BM25 values, cosine similarities, learned sparse scores.
Any normalization is an assumption, and any weight is tuned against one corpus
and mis-tuned for the next.

**Dense only, with better embeddings.** Rejected: a better embedding model
narrows the gap on rare exact tokens but does not close it. The failure is
structural.

**Query classification — route to lexical or dense per question.** Rejected: it
converts a retrieval problem into a classification problem, and a
misclassification produces the exact failure the hybrid design eliminates. It
also fails on questions that are legitimately both.
