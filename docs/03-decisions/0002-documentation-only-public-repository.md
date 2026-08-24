# ADR 0002: Documentation-only public repository

- **Status:** Accepted
- **Realized:** Baseline
- **Related:** [engineering boundaries](../07-security/engineering-boundaries.md)

## Context

The system is a proprietary asset. It is also the strongest available evidence
of the author's engineering work, and evidence that cannot be shown does not
count in hiring conversations.

These two facts pull in opposite directions. A public source repository would
resolve the second at the cost of the first: it would expose implementation
logic, weaken trade-secret protection, and make the private system
straightforward to reproduce.

The reflexive alternative — publishing nothing and describing the work in prose
on a CV — resolves the first at the cost of the second. Claims about system
design carry very little weight without artifacts.

## Decision

Publish the **architecture, reasoning and operating model** in a public
repository. Keep source code, prompts, configuration, model weights, data and
deployable artifacts private.

Deeper access follows a tiered disclosure path:

1. Public repository — architecture and engineering evidence.
2. Interview screen share — deeper walkthrough, nothing transferred.
3. Private review — selected code, under NDA.
4. Operational handover — source or installers, under written agreement.

## Consequences

**Positive**

- The engineering is reviewable without giving the asset away.
- The documentation is genuinely useful rather than a compliance exercise —
  it is what a new maintainer would need.
- Architecture-level writing is itself a demonstrable skill, and one that a code
  dump does not evidence.
- Every claim can be made specific because the underlying system is real.

**Negative**

- No `git clone` and run. Some reviewers weigh runnable code above everything
  else, and this repository will not satisfy them.
- No commit history as evidence of working style.
- The documentation has to be maintained deliberately; it does not follow from
  the code automatically.
- Claims rest on credibility rather than inspection. This is mitigated by
  specificity: measured numbers, named trade-offs, documented failures.

## Alternatives considered

**Full public source.** Rejected: gives away the asset.

**Redacted or partial source.** Rejected: the fragments most worth showing are
the ones most worth protecting, and a redacted codebase reads as neither
complete evidence nor a protected asset.

**A separate toy reimplementation.** Rejected: it would demonstrate the ability
to build a toy. The interesting engineering in this system is in the parts a toy
does not have — lifecycle, recovery, evaluation, deployment.
