# Roadmap

**Status: genesis closed; P01 not started.** Nothing is implemented: no code,
no definitive stack, no release. The Genesis synthesis is accepted
([docs/genesis/P00-D.md](docs/genesis/P00-D.md)) and the first experiment is
defined but on HOLD ([docs/experiments/E01.md](docs/experiments/E01.md)).
This roadmap is indicative. The phases, their order and their names may still
be revised. There are no dates and no promises.

A phase is "done" only when its qualification gate is met. Gates below are
criteria, not executed tests. The P00 gate is recorded as met at the documentary
level; no later gate has been evaluated.

## Phase overview

| Phase | Theme | Status |
|---|---|---|
| P00 | Genesis | **Closed** - P00-A/B/C/D produced and accepted; E01 defined and on HOLD |
| P01 | Observer | Not started |
| P02 | Understand | Not started |
| P03 | Suggest | Not started |
| P04 | Organize | Not started |
| P05 | Desktop | Not started |
| P06 | Intelligence | Not started |

The sequence follows the motto: first see (P01), then understand (P02), then
suggest (P03), then organize (P04), then make it liveable (P05), then make it
smarter (P06). Intelligence comes last because it is optional - NESTOR must be
useful without it.

## P00 - Genesis

Documentation and decisions only. No application code.

- **P00-A - Capitalization.** Produce the founding documents from the
  consolidated mandate, classify statements, challenge fragile orientations.
  Status: produced, qualified PASS with one non-blocking reserve, closed
  ([docs/genesis/P00-A-qualification.md](docs/genesis/P00-A-qualification.md)).
- **P00-B - Independent blind consultation.** Status: produced and reviewed -
  documentary PASS. Its contributions are synthesized in P00-D.
- **P00-C - State of the art.** Status: produced - targeted state of the art,
  documentary PASS with reserves. Its external sources are not re-verified in
  this repository.
- **P00-D - Synthesis and decisions.** Status: produced and accepted at
  P00-D-CLOSE ([docs/genesis/P00-D.md](docs/genesis/P00-D.md)). It reconciles
  P00-A/B/C and defines E01
  ([docs/experiments/E01.md](docs/experiments/E01.md)), which remains HOLD.

### Inputs from the P00-A review (consumed by P00-D)

The list below is preserved as history. All six items were examined in P00-D;
the dispositions are in [docs/genesis/P00-D.md](docs/genesis/P00-D.md).

Recorded from the independent P00-A review, without decision:

- distinguish technical stabilization, filing delay and actual use of a file;
- distinguish classification, authorization and execution;
- examine a synthetic vertical slice: detection, indexing, simple
  classification, proposal, approval, move, location resolution, undo and
  integrity verification - without mandatory LLM or MCP;
- examine the limits of persistent identity, partial reconciliation and undo
  guarantees;
- examine whether a read-only agentic consultation interface should be
  delivered earlier than P06.

**Exit gate for P00:** the founding documents are consistent; every
architectural hypothesis is either decided, parked with a criterion, or
rejected with a reason; stack criteria (not a stack) are agreed; no open
contradiction remains between documents. **Recorded as met at the documentary
level at P00-D-CLOSE** (see P00-D §9 of the genesis record). E01 execution is
outside this gate and remains on HOLD.

## P01 - Observer

Goal: see and remember, without touching anything.

P01 remains distinct from E01. E01's approved synthetic mutations do not
qualify P01's read-only gate; P01 must be qualified independently on synthetic
watched spaces. E01 is a qualification instrument defined in
[docs/experiments/E01.md](docs/experiments/E01.md), on HOLD.

Scope:

- watched spaces configuration and exclusions;
- event watching plus reconciliation, debounce, file stabilization;
- resume after sleep, crash and unavailable volumes;
- identity v0: engine-owned identifiers with evidence and confidence;
- persistent local index;
- multidimensional search and filters over metadata;
- offline-volume handling;
- local observability (logs) without telemetry.

Out of scope: any write to watched spaces, classification beyond metadata,
proposals, agent interface, desktop UI.

