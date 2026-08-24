# Evolution

The architecture documents in this repository describe the system as it is
today. This section describes how it got there.

That distinction is deliberate. Keeping two parallel sets of architecture
documentation — one for the MVP, one for the current system — produces
duplication that drifts apart within a few releases. The maintainable form is
one current architecture plus an explicit record of the path to it.

## The two stages

| | **Baseline (MVP)** | **Extended System** |
|---|---|---|
| Goal | Prove the concept end to end | Make it operable, trustworthy and deployable |
| Started by | Three terminals, by hand | An installer and a desktop shortcut |
| Retrieval | Dense only | Three channels, fused and reranked |
| Model | One file, fixed at setup | A catalog, changeable at runtime |
| On crash | Someone notices, restarts | Supervised recovery with a breaker |
| Quality | Judged by trying it | Measured against gates in CI |
| Deployment | One machine | Single-node or split across a network |
| Answers | Whatever the model produced | Cited, or an explicit abstention |

## Documents

| Document | Contents |
|---|---|
| [Baseline (MVP)](baseline-mvp.md) | What the first working version was, and what it proved |
| [Extended system](extended-system.md) | What was added, and which failure each addition answers |
| [Capability matrix](capability-matrix.md) | Feature-by-feature comparison in one table |
| [Release history](release-history.md) | The release trail, with what each one changed and why |

## Why the MVP is documented at all

A portfolio that shows only the finished system invites the assumption that it
was designed that way from the start. It was not. Nearly every mechanism in the
extended system exists because something in the MVP failed in a specific way,
and the interesting engineering is in that transition — recognizing the failure,
understanding its cause, and choosing a fix that does not create the next one.

The MVP was also correct as an MVP. It answered the question that mattered at
the time — *can a local RAG system produce useful answers over this corpus at
all* — with the least possible machinery. Building the supervisor, the installer
and the evaluation harness before knowing that would have been the more
expensive mistake.
