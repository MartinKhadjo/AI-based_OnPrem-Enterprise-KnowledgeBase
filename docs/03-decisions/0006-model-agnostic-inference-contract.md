# ADR 0006: Model-agnostic inference contract

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [0001](0001-on-premises-only-inference.md), [0007](0007-supervisor-owns-model-lifecycle.md), [model-agnostic inference](../02-architecture/model-agnostic-inference.md)

## Context

The MVP was built around one specific model file, started by hand. Changing the
model meant editing paths, restarting services manually, and hoping nothing else
depended on that model's behaviour.

That is untenable over the life of the system for three reasons. Local models
improve every few months, and a system that cannot follow falls behind on
quality it could have had for free. Different deployments have different
hardware — the model that fits a workstation is not the model that fits a
laptop. And some organizations already run a shared inference host, and would
reasonably expect this system to use it rather than duplicate it.

## Decision

Define **one inference contract** — an OpenAI-compatible surface — with two
implementations selected by configuration:

- `local-gguf` — a model server this system starts, probes and restarts.
- `openai-compatible` — any external compatible endpoint, including common
  self-hosted runtimes addressed by name.

Provider selection is resolved once at startup into a validated selection.
External endpoints are probed before the stack is declared ready, and
non-loopback endpoints must use HTTPS unless explicitly overridden.

Models themselves are catalog entries with an install → validate → activate
lifecycle, changeable at runtime through the browser.

## Consequences

**Positive**

- Changing the model is an operator action, not a deployment.
- The same build serves a standalone workstation and an organization with a
  shared inference host.
- Validation runs a candidate in a throwaway runtime before activation, so the
  system is never live with an unverified model.
- Application logic above the contract — prompting, citation enforcement,
  abstention, memory — is written once.

**Negative**

- The abstraction covers only what the contract expresses. Runtime-specific
  features outside that surface are unreachable.
- It does not equalize quality: a smaller model abstains more often. The
  contract makes a swap possible, not free.
- Two code paths to keep working, and an external provider adds failure modes
  the local path does not have — network partitions, authentication, version
  drift.
- Embedding and reranking are deliberately *not* behind the contract. Moving
  them across a network hop would defeat both their latency profile and the
  confidentiality guarantee of [ADR 0001](0001-on-premises-only-inference.md).

## Alternatives considered

**Bind to one runtime.** Rejected: guarantees a rewrite on someone else's
schedule.

**A full abstraction layer over multiple provider SDKs.** Rejected: far more
surface to maintain, and it would encode assumptions from each vendor's client
library. The OpenAI-compatible surface is a de-facto standard that local
runtimes already implement — adopting it costs nothing and covers the field.

**Allow plain HTTP to any endpoint.** Rejected as a default. An unencrypted
model endpoint carries every question and every retrieved passage in the clear,
which contradicts the system's reason for existing. It remains available as an
explicit override for isolated network segments.
