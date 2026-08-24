# Deployment Topologies

The same system ships in two shapes. Which one applies is a deployment decision,
not a different product: the retrieval and answer paths are identical.

## Topology A — single node

Everything on one machine. Documents, processing, indexes, inference and the
browser interface.

```mermaid
flowchart LR
    subgraph node["Workstation or server"]
        ui["Web UI"] --> api["RAG API"]
        api --> llm["Model server"]
        api --> store[("Processed artifacts")]
        worker["Ingest worker"] --> store
        raw[("Raw documents")] --> worker
    end
    user(["User"]) --> ui

    classDef svc fill:#e8f0fe,stroke:#1a73e8,color:#202124
    classDef store fill:#f1f3f4,stroke:#5f6368,color:#202124
    class ui,api,llm,worker svc
    class store,raw store
```

Suitable for an individual, a small team sharing one machine, or evaluation.
The limit is arithmetic: ingest is minutes of GPU-bound work per document batch,
and it competes with inference for the same GPU.

## Topology B — split RAG

One node ingests. Many nodes answer.

```mermaid
flowchart TB
    subgraph ingest["Ingest node — GPU workstation"]
        iraw[("Raw documents")] --> ipipe["OCR · partition · chunk<br/>embed · index"]
        ipipe --> irel["Release builder<br/><small>manifest + checksum inventory</small>"]
    end

    share[("Network share<br/><small>immutable index releases</small>")]
    irel -->|publish| share

    subgraph clients["Retriever clients — employee machines"]
        direction LR
        c1["Client A<br/><small>sync · retrieve · generate</small>"]
        c2["Client B"]
        c3["Client C"]
    end

    share -->|"pull · validate · switch"| c1
    share --> c2
    share --> c3

    classDef proc fill:#e8f0fe,stroke:#1a73e8,color:#202124
    classDef store fill:#f1f3f4,stroke:#5f6368,color:#202124
    classDef client fill:#e6f4ea,stroke:#34a853,color:#202124
    class ipipe,irel proc
    class iraw,share store
    class c1,c2,c3 client
```

The expensive, occasional work happens once on capable hardware. The cheap,
frequent work happens where the user is. Each client keeps a local copy of the
index and runs its own inference, so answering does not depend on the ingest
node being reachable — or being up at all.

### Editions

| Edition | Contains | Deployed on |
|---|---|---|
| **Full** | Ingest and retrieval, single node | Standalone workstation |
| **Ingest** | Processing pipeline and release publishing | The GPU node |
| **Retriever** | Sync, retrieval, generation, UI | Employee machines |

## Immutable index releases

Publishing an index over a network share to machines that are actively serving
queries is where naive designs corrupt themselves: a client reading a half-copied
index gets an index that is neither the old one nor the new one.

Releases are therefore **immutable and switched atomically**.

```mermaid
sequenceDiagram
    autonumber
    participant I as Ingest node
    participant S as Network share
    participant C as Retriever client

    I->>I: build release, compute checksum inventory
    I->>S: write release directory
    I->>S: write manifest
    Note over S: previous release still current

    C->>S: read manifest
    C->>C: copy release to local staging
    C->>C: verify every checksum
    C->>C: integrity-check the stores

    alt verification passed
        C->>C: switch pointer atomically
        Note over C: queries now use the new release
    else any check failed
        C->>C: discard staging, keep previous pointer
        Note over C: still serving the previous release
    end
```

Four properties make this safe:

1. **Complete checksum inventory.** Every file in a release is hashed at build
   time; a client verifies before switching, not after.
2. **Databases copied through their own backup interface**, not as raw file
   copies — a file-level copy of a live database can capture an inconsistent
   state. Copies are integrity-checked before acceptance.
3. **No hard links across releases.** A release is a genuinely separate set of
   files; nothing in a new release can mutate an older one.
4. **Failure leaves the previous release active.** A failed copy, a checksum
   mismatch or an integrity failure aborts the switch. The client keeps
   answering from what it already had.

The worst realistic outcome is a client that is one release behind. There is no
path to a corrupted or partially updated index.

Recorded as [ADR 0008](../03-decisions/0008-immutable-index-releases.md).

## Choosing a topology

| Question | Single node | Split RAG |
|---|---|---|
| One machine or many? | One | Many |
| Is there a GPU per user? | Not required | Each client benefits from one |
| How often does the corpus change? | Any | Batch updates work best |
| Must answering survive server downtime? | N/A | Yes — clients are independent |
| Operational complexity | Lower | A share, a publish step, a sync step |
