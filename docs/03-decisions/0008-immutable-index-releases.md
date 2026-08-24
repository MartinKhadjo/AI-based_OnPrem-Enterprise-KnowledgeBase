# ADR 0008: Immutable index releases with atomic pointer switch

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [deployment topologies](../02-architecture/deployment-topologies.md)

## Context

Ingest is expensive: OCR, embedding and index construction are minutes of
GPU-bound work per batch. In an office where several people need the same
corpus, running that work on every machine is waste — and it requires a GPU in
every machine.

Publishing a shared index solves that and introduces a distribution problem.
Index artifacts are multiple interdependent files: a chunk database, vector
storage, lexical structures. A client that reads them while they are being
written gets a state that is neither the old index nor the new one. Databases
copied as raw files while in use can be internally inconsistent in ways that
surface much later, as wrong answers rather than errors.

## Decision

The ingest node publishes **immutable releases**. Each release is a complete,
self-contained set of artifacts with a manifest containing a SHA-256 inventory
of every file.

Clients copy a release to local staging, verify every checksum, integrity-check
the databases, and only then switch a pointer atomically. Any failure at any
step aborts the switch and leaves the previous release active.

Additional rules: databases are copied through their own backup interface rather
than as raw files, and no file is hard-linked across releases — so nothing in a
new release can mutate an older one.

## Consequences

**Positive**

- A client is always serving a complete, verified index. There is no state in
  which it serves a partially updated one.
- Answering does not depend on the ingest node being reachable, or up.
- Rollback is trivial: the previous release is still on disk.
- Verification is end-to-end. A network copy that silently truncated a file is
  caught before the switch, not after.

**Negative**

- Disk cost: at least two releases exist on every client during a switch.
- A full release is published even when few documents changed — delta publishing
  was rejected as a source of exactly the partial-state failures this design
  eliminates.
- Checksum verification over a full index takes real time on every client.
- The release format becomes a compatibility surface between ingest and
  retriever editions, which is why the version contract is pinned and tested.

**Worst realistic outcome:** a client one release behind. There is no path to a
corrupted or half-updated index.

## Alternatives considered

**Clients read the share directly.** Rejected: every client reads files that the
ingest node may be rewriting, and the databases would be accessed over a network
filesystem — slow and, for concurrent writers, unsafe.

**Delta updates.** Rejected: reintroduces partial state. A client that applied
three of four deltas is in an undefined state with no cheap way to detect it.

**Lock the share during publish.** Rejected: makes every client's availability
depend on the ingest node's schedule, and a crashed publisher leaves a stale
lock.

**Central retrieval service instead of index distribution.** Rejected: makes the
server a single point of failure for answering, and concentrates all inference
on one GPU. Distributing the index keeps clients independent.
