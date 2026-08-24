# Quality

How quality is established and kept, rather than claimed.

| Document | Contents |
|---|---|
| [Evaluation methodology](evaluation-methodology.md) | The dataset, the metrics, the CI gate, and the discipline around changing a threshold |
| [Testing strategy](testing-strategy.md) | Test categories, contract tests, where mocks are used and where they are not, what is not covered |
| [Performance and scalability](performance-and-scalability.md) | Ingest-time and ask-time characteristics, scaling behaviour |

The reasoning for measuring rather than asserting is in
[ADR 0012](../03-decisions/0012-measured-quality-gates.md).

## The short version

| Metric | Gate | Measured |
|---|---:|---:|
| Retrieval recall | ≥ 0.77 | 0.789 |
| Precision@k | ≥ 0.57 | 0.594 |
| MRR | ≥ 0.755 | 0.772 |
| nDCG | ≥ 0.76 | 0.776 |
| Abstention accuracy | ≥ 0.90 | 0.90–0.94 |
| Latency p50 / p95 | — | 2.5 s / 3.9 s |

Gates are committed to the repository and enforced in CI by replaying a
committed response snapshot offline.
