# Extended System

The production increment. Every mechanism below answers a failure the
[baseline](baseline-mvp.md) exhibited — none of it was designed up front.

```mermaid
timeline
    title From proof of concept to deliverable system
    section Baseline
        Working end to end : Three terminals : Dense retrieval : One fixed model
    section Answer quality
        Hybrid retrieval : Three channels, rank fusion
        Reranking : Cross-encoder precision stage
        Abstention contract : Citation enforcement : Unanswerable probes
    section Operability
        Managed launcher : Process identity : Ordered startup
        Supervisor : Crash recovery : Breaker
        Installer : Browser-only operation
    section Trust and scale
        Access control : Deny-first, fail-closed
        Model catalog : Runtime model changes
        Split-RAG : Immutable index releases
        Quality gates : Measured, not asserted
```

## Four directions of work

### 1. Answer quality became measurable and enforced

Retrieval went from one channel to three, fused by rank and cut back by a
cross-encoder. Answers stopped being whatever the model produced: an
answerability gate runs before generation, citation enforcement after it, and an
answer that cites nothing becomes an abstention.

The part that makes this more than a feature list is that it is **measured**. A
fixed evaluation set with correct-by-construction relevance labels, curated
unanswerable probes, and CI gates on retrieval quality, abstention accuracy and
citation resolution. The reranker no-op incident — a silently misconfigured
reranker degrading answers with no error anywhere — is why measurement came
before further features.

### 2. The system became operable by non-engineers

Three terminals became an installer and a desktop shortcut. Behind that:

- A launcher that owns service startup, verifies process identity before acting,
  and serializes GPU initialization.
- A supervisor that restarts the model server with backoff and opens a
  crash-loop breaker instead of restarting forever.
- Health surfaced as status cards rather than log files.
- Shutdown that verifies termination rather than trusting a delivered signal.

None of this is visible as a feature. All of it is what separates software that
works on the author's machine from software that can be handed over.

### 3. The system stopped depending on one model

An OpenAI-compatible inference contract with two implementations — a locally
managed server or any external compatible endpoint — plus a model catalog with
an install → validate → activate lifecycle. Validation runs a candidate in a
throwaway runtime, so the system is never live with an unverified model.

Changing the model became an operator action in a browser rather than a
deployment.

### 4. The system became deployable across an organization

Split-RAG: one ingest node publishes immutable index releases; retriever clients
verify checksums and switch a pointer atomically, with any failure leaving the
previous release active. Three editions — Full, Ingest, Retriever — built from
one source tree with a synchronization gate that fails the build if the edition
trees diverge.

## Cross-cutting engineering

The parts that do not appear in a feature list and take a large share of the
effort:

| Area | What was built |
|---|---|
| **Regression discipline** | Each production defect becomes a named test that documents the observed symptom — not just an assertion, but the failure it prevents recurring |
| **Contract tests** | Cross-cutting invariants pinned: product version consistent across six files, shutdown completeness, no console windows during ingest, edition-tree synchronization |
| **Observability** | Structured logs with request correlation, job state transitions, health endpoints separating liveness from readiness from worker state |
| **Release engineering** | Version contract, checksum inventories, release evidence records, reproducible installer builds |
| **Concurrency control** | Bounded semaphores for retrieval and generation, so overload degrades visibly instead of exhausting the GPU |
| **Backup and retention** | Databases backed up through their own interface and integrity-checked; child logs rotate on start with bounded generations |

## What did not change

Worth stating, because it is the part that was right the first time:

- Raw input and processed artifacts stay separate; the system never searches the
  raw folder.
- Every pipeline stage persists inspectable output.
- Everything runs on organization-controlled hardware.
- The browser is the only interface a normal user needs.

## Current state

61 modules, roughly 29,000 lines of application code, 75 test modules, twelve
documented releases with a handoff record for each. The
[release history](release-history.md) shows what each one changed and why.
