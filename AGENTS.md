# AGENTS.md - instructions for AI agents in this repository

This file applies to any AI agent - coding assistant, autonomous agent or
reviewer - working on the NESTOR repository. It complements, and never
overrides, explicit instructions given by the owner for a specific mission.

## Read first

1. [README.md](README.md) - real status.
2. [VISION.md](VISION.md) - what NESTOR is meant to be.
3. [ROADMAP.md](ROADMAP.md) - what phase the project is in.
4. [docs/genesis/P00-A.md](docs/genesis/P00-A.md) - what is decided, hypothesized
   or still open. Do not treat a hypothesis as a decision.

## Current phase: documentation only

Unless the owner explicitly says otherwise:

- do not write application code, choose a stack, scaffold a project, add
  dependencies, install or deploy anything;
- do not launch genesis sub-missions (P00-B, P00-C, P00-D) or later phases;
- do not commit or push;
- do not modify `LICENSE`.

## Non-negotiable rules

1. **Public repository.** No personal data, secrets, private paths, real
   document corpus, private indexes or logs. Synthetic examples only.
2. **Never invent results.** Report validations as passed, failed or not
   performed, separately and honestly.
3. **Classify statements.** Distinguish requirement, hypothesis, candidate,
   open question and not-implemented capability. Do not promote a hypothesis to
   a decision.
4. **Preserve the founding principles** (VISION.md §4). Challenge them
   explicitly with reasons rather than weakening them silently.
5. **Respect existing work.** Inspect the repository before editing; never
   overwrite uncommitted user changes.
6. **Engine independence.** Anything you propose must keep the engine
   independent of the UI, of any LLM and of MCP.
7. **Portability.** Windows 11 and Linux are both first-class; no WSL-only
   solution.
8. **Non-intrusiveness.** No automatic deletion, no hidden action, no behavior
   that bypasses the journal or the owner's policy.
9. **Stop and ask** when a task is ambiguous or conflicts with the mandate,
   instead of guessing.

## Repository map

```
.
├── README.md            project identity and real status
├── LICENSE              Apache-2.0
├── VISION.md            founding vision
├── ROADMAP.md           indicative phases and gates
├── SECURITY.md          security principles and reporting
├── CONTRIBUTING.md      contribution rules
├── AGENTS.md            this file
└── docs/genesis/
    └── P00-A.md         genesis record: ledger, challenges, questions
```

## Language and terminology

Repository documents are in English. Keep the vocabulary of the P00-A glossary
consistent (document, location, identity, version, proposal, policy, journal,
capability, agent client, watched space, reconciliation).

## Validating document changes

Before reporting a documentation change:

- every relative link resolves to an existing file;
- no secret, personal data or private path was introduced (search the diff);
- the diff stays within the requested scope;
- terminology is consistent across documents;
- no unverified claim is presented as fact;
- `git status` and `git diff --stat` are included in the report.

## Expected report

Concise, with: initial HEAD, files changed, validations actually performed and
their results, blockers, open questions, `git status` and `git diff --stat`.
