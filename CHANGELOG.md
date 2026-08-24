# Changelog

All notable changes to this documentation repository are recorded here. The
format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
applied to the documentation itself: a major version marks a restructuring or a
new generation of the described system, a minor version adds material, a patch
corrects it.

Each version below is tagged in Git and published as a
[GitHub release](https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases),
so any earlier state of this documentation can be read as it stood.

> **Note on versions.** These version numbers describe *this documentation*, not
> the software it documents. The system's own release trail — 1.3.1 through
> 1.3.12 — is documented in
> [docs/04-evolution/release-history.md](docs/04-evolution/release-history.md).

## [2.1.0] — 2026-08-24

Identity and access. Version 2.0.0 documented content-level permissions but not
how identity reaches the system in the first place, nor how the administrative
surface is protected — the two questions a reviewer asks first about an
on-premises system.

### Added
- `docs/07-security/identity-and-access.md`: the three access mechanisms kept
  separate — authentication (who is calling), administrative authorization (who
  may administer) and data permissions (what content they may see) — with the
  trust boundary that makes header-asserted identity safe, the browser-facing
  protections, and an explicit list of what the model does *not* provide.
- [ADR 0013](docs/03-decisions/0013-authentication-delegated-to-perimeter.md):
  authentication delegated to the deployment perimeter, with identity headers
  honoured only from configured trusted networks and request-body identity
  untrusted by default.
- [ADR 0014](docs/03-decisions/0014-administrative-surface-separated.md): the
  administrative surface separated and token-guarded, with a timing-safe
  comparison, a role-dependent loopback exemption, and an unconfigured
  deployment answering 503 rather than 401.
- Two diagrams: the access decision flow across all three mechanisms, and the
  perimeter trust boundary as a sequence.

### Changed
- Capability matrix: the security section expanded into "Identity and access"
  with eleven mechanisms, including three deliberately marked absent — per-user
  encryption at rest, a compliance-grade audit trail, and application-local user
  management.
- Component view, quality attributes and the security section index now point at
  the identity model instead of describing access control as ACL filtering alone.

## [2.0.0] — 2026-08-24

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
- Nineteen Mermaid diagrams rendered natively by GitHub and diffable in review,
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

## [1.2.0] — 2026-07-18

### Added
- Demo video: a public-safe walkthrough linked from the README and documented in
  `docs/demo/demo_video.md`.

## [1.1.0] — 2026-07-18

### Added
- Added a public-safe Knowledge Base UI screenshot to `docs/assets/knowledge-base-ui-screenshot.png`.
- Added a README product preview and quick-link table for demo, architecture, workflows, operations, security and portfolio evidence.
- Added the demo video document to the repository manifest.
- Added an explicit asset inventory for screenshots and architecture diagrams.

### Changed
- Moved the UI screenshot out of the repository root into the documentation asset folder.

## [1.0.0] — 2026-05-02

### Added
- Professional public showcase package for the AI-based on-premises Knowledge Base.
- Clean README and recruiter-oriented project documentation.
- Architecture, user workflow, deployment, security, scalability and portfolio-evidence documents.
- High-resolution extracted diagrams from the original Knowledge Base manual.
- Documentation-only license and notice files clarifying proprietary source boundaries.

### Security
- Explicitly documents that no source code, secrets, prompts, model weights, raw data, installers or deployable payloads are included.

---

[2.1.0]: https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases/tag/v2.1.0
[2.0.0]: https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases/tag/v2.0.0
[1.2.0]: https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases/tag/v1.2.0
[1.1.0]: https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases/tag/v1.1.0
[1.0.0]: https://github.com/MartinKhadjo/AI-based_OnPrem-Enterprise-KnowledgeBase/releases/tag/v1.0.0
