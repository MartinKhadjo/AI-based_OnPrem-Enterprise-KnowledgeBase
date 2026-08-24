# Security Policy

## Scope

This repository contains **documentation only** — no source code, no
configuration, no binaries, no credentials. There is nothing here to exploit,
and no dependency chain to compromise.

The system it documents is deployed on-premises by individual organizations.
Each deployment is operated independently; there is no hosted service, no
shared infrastructure and no update channel that a vulnerability here could
reach.

## Reporting

If you believe you have found a security-relevant issue, the appropriate channel
depends on what it concerns.

**Something in this documentation.** For example: a diagram or description that
inadvertently discloses an internal path, hostname, credential or other
non-public detail. Please report it privately through GitHub's
[private vulnerability reporting](https://docs.github.com/code-security/security-advisories/guidance-on-reporting-and-writing/privately-reporting-a-security-vulnerability)
on this repository, or by direct message to the repository owner. Please do not
open a public issue for this.

**A weakness in the described architecture.** Analysis and critique are welcome
and useful. A public issue is fine, unless the finding would give an attacker a
concrete advantage against a live deployment — in which case, private reporting
first.

**A defect in a deployed installation.** Contact the operator of that
installation. The author has no access to any deployment.

## Response

Documentation disclosures are corrected as a priority, including a rewrite of
the affected material where necessary. Architectural findings are assessed and,
where they lead to a change, recorded as an
[Architecture Decision Record](docs/03-decisions/) — including when the
resolution is to accept a risk and say so.

## Security properties of the described system

For readers assessing the architecture rather than this repository:

| Property | Where it is documented |
|---|---|
| On-premises-only inference; nothing leaves the network | [ADR 0001](docs/03-decisions/0001-on-premises-only-inference.md) |
| Deny-first, fail-closed access control on retrieved content | [ADR 0011](docs/03-decisions/0011-deny-first-access-control.md) |
| HTTPS required for non-loopback model endpoints | [model-agnostic inference](docs/02-architecture/model-agnostic-inference.md) |
| Process identity verified before any lifecycle action | [service lifecycle](docs/02-architecture/service-lifecycle.md) |
| Checksum-verified index distribution with safe rollback | [ADR 0008](docs/03-decisions/0008-immutable-index-releases.md) |
| Public/private disclosure boundaries | [engineering boundaries](docs/07-security/engineering-boundaries.md) |

On-premises operation is a precondition for confidentiality, not a complete
security model. Access control, backup strategy, disk encryption, logging policy
and operational procedures remain the responsibility of the deploying
organization.
