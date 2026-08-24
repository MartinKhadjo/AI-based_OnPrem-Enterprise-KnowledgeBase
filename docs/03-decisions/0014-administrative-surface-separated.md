# ADR 0014: The administrative surface is separated and token-guarded

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [0013](0013-authentication-delegated-to-perimeter.md), [identity and access](../07-security/identity-and-access.md)

## Context

Some operations are qualitatively different from asking a question: triggering a
full reindex, installing and activating a model, shutting the system down,
reading deployment state. They consume significant resources, change what the
system answers with, or stop it entirely.

[ADR 0013](0013-authentication-delegated-to-perimeter.md) delegates user
identity to the perimeter — but administrative access cannot depend on that
being present. The shipped single-workstation deployment has no proxy at all,
and the ingest node has no interactive users. Both still need administration.

Using network position alone as the criterion is the tempting shortcut and does
not survive the second deployment: "local" on a workstation means the operator
sitting at it, while "local" on a network-bound ingest node means anything that
reached the machine.

## Decision

Administrative endpoints live under a distinct path prefix and are guarded by
middleware that runs before any handler.

- **A shared token authorizes administrative access**, presented either as a
  dedicated header or as a standard bearer credential.
- **The comparison is timing-safe.** A plain equality check leaks the length of
  the matching prefix through response timing, which makes a token recoverable
  incrementally.
- **Loopback callers may administer by default — except in the ingest role**,
  where the exemption is off because network-bound deployment makes "local" a
  weaker statement.
- **A deployment with no token configured, reached from a non-loopback address,
  answers 503 with an explicit message**, not 401.

The Web UI holds the token and proxies privileged actions, so the operator is
never asked to paste a credential into a browser form.

## Consequences

**Positive**

- Administration works identically whether or not a user-identity perimeter
  exists.
- The privileged surface is enumerable — one path prefix, one guard — rather
  than being scattered across handlers that each decide for themselves.
- The workstation case stays frictionless; the network-bound case stays closed.
- `503` tells an operator the truth: the deployment is not configured for remote
  administration. `401` would have invited credential guessing against something
  that cannot succeed.

**Negative**

- **A shared token is not per-user.** There is no record of *which*
  administrator acted, only that an authorized one did. For a single-operator
  installation this is proportionate; for a larger deployment it is a real
  limitation.
- No rotation mechanism beyond changing the configuration and restarting.
- No rate limiting on token attempts. Concurrency limits exist for resource
  reasons, not as an authentication control.
- The Web UI holding the token makes the browser a privileged client — which is
  why cross-origin state-changing requests are rejected outright
  (see [identity and access](../07-security/identity-and-access.md)).

## Alternatives considered

**Loopback-only administration, no token.** Rejected: leaves the ingest node
with no administrative path at all, and treats "reached this machine" as
equivalent to "is authorized" on a networked host.

**Reuse the perimeter identity with an admin group.** Attractive, and rejected
as the *only* mechanism: it makes administration impossible wherever no
perimeter exists, including the shipped default. It remains a sensible addition
for deployments that do have one — the token would become the fallback rather
than the primary path.

**Per-administrator credentials.** Rejected for now as disproportionate: it
reintroduces exactly the user store that
[ADR 0013](0013-authentication-delegated-to-perimeter.md) avoids. The correct
version of this is perimeter-provided admin groups, not an application-local
directory.
