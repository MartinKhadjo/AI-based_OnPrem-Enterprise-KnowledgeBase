# System Context (C4 Level 1)

The context view answers one question: what sits inside the system boundary, and
what does it talk to? For an on-premises system the interesting part is how
little crosses that boundary.

```mermaid
flowchart TB
    subgraph org["Organization network"]
        direction TB
        operator(["Knowledge worker<br/><small>asks questions, reads cited answers</small>"])
        admin(["Operator / administrator<br/><small>adds documents, triggers refresh, manages models</small>"])

        subgraph boundary["Knowledge Base — system boundary"]
            kb["<b>AI-based On-Premises<br/>Enterprise Knowledge Base</b><br/><small>ingest · retrieval · generation · chat</small>"]
        end

        raw[("Raw document share<br/><small>owned by the organization</small>")]
        state[("Processed artifacts<br/><small>chunk store · indexes · chat state</small>")]
        gpu["Local GPU hardware<br/><small>embedding · reranking · generation</small>"]
    end

    external(["External model provider<br/><small>optional, opt-in, HTTPS-gated</small>"])

    operator -->|"browser"| kb
    admin -->|"browser"| kb
    kb -->|"reads"| raw
    kb -->|"reads and writes"| state
    kb -->|"uses"| gpu
    kb -.->|"only if explicitly configured"| external

    classDef person fill:#e8f0fe,stroke:#4285f4,color:#202124
    classDef system fill:#1a73e8,stroke:#174ea6,color:#ffffff
    classDef store fill:#f1f3f4,stroke:#5f6368,color:#202124
    classDef optional fill:#fce8e6,stroke:#d93025,color:#202124,stroke-dasharray: 5 5
    class operator,admin person
    class kb system
    class raw,state,gpu store
    class external optional
```

## Actors

| Actor | Interaction |
|---|---|
| **Knowledge worker** | Asks questions in the browser, reads answers with resolvable citations, keeps conversations, exports transcripts. |
| **Operator / administrator** | Places documents in the raw folder, triggers incremental refresh, watches service health, installs and activates models. |

Both work through the same browser interface. There is no command line in the
normal operating path.

## External dependencies

The dashed edge is the only one that can leave the machine, and it is off by
default. The system ships with a locally managed model server and reaches an
external provider only when an administrator explicitly configures one — for
example a self-hosted vLLM instance elsewhere in the organization's network.
Even then, any non-loopback endpoint must use HTTPS unless an operator
deliberately overrides that check. See
[model-agnostic inference](../02-architecture/model-agnostic-inference.md).

Everything else stays inside the box: no telemetry, no hosted embeddings, no
model downloads at query time, no external search.

## The boundary that matters most

Raw documents and processed artifacts are separate stores, and the system
**never answers from the raw folder**. It answers from processed artifacts:
OCR output, parsed elements, chunk records, lexical and vector indexes.

This is not an implementation detail. It is what makes the pipeline inspectable
(each stage has durable output you can look at), prevents self-indexing (the
system's own output never becomes its input), and allows the search layer to be
rebuilt or replaced without touching the originals. It is recorded as
[ADR 0003](../03-decisions/0003-processed-artifacts-as-source-of-truth.md).
