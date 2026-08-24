# Identity and Access

Three questions, three separate mechanisms. Conflating them is how access
control quietly breaks.

| Question | Mechanism | Fails how |
|---|---|---|
| **Who is calling?** | Identity asserted by the deployment perimeter | Anonymous |
| **May they administer?** | Token-guarded admin surface | Rejected |
| **Which content may they see?** | Deny-first ACL evaluation on retrieved chunks | Excluded |

```mermaid
flowchart TB
    caller(["Caller"]) --> perim{"Perimeter<br/><small>reverse proxy, optional</small>"}
    perim -->|"asserts identity<br/>via headers"| edge
    perim -->|"no perimeter:<br/>anonymous"| edge

    edge["Request edge"] --> peer{"Peer address in<br/>trusted networks?"}
    peer -->|no| drop["Identity headers ignored<br/><small>caller stays anonymous</small>"]
    peer -->|yes| accept["Identity accepted"]

    drop --> route{"Which surface?"}
    accept --> route

    route -->|"/admin/*"| admin{"Valid admin token,<br/>or permitted loopback?"}
    admin -->|no| reject(["Rejected"])
    admin -->|yes| adminok(["Administrative action"])

    route -->|"ask · documents"| acl["ACL evaluation<br/><small>deny-first, fail-closed</small>"]
    acl --> content(["Only permitted content"])

    route -->|"chats"| own["Ownership scope"]
    own --> chats(["Only own conversations"])

    classDef deny fill:#fce8e6,stroke:#d93025,color:#202124
    classDef ok fill:#e6f4ea,stroke:#34a853,color:#202124
    classDef check fill:#fef7e0,stroke:#fbbc04,color:#202124
    class reject,drop deny
    class adminok,content,chats ok
    class peer,admin,route,perim check
```

## 1. Authentication: delegated, not implemented

**The system does not authenticate users itself.** There is no login page, no
user database, no password storage, no session management, no token issuance.

That is a decision, not an omission — see
[ADR 0013](../03-decisions/0013-authentication-delegated-to-perimeter.md).
Identity is asserted by whatever already authenticates in the deploying
organization: a reverse proxy doing Kerberos, SAML, OIDC or LDAP. The system
consumes the result through configurable headers.

### The trust boundary

Consuming identity headers is only safe if the headers cannot be forged. A
service that trusts `X-Forwarded-User` from anyone lets any caller on the
network claim to be anyone.

The rule is therefore explicit:

**Identity headers are read only when the peer address falls inside a
configured trusted network. Otherwise they are ignored entirely and the caller
is anonymous.**

The default trusted set is loopback only — `127.0.0.0/8` and `::1/128`. A
deployment behind a proxy adds that proxy's address; nothing else is trusted by
default.

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant P as Reverse proxy
    participant A as RAG API

    U->>P: request (organizational auth)
    P->>P: authenticate
    P->>A: request + identity headers
    A->>A: is peer inside trusted networks?

    alt peer trusted
        A->>A: accept asserted identity and groups
        A-->>P: response scoped to that identity
    else peer not trusted
        A->>A: ignore headers, treat as anonymous
        A-->>P: response scoped to anonymous
    end

    Note over U,A: A direct caller bypassing the proxy<br/>cannot forge identity — it is not in the trusted set
