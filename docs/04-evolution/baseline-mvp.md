# Baseline (MVP)

The first version that worked end to end. Its purpose was to answer one
question — *can a locally hosted RAG system give useful answers over this
corpus?* — with the least machinery that could produce a credible answer.

## What it was

```mermaid
flowchart LR
    subgraph t1["Terminal 1"]
        llm["Model server<br/><small>one fixed model file</small>"]
    end
    subgraph t2["Terminal 2"]
        api["API<br/><small>retrieval + generation</small>"]
    end
    subgraph t3["Terminal 3"]
        ui["Web UI"]
    end

    op(["Operator"]) -->|"starts each one<br/>by hand, in order"| t1
    op --> t2
    op --> t3
    user(["User"]) --> ui --> api --> llm
    api --> idx[("Index")]

    classDef term fill:#f1f3f4,stroke:#5f6368,color:#202124
    class t1,t2,t3 term
```

Three processes, started manually in a fixed order, each in its own terminal
window. A shell script automated the sequence and waited for each health
endpoint before starting the next. Process IDs were written to a file so a
matching stop script could find them.

| Aspect | Baseline behaviour |
|---|---|
| Startup | Manual, ordered, one terminal per service |
| Model | One file, path configured at setup |
| Retrieval | Dense embedding similarity |
| Reranking | None |
| Answers | Whatever the model produced from retrieved context |
| Chat | Single-turn |
| Access control | None — one corpus, one trust level |
| Ingest | Full rebuild |
| Recovery | An operator noticing and restarting |
| Deployment | Copy the folder, install the environment, follow a runbook |
| Quality assessment | Asking it questions and reading the answers |

## What it proved

- **Local models are good enough.** A quantized local model over well-retrieved
  passages produces useful answers on a technical corpus. That was not obvious
  in advance and was the point of the exercise.
- **The document pipeline is the hard part.** OCR quality, partitioning and
  chunking determined answer quality far more than model choice did.
- **The separation of raw and processed data was right from the start.** It is
  one of the few baseline decisions that survived unchanged —
  [ADR 0003](../03-decisions/0003-processed-artifacts-as-source-of-truth.md).

## Where it broke

Each of these is a real observed failure, and each is the direct origin of a
mechanism in the extended system.

| Failure observed | Consequence | Became |
|---|---|---|
| Questions with exact part numbers returned topically related passages instead of the right one | Dense-only retrieval cannot find rare exact tokens | [Hybrid retrieval](../03-decisions/0004-hybrid-retrieval-with-rank-fusion.md) |
| Too many mediocre passages reached the model, diluting answers | Recall without precision degrades generation | [Cross-encoder reranking](../03-decisions/0005-cross-encoder-reranking.md) |
| Questions the corpus could not answer got fluent, invented answers | Trust in the whole corpus is destroyed by one confident fabrication | [Abstention contract](../03-decisions/0010-abstention-over-unsupported-answers.md) |
| The model server died; answering stopped until someone noticed | No recovery, no visibility | [Supervisor](../03-decisions/0007-supervisor-owns-model-lifecycle.md) |
| Changing the model meant editing paths and restarting by hand | The system was married to one model | [Inference contract](../03-decisions/0006-model-agnostic-inference-contract.md) and model catalog |
| Adding one document meant reprocessing everything | Update cost grew with corpus size | Registry and incremental ingest |
| Three terminals were an unacceptable interface for a domain expert | The system was not deliverable to its actual users | Installer, managed launcher, browser-only operation |
| Follow-up questions ("how is it composed?") retrieved nothing | Bare pronouns carry no retrievable terms | Deterministic query contextualization |
| A change improved one question and quietly worsened others | No way to tell improvement from regression | [Measured quality gates](../03-decisions/0012-measured-quality-gates.md) |

## The honest assessment

The baseline was the right thing to build and the wrong thing to ship. It
demonstrated feasibility with a fraction of the effort the extended system took.
Building the supervisor, the installer and the evaluation harness before knowing
whether local RAG worked on this corpus would have been the more expensive
mistake — and possibly a complete write-off.

What the baseline could not do is survive contact with users who are not its
author. Every gap in the table above is a variation on the same theme: it worked
when operated by someone who knew exactly how it worked.
