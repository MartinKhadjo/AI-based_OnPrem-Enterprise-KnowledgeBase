# Quality Attributes

The non-functional requirements that shaped the architecture, in rough order of
how much they constrained the design. Each names the concrete mechanism that
serves it, so the claim can be checked against the architecture rather than
taken on trust.

## 1. Confidentiality

**Requirement.** No document, query or answer leaves organization-controlled
hardware.

**Mechanism.** Local model serving, local embedding, local reranking, embedded
vector storage. External providers are opt-in and refused over plain HTTP
outside loopback. Access control filters retrieval results deny-first and
fails closed: a chunk whose ACL cannot be evaluated is not returned.

Identity itself comes from the deployment perimeter rather than from an
application-local user store, and is honoured only from configured trusted
networks — which is what makes header-asserted identity safe rather than
forgeable. Administrative operations sit on a separate, token-guarded surface
that does not depend on a user perimeter existing at all. See
[identity and access](../07-security/identity-and-access.md).

**Cost accepted.** No frontier-model quality. The system compensates with
retrieval quality and honest abstention rather than model scale.

## 2. Answer trustworthiness

**Requirement.** An answer is either supported by the corpus and cites it, or
the system says it does not know.

**Mechanism.** Answerability is evaluated before generation and the citation
contract after it. Returned sources contain only evidence the answer actually
cited, renumbered densely. An answer that cites nothing becomes an abstention.
Abstention accuracy, citation-resolution rate and retrieval quality are gated in
CI against a fixed evaluation set.

**Cost accepted.** Measurable over-abstention on borderline questions. This is
a deliberate asymmetry: a wrong answer costs more than a refused one.

## 3. Operability without engineers

**Requirement.** Installation, start, document refresh and recovery are possible
for someone whose job is not software.

**Mechanism.** Windows installer; desktop shortcut; browser-only operation.
Service lifecycle is owned by a launcher that verifies process identity before
acting, so a foreign listener on a system port is never mistaken for the
system's own. A supervisor restarts the model server with backoff and opens a
crash-loop breaker instead of restarting forever. Health is surfaced as status
cards, not log files.

**Cost accepted.** Substantial engineering in process management and installer
work that adds no user-visible feature.

## 4. Corpus freshness at acceptable cost

**Requirement.** Adding a document must not mean reprocessing the corpus.

**Mechanism.** A registry detects new, changed and deleted files; only the delta
is processed. Deletions propagate into the search artifacts. Refresh runs as a
tracked background job with observable state.

**Cost accepted.** A registry and job system to build and keep correct — more
moving parts than a rebuild-everything script.

## 5. Vendor and model independence

**Requirement.** The system must outlive any specific model.

**Mechanism.** One OpenAI-compatible provider contract with two
implementations: a locally managed model server, or any external compatible
endpoint. Models are catalog entries that can be installed, validated and
activated at runtime; switching does not touch application code. See
[ADR 0006](../03-decisions/0006-model-agnostic-inference-contract.md).

**Cost accepted.** The abstraction only covers what the contract expresses;
model-specific features outside it are not reachable.

## 6. Predictable behaviour under concurrent load

**Requirement.** Several users on one GPU must not produce failures that look
like corruption.

**Mechanism.** Retrieval and reranking run under a bounded queueing semaphore so
concurrent requests cannot issue unbounded GPU passes next to the model server.
Generation has its own semaphore and rejects with an explicit status when
saturated. Startup is serialized: warmup waits for the model server rather than
racing it for GPU memory.

**Cost accepted.** Lower peak throughput than an unbounded design, in exchange
for a system that degrades visibly instead of crashing.

## 7. Deployability across a network

**Requirement.** A GPU workstation should be able to serve an office without
each machine reprocessing the corpus.

**Mechanism.** Split-RAG: an ingest node publishes immutable index releases to a
shared path; retriever clients validate a manifest and switch a pointer
atomically. A failed copy, checksum or integrity check leaves the previous
release active. See [deployment topologies](../02-architecture/deployment-topologies.md).

**Cost accepted.** Release manifests, checksum inventories and pointer-switch
logic — a distribution problem on top of a retrieval problem.

## 8. Maintainability under a single maintainer

**Requirement.** The system must remain changeable by one person over years.

**Mechanism.** Each production defect becomes a named regression test that
documents the observed symptom, not just the assertion. Contract tests pin
cross-cutting invariants — product identity across six files, service shutdown
completeness, no console windows, tree synchronization between edition trees.
Architecture decisions are recorded with their consequences.

**Cost accepted.** A test suite that grows faster than the feature set.

## Explicit trade-offs

| Chosen | Over | Reason |
|---|---|---|
| Local models | Frontier model quality | Confidentiality is not negotiable |
| Abstention | Answer coverage | A confident wrong answer destroys trust in the whole corpus |
| Multiple storage layers | One database | Each stage stays inspectable and independently replaceable |
| Bounded concurrency | Peak throughput | Visible degradation beats resource exhaustion |
| Incremental ingest | Simpler full rebuild | Rebuild cost grows with the corpus; edit cost should not |
| Documentation-only publication | Public source code | Protects the asset while still evidencing the engineering |
