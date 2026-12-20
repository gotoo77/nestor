# NESTOR - Vision

> Observe. Understand. Organize.

This document states what NESTOR is meant to be and why. It was written during
the genesis phase (P00). It deliberately records no technology choice: the full
classification of every statement - requirement, hypothesis, candidate, open
question, not implemented - is maintained in the genesis record
[docs/genesis/P00-A.md](docs/genesis/P00-A.md).

**Legend.**
`[R]` requirement - intent stated as required by the founding mandate.
`[H]` hypothesis - architectural belief to be tested, not a decision.
`[C]` candidate - option under study, no choice made.
`[Q]` open question - needs evidence or a decision.
`[NI]` not implemented - true of everything in this phase.

## 1. The problem

Documents are not stored the way they are remembered.

A folder tree records where a file was put once, following a momentary logic. It
does not record what the document is, what it belongs to, whether it is current,
whether three copies are the same document, or whether a file moved, was edited,
or was replaced by a newer version under the same name.

The consequences are familiar:

- retrieval requires remembering a past decision instead of asking the present
  question;
- duplicates and stale versions accumulate silently;
- downloads, desktops and debug folders become indefinite queues;
- archives hide material nobody can find again;
- work in progress collides with prototypes and generated artifacts;
- and the same document changes "identity" every time it is copied, renamed or
  moved.

Search engines index content but do not manage documents. File managers manage
paths but do not understand documents. Sync tools replicate mistakes. NESTOR is
meant to sit between them: a local engine that maintains a durable, explainable
model of the documents found in configured spaces, and uses it to answer
questions and to propose - or, under explicit policy, perform - organization.

## 2. The promise

For a person, or for an authorized agent, NESTOR should be able to answer
locally:

- What is this document, and what is it part of?
- Where are all its copies and versions, and which one is current?
- What changed since I last looked?
- What belongs together, even when scattered across folders?
- What would happen if this were moved - and can I undo it?

And it should act only as far as its owner allows: observe, suggest, act on
approval, or act silently under a policy the owner wrote.

## 3. Who it is for

- Developers and technical users whose work spreads across repositories,
  prototypes, debug output and downloads.
- Anyone who wants document organization without sending documents to a cloud.
- Agent clients - coding assistants, personal agents - that need a bounded,
  auditable way to query and act on documents, without being handed a shell.
- First-class platforms: Windows 11 and Linux, KDE among others. `[R]`

## 4. Principles

Ten orientations are preserved by mandate. Each is a requirement; the
operational consequences are partly hypotheses, examined in P00-A.

| # | Principle | Operational consequence | Risk |
|---|---|---|---|
| P-1 | Engine independent of UI, LLM and MCP `[R]` | The domain is usable through a programmatic interface; desktop UI, CLI and MCP are clients, not the core. A capability that exists only in the UI is a defect. | "Independence" can be claimed while the interface is shaped by one client. Needs dependency rules and client-parity criteria. |
| P-2 | Windows/Linux portability, native, no mandatory WSL `[R]` | Every OS interaction sits behind a seam: watching, file identity, locking, trash, long paths, case sensitivity, Unicode, IPC, service model. | A feature that only works through WSL would violate the principle. |
| P-3 | Persistent documentary identity `[R]` | Identity is a durable engine record, not a path or a hash (section 5). | The hardest part of the project; see P00-A. |
| P-4 | Event watching + reconciliation `[R]` | Events are a latency optimization; periodic and triggered reconciliation is the source of truth; debounce and stabilization before reading; resume after sleep, crash or unavailable volume. | Correctness must not depend on receiving every event. |
| P-5 | Multidimensional intelligence `[R]` | Project, mission, type, function, state, dates and relations are attributes of the document model, not folder names; views are virtual and path-independent. | Classification can be wrong; needs confidence and abstention. |
| P-6 | Configurable, non-intrusive autonomy `[R]` | Per-space policies and modes: observation, suggestion, hybrid, silent. | "Silent" can contradict non-intrusiveness and traceability if it is not defined precisely (P00-A §10). |
| P-7 | Security, traceability, reversibility `[R]` | Least privilege, durable journal, undo, quarantine instead of deletion. | Journal and index themselves become sensitive assets. |
| P-8 | Agentic interoperability `[R]` | Business interface independent of the UI; MCP studied as an optional adapter; capability separation; same policies for all clients; audit; no terminal; no assumed network. | MCP is not a security boundary (P00-A §11). |
| P-9 | Resource sobriety `[R]` | Budgets, throttling, incremental work, no permanent full scan. | Content extraction and embeddings can dominate cost if left unbounded. |
| P-10 | Confidentiality `[R]` | Local processing, no imposed telemetry, exclusions, export and restore of knowledge. | The index concentrates knowledge and may need protection at rest. |

None of these principles requires a particular technology. That is intentional.

