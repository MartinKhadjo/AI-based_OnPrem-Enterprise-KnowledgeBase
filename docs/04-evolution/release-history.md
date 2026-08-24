# Release History

Twelve releases of the extended system, each with a handoff record. The value of
this list is not the feature announcements — it is the sequence 1.3.7 through
1.3.10, four releases spent isolating a single class of startup failure. That is
what production hardening actually looks like.

## The trail

| Release | Focus | What it changed |
|---|---|---|
| **1.3.1** | Baseline | Three production-blocking index and retrieval defects fixed; the first version of the extended system to hold together |
| **1.3.2** | Lifecycle correctness | Termination reports success only after verified process death — a delivered signal is not evidence of exit. Supervisor wired in: model activation starts the model, crashes self-heal |
| **1.3.3** | Correctness pass | Reranker running as a silent no-op; a full-ingest crash; a configuration leak; an OCR fallback that did not trigger. Conversations scoped to an identity |
| **1.3.4** | Quality and hardening | Warmup, deterministic query rewriting, access control on document endpoints, backups, log rotation |
| **1.3.5** | Conversation and resources | Chat sessions in the UI; latency and resource hardening; sparse retrieval channel enabled; gates recalibrated |
| **1.3.6** | Memory completion | Rolling conversation summary and prompt caching — the memory architecture finished rather than approximated |
| **1.3.7** | Startup stability (1/4) | Warmup holds a retrieval slot, fixing a native crash on the first request |
| **1.3.8** | Startup stability (2/4) | Startup serialized: warmup waits for the model server instead of racing it |
| **1.3.9** | Startup stability (3/4) | Half-precision reranking disabled; quality gates recalibrated onto the configuration that actually ships |
| **1.3.10** | Startup stability (4/4) | Reranker loads lazily on first use — the change that made cold starts deterministic |
| **1.3.11** | Follow-up questions | Deterministic contextualization of follow-ups; self-healing retrieval fallback |
| **1.3.12** | Shutdown correctness | A shutdown triggered from the browser terminated itself halfway through, leaving services running and the next start refusing to launch |

## What the sequence shows

**Releases 1.3.7 – 1.3.10 are the honest part of this list.** One class of
failure — intermittent, hardware-dependent startup crashes with no useful error —
took four releases to isolate. Each earlier attempt made it *less frequent*,
which is the trap: a race condition that fails rarely looks fixed. It was only
resolved once the underlying rule was identified and made explicit — concurrent
GPU initialization is a critical section, not parallelizable work
([ADR 0009](../03-decisions/0009-serialized-gpu-initialization.md)).

The cost was measurable: half-precision reranking, which scored better on the
evaluation set, had to be given up because its *load* was one of the racing
parties. The shipping numbers are the slower, reliable configuration's numbers.
The faster ones are recorded in the results history as unattainable on this
hardware rather than quietly presented as achieved.

**1.3.3 is the argument for measured quality.** A reranker running as a silent
no-op degraded every answer while every service reported healthy and no error
was logged. It was found by evaluation metrics. Without them it would still be
running that way — which is why
[ADR 0012](../03-decisions/0012-measured-quality-gates.md) exists.

**1.3.2 and 1.3.12 are the same lesson, four months apart.** Both are about
termination being harder than it looks. In 1.3.2, a termination request that
returned success had only delivered a signal; a console-less service ignored it
and kept serving. In 1.3.12, a shutdown triggered from the browser ran as a
child of the first service it terminated, and a tree kill took the terminating
process down with its target — leaving the remaining services running and the
recorded state claiming success. Both were found the same way: by checking
whether the thing that reported success had actually happened.

## Release practice

Each release carries a version contract pinned across six locations and verified
by a contract test — a version bump that misses one place fails the build rather
than shipping an installer that disagrees with its own runtime about what it is.

Every release produces a checksum inventory and a release evidence record. The
source trees for the different editions are compared byte-for-byte by a
synchronization gate, because a fix that lands in one edition and not the other
is silent and expensive.
