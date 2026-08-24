# Architecture Decision Records

Every non-obvious structure in this system exists because an alternative was
rejected for a reason. These records capture that reasoning in
[Michael Nygard's format](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions.html):
context, decision, consequences — including the negative ones.

They are written after the fact for decisions that were made during
development. Where a decision was later revised, the revision is recorded rather
than the original edited: a decision log that only shows the current answer
hides the part that is worth reading.

Each record names the stage at which it was realized — **Baseline** for
decisions present in the original MVP, or the release in which the extended
system adopted it. See [evolution](../04-evolution/) for the full progression.

## Index

| # | Decision | Status | Realized |
|---|---|---|---|
| [0001](0001-on-premises-only-inference.md) | On-premises-only inference | Accepted | Baseline |
| [0002](0002-documentation-only-public-repository.md) | Documentation-only public repository | Accepted | Baseline |
| [0003](0003-processed-artifacts-as-source-of-truth.md) | Processed artifacts as the source of truth | Accepted | Baseline |
| [0004](0004-hybrid-retrieval-with-rank-fusion.md) | Hybrid retrieval with unweighted rank fusion | Accepted | Extended |
| [0005](0005-cross-encoder-reranking.md) | Cross-encoder reranking as a separate stage | Accepted | Extended |
| [0006](0006-model-agnostic-inference-contract.md) | Model-agnostic inference contract | Accepted | Extended |
| [0007](0007-supervisor-owns-model-lifecycle.md) | A supervisor owns the model lifecycle | Accepted | Extended |
| [0008](0008-immutable-index-releases.md) | Immutable index releases with atomic pointer switch | Accepted | Extended |
| [0009](0009-serialized-gpu-initialization.md) | Serialized GPU initialization | Accepted | Extended |
| [0010](0010-abstention-over-unsupported-answers.md) | Abstention over unsupported answers | Accepted | Extended |
| [0011](0011-deny-first-access-control.md) | Deny-first, fail-closed access control | Accepted | Extended |
| [0012](0012-measured-quality-gates.md) | Measured quality gates instead of asserted quality | Accepted | Extended |
| [0013](0013-authentication-delegated-to-perimeter.md) | Authentication delegated to the deployment perimeter | Accepted | Extended |
| [0014](0014-administrative-surface-separated.md) | The administrative surface is separated and token-guarded | Accepted | Extended |

## How to read these

For an interview or a review, the five that carry the most design weight are
[0004](0004-hybrid-retrieval-with-rank-fusion.md) (why retrieval is not one
channel), [0006](0006-model-agnostic-inference-contract.md) (why the system
outlives its model), [0010](0010-abstention-over-unsupported-answers.md) (why
not answering is a feature),
[0012](0012-measured-quality-gates.md) (why quality claims here come with
numbers) and [0013](0013-authentication-delegated-to-perimeter.md) (why the
system deliberately implements no authentication of its own).

Access control spans three records that are easiest to read together:
[0013](0013-authentication-delegated-to-perimeter.md) establishes *who is
calling*, [0014](0014-administrative-surface-separated.md) governs *who may
administer*, and [0011](0011-deny-first-access-control.md) decides *what content
they may see*. The combined picture is in
[identity and access](../07-security/identity-and-access.md).
