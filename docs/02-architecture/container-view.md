# Container View (C4 Level 2)

Four processes, each with one responsibility, each independently restartable.
The split is not decorative: it exists because these four things fail
differently and need different lifecycles.

```mermaid
flowchart TB
    browser(["Browser"])

    subgraph host["Application host"]
        direction TB

        ui["<b>Web UI</b><br/>Flask + React bundle<br/><small>:5000</small><br/><br/>Serves the SPA, proxies to the<br/>control plane, holds the admin token"]

        api["<b>RAG API</b><br/>FastAPI / uvicorn<br/><small>:8000</small><br/><br/>Retrieval, generation, chat persistence,<br/>ingest orchestration, health"]

        sup["<b>Model Supervisor</b><br/>FastAPI<br/><small>:8002</small><br/><br/>Owns the model server lifecycle:<br/>autostart, watchdog, backoff, breaker"]

        llm["<b>Model Server</b><br/>OpenAI-compatible<br/><small>:8001</small><br/><br/>Local inference"]

        worker["<b>Ingest Worker</b><br/><small>process or in-process runner</small><br/><br/>Claims and executes ingest jobs"]
    end

    stores[("Processed artifacts<br/><small>chunk store · lexical index<br/>vector index · chat state</small>")]
    raw[("Raw documents")]

    browser -->|HTTPS-capable HTTP| ui
    ui -->|control-plane calls| api
    ui -->|model lifecycle calls| sup
    api -->|OpenAI-compatible| llm
    api -->|enqueue / poll| worker
    sup -->|spawn · probe · restart| llm
    api --> stores
    worker --> stores
    worker -->|read only| raw

    classDef service fill:#e8f0fe,stroke:#1a73e8,color:#202124
    classDef store fill:#f1f3f4,stroke:#5f6368,color:#202124
    classDef person fill:#fef7e0,stroke:#fbbc04,color:#202124
    class ui,api,sup,llm,worker service
    class stores,raw store
    class browser person
```

## Why these four

| Container | Exists separately because |
|---|---|
| **Web UI** | Browser-facing concerns — asset serving, session handling, CSRF protection, the admin token — should not live in the retrieval control plane. It also lets the UI stay responsive and report status while the backend is busy. |
| **RAG API** | The control plane. Every stateful operation goes through it, which makes concurrency limits, access control and health enforceable in one place. |
| **Model Supervisor** | Inference processes crash — out of memory, driver faults, corrupt model files. Recovery is a distinct concern with distinct state (restart counts, backoff windows, a circuit breaker). Embedding that logic in the API would mean an API restart every time recovery misbehaves. |
| **Model Server** | An independent process is what makes the system model-agnostic: it can be one this system manages, or one it merely talks to. It also isolates native crashes from the Python services. |
| **Ingest Worker** | Ingest is minutes of CPU- and GPU-bound work. Running it inside the API would block request handling. It is a separate runner whose topology adapts to the storage engine in use. |

## Process ownership and identity

Services are started by a launcher that records each process together with a
creation-time token. Every later lifecycle action verifies that token before
acting.

This solves a real class of failure. Process IDs are reused by the operating
system, and application ports get occupied by unrelated software. Without an
identity check, a shutdown can terminate whatever now holds a recorded PID, and
a startup can mistake a foreign listener for a healthy own service. The system
treats "is this really my process" as a first-class question:

- Health probes verify a service identity marker, so an unrelated HTTP 200 on a
  system port is not accepted as readiness.
- Shutdown reports success only after a process identity has actually
  disappeared — a delivered signal is not evidence of termination.
- A tree termination that would include the terminating process itself is
  detected and executed differently, so a shutdown cannot kill itself halfway
  through and strand the remaining services.

## Failure isolation

| Failure | Blast radius |
|---|---|
| Model server crashes | Supervisor restarts it with backoff; the API returns structured errors meanwhile. Retrieval keeps working. |
| Model server crash-loops | Breaker opens; the system stays up in model-management mode so an operator can change the model instead of watching restarts. |
| Ingest worker dies | Jobs are recoverable state, not in-flight memory; the corpus stays queryable with the previous index. |
| API restarts | Chats and indexes are durable; the UI reports the outage and recovers. |
| Web UI restarts | Nothing is lost. It holds no authoritative state. |

## Configuration precedence

Configuration resolves in a fixed order, from most to least specific:

```text
process environment  →  local environment file  →  installed environment file
                     →  application configuration  →  typed defaults
```

Every setting has a typed default, so a missing configuration file degrades to
documented behaviour rather than an error at startup.
