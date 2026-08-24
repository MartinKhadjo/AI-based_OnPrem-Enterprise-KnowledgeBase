# Documentation Index

This documentation describes an on-premises, retrieval-augmented knowledge base
that turns internal documents into cited, evidence-based answers. It is written
for technical readers who want to assess the engineering behind the system
without access to the private source code.

The architecture sections describe the **current system**. The evolution section
shows how it got there, from the original MVP to the extended production
increment.

## Reading paths

**Recruiter or hiring manager — about 10 minutes**

1. [Problem statement](01-overview/problem-statement.md) — what the system solves and why it exists.
2. [System context](01-overview/system-context.md) — one diagram, the whole picture.
3. [Capability matrix](04-evolution/capability-matrix.md) — MVP versus extended system at a glance.
4. [Portfolio evidence](01-overview/portfolio-evidence.md) — what this demonstrates as engineering work.

**Engineer or technical interviewer — about 45 minutes**

1. [Quality attributes](01-overview/quality-attributes.md) — the constraints that shaped every decision.
2. [Container view](02-architecture/container-view.md) and [component view](02-architecture/component-view.md) — the runtime structure.
3. [Retrieval pipeline](02-architecture/retrieval-pipeline.md) — the three-channel fusion and why single-channel retrieval was not enough.
4. [Model-agnostic inference](02-architecture/model-agnostic-inference.md) — how the system stays independent of any one model or vendor.
5. [Deployment topologies](02-architecture/deployment-topologies.md) — single-node and split-RAG.
6. [Identity and access](07-security/identity-and-access.md) — who is calling, who may administer, what they may see.
7. [Architecture decisions](03-decisions/) — the reasoning, in Nygard-format ADRs.
8. [Evaluation methodology](06-quality/evaluation-methodology.md) — how quality is measured rather than asserted.

## Sections

| Section | Contents |
|---|---|
| [01 Overview](01-overview/) | Problem statement, system context, quality attributes, portfolio evidence |
| [02 Architecture](02-architecture/) | Container and component views, retrieval pipeline, inference abstraction, deployment topologies, data architecture, service lifecycle |
| [03 Decisions](03-decisions/) | Architecture Decision Records |
| [04 Evolution](04-evolution/) | Baseline MVP, extended system, capability matrix, release history |
| [05 Operations](05-operations/) | Deployment model, operator and developer workflows |
| [06 Quality](06-quality/) | Testing strategy, evaluation methodology, performance and scalability |
| [07 Security](07-security/) | Identity and access model, security and privacy, engineering boundaries |

## Diagram conventions

Diagrams are written as [Mermaid](https://mermaid.js.org/) source and render
directly on GitHub. They live in the document they explain, so a change to the
architecture and a change to its diagram happen in the same commit and show up
in the same diff.

The five raster diagrams in [`assets/`](assets/) predate this convention. They
are extracted from the original technical manual and are kept as-is; their
provenance is recorded in [source-notes](source-notes/diagram-provenance.md).

The architecture views follow the [C4 model](https://c4model.com/): context
(level 1), containers (level 2) and components (level 3). Level 4 — code — is
deliberately out of scope for a public repository; see
[engineering boundaries](07-security/engineering-boundaries.md).
