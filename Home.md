Execution board: https://github.com/dlworrell/Catylist/issues/14

Project log: https://github.com/dlworrell/Catylist/discussions/44

# Catylist: purpose, local work and delivery phases

**Current work gate: Phase 2 of 5 — Engineering foundation.**
Current phase is the first gate still requiring evidence. Implemented capabilities beyond that gate remain recorded in the source; this is not a percentage-of-code estimate or a new AES certification.

## Purpose and authority

Defines program governance, repository relationships, authority boundaries and shared engineering contracts.

Owner repository: [dlworrell/Catylist](https://github.com/dlworrell/Catylist). Catylist inventory class: **authority**. Repository code/specifications/ADRs remain authoritative; Wiki and Discussions are coordination views.
Purpose source: [README at the inspected revision](https://github.com/dlworrell/Catylist/blob/5cc5f649f038bcf498ac73e37422d89106b9dc9c/README.md), Git blob `e0d07f47b7d9256f62e92e85188328657072eef7`.

## Phase graph

```mermaid
flowchart LR
  P1["1. Purpose and scope"]
  P2["2. Engineering foundation"]
  P3["3. Bounded implementation"]
  P4["4. Verification and recovery"]
  P5["5. Release and operation"]
  P1 --> P2 --> P3 --> P4 --> P5
  classDef done fill:#d7f5dd,stroke:#257d3e
  class P1 done
  classDef active fill:#fff1b8,stroke:#9d6b00
  class P2 active
```

## Phase exit evidence

| Phase | Evidence needed to clear the gate | Current disposition |
|---|---|---|
| 1. Purpose and scope | Source-backed purpose, ownership, bounded scope and unresolved mission decisions recorded | Observed in the linked source |
| 2. Engineering foundation | Repository identity/manifest, adopted applicability, verified publication, useful CI and traceable local work | Open: reconcile the repository-specific gaps below |
| 3. Bounded implementation | One supported vertical slice and reproducible build/use contract | Retain existing implementations; reconcile the selected slice's evidence |
| 4. Verification and recovery | Functional/negative/security evidence, provenance and restore/rollback exercise | Open until exact-subject evidence is linked |
| 5. Release and operation | Owning release decision, supported limits and durable operating documentation | Not inferred from a passing build or this planning record |

## Next bounded work

- [ ] **1. Draft one desired-state inventory fixture and list the exact fields still awaiting AES authority; validate it without applying settings.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **2. Map the five delivery phases to existing CAT closure evidence and link the owning issues; retain unknown evidence explicitly.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **3. Reconcile the current decision index and missing CAT-PL references against exact source commits; produce one linked gap list.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

## Existing repository work

- [#34: Governance review: SQLite evidence index for ATARIX AEMS (AES criteria requested)](https://github.com/dlworrell/Catylist/issues/34) — retain this issue and its acceptance criteria.
- [#28: code-noodling: declare scopes, migrate per scope, and fix the election input file](https://github.com/dlworrell/Catylist/issues/28) — retain this issue and its acceptance criteria.
- [#27: P0: remediate existing repositories to bring them under Catylist management](https://github.com/dlworrell/Catylist/issues/27) — retain this issue and its acceptance criteria.
- [#24: AEMS: scoped scanning for governed project scopes (ADR-0004)](https://github.com/dlworrell/Catylist/issues/24) — retain this issue and its acceptance criteria.
- [#23: AEMS: per-repository conformance check and scheduled drift audit](https://github.com/dlworrell/Catylist/issues/23) — retain this issue and its acceptance criteria.
- [#18: Catylist: extend the inventory to declare each repository's desired state](https://github.com/dlworrell/Catylist/issues/18) — retain this issue and its acceptance criteria.
- [#14: Tracking: bring Catalyst repositories under Catylist management](https://github.com/dlworrell/Catylist/issues/14) — retain this issue and its acceptance criteria.

## Coordination and updates

Use Issues for executable tasks and defects; use Discussions for purpose clarification, decisions under review and progress explanations; use the Wiki as the maintained navigation and evidence index. Link existing specifications and ADRs instead of copying competing normative text.
Update this record after a verified source change, not merely after a chat claim. Record the exact PR/merge, test or artifact, current phase and next work gate. Preserve human-owned priorities and historical source links.
Donovan reviews/approves from iOS. Agents produce verified commits and complete authorized merges. No desktop, Working Copy or second signing pass is a dependency for agent-created work.

PM method: the requested Dropbox Senior Project Manager prompt, applied to the repository's actual stack and source. Its website-specific framework examples are not imposed on these projects.
