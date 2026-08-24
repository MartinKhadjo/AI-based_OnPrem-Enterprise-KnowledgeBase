# ADR 0013: Authentication delegated to the deployment perimeter

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [0011](0011-deny-first-access-control.md), [0014](0014-administrative-surface-separated.md), [identity and access](../07-security/identity-and-access.md)

## Context

Multi-user operation requires knowing who is asking. The obvious approach is to
build authentication into the application: a login page, a user table, password
hashing, session or token management, password reset, lockout policy.

For this system that would be both a large amount of security-critical code and
the wrong answer. Every organization that deploys it **already has** an identity
system — Active Directory, LDAP, an SSO provider. A second, application-local
user directory means users maintain two sets of credentials, administrators
maintain two lifecycles, and an employee who leaves is deprovisioned in one
place but not the other.

It also means the highest-risk code in the system would be code written once, by
one developer, and not reviewed by anyone whose job is authentication.

## Decision

**The application does not authenticate. It consumes an identity asserted by the
deployment perimeter.**

A reverse proxy performs whatever authentication the organization uses and
forwards the resulting user and group identity through configurable headers.

The safety of that arrangement rests on one rule:

> Identity headers are honoured **only** when the peer address falls inside a
> configured set of trusted networks. Otherwise they are ignored and the caller
> is anonymous.

The default trusted set is loopback only. Identity supplied in a request body is
a separate channel, disabled by default, for controlled test setups.

## Consequences

**Positive**

- No password storage, no session management, no credential reset flow — a large
  class of vulnerabilities is absent rather than mitigated.
- Organizations keep one identity system. Deprovisioning happens in one place
  and takes effect immediately.
- Whatever the organization already trusts — Kerberos, SAML, OIDC, certificates,
  MFA — works without the application knowing about it.
- The shipped single-workstation default needs no configuration at all: loopback,
  anonymous, one corpus.

**Negative**

- **Security depends on deployment correctness.** A proxy misconfigured to pass
  through client-supplied identity headers, or a trusted-network range set too
  wide, breaks the model. The application cannot detect this.
- Exposing the service directly to a network without a proxy means every caller
  is anonymous — usable, but with no per-user separation.
- Group membership is only as accurate as the directory behind the proxy.
- There is no application-level "log in as" for support scenarios.

**The failure direction is safe.** A caller who is not behind the proxy does not
become an *arbitrary* user — they become anonymous, which is the least
privileged identity. Forging an identity requires being inside the trusted
network in the first place.

## Alternatives considered

**Built-in user management.** Rejected: duplicates an identity system the
organization already operates, doubles the deprovisioning surface, and puts the
most security-critical code in the project on a single developer.

**Trust identity headers unconditionally.** Rejected: any caller with network
reach could then claim any identity. This is the standard way header-based
authentication is broken, and the trusted-network check is what prevents it.

**Trust identity from the request body.** Rejected as a default: a field the
client fills in about itself is an assertion, not authentication. Retained
behind an explicit off-by-default flag for test environments.

**Mutual TLS between clients and the service.** Considered. Strong, but it moves
certificate lifecycle management onto every client machine, which conflicts with
[the requirement to be operable without engineers](../01-overview/quality-attributes.md).
