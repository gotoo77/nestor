# NESTOR

**NESTOR** - Non-intrusive Engine for Semantic Tracking, Organization & Retrieval.

> Observe. Understand. Organize.

NESTOR is a local-first document steward. It watches the places where documents
accumulate, builds a durable understanding of what each document is, and helps
its owner organize them - with proposals first, explicit policies later, and
nothing happening behind the owner's back.

Documents stay on the machine. NESTOR is designed to work fully offline, without
a cloud account, without a large language model, and without handing a shell to
an agent.

## Status

**Genesis - documentation only.** This repository currently contains founding
documents, not software:

- no application code, build system, package or installer;
- no release and no supported version;
- no technology stack has been chosen;
- nothing described in these documents is implemented.

Statements are labeled as requirements, hypotheses, candidates, open questions
or not-implemented capabilities. The classification ledger lives in
[docs/genesis/P00-A.md](docs/genesis/P00-A.md).

## What NESTOR aims to be

A document steward for people whose work spreads across downloads, desktops,
prototypes, debug output, work in progress and archives. A folder tree records
one past decision; NESTOR aims to answer the questions of the present: what is
this document, where does it live now, what is it related to, and where would it
belong?

Intended properties (requirements, not implemented features):

- **Configurable watched spaces**, each with its own policy; active source
  repositories are read-only by default.
- **Event-driven watching plus periodic reconciliation**, so that a missed
  event, a sleep cycle or an unavailable volume are recovered from instead of
  silently corrupting the index - an objective to qualify, not a guarantee:
  partial reconciliation never proves that a file is gone.
- **Persistent document identity** with path history, distinguishing copies,
  versions, modifications and moves - a content hash alone is not an identity.
- **Multidimensional search** over project, mission, type, function, state,
  dates and relations, independent of folder paths.
- **Hybrid analysis**: rules and metadata first, content when useful, local
  semantics optional; every proposal carries provenance, confidence and a
  justification, and the engine abstains when in doubt.
- **Graduated autonomy**: observation, suggestion, hybrid and silent modes,
  driven by explicit policies.
- **Controlled physical operations** with preconditions, collision handling, a
  durable journal, resume and undo where possible. No automatic deletion in the
  initial scope - quarantine included; a source is removed only after a
  verified move.
- **A portable engine** for Windows 11 and Linux (KDE among others), native,
  with no mandatory WSL.
- **Sober resource use** and **local confidentiality**: no imposed telemetry.

## What NESTOR is not

- Not a cloud service, a sync client or a backup tool.
- Not an autonomous agent with shell access.
- Not a chatbot wrapper around a file manager.
- Not a promise: everything above is design intent until the roadmap says
  otherwise.

## Principles

1. The engine is independent of the interface, of any LLM and of MCP.
2. Events are an optimization; reconciliation is the source of truth.
3. Nothing is deleted automatically - quarantine is never purged automatically.
4. Every automatic action is journaled and reversible where possible.
5. The same policies apply to every client - desktop UI, CLI or agent.
6. Abstain rather than guess.
7. Local by default; no network exposure is assumed.
8. Windows and Linux are first-class.

## Documentation

| Document | Purpose |
|---|---|
| [VISION.md](VISION.md) | Founding vision and product definition |
| [ROADMAP.md](ROADMAP.md) | Indicative phases and qualification gates |
| [SECURITY.md](SECURITY.md) | Security principles and vulnerability reporting |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute during genesis |
| [AGENTS.md](AGENTS.md) | Rules for AI agents working in this repository |
| [docs/genesis/P00-A.md](docs/genesis/P00-A.md) | Genesis record: capitalization, challenges, open questions |

## License

Apache License 2.0 - see [LICENSE](LICENSE).
