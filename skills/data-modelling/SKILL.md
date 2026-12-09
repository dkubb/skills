---
name: data-modelling
description: >-
  Design or audit strict contracts for data and functions. Define valid states,
  permitted transitions, and observable outcomes, then verify those guarantees
  with types, proofs, coverage, and mutation evidence.
compatibility: Unified agent skills CLI
metadata:
  author: dkubb
  version: "2026-12-v10"
triggers:
  - "data modelling"
  - "data modeling"
  - "data model audit"
  - "audit project data model"
  - "steer data model"
  - "domain contract"
  - "data modelling worksheet"
  - "data modeling worksheet"
---

# Data Modelling

Use this skill in either of two explicit modes—**Audit** (evaluate an existing
codebase or project setup, read-only by default) or **Steer** (guide the design
and implementation of new code)—using the same contract questions, dependency
discipline, and standard of evidence. Start from collaborators and promised
outcomes in the owner's vocabulary, then use domain-driven design to discover
concepts, type-driven design to encode invariants, and tests/proofs/mutations
to challenge every boundary.

**Continuous objective (both modes):** Whenever this skill is active, actively
look for concrete ways to shrink the state space—eliminating representable or
reachable invalid states, uncanonical representations, forged error paths, and
unchecked TCB seams—while preserving every required valid state and promised
outcome. When a real case exposes a missing distinction, counter-example, or
reusable narrowing technique, capture a brief evidence-backed skill-refinement
candidate (case, distinction, target module) for the owner to fold back into
this skill without auto-editing it unprompted.

## When to Activate

- **Audit mode:** Pointing at an existing project, module, schema, wire format,
  or verification setup to audit its contracts, trust boundaries, exclusivity,
  and assurance gates (read-only unless edits are requested).
- **Steer mode:** Designing and implementing a new data model, domain type,
  collection, refinement library, or state lifecycle from the ground up.
- Replacing or migrating an existing representation while preserving required
  observable behavior.
- Aligning types, proofs, execution coverage, mutation tests, and docs around a
  strict contract.

## When Not to Use

- Purely cosmetic formatting, naming, or editorial prose changes with no
  behavioral or contract impact.
- Tasks that only need a deep formal state-space calculus derivation (load
  `state-space-minimization-formal`) or generic code-review formatting checks
  (load `code-review`).

## Inputs

- The artifact, schema, type set, or operation under design or audit.
- Its collaborators, domain contract, supported writers/readers, and available
  evidence.

## Outputs

- **Audit mode (read-only by default):** Scope and exact revision inspected,
  reconstructed per-observer contract table, prioritized evidence-backed
  findings (observation, violated/missing guarantee, witness, consequence,
  smallest improvement), contracts worth preserving, and open/unverified gaps.
- **Steer mode:** Per-observer allowlist contracts, domain facts and functional
  dependencies, prerequisite implementation DAG, minimal faithful types + tests
  developed together, and ratcheted gate evidence as each behavior lands.
- **Continuous state-space reduction (both modes):** Concrete opportunities to
  narrow domains, codomains, carried fixed-point sets, transitions, error
  witnesses, or TCB boundaries without breaking valid contracts, plus any
  material skill-refinement candidates exposed by the case (or omit when none
  arose).

## Utilities

Load only the reference modules needed for the task (progressive disclosure):

- [`references/interview-and-contract.md`](./references/interview-and-contract.md)
  — interview loop, collaborators, allowlist contract, constraint push-down,
  and claim scope.
- [`references/representation-and-collections.md`](./references/representation-and-collections.md)
  — domain facts, normalization, wire decoding, round trips, collections,
  field types, candidate comparison, and model replacement.
- [`references/construction-and-evidence.md`](./references/construction-and-evidence.md)
  — single audited construction point, soundness vs. exclusivity,
  post-construction transitions, minimal interface, and evidence flow
  (including `Intent -> I/O -> Result`).
- [`references/verification-and-mutation.md`](./references/verification-and-mutation.md)
  — encoding ladder, ratcheted gates (including execution coverage), evidence
  verdicts, mutation pass and survivor triage, and local sibling procedures.
- [`references/stack-examples.md`](./references/stack-examples.md)
  — non-normative PostgreSQL and Rust worked illustrations.

## Process

1. **Select operating mode first:**
   - **Audit existing code/project:** Stay read-only unless edits are
     requested. Pin the exact revision/worktree, inspect docs/schemas/types/
     gates/TCB inventory, reconstruct per-observer contracts, trace real
     construction/mutation/persistence paths, and challenge every claim with
     concrete witnesses before reporting.
   - **Steer new code/model:** Run the contract interview before writing code,
     build the prerequisite DAG, sketch consumer call sites + tests alongside
     types, and implement behavior-by-behavior through the ratcheted gates.
2. Load `references/interview-and-contract.md` first. Identify collaborators,
   promised outcomes, and allowed disclosures in the owner's vocabulary.
3. Route by artifact to load only the next needed modules:
   - **Replacement or migration:** `references/representation-and-collections.md`
     (§ Replacing an existing model) to reconstruct the target and map records.
   - **Lifecycle, capability, or certificate:**
     `references/interview-and-contract.md` (§ Establishing what the claim
     requires), `references/construction-and-evidence.md` (§ Post-construction
     audit and § Following evidence through an operation), then
     `references/verification-and-mutation.md` (§ Deciding what the evidence
     establishes and § Mutation pass).
   - **Wire, text, or refinement type:**
     `references/representation-and-collections.md` (§ Domain facts and
     § Choosing a type for each field) plus
     `references/construction-and-evidence.md` (§3 exclusivity & error
     witnesses).
   - **Collection:** `references/representation-and-collections.md`
     (§ Defining a collection's contract and § Choosing a layout).
   - **Project setup / verification / TCB audit:**
     `references/verification-and-mutation.md` (§4–§5 gates, AST/TCB hygiene,
     coverage, and mutation triage).
4. Load `references/stack-examples.md` only when concrete database or language
   illustrations are helpful (non-normative; the core skill is tool-agnostic).
5. Work backward from consumers to construct their needed form at the earliest
   point with sufficient facts and preserved guarantees, carrying validated
   pieces until new facts arrive when necessary.
6. Order work by prerequisite dependencies and advance independent items in
   parallel. Bring unresolved ambiguities or contradictions to the owner one
   at a time with a concrete example and recommended answer.
7. Verify guarantees through the ratcheted gates in
   `references/verification-and-mutation.md` (types, proofs, execution
   coverage, tests, mutation evidence, lint, format), recording every claim
   within the strength and scope of its evidence.
8. **Close the loop:** Throughout auditing or steering, note concrete ways to
   narrow the artifact's state space further without breaking required valid
   states. If the case exposes a reusable pattern or gap in this skill itself,
   append a concise evidence-backed skill-refinement candidate (observation,
   distinction, target module) for user approval.

## Validation Checklist

- Required valid states and promised successes are preserved; unexpected states
  are rejected explicitly.
- Active state-space reduction was pursued across types, canonical carried
  sets, transitions, error paths, and TCB boundaries (without removing valid
  states).
- Initial admission guarantees remain separate from consumer-specific
  refinements and from independent trust-boundary checks.
- Domain meaning precedes layout optimization; layout/ABI commitments answer a
  demonstrated or measured requirement.
- Execution coverage is established before mutation testing; mutation evidence
  is the default local bar for retained tests unless a documented exception
  applies.
- Claims, choices, assumptions, and unresolved gaps are recorded at the exact
  strength of their evidence.
