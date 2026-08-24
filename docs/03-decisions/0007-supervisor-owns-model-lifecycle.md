# ADR 0007: A supervisor owns the model lifecycle

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [0006](0006-model-agnostic-inference-contract.md), [service lifecycle](../02-architecture/service-lifecycle.md)

## Context

Local inference processes crash. Out of memory on a long context, a driver
fault, a corrupt model file, a transient GPU error — on hardware that is also
running a desktop, these are ordinary events rather than exceptional ones.

In the MVP the model server was started by hand in its own terminal. When it
died, answering stopped until someone noticed and restarted it. On a machine
without an operations team, that is an outage measured in hours.

The obvious fix — let the control plane restart it — puts recovery logic inside
the service that depends on it. Recovery then has its own state (restart counts,
backoff windows, breaker status) living in a process whose restart would erase
it, and a bug in recovery takes the API down with it.

## Decision

A dedicated supervisor process owns the model server's lifecycle: autostart on
activation, readiness probing, crash detection, restart with backoff, and a
crash-loop breaker. It exposes that state over HTTP so the UI can show it.

The control plane never starts or stops the model server. It talks to the
inference endpoint and reports structured errors when it is unavailable.

## Consequences

**Positive**

- Model crashes self-heal without human intervention.
- Recovery state survives an API restart, because it does not live there.
- A crash loop becomes a *visible* state instead of an infinite restart loop
  hiding the actual cause.
- Model activation has a natural owner: stop the old server, start the new one,
  await readiness, report failure honestly.
- The system stays up in model-management mode when no model can run — an
  operator can fix the cause in the browser rather than the task manager.

**Negative**

- A fourth process to start, monitor and shut down.
- Its own failure mode: a dead supervisor means no recovery, so shutdown
  ordering and identity verification must account for it.
- The supervisor's child is a native process, so terminating the supervisor must
  also take that child down — which made complete shutdown a correctness
  requirement rather than a convenience.

## Alternatives considered

**Restart from the control plane.** Rejected: couples recovery to the service
being recovered, and loses recovery state on every API restart.

**A Windows service or external process manager.** Rejected: adds an
installation and permissions dependency, and the recovery policy this system
needs — probe semantics, model-aware readiness, breaker thresholds — is
application knowledge that a generic supervisor cannot express.

**Restart forever, no breaker.** Rejected: converts a broken model into an
endless loop of GPU allocations, and buries the real error in log noise.
