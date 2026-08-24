# ADR 0001: On-premises-only inference

- **Status:** Accepted
- **Realized:** Baseline (MVP)
- **Related:** [0006](0006-model-agnostic-inference-contract.md)

## Context

The corpus consists of internal engineering and research documents. The
organizations that need this system most — research institutes, engineering
departments, any organization under confidentiality obligations — are precisely
the ones that cannot send those documents to an external service. This is not a
preference to be traded against convenience; it is the condition under which the
system is permitted to exist at all.

Hosted assistants would deliver better answer quality with a fraction of the
engineering effort. That option was not available.

## Decision

Every stage that sees document content or user queries runs on hardware the
organization controls: OCR, partitioning, embedding, indexing, retrieval,
reranking and generation.

External inference endpoints are supported but opt-in, and even then intended
for a runtime elsewhere in the organization's own network rather than a public
API. Non-loopback endpoints require HTTPS unless an operator explicitly
overrides that check.

## Consequences

**Positive**

- Documents, questions and answers never leave organization-controlled hardware.
- The system works without an internet connection.
- No per-query cost, no rate limits, no vendor availability dependency.
- Deployment into restricted networks is possible at all.

**Negative**

- Answer quality is bounded by what runs on local hardware.
- GPU memory becomes a shared, contended resource that the architecture must
  manage explicitly — the reason [ADR 0009](0009-serialized-gpu-initialization.md)
  exists.
- Model lifecycle, crash recovery and installation become the system's problem
  rather than a provider's.
- Roughly the entire operations layer — supervisor, launcher, installer, health
  surfacing — is a consequence of this decision.

## Alternatives considered

**Hosted model API.** Rejected: violates the constraint that defines the
product.

**Hybrid — local embedding, hosted generation.** Rejected: retrieved passages
are sent to the generator, so the confidential content leaves the network
anyway. The split provides the illusion of privacy, not privacy.

**On-premises deployment of a commercial model.** Considered and left open. The
[inference contract](0006-model-agnostic-inference-contract.md) makes it a
configuration change rather than a redesign, should licensing ever permit it.
