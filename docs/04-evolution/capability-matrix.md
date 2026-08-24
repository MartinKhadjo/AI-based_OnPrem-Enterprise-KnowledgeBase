# Capability Matrix

Feature by feature, baseline against the current system. The rightmost column
links the decision record where a capability's reasoning lives.

Legend: ● full · ◐ partial · ○ absent

## Retrieval and answer quality

| Capability | Baseline | Extended | Reasoning |
|---|:---:|:---:|---|
| Dense (embedding) retrieval | ● | ● | |
| Lexical (full-text, BM25) retrieval | ○ | ● | [ADR 0004](../03-decisions/0004-hybrid-retrieval-with-rank-fusion.md) |
| Learned sparse retrieval | ○ | ● opt-in | [ADR 0004](../03-decisions/0004-hybrid-retrieval-with-rank-fusion.md) |
| Rank fusion across channels | ○ | ● | [ADR 0004](../03-decisions/0004-hybrid-retrieval-with-rank-fusion.md) |
| Cross-encoder reranking | ○ | ● | [ADR 0005](../03-decisions/0005-cross-encoder-reranking.md) |
| Answerability gate before generation | ○ | ● | [ADR 0010](../03-decisions/0010-abstention-over-unsupported-answers.md) |
| Citation enforcement after generation | ○ | ● | [ADR 0010](../03-decisions/0010-abstention-over-unsupported-answers.md) |
| Sources limited to what was cited | ○ | ● | [ADR 0010](../03-decisions/0010-abstention-over-unsupported-answers.md) |
| Structured errors instead of degraded answers | ○ | ● | |
| Bilingual question handling | ◐ | ● | |

## Conversation

| Capability | Baseline | Extended | Reasoning |
|---|:---:|:---:|---|
| Single-turn question answering | ● | ● | |
| Persistent chat sessions | ○ | ● | |
| Recent-window memory | ○ | ● | |
| Semantic recall over earlier turns | ○ | ● | |
| Rolling conversation summary | ○ | ● | |
| Follow-up query contextualization | ○ | ● | |
| Owner-scoped conversations | ○ | ● | |
| Transcript export | ○ | ● | |

## Inference

| Capability | Baseline | Extended | Reasoning |
|---|:---:|:---:|---|
| Local model serving | ● | ● | [ADR 0001](../03-decisions/0001-on-premises-only-inference.md) |
| Model changeable without code changes | ○ | ● | [ADR 0006](../03-decisions/0006-model-agnostic-inference-contract.md) |
| External OpenAI-compatible endpoints | ○ | ● | [ADR 0006](../03-decisions/0006-model-agnostic-inference-contract.md) |
| Transport policy for remote endpoints | ○ | ● | [ADR 0006](../03-decisions/0006-model-agnostic-inference-contract.md) |
| Model catalog with install and validation | ○ | ● | [ADR 0006](../03-decisions/0006-model-agnostic-inference-contract.md) |
| Runtime model activation | ○ | ● | [ADR 0007](../03-decisions/0007-supervisor-owns-model-lifecycle.md) |
| Provider health probe at startup | ○ | ● | |

## Ingest

| Capability | Baseline | Extended | Reasoning |
|---|:---:|:---:|---|
| OCR for scans and images | ● | ● | |
| Document partitioning | ● | ● | |
| Chunking | ● | ● | |
| Full corpus rebuild | ● | ● | |
| Incremental refresh by registry delta | ○ | ● | |
| Deletion propagation into all stores | ○ | ● | |
| Ingest as a tracked, recoverable job | ○ | ● | |
| Progress visible in the browser | ○ | ● | |
| Parallel OCR | ○ | ● | |

## Operations

| Capability | Baseline | Extended | Reasoning |
|---|:---:|:---:|---|
| Manual multi-terminal startup | ● | ○ | superseded |
| Installer | ○ | ● | |
| Managed service lifecycle | ○ | ● | [service lifecycle](../02-architecture/service-lifecycle.md) |
| Process identity verification | ○ | ● | [service lifecycle](../02-architecture/service-lifecycle.md) |
| Serialized GPU initialization | ○ | ● | [ADR 0009](../03-decisions/0009-serialized-gpu-initialization.md) |
| Automatic crash recovery | ○ | ● | [ADR 0007](../03-decisions/0007-supervisor-owns-model-lifecycle.md) |
| Crash-loop breaker | ○ | ● | [ADR 0007](../03-decisions/0007-supervisor-owns-model-lifecycle.md) |
| Verified complete shutdown | ○ | ● | [service lifecycle](../02-architecture/service-lifecycle.md) |
| Health surfaced in the UI | ◐ | ● | |
| Automatic port conflict handling | ○ | ● | |
| Log rotation and bounded retention | ○ | ● | |
| Backup with integrity verification | ○ | ● | |

