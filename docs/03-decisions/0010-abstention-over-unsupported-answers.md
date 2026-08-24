# ADR 0010: Abstention over unsupported answers

- **Status:** Accepted
- **Realized:** Extended system
- **Related:** [0012](0012-measured-quality-gates.md), [component view](../02-architecture/component-view.md)

## Context

A language model asked a question it has no evidence for will produce an answer
anyway. It will be fluent, plausible, and formatted exactly like a correct one.

In a knowledge base this is worse than a missing feature. The system's value
rests entirely on users trusting what it returns; a user who cannot distinguish
a grounded answer from an invented one has to verify everything, at which point
the system has negative value — it costs time and returns no certainty.

Instructing the model to "only answer from the context" helps and is not
sufficient. Model instruction is a tendency, not a guarantee, and the failure is
silent when it breaks.

## Decision

Treat groundedness as an **enforced contract with two gates**, not as prompt
guidance.

**Before generation** — an answerability gate evaluates whether retrieved
evidence can support an answer. If not, the request ends in an abstention and
the model is never called.

**After generation** — citation enforcement resolves the answer's citation
markers back to retrieved passages and rebuilds the source list to contain only
what was actually cited, renumbered densely. **An answer that cites nothing is
converted into an abstention.**

Abstentions use a fixed sentence, carry an empty source list, and are returned
with a machine-readable status and reason code. Model outages produce structured
errors — never a degraded answer.

## Consequences

**Positive**

- A returned answer always has resolvable evidence behind it.
- Users can act on answers without independently verifying each one.
- The failure mode is visible: "I don't know" rather than a confident invention.
- Abstention accuracy is measurable and gated, so regressions are caught.
- Sources shown are the ones used — not everything retrieval happened to find,
  which is a subtler form of the same dishonesty.

**Negative**

- Measurable over-abstention on borderline answerable questions. The system
  sometimes refuses questions it could have answered.
- Two enforcement points to maintain, and a class of bugs where a legitimate
  citation fails to resolve and a good answer is discarded.
- User expectation management: people accustomed to assistants that always
  answer read an abstention as a defect.

This is a deliberate asymmetry. A wrong answer costs more than a refused one,
because a wrong answer is acted upon.

## Alternatives considered

**Prompt instruction only.** Rejected: unenforceable and silent when it fails.

**Confidence score shown to the user.** Rejected: model self-reported confidence
is poorly calibrated, and it shifts the judgement onto the user, who has less
information than the system does.

**Answer with a caveat.** Rejected: caveats are read past. The answer is
remembered; the hedge is not.

**A single strict pre-generation gate.** Rejected: tightening it until nothing
ungrounded passes also rejects legitimate questions. The post-generation gate
catches the remainder at the point where the evidence is unambiguous — either
the answer cited a passage or it did not.
