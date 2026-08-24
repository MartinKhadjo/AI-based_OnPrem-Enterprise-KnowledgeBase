# Architecture

The Knowledge Base is deliberately layered. The Web UI handles operator
interaction, the control plane coordinates every stateful operation, the ingest
subsystem converts raw files into search artifacts, retrieval and reranking turn
a question into candidate evidence, and the answer layer turns evidence into a
cited answer — or into an honest abstention.

These documents describe the **current system**. How it grew from the original
MVP is documented separately in [evolution](../04-evolution/).

## The views

| Document | Answers |
|---|---|
| [Container view](container-view.md) | Which processes exist, why they are separate, what happens when each one fails |
| [Component view](component-view.md) | What sits inside the control plane, and where the two answer-blocking gates are |
| [Retrieval pipeline](retrieval-pipeline.md) | Why three retrieval channels, how they are fused, how quality is measured |
| [Model-agnostic inference](model-agnostic-inference.md) | How the system stays independent of any one model or runtime |
| [Deployment topologies](deployment-topologies.md) | Single-node and split-RAG, and how index releases stay safe across a network |
| [Data architecture](data-architecture.md) | The storage layers, the ingest pipeline, incremental refresh |
| [Service lifecycle](service-lifecycle.md) | Startup ordering, crash recovery, complete shutdown |

The reasoning behind these structures — with alternatives and consequences — is
in [Architecture Decision Records](../03-decisions/).

## At a glance

| Layer | Responsibility | Default port |
|---|---|---:|
| Web UI (Flask + React bundle) | Browser interface, status surfacing, chat and refresh controls, admin token | 5000 |
| RAG API (FastAPI) | Retrieval, generation, chat persistence, ingest orchestration, health | 8000 |
| Model server (OpenAI-compatible) | Local inference | 8001 |
| Model supervisor (FastAPI) | Model-server lifecycle: autostart, watchdog, backoff, crash-loop breaker | 8002 |

![Component-oriented architecture view across UI, API, ingest, retrieval, chat and LLM subsystems](../assets/component-architecture.png)

Four responsibilities are visible in the component view:

1. **Operator and UI layer** — the user works in the browser.
2. **Control plane** — coordinates ingest, retrieval, chat and generation.
3. **Search artifact pipeline** — registry, OCR, partitioning, chunking, indexing.
4. **Answer pipeline** — hybrid retrieval, fusion, reranking, prompt construction,
   generation, citation enforcement.

## The architectural principle

**The system does not answer from the raw file folder. It answers from processed
artifacts.**

OCR output, parsed elements, chunk records, lexical and vector indexes, chat
state. This keeps every pipeline stage inspectable, prevents the system from
ingesting its own output, and lets the search layer be rebuilt or replaced
without touching the originals. See
[data architecture](data-architecture.md) and
[ADR 0003](../03-decisions/0003-processed-artifacts-as-source-of-truth.md).

## Where to look when something is wrong

Debugging follows responsibility boundaries rather than intuition:

| Symptom | Inspect in this order |
|---|---|
| UI broken, services healthy | Web UI layer and browser assets |
| Status green, answers weak | Chunking → retrieval → reranking. Change prompts last, not first |
| No answer generated | Model readiness, then the provider path, then generation |
| Fresh documents missing from answers | Registry scan → job runner → chunking → index build, in that order |
| Answers cite documents that were deleted | Deletion propagation into all three stores |
| Start fails with "already running" | Leftover processes from an interrupted transition — see [service lifecycle](service-lifecycle.md) |

The ordering matters. Prompt changes are the most tempting and least often
correct response to weak answers; if retrieval did not find the evidence, no
prompt recovers it.