## Identity and access

| Capability | Baseline | Extended | Reasoning |
|---|:---:|:---:|---|
| On-premises operation | ● | ● | [ADR 0001](../03-decisions/0001-on-premises-only-inference.md) |
| Per-user identity from a deployment perimeter | ○ | ● | [ADR 0013](../03-decisions/0013-authentication-delegated-to-perimeter.md) |
| Identity headers honoured only from trusted networks | ○ | ● | [ADR 0013](../03-decisions/0013-authentication-delegated-to-perimeter.md) |
| Request-body identity untrusted by default | ○ | ● | [ADR 0013](../03-decisions/0013-authentication-delegated-to-perimeter.md) |
| Separated administrative surface | ○ | ● | [ADR 0014](../03-decisions/0014-administrative-surface-separated.md) |
| Timing-safe admin token comparison | ○ | ● | [ADR 0014](../03-decisions/0014-administrative-surface-separated.md) |
| Role-dependent loopback exemption | ○ | ● | [ADR 0014](../03-decisions/0014-administrative-surface-separated.md) |
| Access-control filtering on retrieval | ○ | ● | [ADR 0011](../03-decisions/0011-deny-first-access-control.md) |
| Deny-first, fail-closed evaluation | ○ | ● | [ADR 0011](../03-decisions/0011-deny-first-access-control.md) |
| Ingest-time access defaults | ○ | ● | [ADR 0011](../03-decisions/0011-deny-first-access-control.md) |
| Document access mirrors retrieval permissions | ○ | ● | [identity and access](../07-security/identity-and-access.md) |
| Conversation ownership scoping | ○ | ● | [identity and access](../07-security/identity-and-access.md) |
| Cross-origin rejection on state-changing requests | ○ | ● | [identity and access](../07-security/identity-and-access.md) |
| Restrictive response and content-security headers | ○ | ● | [identity and access](../07-security/identity-and-access.md) |
| Restricted permissions on configuration | ○ | ● | |
| Per-user encryption at rest | ○ | ○ | out of scope — [identity and access](../07-security/identity-and-access.md) |
| Compliance-grade audit trail | ○ | ○ | out of scope — [identity and access](../07-security/identity-and-access.md) |
| Application-local user management | ○ | ○ | deliberately not built — [ADR 0013](../03-decisions/0013-authentication-delegated-to-perimeter.md) |

## Deployment

| Capability | Baseline | Extended | Reasoning |
|---|:---:|:---:|---|
| Single-machine operation | ● | ● | |
| Split ingest and retrieval roles | ○ | ● | [ADR 0008](../03-decisions/0008-immutable-index-releases.md) |
| Immutable index releases | ○ | ● | [ADR 0008](../03-decisions/0008-immutable-index-releases.md) |
| Checksum-verified index distribution | ○ | ● | [ADR 0008](../03-decisions/0008-immutable-index-releases.md) |
| Atomic pointer switch with safe rollback | ○ | ● | [ADR 0008](../03-decisions/0008-immutable-index-releases.md) |
| Multiple product editions from one source | ○ | ● | |
| Uninstall with complete state removal | ○ | ● | |

## Quality assurance

| Capability | Baseline | Extended | Reasoning |
|---|:---:|:---:|---|
| Manual verification | ● | ● | |
| Automated test suite | ◐ | ● | [testing strategy](../06-quality/testing-strategy.md) |
| Regression test per production defect | ○ | ● | [testing strategy](../06-quality/testing-strategy.md) |
| Cross-cutting contract tests | ○ | ● | [testing strategy](../06-quality/testing-strategy.md) |
| Evaluation dataset from the real corpus | ○ | ● | [ADR 0012](../03-decisions/0012-measured-quality-gates.md) |
| Retrieval quality metrics | ○ | ● | [ADR 0012](../03-decisions/0012-measured-quality-gates.md) |
| Abstention accuracy measurement | ○ | ● | [ADR 0012](../03-decisions/0012-measured-quality-gates.md) |
| CI quality gates | ○ | ● | [ADR 0012](../03-decisions/0012-measured-quality-gates.md) |
| Faithfulness measurement | ○ | ● trend | [evaluation methodology](../06-quality/evaluation-methodology.md) |
| Release evidence records | ○ | ● | |
