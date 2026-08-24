# Changelog

## 2026-08-24

Documentation of the extended system. The repository previously described the
system at roughly its MVP state; this release brings it to the current
architecture and adds the engineering reasoning behind it.

### Added
- Sectioned documentation structure (`01-overview` through `07-security`) with a
  documentation index and two reading paths — recruiter and engineer.
- Twelve Architecture Decision Records in Nygard format, covering on-premises
  inference, the documentation-only publication model, processed artifacts as
  source of truth, hybrid retrieval, cross-encoder reranking, the model-agnostic
  inference contract, supervised model lifecycle, immutable index releases,
  serialized GPU initialization, the abstention contract, deny-first access
  control and measured quality gates.
- Evolution section distinguishing the **baseline (MVP)** from the **extended
  system**: capability matrix, release history and a documented account of which
  MVP failure produced each extended mechanism.
- Architecture views following the C4 model: system context, container view and
  component view.
- New architecture documents: retrieval pipeline, model-agnostic inference,
  deployment topologies, data architecture and service lifecycle.
- Quality section: evaluation methodology with measured metrics and CI gates,
  and testing strategy.
- Overview section: problem statement, system context and quality attributes
  with explicit trade-offs.
- Eleven Mermaid diagrams rendered natively by GitHub and diffable in review,
  including the retrieval pipeline, the inference abstraction, both deployment
  topologies, the supervisor state machine, the index-release protocol and the
  MVP-to-extended timeline.
- `SECURITY.md` with a reporting policy scoped to a documentation-only
  repository.
- `CITATION.cff` for academic and professional citation.
- README badges, an engineering profile summary and reading paths.

### Changed
- Architecture documentation updated from the MVP-era description to the current
  system: four managed services rather than an optional supervisor, three
  retrieval channels rather than lexical-plus-vector, and the model-agnostic
  inference layer, split-RAG deployment, access control and abstention contract
  that the previous version did not cover.
- Existing documents moved into the sectioned structure. No content was removed.

### Security
- Boundaries unchanged: still no source code, prompts, configuration, model
  weights, credentials, internal paths, customer data or deployable artifacts.
  All figures published here are aggregates that evidence engineering depth
  without making the private implementation reproducible.

## 2026-07-18

### Added
- Added a public-safe Knowledge Base UI screenshot to `docs/assets/knowledge-base-ui-screenshot.png`.
- Added a README product preview and quick-link table for demo, architecture, workflows, operations, security and portfolio evidence.
- Added the demo video document to the repository manifest.
- Added an explicit asset inventory for screenshots and architecture diagrams.

### Changed
- Moved the UI screenshot out of the repository root into the documentation asset folder.

## 2026-05-02

### Added
- Professional public showcase package for the AI-based on-premises Knowledge Base.
- Clean README and recruiter-oriented project documentation.
- Architecture, user workflow, deployment, security, scalability and portfolio-evidence documents.
- High-resolution extracted diagrams from the original Knowledge Base manual.
- Documentation-only license and notice files clarifying proprietary source boundaries.

### Security
- Explicitly documents that no source code, secrets, prompts, model weights, raw data, installers or deployable payloads are included.
