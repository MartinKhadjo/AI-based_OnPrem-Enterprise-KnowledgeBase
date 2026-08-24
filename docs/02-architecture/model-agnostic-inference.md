# Model-Agnostic Inference

A knowledge base outlives the model it was built around. Models are replaced
every few months; corpora, access rules and operational habits last years.
Binding application logic to one model or one runtime guarantees a rewrite on a
schedule set by someone else.

The system therefore treats inference as a **contract with interchangeable
implementations**, not as a dependency.

```mermaid
flowchart TB
    app["Answer construction<br/><small>prompt · generation · citation enforcement</small>"]

    app --> contract{{"<b>Inference contract</b><br/><small>OpenAI-compatible surface</small>"}}

    contract --> managed["<b>Locally managed</b><br/><small>kind: local-gguf</small>"]
    contract --> external["<b>External endpoint</b><br/><small>kind: openai-compatible</small>"]

    managed --> sup["Supervisor<br/><small>lifecycle owner</small>"]
    sup --> server["Local model server<br/><small>started, probed, restarted</small>"]
    server --> weights[("Installed model<br/><small>from the catalog</small>")]

    external --> gate{"Endpoint policy"}
    gate -->|"loopback"| ok1["accepted"]
    gate -->|"HTTPS"| ok2["accepted"]
    gate -->|"plain HTTP,<br/>non-loopback"| refused["<b>refused</b><br/><small>unless explicitly overridden</small>"]
    ok1 & ok2 --> remote["Self-hosted runtime<br/><small>elsewhere in the network</small>"]

    classDef contract fill:#1a73e8,stroke:#174ea6,color:#ffffff
    classDef impl fill:#e8f0fe,stroke:#1a73e8,color:#202124
    classDef deny fill:#fce8e6,stroke:#d93025,color:#202124
    classDef ok fill:#e6f4ea,stroke:#34a853,color:#202124
    class contract contract
    class managed,external,sup,server,remote impl
    class refused deny
    class ok1,ok2 ok
```

## Two kinds, one surface

| | **Locally managed** | **External endpoint** |
|---|---|---|
| Lifecycle | The system starts, probes, restarts and stops the process | Someone else's problem |
| Deployment | Everything on one machine | Runtime elsewhere in the network |
| Model changes | Through the catalog, at runtime | On the remote runtime |
| Transport policy | Loopback | HTTPS required outside loopback |
| Used when | Single-workstation and client installs | A shared GPU host already serves the organization |

The application layer above the contract sees no difference. Prompt
construction, citation enforcement, the abstention path and chat memory are
identical in both cases.

## The provider resolution

Provider selection happens once at startup and produces a validated selection —
kind, display name, endpoint, and whether the system manages the lifecycle.
Selection is by alias, so common runtimes are named directly rather than
requiring users to know they are OpenAI-compatible.

Endpoint normalization is intentionally forgiving about the shape of a URL and
strict about its transport. Trailing slashes, a missing version path and mixed
casing are normalized; a non-loopback endpoint over plain HTTP is refused.

That refusal is a deliberate default, not an oversight. The system exists
because its data must not travel carelessly, and an unencrypted model endpoint
across a network carries every question and every retrieved passage in the
clear. An operator who genuinely needs it — an isolated lab segment, a
mid-migration setup — can override it explicitly. The point is that it cannot
happen *by accident*.

Before the stack is declared ready, a configured external provider is probed:
does it answer, does it list models, does it behave like the contract says. A
provider that is unreachable at startup is a recorded, surfaced issue rather
than a failure that only appears when a user asks the first question.

## Models as catalog entries

Model-agnostic at the runtime level is only half the property. The other half is
being able to change the *model* without reinstalling anything.

Models are catalog entries with a lifecycle:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Available: listed in catalog
    Available --> Installing: operator installs
    Installing --> Installed: download verified
    Installing --> Failed: checksum or size mismatch
    Failed --> Available: retry
    Installed --> Validating: operator validates
    Validating --> Validated: throwaway runtime answers correctly
    Validating --> Installed: validation failed
    Validated --> Active: operator activates
    Active --> Validated: another model activated
    Active --> [*]
```

Validation runs the candidate model in a **throwaway runtime** before it is
allowed to become active. A model that cannot load, cannot answer, or does not
fit available memory is rejected while the current model keeps serving. There is
no window in which the system is live with an unverified model.

Activation is a supervisor operation: the running server is stopped, the new
model started, readiness awaited. If the new model fails to become ready, the
failure is reported rather than silently leaving the system without inference.

## What the abstraction does not do

Honest boundaries, because an abstraction that claims too much is worse than
none:

- **It covers what the contract expresses.** Chat completions, model listing,
  standard generation parameters. Runtime-specific extensions outside that
  surface are not reachable through it.
- **It does not equalize quality.** A smaller local model abstains more often
  than a larger one. The contract makes the swap possible; it does not make the
  results identical.
- **It does not abstract embedding or reranking.** Those models are local by
  design and are not part of the provider contract — moving them behind a
  network hop would defeat both their latency profile and the confidentiality
  guarantee.

## Why this matters operationally

The property that pays off is not "we could switch vendors". It is that model
changes stop being deployments. A new local model is a catalog install, a
validation and an activation — performed by an operator in a browser, with the
previous model still serving until the new one proves it works.

Recorded as [ADR 0006](../03-decisions/0006-model-agnostic-inference-contract.md)
and [ADR 0007](../03-decisions/0007-supervisor-owns-model-lifecycle.md).
