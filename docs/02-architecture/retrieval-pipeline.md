# Retrieval Pipeline

Retrieval is the part of a RAG system that decides whether an answer is possible
at all. Generation can only work with what retrieval found; no prompt recovers
from evidence that was never retrieved.

The pipeline therefore runs **three independent retrieval channels**, fuses
them, filters for access, and reranks with a model that sees query and passage
together.

```mermaid
flowchart TB
    q(["User question"]) --> ctx["Contextualization<br/><small>restore referents from conversation</small>"]

    ctx --> lex["<b>Lexical</b><br/><small>full-text search, BM25</small><br/><br/>exact terms, part numbers,<br/>identifiers, rare tokens"]
    ctx --> dense["<b>Dense</b><br/><small>embedding similarity</small><br/><br/>paraphrase, synonymy,<br/>cross-language meaning"]
    ctx --> sparse["<b>Learned sparse</b><br/><small>opt-in</small><br/><br/>term importance learned<br/>rather than counted"]

    lex --> rrf["<b>Reciprocal Rank Fusion</b><br/><small>rank-based, unweighted</small>"]
    dense --> rrf
    sparse --> rrf

    rrf --> hyd["Hydration<br/><small>text from the chunk store</small>"]
    hyd --> acl["Access filter<br/><small>deny-first, fail-closed</small>"]
    acl --> rr["<b>Cross-encoder rerank</b><br/><small>query and passage scored together</small>"]
    rr --> gate{"Answerability<br/>gate"}

    gate -->|"evidence sufficient"| prompt["Prompt construction"]
    gate -->|"evidence insufficient"| abst(["Abstention"])

    classDef channel fill:#e8f0fe,stroke:#1a73e8,color:#202124
    classDef stage fill:#f8f9fa,stroke:#5f6368,color:#202124
    classDef stop fill:#fce8e6,stroke:#d93025,color:#202124
    class lex,dense,sparse channel
    class rrf,hyd,acl,rr,ctx,prompt stage
    class abst stop
```

## Why three channels

Each channel has a failure mode the others cover.

**Lexical search** finds exact tokens: a part number, an error code, a proper
noun that appears verbatim. It fails when the question and the document use
different words for the same thing.

**Dense retrieval** matches meaning, which handles paraphrase and cross-language
questions — a German question against English documentation still retrieves.
It fails on rare exact tokens, because an identifier that never appeared in
training has no meaningful position in embedding space. It is also prone to
returning something topically adjacent for questions the corpus cannot answer,
which is precisely when a system must not appear confident.

**Learned sparse retrieval** sits between them: sparse like lexical search, but
with term weights learned rather than counted, so it captures importance that
raw frequency misses.

Enabling the sparse channel requires a specific index layout. Turning it on over
an existing dense-only index requires one full rebuild — a genuine operational
cost, which is why it is an explicit opt-in rather than a default.

## Fusion without weights

The three channels produce incomparable scores: BM25 values, cosine
similarities, and learned sparse scores live on different scales and are not
meaningfully normalizable against each other.

Fusion therefore uses **rank** rather than score. Reciprocal Rank Fusion combines
positions, not values, and needs no per-channel weight tuning. Weights are
tempting but treacherous — they are tuned on one corpus and silently mis-tuned
for the next. Unweighted rank fusion has no such hidden state.

## Hydration: one source of truth for text

Fusion produces identifiers. Passage text is then read from the chunk store —
never from the vector index. The chunk store is the single source of truth for
what a passage says, so text and metadata cannot drift apart from what was
embedded, and the vector backend stays replaceable.

## Reranking

The channels are recall-oriented: they cast wide. Reranking is
precision-oriented and cuts back.

A cross-encoder scores query and passage **together** rather than comparing two
independently produced vectors. That is strictly more informative and strictly
more expensive, which is why it runs only on the fused candidate set and only
after access filtering.

Two operational notes that cost real debugging time:

- The reranker loads lazily on first use, as part of a deliberately serialized
  startup. Loading a model concurrently with other GPU initialization was a
  reproducible source of startup instability.
- Half-precision inference is disabled on the reference hardware. The
  half-precision *load* raced concurrent GPU activity. Full precision measured
  slightly worse on the evaluation set but is the configuration that starts
  reliably — the shipping numbers are the full-precision ones. See
  [ADR 0009](../03-decisions/0009-serialized-gpu-initialization.md).

## Concurrency

Retrieval and reranking run under a bounded semaphore. Without it, concurrent
requests issue unbounded GPU passes next to the model server, and the resulting
failure looks like corruption rather than load. Generation has its own limit and
rejects with an explicit status when saturated.

The design goal is that overload is *visible* — a queue and an honest rejection
— rather than a crash.

## Ask-time sequence

![Ask-answer sequence across UI, backend, chat store, memory, retrieval, reranking and generation](../assets/ask-answer-sequence.png)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant U as Web UI
    participant A as RAG API
    participant C as Chat store
    participant R as Retrieval
    participant M as Model server

    B->>U: question
    U->>A: ask (chat context)
    A->>C: create or reuse chat, store user turn
    A->>C: assemble memory bundle
    A->>R: contextualized query
    R->>R: three channels, fuse, filter, rerank
    R-->>A: ranked evidence

    alt evidence insufficient
        A-->>U: abstention, no sources
    else evidence sufficient
        A->>M: prompt with numbered evidence
        M-->>A: answer with citation markers
        A->>A: resolve citations, keep only cited sources
        alt answer cited nothing
            A-->>U: abstention, no sources
        else citations resolve
            A->>C: store answer turn
            A-->>U: grounded answer with sources
        end
    end
    U-->>B: rendered answer
```

## Measured quality

Retrieval quality is measured against a fixed evaluation set and gated in CI,
not asserted. Current shipping configuration:

| Metric | Gate | Measured |
|---|---:|---:|
| Retrieval recall | ≥ 0.77 | 0.789 |
| Precision@k | ≥ 0.57 | 0.594 |
| MRR | ≥ 0.755 | 0.772 |
| nDCG | ≥ 0.76 | 0.776 |
| Citation-resolution rate | ≥ 0.98 | — |
| Abstention accuracy | ≥ 0.90 | 0.90–0.94 band |
| Latency p50 / p95 | — | 2.5 s / 3.9 s |

Method, dataset construction and the discipline around changing a gate are
described in [evaluation methodology](../06-quality/evaluation-methodology.md).
