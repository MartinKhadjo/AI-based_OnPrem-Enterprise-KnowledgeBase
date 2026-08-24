# Problem Statement

## The situation

Organizations accumulate knowledge in documents: technical manuals, reports,
specifications, presentations, scanned records. That knowledge is searchable
only by filename and folder, which means it is effectively searchable by whoever
already knows where it is. Everyone else asks a colleague.

The obvious modern answer — upload everything to a hosted assistant — is
unavailable to a large class of organizations. Research institutes, engineering
departments, medical and legal practices, and any organization under
confidentiality obligations cannot send internal documents to an external
service, regardless of the vendor's assurances.

## The constraint that shapes everything

**No document, no query and no answer may leave the organization's own
hardware.**

This single constraint invalidates most of the convenient architecture. There is
no managed vector database, no hosted embedding API, no frontier model behind a
key. Every component — document processing, OCR, embedding, indexing,
reranking, generation — must run on hardware the organization controls, be
installable by someone who is not a Python developer, and keep working without
an internet connection.

## What the system does

It converts a folder of raw documents into a queryable knowledge base that
answers in natural language and cites its evidence.

```mermaid
flowchart LR
    A["Raw documents<br/><small>PDF · DOCX · PPTX · scans</small>"] --> B["Ingest pipeline<br/><small>OCR · partition · chunk · embed</small>"]
    B --> C["Search artifacts<br/><small>chunk store · lexical index · vector index</small>"]
    D(["User question"]) --> E["Retrieval + reranking"]
    C --> E
    E --> F["Local language model"]
    F --> G(["Cited answer<br/><small>or an honest abstention</small>"])

    classDef input fill:#e8f0fe,stroke:#4285f4,color:#202124
    classDef process fill:#e6f4ea,stroke:#34a853,color:#202124
    classDef output fill:#fef7e0,stroke:#fbbc04,color:#202124
    class A,D input
    class B,C,E,F process
    class G output
```

## What "answering" has to mean here

A knowledge base that invents plausible answers is worse than no knowledge base,
because it is trusted. Three properties are therefore non-negotiable and are
enforced as contracts rather than encouraged by prompt wording:

1. **Every answer cites its evidence.** Returned sources contain only the
   passages the answer actually cited — not everything retrieval happened to
   find. An answer that cites nothing is converted into an abstention.
2. **Not knowing is a valid outcome.** When the corpus does not support an
   answer, the system says so in a fixed sentence rather than generalizing from
   whatever text was nearest. Abstention accuracy is a measured, gated metric.
3. **A model outage is an error, not an answer.** Generation failures surface as
   structured errors, never as degraded prose.

## Who operates it

Not a platform team. The system is installed by a Windows installer, started
from a desktop shortcut, and operated through a browser by domain experts whose
job is not software. That shapes the architecture as much as the privacy
constraint does: service lifecycle, crash recovery, health surfacing and index
updates have to work without a terminal.

## Non-goals

- **Not a general-purpose chatbot.** Questions outside the corpus are answered
  with an abstention, by design.
- **Not multi-tenant SaaS.** One installation serves one organization's corpus.
- **Not a document editor.** Raw files are input; the system never modifies them.
- **Not model-locked.** The system is deliberately independent of any specific
  model or vendor — see [model-agnostic inference](../02-architecture/model-agnostic-inference.md).
