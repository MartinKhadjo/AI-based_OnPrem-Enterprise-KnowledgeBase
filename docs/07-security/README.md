# Security

Two different concerns share this section: how the **system** protects data, and
how this **repository** protects the asset it documents.

| Document | Contents |
|---|---|
| [Security and privacy](security-and-privacy.md) | Operational security principles, secrets handling, what on-premises does and does not guarantee |
| [Engineering boundaries](engineering-boundaries.md) | What is published here, what stays private, and the tiered disclosure path |

## System-side mechanisms

| Mechanism | Documented in |
|---|---|
| On-premises-only inference | [ADR 0001](../03-decisions/0001-on-premises-only-inference.md) |
| Deny-first, fail-closed access control on retrieval | [ADR 0011](../03-decisions/0011-deny-first-access-control.md) |
| HTTPS requirement for non-loopback model endpoints | [model-agnostic inference](../02-architecture/model-agnostic-inference.md) |
| Conversation ownership scoping | [component view](../02-architecture/component-view.md) |
| Process identity verification before lifecycle actions | [service lifecycle](../02-architecture/service-lifecycle.md) |

## The honest caveat

On-premises deployment is a precondition for confidentiality, not a complete
security model. Access control, backup strategy, disk encryption, logging policy
and operational procedures remain the deploying organization's responsibility.
A system that runs locally and is then operated carelessly is not private.
