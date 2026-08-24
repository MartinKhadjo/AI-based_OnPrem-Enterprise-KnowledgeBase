# Data Architecture

The system uses several storage layers rather than one database. That is more
moving parts on purpose: each layer solves a problem the others solve badly, and
each stage of the pipeline leaves durable, inspectable output.

## From raw input to searchable knowledge

![End-to-end ingest and retrieval pipeline from raw input to cited answer](../assets/raw-to-searchable-knowledge.png)

```mermaid
flowchart LR
    raw[("Raw documents")] --> reg["Registry scan<br/><small>new · changed · deleted</small>"]
    reg --> stage["Staging<br/><small>optional fast working copy</small>"]
    stage --> ocr["OCR<br/><small>scanned PDFs and images</small>"]
    ocr --> part["Partitioning<br/><small>normalized elements</small>"]
    part --> chunk["Chunking<br/><small>retrieval-sized passages</small>"]
    chunk --> embed["Embedding<br/><small>and lexical features</small>"]
    embed --> idx["Index update"]

    idx --> cs[("Chunk store")]
    idx --> li[("Lexical index")]
    idx --> vi[("Vector index")]

    classDef stage fill:#e8f0fe,stroke:#1a73e8,color:#202124
    classDef store fill:#f1f3f4,stroke:#5f6368,color:#202124
    class reg,stage,ocr,part,chunk,embed,idx stage
    class raw,cs,li,vi store
```

Each arrow is a stage boundary with persisted output. When answers are wrong,
the question "at which stage did this go wrong?" is answerable by looking at
what that stage produced, rather than by re-running the pipeline with print
statements.

## Storage layers

| Layer | Holds | Why it is separate |
|---|---|---|
| **Raw folder** | Original documents, owned by users | Never written by the system; the organization's own file discipline stays intact |
| **OCR output** | Extracted text from scans and images | OCR is expensive and deterministic — cache it, never redo it |
| **Parsed elements** | Normalized document structure | Chunking strategies change; parsing should not have to rerun when they do |
| **Chunk records** | Retrieval-sized passages with metadata | The unit retrieval actually operates on |
| **Chunk store** | Authoritative passage text and metadata | Single source of truth for what a passage says |
| **Lexical index** | Full-text search structures | Exact-term retrieval, a different access pattern from vectors |
| **Vector index** | Dense and optional sparse vectors | Similarity search, replaceable without touching the text |
| **Chat store** | Conversations, memory state, exports | Conversational continuity is user data with a different lifecycle from the corpus |

## The rule that holds it together

**Raw files are input. Processed artifacts are the searchable truth.**

The system never searches the raw folder and never writes to it. This prevents
self-indexing — the failure where a system's own output (an export, a log, a
generated report) lands back in its input folder and is ingested as source
material, at which point the corpus starts citing itself.

Passage text is always read from the chunk store, never from the vector index.
Vector backends store what they need for similarity; treating them as a text
store is how text and embeddings drift apart.

## Incremental refresh

![Incremental refresh sequence from browser action to background worker completion](../assets/incremental-ingest-sequence.png)

```mermaid
sequenceDiagram
    autonumber
    participant U as Web UI
    participant A as RAG API
    participant W as Ingest worker
    participant R as Registry
    participant S as Stores

    U->>A: trigger refresh
    A->>A: create job (queued)
    A-->>U: job id
    W->>A: claim job
    A->>A: job running
    W->>R: scan for changes
    R-->>W: new, changed, deleted
    W->>W: process delta only
    W->>S: update chunk, lexical and vector stores
    W->>S: propagate deletions
    W->>A: job finished
    loop until terminal
        U->>A: poll status
        A-->>U: stage and progress
    end
```

Full reprocessing cost grows with the corpus. Edit cost should not. The registry
detects what actually changed, and only that is reprocessed.

Deletion propagation is the part that is easy to get wrong and expensive to miss:
a document removed from the raw folder must disappear from the chunk store, the
lexical index and the vector index. A deleted document that still surfaces as
answer evidence is a correctness failure, not a staleness annoyance.

## Job state is durable

Refresh runs as a job with recorded state, not as an in-flight background task.
A worker that dies mid-job leaves a job in a recoverable state rather than a
silently vanished operation. Jobs that began before the current process started
cannot be running inside it — which is how abandoned jobs are recognized after a
restart instead of appearing to run forever.

## Backup and retention

Databases are backed up through their own backup interface and integrity-checked,
not copied as raw files. Child-process logs rotate on start with a bounded number
of generations, so a long-running installation cannot fill its disk with logs
from months of restarts.
