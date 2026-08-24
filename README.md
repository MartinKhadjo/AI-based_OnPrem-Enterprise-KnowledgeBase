# AI-based On-Premises Enterprise Knowledge Base

**Documentation-only public showcase for a proprietary on-premises RAG system.**

![Documentation](https://img.shields.io/badge/repository-documentation--only-1a73e8)
![Deployment](https://img.shields.io/badge/deployment-on--premises-34a853)
![Architecture](https://img.shields.io/badge/architecture-C4%20%2B%20ADR-5f6368)
![Release](https://img.shields.io/badge/system%20release-1.3.12-fbbc04)
![License](https://img.shields.io/badge/license-proprietary%20documentation-d93025)

An enterprise knowledge base that turns internal documents into cited,
evidence-based answers — and runs entirely on hardware the organization
controls. No document, question or answer leaves the network.

This repository presents its architecture, engineering reasoning and operating
model. It contains no source code; the reasoning for that is
[ADR 0002](docs/03-decisions/0002-documentation-only-public-repository.md).

## Demo

[Watch the public-safe Knowledge Base walkthrough on YouTube](https://www.youtube.com/watch?v=2YoWu04axCs)

[![Watch the Knowledge Base demo on YouTube](https://img.youtube.com/vi/2YoWu04axCs/hqdefault.jpg)](https://www.youtube.com/watch?v=2YoWu04axCs)

## Product preview

![Browser UI of the AI-based On-Premises Enterprise Knowledge Base showing the operator-facing knowledge workflow](docs/assets/knowledge-base-ui-screenshot.png)

## Where to start

**Ten minutes** — [problem statement](docs/01-overview/problem-statement.md) ·
[system context](docs/01-overview/system-context.md) ·
[capability matrix](docs/04-evolution/capability-matrix.md) ·
[portfolio evidence](docs/01-overview/portfolio-evidence.md)

**Forty-five minutes** — the [documentation index](docs/README.md) lays out the
full engineering reading path.

| Topic | Link |
|---|---|
| Architecture | [Container, component and pipeline views](docs/02-architecture/) |
| Decisions | [14 Architecture Decision Records](docs/03-decisions/) |
| Evolution | [MVP → extended system](docs/04-evolution/) |
| Model independence | [Model-agnostic inference](docs/02-architecture/model-agnostic-inference.md) |
| Deployment | [Single-node and split-RAG topologies](docs/02-architecture/deployment-topologies.md) |
| Quality | [Measured, gated evaluation](docs/06-quality/evaluation-methodology.md) |
| Operations | [Deployment and operating model](docs/05-operations/) |
| Identity and access | [Authentication, authorization, data permissions](docs/07-security/identity-and-access.md) |
| Security | [Boundaries and disclosure model](docs/07-security/) |

## What the system does

Raw documents are registered, OCR-processed when needed, partitioned, chunked,
embedded and indexed. A question is contextualized against the conversation,
retrieved through three independent channels, fused by rank, filtered for
access, reranked by a cross-encoder, and answered by a local language model —
with every claim cited.

When the corpus cannot support an answer, the system says so. That is enforced
as a contract, not requested in a prompt:
[ADR 0010](docs/03-decisions/0010-abstention-over-unsupported-answers.md).

```mermaid
flowchart LR
    A["Raw documents"] --> B["Ingest pipeline<br/><small>OCR · partition · chunk · embed</small>"]
    B --> C["Search artifacts"]
    D(["Question"]) --> E["Three-channel retrieval<br/>+ rank fusion + rerank"]
    C --> E
    E --> F{"Evidence<br/>sufficient?"}
    F -->|yes| G["Local model"] --> H(["Cited answer"])
    F -->|no| I(["Abstention"])

    classDef ok fill:#e6f4ea,stroke:#34a853,color:#202124
    classDef stop fill:#fce8e6,stroke:#d93025,color:#202124
    class H ok
    class I stop
```

## Engineering profile

| | |
|---|---|
| **Scale** | 61 modules · ~29,000 lines · 75 test modules · 12 documented releases |
| **Retrieval** | Full-text + dense + learned-sparse, unweighted reciprocal rank fusion, cross-encoder reranking |
| **Measured quality** | recall 0.789 · MRR 0.772 · nDCG 0.776 · p95 3.9 s · abstention 0.90–0.94, all CI-gated |
| **Inference** | One OpenAI-compatible contract, locally managed or external; models installable and switchable at runtime |
| **Operations** | Managed service lifecycle, process identity verification, crash-loop breaker, verified shutdown, Windows installer |
| **Deployment** | Single-node, or split ingest/retriever with checksum-verified immutable index releases |

## What this repository demonstrates

- **System design under a hard constraint.** Confidentiality is not negotiable,
  which removes the convenient architecture and forces every component to be
  local, installable and recoverable.
- **Engineering judgement, recorded.** Fourteen ADRs state what was chosen, what
  was rejected, and what each choice cost — including the decisions that were
  later revised.
- **Quality as measurement, not assertion.** A fixed evaluation set with
  correct-by-construction labels, CI gates, and a documented discipline for
  changing a threshold.
- **Production hardening, honestly documented.** Four consecutive releases spent
  isolating one class of startup failure are in the
  [release history](docs/04-evolution/release-history.md), not omitted from it.

## Repository structure

```text
.
├── README.md · CHANGELOG.md · LICENSE.md · NOTICE.md · SECURITY.md · CITATION.cff
└── docs/
    ├── 01-overview/     problem, context, quality attributes, portfolio evidence
    ├── 02-architecture/ container · component · retrieval · inference · deployment · data · lifecycle
    ├── 03-decisions/    14 Architecture Decision Records
    ├── 04-evolution/    baseline MVP · extended system · capability matrix · release history
    ├── 05-operations/   deployment model · operator workflows
    ├── 06-quality/      evaluation methodology · testing strategy · performance
    ├── 07-security/     identity and access · security model · engineering boundaries
    ├── assets/          diagrams and screenshots
    ├── demo/            walkthrough video
    └── source-notes/    diagram provenance
```

Architecture views follow the [C4 model](https://c4model.com/); decisions use
[Nygard-format ADRs](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions.html).
Diagrams are Mermaid source, rendered by GitHub and diffable in review.

## Documentation history

Every earlier state of this documentation is tagged and published as a release,
so the progression is readable rather than asserted:

| Version | Date | What it documented |
|---|---|---|
| [v2.1.0](https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases/tag/v2.1.0) | 2026-08-24 | Identity and access: authentication, admin authorization, data permissions |
| [v2.0.0](https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases/tag/v2.0.0) | 2026-08-24 | The extended system: C4 views, 12 ADRs, MVP-to-production evolution |
| [v1.2.0](https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases/tag/v1.2.0) | 2026-07-18 | Demo video walkthrough |
| [v1.1.0](https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases/tag/v1.1.0) | 2026-07-18 | UI preview, quick links, asset inventory |
| [v1.0.0](https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases/tag/v1.0.0) | 2026-05-05 | Initial showcase — the system at roughly its MVP state |

The jump from 1.x to 2.0.0 is the same transition documented in
[evolution](docs/04-evolution/): 1.x described the system before hybrid
retrieval, supervised model lifecycle, model-agnostic inference, split-node
deployment and measured quality gates existed. Reading v1.0.0 next to v2.0.0
shows what changed in the system — and in how it is reasoned about.

These version numbers describe *this documentation*. The software's own release
trail is in [release history](docs/04-evolution/release-history.md). Full detail
in the [changelog](CHANGELOG.md).

## What is intentionally not included

No production source code, model weights, prompts, API keys, `.env` files,
local paths, binaries, installers, customer or institute documents, or any
inventory that would make the private implementation straightforward to
reproduce.

For deeper review, code walkthroughs or deployable artifacts, access is handled
privately under appropriate NDA or licensing terms — see
[engineering boundaries](docs/07-security/engineering-boundaries.md).

## Copyright

Copyright © 2026 Martin Khadjavian. All rights reserved.

Developed in cooperation with the Chair of Production Engineering of E-Mobility
Components (PEM), RWTH Aachen University.
