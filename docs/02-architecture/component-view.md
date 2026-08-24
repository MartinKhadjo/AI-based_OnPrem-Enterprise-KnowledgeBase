# Component View (C4 Level 3)

Inside the control plane. The grouping below is by responsibility, not by
module layout — the public documentation stops short of source structure (see
[engineering boundaries](../07-security/engineering-boundaries.md)).

```mermaid
flowchart TB
    subgraph api["RAG API — control plane"]
        direction TB

        subgraph edge["Request edge"]
            health["Health and readiness<br/><small>liveness · startup · worker state</small>"]
            askep["Ask and chat endpoints"]
            docs["Document and admin endpoints"]
        end

        subgraph retrieval["Retrieval"]
            lex["Lexical channel<br/><small>full-text search, BM25-ranked</small>"]
            dense["Dense channel<br/><small>embedding similarity</small>"]
            sparse["Learned-sparse channel<br/><small>opt-in</small>"]
            fusion["Rank fusion"]
            acl["Access-control filter<br/><small>deny-first, fail-closed</small>"]
            rerank["Cross-encoder reranker"]
        end

        subgraph answer["Answer construction"]
            memory["Chat memory<br/><small>window · semantic recall · rolling summary</small>"]
            rewrite["Query contextualization"]
            answerability["Answerability gate"]
            prompt["Prompt construction"]
            citation["Citation enforcement"]
        end

        subgraph ingestgrp["Ingest orchestration"]
            registry["Document registry<br/><small>new · changed · deleted</small>"]
            jobs["Job store and runner"]
            pipeline["Processing pipeline<br/><small>OCR · partition · chunk · embed · index</small>"]
        end

        provider["Inference provider<br/><small>one OpenAI-compatible contract</small>"]
    end

    askep --> memory --> rewrite --> lex & dense & sparse
    lex & dense & sparse --> fusion --> acl --> rerank --> answerability
    answerability -->|sufficient evidence| prompt --> provider
    answerability -->|insufficient evidence| abstain(["Abstention<br/><small>no sources</small>"])
    provider --> citation
    citation -->|"answer cites nothing"| abstain
    citation -->|"citations resolve"| grounded(["Grounded answer<br/><small>cited sources only</small>"])
    docs --> jobs --> registry --> pipeline

    classDef group fill:#f8f9fa,stroke:#dadce0,color:#202124
    classDef out fill:#e6f4ea,stroke:#34a853,color:#202124
    classDef stop fill:#fce8e6,stroke:#d93025,color:#202124
    class grounded out
    class abstain stop
```

## The two gates

Everything above exists to serve two decision points, and both can end the
request without an answer.

**The answerability gate** runs *before* generation. It asks whether the
retrieved evidence can support an answer at all. If not, the request ends in an
abstention and the model is never called — an outcome that is cheaper and more
honest than generating from insufficient evidence.

**Citation enforcement** runs *after* generation. The model produced text; this
stage checks that it cited evidence, resolves the citation markers back to
retrieved passages, and rebuilds the source list to contain *only* what the
answer actually cited, renumbered densely. An answer citing nothing is converted
into an abstention here.

The second gate exists because the first one cannot be strict enough. Tightening
the pre-generation gate until nothing ungrounded slips through also rejects
legitimate questions. Keeping it permissive and enforcing the citation contract
afterwards catches the remaining cases at the point where the evidence is
unambiguous: either the answer cited a passage or it did not.

## Chat memory

Memory is three layers, assembled per request:

| Layer | Content | Purpose |
|---|---|---|
| **Recent window** | The last turns verbatim | Immediate conversational context |
| **Semantic recall** | Earlier messages retrieved by similarity | Long conversations without unbounded context |
| **Rolling summary** | Incrementally folded conversation state | Continuity beyond what fits in the window |

Under context-budget pressure the summary is kept and the verbatim window is
trimmed first — the compressed representation carries more continuity per token.
The summary is refreshed off the request path; a model outage skips a refresh
rather than failing the request.

## Query contextualization

Follow-up questions are the failure mode that hybrid retrieval alone does not
solve. *"How is it composed?"* contains no retrievable terms; embedded and
searched as written, it matches nothing useful.

Before retrieval, follow-ups are deterministically rewritten against prior
conversation turns to restore the referent. The rewrite is deterministic rather
than model-driven: it costs no inference call, adds no latency, cannot
hallucinate a subject, and is testable. It handles both German and English
pronoun and possessive forms.

## Access control

Filtering happens after fusion and before reranking — early enough that the
expensive reranking pass never runs on inaccessible content, late enough that
all channels are covered by one filter.

The evaluation is deny-first and fails closed: an explicit deny wins over any
allow, and a chunk whose access metadata cannot be evaluated is excluded rather
than included. The default for content ingested without explicit access rules is
set at ingest time, not guessed at query time.

The identity this filter evaluates against does not originate here. The
application performs no authentication of its own: identity is asserted by the
deployment perimeter and accepted only from configured trusted networks, which
is what makes header-based identity safe rather than forgeable. Administrative
endpoints are a separate surface with their own token guard, independent of
whether a user perimeter exists at all.

All three mechanisms — who is calling, who may administer, what content they may
see — are described together in
[identity and access](../07-security/identity-and-access.md).
