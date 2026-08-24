# Security

Two different concerns share this section: how the **system** protects data, and
how this **repository** protects the asset it documents.

| Document | Contents |
|---|---|
| [Identity and access](identity-and-access.md) | Authentication, administrative authorization and content permissions — the three separate mechanisms and their trust boundaries |
| [Security and privacy](security-and-privacy.md) | Operational security principles, secrets handling, what on-premises does and does not guarantee |
| [Engineering boundaries](engineering-boundaries.md) | What is published here, what stays private, and the tiered disclosure path |

## The three access questions

Kept deliberately separate, because conflating them is how access control
quietly breaks:

| Question | Mechanism | Decision record |
|---|---|---|
| **Who is calling?** | Identity asserted by the deployment perimeter, honoured only from trusted networks | [ADR 0013](../03-decisions/0013-authentication-delegated-to-perimeter.md) |
| **May they administer?** | Separated admin surface with a timing-safe token guard | [ADR 0014](../03-decisions/0014-administrative-surface-separated.md) |
| **Which content may they see?** | Deny-first, fail-closed ACL evaluation on retrieved chunks | [ADR 0011](../03-decisions/0011-deny-first-access-control.md) |

## Further mechanisms

| Mechanism | Documented in |
|---|---|
| On-premises-only inference; nothing leaves the network | [ADR 0001](../03-decisions/0001-on-premises-only-inference.md) |
| HTTPS requirement for non-loopback model endpoints | [model-agnostic inference](../02-architecture/model-agnostic-inference.md) |
| Conversation ownership scoping | [identity and access](identity-and-access.md) |
| Document access mirrors retrieval permissions exactly | [identity and access](identity-and-access.md) |
| Cross-origin rejection and restrictive response headers | [identity and access](identity-and-access.md) |
| Process identity verified before any lifecycle action | [service lifecycle](../02-architecture/service-lifecycle.md) |
| Checksum-verified index distribution with safe rollback | [ADR 0008](../03-decisions/0008-immutable-index-releases.md) |
| Public/private disclosure boundaries | [engineering boundaries](engineering-boundaries.md) |

## The honest caveat

On-premises deployment is a precondition for confidentiality, not a complete
security model. This is access control for a trusted internal network with an
authenticating perimeter — not a hardened multi-tenant system. There is no
per-user encryption at rest, no compliance-grade audit trail, and no
application-level user management.

Access control, backup strategy, disk encryption, logging policy, TLS
termination and operational procedures remain the deploying organization's
responsibility. The full list of what the model does *not* do is at the end of
[identity and access](identity-and-access.md) — stated there rather than omitted,
because a security model that oversells itself is worse than a modest one.
