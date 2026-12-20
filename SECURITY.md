# Security policy

NESTOR handles documents, their history and an index that concentrates
knowledge about them. Security is a design requirement, not a later feature.

## Supported versions

None yet. The project is in its genesis phase: there is no code, no release and
no supported version. This policy will be updated when the first release
exists.

## Reporting a vulnerability

- Do **not** open a public issue for a suspected vulnerability.
- Preferred: GitHub's private vulnerability reporting / security advisory for
  this repository (Security tab). Its availability has not been confirmed: if
  no private channel is offered, open a minimal public issue asking the
  maintainers for a private way to report, without disclosing any detail.
- Describe the affected part, how to reproduce it, the impact you expect, and a
  suggested fix if you have one.
- Do not include secrets, personal data or real documents in a report. Use
  synthetic examples.
- Reports are handled on a best-effort basis. No response time is promised while
  the project has no supported release.

## Scope

Once code exists, in scope: the engine, the index, the journal, the policy
engine, the agent interface, the desktop UI, and packaging/update mechanisms.
Out of scope: third-party dependencies (report them upstream as well), and the
configuration of the user's operating system.

## Security principles

These are requirements for the design (see [VISION.md](VISION.md) §7):

1. **Local by default.** No network listener is assumed. IPC is local (standard
   I/O, named pipe or Unix socket). If a network transport is ever offered, it
   is explicit opt-in, authenticated and loopback-first.
2. **Least privilege.** No elevation by default. The engine accesses only
   configured spaces. No shell, no arbitrary path access.
3. **Capability separation.** Reading metadata, reading content, proposing,
   authorizing, executing, managing policy, reading the journal and exporting
   are distinct grants.
4. **Same policy for every client.** Desktop UI, CLI and agent clients are
   evaluated by the same policy engine.
5. **Revocation and audit.** Per-client grants are revocable. The journal
   records who did what, when and why - not document content by default.
6. **Reversibility.** No automatic deletion in the initial scope, including
   automatic expiry or purge of quarantine. Removing a source after a verified
   move is not deletion: the document still exists at its destination.
   Quarantine retention is owner-managed, and undo is provided where possible.
7. **Untrusted inputs.** Documents, filenames, metadata, archives and agent
   responses are untrusted. Validate, bound sizes, and never hydrate cloud
   placeholders or follow links outside configured spaces without an explicit
   decision.
8. **Prompt injection is assumed.** Document content may carry instructions.
   NESTOR separates metadata from content and marks provenance, but it cannot
   make an agent's interpretation safe. Agents connected to NESTOR must treat
   returned content as untrusted data.
9. **Index confidentiality.** The index may contain excerpts and learned
   knowledge. Protection at rest is an open question (see P00-A §8).
10. **No telemetry, no secrets in the repository.** Logs stay local and minimal.

## Threat model (summary)

Hypotheses to be validated in later phases, not current guarantees:

| Asset | Example threat |
|---|---|
| Documents | Malicious document content, path traversal, symlink/junction escape |
| Index and journal | Disclosure to another local process or user, tampering |
| Policies | An agent client escalating its own capabilities |
| Incoming content | Indirect prompt injection through documents |
| Resources | Exhaustion by huge trees, archives or crafted files |
| Cloud placeholders | Unintended download of online-only files |
| Supply chain | Compromised dependency or model file |

## What is *not* a security guarantee

- "Local" does not mean safe: local documents and local agents can be hostile.
- MCP is a protocol, not a security boundary.
- NESTOR does not sandbox the UI or the agents that connect to it.
- NESTOR is not an antivirus and makes no malware-scanning promise.

## Repository hygiene

The repository is public. No secrets, no personal data, no real document
corpus, no private index or log may be committed. Examples must be synthetic.
See [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md).
