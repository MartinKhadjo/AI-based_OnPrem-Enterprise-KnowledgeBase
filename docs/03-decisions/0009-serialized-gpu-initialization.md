# ADR 0009: Serialized GPU initialization

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [0005](0005-cross-encoder-reranking.md), [service lifecycle](../02-architecture/service-lifecycle.md)

## Context

Three components want GPU memory during startup: the inference server loading a
model, the embedding model, and the reranker. Starting services in parallel is
faster and was the original design.

It was also the source of the system's most expensive class of bug. Startup
failures were intermittent, hardware-dependent, and presented as crashes with no
useful error — a native process disappearing during model load, or a first
request failing in a way that looked like corruption rather than contention.
Reproducing them required repeated cold starts, and any change appeared to fix
them for as long as timing happened to shift.

Several releases went into isolating this. The conclusion: **concurrent GPU
initialization is a critical section**, and the system had been treating it as
parallelizable work.

## Decision

Serialize everything that touches the GPU during startup:

1. The supervisor starts and brings the model server up; the launcher **waits**
   for readiness before starting anything else.
2. API warmup holds a retrieval slot while it runs, so the first real request
   cannot race it.
3. The reranker loads lazily on first use rather than during startup.
4. Half-precision reranker inference is disabled on the reference hardware — the
   half-precision *load* was itself a racing party.

## Consequences

**Positive**

- Cold starts became deterministic. The failure class disappeared.
- Failures that remain are attributable: a service that does not become ready
  fails with its own log rather than a timing artifact.
- The ordering constraint is explicit in the code and in this document, so a
  future change cannot silently reintroduce parallel initialization.

**Negative**

- Startup takes longer — by design. The model must be ready before other
  services begin.
- Lazy reranker loading moves the cost to the first query, making it slower than
  subsequent ones.
- Full-precision reranking measures slightly worse than half precision on the
  evaluation set. The shipping numbers are the full-precision ones; the
  half-precision figures are recorded in the results history as unattainable on
  this hardware rather than quietly presented as achieved.
- The constraint is hardware-specific. On different hardware some of it may be
  unnecessary — but the failure mode is severe and intermittent enough that
  relaxing it requires evidence, not optimism.

## Alternatives considered

**Parallel start with retry.** Rejected: retries around a resource race produce
a system that usually works, which is the hardest kind to operate. The
underlying contention is still there.

**Explicit GPU memory reservation.** Rejected: requires each component to know
the others' requirements, and those change with every model swap — directly
against [ADR 0006](0006-model-agnostic-inference-contract.md).

**Move the reranker to CPU.** Considered. It removes one competitor for GPU
memory at a significant latency cost, and remains a valid option for
deployments without a capable GPU.