## 5. Document identity - the hard core

The mandate says explicitly: do not assume a hash is enough. It is not.

- A hash describes content only: two copies share it, an edit changes it, a move
  preserves it.
- A path describes a location only: a move destroys it, a rename destroys it,
  and two copies at different paths look like different documents.
- An OS file identifier (inode, Windows file ID) is stable only on one volume
  and one machine; copies, backups, extractions and cross-volume moves change
  it, and some filesystems have none.

Three notions must stay distinct: content equality (same bytes), physical
instance (one file object at one location) and logical identity (the engine's
claim that instances belong to the same document). Content equality is evidence,
never identity by itself.

A working hypothesis `[H]`:

> Identity is an engine-owned persistent record with a stable identifier,
> linked to evidence: content hashes, size, timestamps, OS file identifiers,
> path history, and user confirmations. OS identifiers and hashes are evidence,
> never identity itself.

Why engine-owned identifiers: identity must survive export/restore and machine
change, which OS identifiers cannot. Why evidence: ambiguity is the normal case
(copies, forks of a document, files edited outside NESTOR).

Consequences `[H]`:

- identity carries a confidence level;
- merge and split of identities are explicit, auditable operations;
- nothing destructive happens on low confidence;
- ambiguous cases are confirmed by the owner;
- versions form a graph: one document, several versions, several locations.

## 6. Autonomy and trust

The mandate names four modes. Proposed disambiguation `[H]` (details in P00-A
§10):

| Mode | Acts? | Notifies? | Requires approval? |
|---|---|---|---|
| Observation | No | Only through reports | - |
| Suggestion | No | Yes | - |
| Hybrid | Within policy | Yes | Only above the policy threshold |
| Silent | Within policy | No | No, by definition of the policy |

Invariants that no mode may bypass `[R]`:

- every action is journaled, including in silent mode;
- no mode permits automatic deletion;
- silent mode is opt-in per policy, never a global default, and its state is
  visible;
- every action is reversible where possible, and the engine can always be
  stopped.

Trust is a product property, not compliance: one bad move can destroy adoption.
Conservative defaults and easy undo are therefore part of the vision.

## 7. Agentic interoperability

NESTOR is meant to be useful to agents without being owned by them.

Capabilities are separated `[R]`:

| Capability | Meaning |
|---|---|
| read-metadata | paths, attributes, classification, relations, history |
| read-content | document text or extracted content |
| propose | create proposals, never act |
| authorize | approve or reject a proposal |
| execute | perform an authorized operation |
| manage-policy | read or change watched spaces, policies, exclusions |
| read-journal | inspect the audit trail |
| export | export index or learned knowledge |

Invariants `[R]`:

- the same policy engine evaluates every client;
- grants are least-privilege, per client, revocable and audited;
- no client gets a shell or arbitrary path access;
- no network exposure is assumed: local IPC by default;
- content returned to an agent is untrusted input for that agent; NESTOR can
  mark provenance and separate metadata from content, but cannot make an
  agent's interpretation injection-proof;
- NESTOR works without MCP and without any LLM.

MCP is a `[C]` adapter option, not an architecture and not a boundary.

## 8. Architecture hypothesis (not a stack)

The minimum shape implied by the principles `[H]`:

- a domain core - identity, classification, policy, operations, journal -
  independent of adapters;
- adapters for the filesystem, the index store, the desktop UI, a CLI and an
  agent protocol;
- local IPC between UI and engine;
- a durable journal for physical operations;
- event watching as an optimization over reconciliation.

No language, UI toolkit, storage engine, packaging format or protocol library is
chosen here. These hypotheses exist to be challenged, not to be assumed.

## 9. Non-goals

- Not a backup tool, a sync client or a cloud service.
- Not a general-purpose agent with shell access.
- Not a malware scanner or a regulated-records DMS.
- Not dependent on an LLM or on MCP.
- Not an auto-cleaner: absence of automatic deletion is intentional.

## 10. What success would look like

Future qualification criteria - proposed, never presented as executed tests
(details in P00-A §12):

- identity: no data loss, no silent merges, copies and versions distinguished;
- abstention: the engine refuses when uncertain, and this is measured;
- search: relevant, explainable, path-independent results;
- resume: crash, sleep and volume loss recovered without corruption;
- security: capabilities enforced, policies identical across clients;
- reversibility: undo works or reports conflicts;
- sobriety: near-zero idle cost and bounded work;
- portability: equivalent behavior on Windows and Linux.

## 11. Open questions

Consolidated in [docs/genesis/P00-A.md](docs/genesis/P00-A.md) §8.

## 12. Status and evolution

Genesis. Nothing is implemented. This document is a vision, not a
specification, and will be revised after the independent consultation, the
state-of-the-art review and the synthesis phases of P00. When a statement here
becomes a decision, it is recorded as such - and until then it stays a
hypothesis.
