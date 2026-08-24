# Testing Strategy

75 test modules covering a system of roughly 29,000 lines. The interesting part
is not the count — it is what the tests are for.

## The organizing principle

**Every production defect becomes a named test that documents the symptom, not
just the assertion.**

A test called `test_terminate_kills_a_signal_ignoring_service_process` opens with
the failure it prevents: the date it was observed, what the user saw, what the
root cause turned out to be. The assertion follows.

This costs a paragraph per test and pays for itself the first time someone —
including the original author, months later — looks at a constraint that seems
arbitrary and considers removing it. A test that says *what broke* answers that
question. A test that only asserts a condition invites the removal.

## Test categories

| Category | Purpose | Example |
|---|---|---|
| **Contract tests** | Pin cross-cutting invariants that no single module owns | Product version identical across six files; uninstaller stops services before deleting files |
| **Regression tests** | One per production defect, documenting the observed failure | Termination reports success only after verified death |
| **Behavioural tests** | Retrieval, ranking, citation handling, abstention logic | Citations resolve; uncited answers become abstentions |
| **Endpoint tests** | The HTTP surface with a faked model transport | Real retrieval, real citation post-processing, scripted model reply |
| **Integration tests** | Real processes for genuinely process-level behaviour | Detached, console-less child processes for lifecycle tests |

## Contract tests deserve their own note

The most valuable tests here are the ones that guard invariants belonging to no
single module:

- **Product identity.** The version appears in six places — build metadata,
  package manifests, frontend package, UI footer, installer metadata, staging
  metadata. A bump that misses one fails the build instead of shipping an
  installer that disagrees with its own runtime.
- **Shutdown completeness.** The uninstaller must stop services before deleting
  files. Windows refuses to remove files with open handles, so a "successful"
  uninstall that skipped this left an undeletable directory behind — observed in
  production, now pinned by a test.
- **No console windows.** Helper processes spawned during ingest must not open
  console windows. Without this, a 199-document ingest opened and closed 199
  windows on the user's desktop.
- **Edition-tree synchronization.** The source trees for the different editions
  are compared byte-for-byte. A fix landing in one edition and not the other is
  silent and was expensive twice.

None of these are unit tests of a function. All of them prevent a class of defect
that unit tests structurally cannot catch.

## Testing real process behaviour

Some behaviour cannot be mocked without mocking away the thing under test.
Process lifecycle is the clearest case: whether a termination actually terminates
depends on operating-system semantics — console attachment, process groups,
parent-child relationships, PID reuse.

Those tests spawn **real detached, console-less child processes** in exactly the
configuration the services run in, then assert on real outcomes. They are slower
and platform-gated, and they are the only tests that could have caught the
1.3.12 defect: a shutdown process terminating a tree it was itself part of.

A mock-based version of that test would have passed against the broken code,
because the mock would have encoded the same wrong assumption the code did.

## Where mocks are used, and where they are not

The API test fixture replaces exactly one thing: the model transport. Retrieval
runs against a real index, answerability logic is real, citation post-processing
is real, the HTTP layer is real. Only the network call to the model is scripted.

The principle — learned the hard way and recorded in a handoff — is that
**mocks encode the assumption under test**. Mocking retrieval to test the answer
pipeline means testing that the pipeline handles the retrieval results you
imagined, which is not the failure mode that occurs.

## What is not covered

Honest gaps:

- **No browser-level UI tests.** The frontend is type-checked and manually
  verified; there is no automated interaction test.
- **Concurrency is tested by construction, not by load.** Semaphore bounds are
  verified logically; there is no sustained multi-user load test.
- **Installer paths are partly manual.** Silent-install behaviour and uninstall
  purge are contract-tested at the script level; a full clean-machine
  install–uninstall cycle is an acceptance protocol run by hand.
- **The full suite depends on a heavy environment.** Modules that import the
  embedding and vector stack cannot run on a minimal runner, so CI gates on a
  subset plus the offline evaluation replay.

## Relationship to the evaluation harness

Tests answer "does it behave as specified". The
[evaluation harness](evaluation-methodology.md) answers "is it any good". Both
are necessary and neither substitutes for the other.

The reranker no-op is the proof: every test passed. The code did what it was
written to do. Only measurement showed that what it was written to do was wrong.