```

Identity supplied in the request **body** is a separate, explicitly untrusted
channel. It is disabled by default and exists for controlled test setups; a
client-supplied field in a request body is an assertion by the client about
itself, which is not authentication.

### What this means per deployment

| Deployment | Identity | Effect |
|---|---|---|
| **Single workstation** (shipped default) | Anonymous, loopback only | One user, one corpus, no meaningful identity to enforce |
| **Behind an authenticating proxy** | Per-user, per-group | Each user sees only permitted content and their own conversations |
| **Ingest node** | Network-bound, no interactive users | Administrative access always requires a token |

## 2. Authorization: the administrative surface

Administrative endpoints — deployment state, index operations, model management
— are guarded by middleware before any handler runs.

**Token comparison is timing-safe.** A naive string comparison leaks how much of
a token matched through its response time, which makes a token recoverable
character by character. The comparison uses a constant-time primitive.

**Tokens are accepted as either a dedicated header or a standard bearer
credential**, so the surface fits both a scripted operator and a proxy that
already forwards authorization.

**Loopback is a configurable convenience, not a rule.** On a single workstation,
requiring a token for an operator sitting at that machine is friction without
benefit, so loopback callers may administer by default. **In the ingest role
this exemption does not apply**: that node is network-bound by definition, and
"local" there is not the same statement about who is asking.

**An unconfigured token produces 503, not 401.** This distinction is deliberate.
`401` means "you did not authenticate" and invites the caller to retry with a
credential. `503` with an explicit message means "this deployment has not been
configured for administrative access" — which is the truth, and which points the
operator at the configuration rather than at a guessing game.

## 3. Data permissions: content-level ACLs

Access control on content happens on **retrieved chunks**, after fusion and
before reranking. The evaluation rules and their reasoning are in
[ADR 0011](../03-decisions/0011-deny-first-access-control.md); the policy itself:

| Rule | Behaviour |
|---|---|
| **Deny wins** | An explicit deny on the user or any of their groups excludes the chunk, regardless of any allow |
| **Missing ACL is denied** | Absence of a decision is not permission (configurable, denies by default) |
| **Wildcard allow** | `*` marks corpus-public content, stamped at ingest time |
| **Empty allow lists** | An explicit ACL with only denies means "public except those denied" — deny-only policies stay expressible |

### Two paths, one rule

A subtle failure was closed here. Retrieval enforced ACLs, but the endpoint that
opens a source document did not — so a caller who could not retrieve a passage
could still open the file it came from, if they knew the path.

**Document access now mirrors retrieval exactly**: a document may be opened only
if at least one of its chunks would be retrievable by that caller. One rule, two
entry points, no way around it.

### Conversations

Conversations are owned. A caller sees their own; an anonymous caller sees only
ownerless conversations. Before an earlier fix, every caller saw every
conversation — which on a shared installation meant reading colleagues' chats,
including the answers and the evidence in them.

## 4. The browser-facing surface

The Web UI holds the administrative token and proxies privileged actions on the
operator's behalf. That makes the browser an attack surface: any page the
operator visits could otherwise trigger a state-changing request that the UI
would faithfully sign.

**Cross-origin state-changing requests are rejected.** A cross-site HTML form
POST is a "simple request" that CORS never blocks, and browsers always attach an
`Origin` header to it. Requests whose origin does not match the UI's own host are
refused. Requests with no origin or referer at all — command-line tools,
same-machine scripts — remain allowed, because they are not the browser-driven
attack this guards against.

**Responses carry restrictive headers** as a matter of course: a content security
policy restricting scripts, styles, images and connections to the application's
own origin with no framing and no external form targets; framing denied;
MIME-sniffing disabled; no referrer; and unused browser capabilities — camera,
microphone, geolocation, payment, USB — switched off.

## 5. What this model does not do

Stated plainly, because a security model that oversells itself is worse than a
modest one:

- **No user management.** No accounts, no roles beyond "administrator or not",
  no self-service. Group membership comes from the perimeter and is only as
  correct as the directory behind it.
- **No per-user encryption.** Content is protected by access control at query
  time, not by cryptography at rest. Anyone with file-system access to the
  processed artifacts reads everything.
- **No audit trail of who read what.** Requests are logged with correlation
  identifiers; there is no tamper-evident access log suitable for a compliance
  audit.
- **No rate limiting or brute-force lockout** on the administrative token.
  Concurrency is bounded for resource reasons, not as an authentication control.
- **Transport security is the perimeter's job.** The services bind to loopback by
  default; exposing them to a network without TLS termination in front is a
  deployment error the application cannot prevent.

The honest summary: this is **access control for a trusted internal network with
an authenticating perimeter**, not a hardened multi-tenant system. That matches
where it is deployed — inside an organization, on its own hardware, behind its
own network controls. Deploying it differently means adding the missing layers
rather than assuming they are present.
