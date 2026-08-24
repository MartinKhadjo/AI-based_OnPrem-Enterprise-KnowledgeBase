# Evaluation Methodology

RAG systems fail quietly. A retrieval regression raises no exception; it returns
slightly worse passages, and answers become slightly less useful. Every service
stays green.

This system learned that concretely: a misconfigured reranker ran as a **no-op**
for a period, degrading every answer, with no error anywhere. Evaluation metrics
found it. Nothing else would have.

## The dataset

50 cases generated **from the real corpus** by a seeded script, not written by
hand.

That matters for one specific reason: `relevant_doc_ids` are **correct by
construction**. A question is generated from a known document, so the ground
truth is known rather than judged. Hand-labelled relevance is expensive, drifts
between labelling sessions, and quietly encodes the labeller's assumptions about
what the system should retrieve.

The set deliberately includes:

| Component | Purpose |
|---|---|
| **12 curated unanswerable probes** | Questions the corpus genuinely cannot answer. They must produce abstentions. This is the only way to measure whether the abstention contract works |
| **Paraphrases** | The same information need in different words — tests dense retrieval where lexical search fails |
| **German and English** | Cross-language retrieval against a mixed corpus is a real usage pattern, not an edge case |
| **Multiple document formats** | Text-native and presentation formats have different partitioning behaviour |

## Metrics

| Metric | Measures | Gate | Measured |
|---|---|---:|---:|
| Retrieval recall | Did the right document reach the candidate set at all | ≥ 0.77 | 0.789 |
| Precision@k | How much of the top-k is actually relevant | ≥ 0.57 | 0.594 |
| MRR | How high the first relevant result ranks | ≥ 0.755 | 0.772 |
| nDCG | Ranking quality with graded relevance | ≥ 0.76 | 0.776 |
| Source-contract rate | Do citations in the answer resolve to returned sources | ≥ 0.98 | — |
| Abstention accuracy | Correct refusal on unanswerable questions | ≥ 0.90 | 0.90–0.94 |
| Latency p50 / p95 | End-to-end responsiveness | — | 2.5 s / 3.9 s |

Retrieval metrics come first because retrieval bounds everything downstream: no
prompt recovers evidence that was never retrieved.

## The gate

Thresholds are committed to the repository. CI replays a committed response
snapshot **offline** and fails the build on any violation.

Offline replay is what makes this practical. Scoring needs no GPU, no model
server and no corpus, so the quality gate runs on an ordinary CI runner in
seconds. Capturing responses requires a running stack; scoring them does not.

## Discipline around changing a gate

A quality gate that can be lowered casually is decoration. The rules:

1. **Capture at least two runs before lowering anything.** Generation has real
   run-to-run variance at non-zero temperature; a single bad run is noise, not a
   regression.
2. **Record the reasoning for every recalibration**, in the thresholds file
   itself. A threshold with no recorded justification is indistinguishable from
   one that was lowered to make a build pass.
3. **Raise gates toward new measurements after an improvement.** Otherwise the
   gate drifts permanently below actual quality and stops detecting anything.
4. **Recalibrate onto the configuration that ships.** Release 1.3.9 exists partly
   because gates had been calibrated on a configuration that turned out not to
   be shippable on the reference hardware — measuring one thing and shipping
   another.

## Reading the abstention band

Abstention accuracy is reported as a **band (0.90–0.94)**, not a point value,
because it genuinely varies across runs.

The variance sits on five hard borderline cases that are answerable but marginal.
Their only failure mode is honest over-abstention — the system refusing a
question it could have answered. All 12 unanswerable probes abstain correctly in
every recorded run.

That asymmetry is worth stating plainly: the measured uncertainty is in the safe
direction. The system does not fabricate answers to unanswerable questions; it
sometimes declines answerable ones.

## Faithfulness

Sentence-level groundedness is measured separately with a hallucination-detection
model, scoring each answer sentence against the chunks the answer cited.

It is a **local trend metric, deliberately not a CI gate**. Making build outcomes
depend on another model's variance would produce flaky builds and false
confidence.

The trend it recorded is the argument for the whole approach: mean 0.507 with
41.7 % of sentences flagged while the reranker was silently inactive, rising to
0.638 with 32.4 % flagged after the reranker and grounding-prompt fixes. That
improvement was invisible in logs and in service health. Only measurement showed
it.

## Limits of this method

Stated honestly, because an evaluation that oversells itself is worse than none:

- **Corpus-specific.** It measures this system on this corpus. It is not a
  general RAG benchmark and does not claim to be.
- **50 cases is small.** Enough to catch a meaningful regression, not enough to
  resolve differences of one or two points.
- **Generated questions are not user questions.** They are well-formed and on
  topic. Real users ask worse questions, and the follow-up-question failure fixed
  in 1.3.11 is exactly the kind of thing this set did not contain.
- **Answer quality is only partially captured.** Answer-term recall and the
  citation contract are proxies. Whether an answer is genuinely *useful* is not
  measured automatically.
