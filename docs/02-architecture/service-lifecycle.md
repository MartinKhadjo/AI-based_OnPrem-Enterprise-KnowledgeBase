# Service Lifecycle

Four processes have to start in the right order, stay healthy on hardware that
occasionally misbehaves, recover from crashes without human intervention, and
shut down completely. On a machine operated by someone who is not an engineer,
lifecycle management *is* the product experience.

## Startup is serialized, not parallel

Starting everything at once is faster on paper and unreliable in practice. GPU
initialization is the reason: several components want GPU memory during startup —
the inference server loading a model, the embedding model, the reranker. Racing
them produced a reproducible class of startup failure that looked like random
corruption.

```mermaid
sequenceDiagram
    autonumber
    participant L as Launcher
    participant S as Supervisor
    participant M as Model server
    participant A as RAG API
    participant U as Web UI

    L->>L: resolve configuration and ports
    L->>L: verify no foreign listener holds a system port
    L->>S: start
    S-->>L: ready
    S->>M: autostart active model
    M-->>S: ready
    Note over L,M: the launcher waits here — GPU work is a critical section
    L->>A: start
    A->>A: warmup (holds a retrieval slot)
    A-->>L: ready
    L->>U: start
    U-->>L: ready
    L->>L: record state: ready
```

The ordering constraint is explicit: **the launcher waits for the model server
before starting anything else that touches the GPU.** Warmup holds a retrieval
slot while it runs, so the first real request cannot race it.

The reranker loads lazily on first use rather than at startup — the last step in
a sequence of changes that turned an unreliable start into a deterministic one.

## Port selection and identity

Before starting a service, the launcher checks whether the intended port is
free. If it is occupied, an alternative is selected — with one exception: a
service whose role requires a fixed, published port fails loudly rather than
moving silently.

Every started process is recorded with a **creation-time token**. Process IDs are
reused by the operating system; a recorded PID alone is not proof of identity.
Every subsequent action — health check, restart, shutdown — verifies the token.

Health probes check for a service identity marker, so an unrelated process that
happens to answer HTTP 200 on a system port is never accepted as a healthy own
service.

## The supervisor's state machine

Inference processes crash: out of memory, driver faults, corrupt model files.
Recovery has to be automatic, bounded, and honest about giving up.

```mermaid
stateDiagram-v2
    [*] --> Idle: no model active
    Idle --> Starting: model activated
    Starting --> Healthy: readiness probe passes
    Starting --> Failed: did not become ready

    Healthy --> Crashed: process exited
    Healthy --> Degraded: probes failing
    Degraded --> Healthy: probes recover
    Degraded --> Crashed: process exited

    Crashed --> Backoff: within crash budget
    Backoff --> Starting: retry
    Crashed --> BreakerOpen: crash budget exhausted

    BreakerOpen --> Idle: operator resets
    Failed --> Idle: operator intervenes

    note right of BreakerOpen
        System stays up in
        model-management mode.
        Operator can install or
        activate a different model.
    end note
```

The **crash-loop breaker** is the part that matters. A supervisor that restarts
forever turns a broken model into an infinite loop of GPU allocations and log
noise, and hides the actual problem. Counting crashes within a window and
opening a breaker converts an invisible loop into a visible, actionable state —
and the rest of the system stays up, so an operator can fix the cause through
the browser instead of the task manager.

## Shutdown must be complete

Shutdown is where "mostly working" becomes a support call. A service that
survives a stop holds file locks, keeps a port bound, holds GPU memory, and
makes the next start fail with "already running".

Three rules, each of them the fix for a real failure:

**Success means verified death, not a delivered signal.** A termination request
returning success only means the signal was delivered. A console-less service
process ignores a soft close entirely and keeps serving. Success is declared
only after the process identity has actually disappeared, escalating to a forced
termination in between.

**A tree termination must not include the terminator.** When shutdown is
triggered from the browser, the process performing it is a *child* of the very
service it terminates first. A naive tree kill takes the terminator down with
its target, leaving the remaining services running and the recorded state
claiming everything is fine. The termination scope is therefore computed first:
if the terminating process is inside the target tree, descendants are terminated
individually and the terminator's own branch is spared.

**State records the transition, not just its end.** The stopping phase is
written before the first termination, so a shutdown interrupted halfway is
visible as an interrupted shutdown. A subsequent start recognizes leftovers from
an unfinished transition and clears them, instead of refusing with "already
running" and leaving the operator to find the task manager.

```mermaid
flowchart TB
    trigger(["Shutdown requested"]) --> mark["Record: stopping<br/><small>with owner identity</small>"]
    mark --> scope{"Is the terminating<br/>process inside<br/>the target tree?"}
    scope -->|no| tree["Terminate tree<br/><small>children included</small>"]
    scope -->|yes| safe["Terminate descendants individually<br/><small>own branch spared</small>"]
    tree --> verify{"Identity gone?"}
    safe --> verify
    verify -->|no| force["Escalate to forced termination"] --> verify
    verify -->|yes| next{"More services?"}
    next -->|yes| scope
    next -->|no| done["Record: stopped<br/><small>with per-service results</small>"]

    classDef ok fill:#e6f4ea,stroke:#34a853,color:#202124
    classDef check fill:#fef7e0,stroke:#fbbc04,color:#202124
    class done ok
    class scope,verify,next check
```

## Why this is in the architecture documentation

Lifecycle management produces no feature a user can point at, and it is where a
large share of this system's engineering went. On a machine without an operations
team, "it starts, it recovers, it stops completely" is not infrastructure work
beneath the architecture — it is the property that decides whether the software
is usable at all.