**Exit gate (proposed):** on a synthetic corpus, the index survives restart,
crash and sleep; deliberately missed events are reconciled, with inaccessible, unknown and
confirmed-absent states distinguished; zero writes to
watched spaces (verified); idle and scan resource budgets respected;
equivalent behavior on Windows and Linux.

Main risks: watcher limits and overflows, network volumes, cloud placeholder
hydration, very large trees, non-UTF-8 filenames, symlink/junction cycles.

## P02 - Understand

Goal: classify documents and know when not to.

Scope:

- rule, metadata and content-based classification;
- project, mission, type, function, state, dates, relations;
- provenance, confidence and justification for every classification;
- abstention when in doubt;
- learning from owner-approved corrections, exportable and resettable.

**Exit gate (proposed):** accuracy and abstention measured on a synthetic
labeled corpus; learned corrections reproduce and can be exported, restored and
reset; no high-impact action is taken from a low-confidence classification.

Main risks: the classification schema is subjective and domain-specific;
overfitting to one owner's corrections; uncalibrated confidence.

## P03 - Suggest

Goal: propose without acting.

Scope:

- proposal engine (organization, rename, duplicate handling, quarantine);
- modes: observation, suggestion, hybrid;
- review workflow and accept/reject recording;
- explicit policies, with a policy language to be decided.

**Exit gate (proposed):** every proposal is explainable (what, why, confidence,
evidence); accept/reject is recorded; policy elevation requires explicit
configuration; nothing happens outside policy.

Main risks: proposal noise; a policy language that becomes a programming
language; silent mode abused to skip review.

## P04 - Organize

Goal: act safely.

Scope:

- controlled physical operations: move, rename, quarantine;
- preconditions: collisions, active files, links, volume state, permissions;
- durable journal, resume, conflict detection, undo where possible;
- no automatic deletion in the initial scope, including quarantine purge; a
  source is removed only after a verified move.

**Exit gate (proposed):** fault injection - crash mid-operation, disk full,
locked file, unplugged volume, colliding names, case-insensitive targets - ends
with no data loss; the journal replays correctly; undo succeeds or reports the
conflict precisely.

Main risks: Windows/Linux semantic differences; undo after external edits;
antivirus interference; cloud placeholder side effects.

## P05 - Desktop

Goal: make the engine usable by humans.

Scope:

- desktop UI for Windows 11 and Linux (KDE among others);
- watched spaces and policy editor;
- review queue, search, document history, journal viewer, status;
- accessibility and localization (candidate).

**Exit gate (proposed):** the UI has no capability that bypasses the engine
policy; UI and CLI behave identically on the same policy; the engine remains
fully usable without the UI.

Main risks: the UI becomes the architecture; platform-specific UI choices leak
into the core.

## P06 - Intelligence

Goal: optional semantic depth and agentic reach.

Scope:

- optional local semantic analysis (embeddings, similarity), off by default;
- improved learning from corrections;
- MCP adapter and other agent clients;
- ecosystem complementarities (optional, never dependencies).

**Exit gate (proposed):** NESTOR works fully with every intelligence feature
disabled; capabilities are enforced per client; injection scenarios on synthetic
malicious documents are handled without privilege escalation; no network is
opened by default.

Main risks: model licensing and size; embedding leakage; MCP injection;
scope creep.

**Sequencing note (consumed by P00-D):** grouping MCP with P06 remains the
indicative order. No MCP server is in E01. An earlier read-only agentic
interface is deferred until a real client need appears
([docs/genesis/P00-D.md](docs/genesis/P00-D.md), D10).

## Cross-cutting tracks

These run through every phase and are never "finished":

- **Security**: capability model, untrusted inputs, audit.
- **Portability**: OS seams, path semantics, IPC.
- **Performance and sobriety**: budgets, throttling, incremental work.
- **Qualification**: synthetic corpus, fault injection, measurable criteria
  (see P00-A §12). No real user corpus is ever committed.
- **Documentation and decisions**: ADRs for every architectural choice.

## What the roadmap does not say

- It does not choose a stack, a UI toolkit or a storage engine.
- It does not promise dates or versions.
- It does not present any gate as passed.
