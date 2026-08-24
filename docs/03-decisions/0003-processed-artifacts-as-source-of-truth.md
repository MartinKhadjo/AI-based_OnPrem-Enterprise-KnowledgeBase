# ADR 0003: Processed artifacts as the source of truth

- **Status:** Accepted
- **Realized:** Baseline (MVP)
- **Related:** [data architecture](../02-architecture/data-architecture.md)

## Context

A retrieval system needs a defensible answer to "what exactly is being
searched?" The tempting answer is "the documents" — read the folder, extract
text, answer. It is simple until any of the following happens:

- The system exports a chat transcript into a folder that is being indexed, and
  starts citing its own output as a source.
- A chunking change requires re-running OCR on the entire corpus because nothing
  intermediate was kept.
- An answer is wrong and there is no way to tell whether OCR, partitioning or
  chunking caused it, because none of them left anything behind.
- The vector index and the stored text disagree, and no layer is authoritative.

## Decision

The raw folder is **input only**. The system never writes to it and never
searches it directly.

Every pipeline stage persists its output as a durable artifact: OCR text, parsed
elements, chunk records, lexical index, vector index, chat state. Retrieval
operates exclusively on these artifacts, and passage text is always read from
the chunk store — never from the vector index.

## Consequences

**Positive**

- Self-indexing is structurally impossible: system output never lands in system
  input.
- Every stage is inspectable. "Where did this go wrong?" is answered by looking
  at what a stage produced.
- Expensive deterministic work (OCR) is computed once and cached.
- The vector backend is replaceable, because it holds no authoritative text.
- Users keep their own file organization; the system imposes nothing on it.

**Negative**

- Storage duplication: the corpus exists as originals plus several derived
  representations.
- Staleness becomes possible, which is why a registry and incremental refresh
  are required rather than optional.
- Deletion has to propagate explicitly into every derived layer. A missed
  propagation means deleted documents still appear as evidence — a correctness
  bug, and one the pipeline must actively prevent.

## Alternatives considered

**Search the raw folder directly.** Rejected: no caching, no inspectability, and
an open path to self-indexing.

**One database for everything.** Rejected: the layers have genuinely different
access patterns — full-text search, vector similarity, relational chat state.
Forcing them into one engine means one of them is served badly.

**Keep intermediate stages in memory.** Rejected: it makes the pipeline
unobservable, and any failure restarts everything from the beginning.
