# ADR 0011: Deny-first, fail-closed access control

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [security and privacy](../07-security/security-and-privacy.md)

## Context

A corpus is rarely uniformly accessible. Personnel matters, contracts, unpublished
research and routine documentation coexist in the same folder structure, and the
people who may read one group may not read another.

Retrieval makes this harder than file-system permissions do. An answer
synthesizes several passages, so a single accessible answer can carry content
from an inaccessible document. Filtering has to happen on the passages that feed
generation, not on the files.

There is also an ordering question. Filter too late and the system does expensive
work on content it must discard. Filter per channel and the rule has to be
correct in three places.

## Decision

Evaluate access on retrieved chunks, **after fusion and before reranking**, with
two rules:

1. **Deny-first** — an explicit deny wins over any allow, regardless of order or
   specificity.
2. **Fail-closed** — a chunk whose access metadata cannot be evaluated is
   excluded. Absence of a decision is a denial, not a permission.

Content ingested without explicit access rules receives an explicit default at
**ingest time** rather than being interpreted at query time.

## Consequences

**Positive**

- One filter covers all retrieval channels; the rule cannot be right in two
  places and wrong in the third.
- Reranking — the most expensive stage — never runs on inaccessible content.
- The failure direction is safe: a metadata bug hides content rather than
  leaking it.
- Inaccessible passages cannot reach the prompt, so they cannot influence an
  answer even indirectly.

**Negative**

- Fail-closed makes a metadata bug look like missing content. The system appears
  to have forgotten a document rather than reporting an error — a real
  diagnostic cost, paid deliberately.
- The ingest-time default is a decision that must be made correctly. Setting it
  wrong is discovered as either a corpus-wide leak or a corpus-wide blackout —
  which is precisely why it is an explicit stamped value with its own regression
  test rather than an implicit runtime interpretation.
- Access metadata must be maintained as the corpus grows.

## Alternatives considered

**Allow-by-default with explicit denies.** Rejected: the failure direction is
disclosure. A missing rule silently grants access.

**Filter after reranking.** Rejected: burns the most expensive stage on content
that will be discarded.

**Filter inside each retrieval channel.** Rejected: three implementations of one
security rule, three chances for them to diverge.

**Rely on file-system permissions.** Rejected: the system reads documents with
its own service identity, so file permissions say nothing about who may see a
passage in an answer.
