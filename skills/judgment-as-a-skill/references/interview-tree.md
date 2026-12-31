# Interview Tree and `grill-me` Extraction Protocol

This reference operationalizes Matt Pocock's `grill-me` method specifically for
extracting review-predictive engineering judgment.

## 0. Core `grill-me` discipline

Always use `grill-me` as the interaction engine (invoke the `grill-me` skill if
installed; otherwise apply these exact rules):

- Inspect local files, git history, PR comments, tests, and configs **first**.
  Never ask the human a fact you can read directly.
- Ask **one concrete question at a time** using this shape:

```text
Question:
[one concrete question]

Recommended answer:
[what you propose and why, grounded in mined evidence]

Why it matters:
[which principle, technique, review blocker, or downstream branch depends on it]
```

- Walk the decision tree branch by branch: settle prerequisite values and
  authority boundaries before grilling on detailed techniques.
- After each answer, summarize the settled decision in **one sentence** and
  move to the next unresolved branch.
- Push back plainly when an answer is vague, contradicts an earlier answer, or
  conflicts with the person's enacted codebase evidence.
- Stop grilling once the critical branches are resolved, safe defaults cover
  the rest, and the next step is drafting or updating the skill.

## 1. Phase 0: Mine enacted judgment before asking anything

Humans often state *espoused* ideals ("keep functions small", "write good
tests") that barely predict their actual PR reviews. Mine **enacted** evidence
first so your questions test real behavior:

1. **Pull request reviews and commit history:** What actually caused them to
   request changes, rewrite a commit, or praise an approach?
2. **Linters, CI gates, and test suites:** What did they care enough to
   automate or block merges on?
3. **Existing docs and agent instructions:** `AGENTS.md`, `CLAUDE.md`,
   `CONTRIBUTING.md`, `PREFERENCES.md`, ADRs, and repo-local skills.
4. **Recurring patterns in code they wrote:** Error handling, module layout,
   boundary parsing, type wrappers, test structure, and dependency choices.

Produce a short **Mined Hypothesis Table** (observed habit, inferred value or
technique, apparent tension or ambiguity) and bring only the unresolved
branches into the interview.

## 2. The 4-layer extraction decision tree

Walk these four layers in order, skipping any sub-branch already settled cleanly
by mined evidence (confirming those concisely in one verification question).

### Layer 1: Values, failure tolerance, and criticality tiers

Goal: uncover what the person optimizes for and what risks they refuse to take.

- **Intolerable vs. tolerable failures:** Which bug classes are unacceptable
  even once (silent data corruption, invalid state propagation, security leaks,
  flaky tests, swallowed errors) vs. acceptable to fix later?
- **Maturity boundary:** How do standards differ between a throwaway spike /
  `provisional` exploration and `publishable` production code?
- **Primary optimization target:** When readability, delivery speed, runtime
  performance, and local verifiability collide, which direction do you default
  to and what evidence overrides it?
- **Process cost threshold:** What makes a check, tool, or abstraction earn its
  keep vs. become ceremony?

### Layer 2: Timeless first principles (the `daas` layer)

Goal: extract durable decision rules that survive changing languages and tools.

For each candidate principle, apply three mandatory `grill-me` filters:

1. **Sensible-opposite test:** Ask *"Would a respected senior engineer argue
   the opposite?"*
   - *Fails (platitude):* "Write clear, bug-free code." (Nobody argues for
     confusing, buggy code.)
   - *Passes (real principle):* "Optimize for local understanding over line
     count" (sensible opposite: DRY / terse abstraction) or "Prefer prevention
     and types over runtime validation even when it adds wrapper types"
     (sensible opposite: lightweight dynamic maps and integration tests).
2. **Time-travel test:** Ask *"If Rust, TypeScript, Git, and today's CI tools
   vanished tomorrow, would this rule still hold?"*
   - If **yes**, keep it in the principles layer.
   - If **no**, move it to Layer 3 (concrete techniques and architectures).
3. **Exception and conflict test:** Ask *"When have you deliberately broken
   this rule, and why was that right?"* and *"When Principle A and Principle B
   collide, how do you decide?"*
   - Record real qualifications and exceptions directly in the principle file;
     never invent a fake universal numerical ranking unless the person truly
     uses one.

### Layer 3: Concrete architectures, techniques, and worked examples (the `sdlc` layer)

Goal: capture the specific machinery and patterns that make a PR reviewer think
like the person.

Probe these high-signal areas (prioritizing the ones that matter in the
person's domain):

- **Architectures and boundaries:** Preferred layering (functional core /
  imperative shell, ports & adapters, Sans-I/O, event sourcing, ACLs, module
  boundaries), *why* each helps, and *when* it is overkill.
- **Data modeling and state:** Smart constructors, domain wrappers vs.
  primitives, explicit state transitions, error modeling, serialization and
  compatibility versioning.
- **Verification and testing ladder:** Exact roles of unit tests, boundary
  tests, property-based tests, coverage metrics, mutation testing, behavioral
  specs, integration tests, fuzzing, simulation (DST), and formal proofs —
  including what each layer catches that the others miss.
- **Bug-fix and change workflow:** Reproduction discipline, fixing root
  representations vs. point checks, sibling-instance sweeps, commit granularity
  and history hygiene, refactoring oracle rules.
- **Worked examples (mandatory for high-impact techniques):** For every major
  technique, capture one short *Good* example, one *Bad* example, *Why it is
  good*, and the exact *PR review signal* that should trigger a finding.

### Layer 4: Review calibration and authority rules

Goal: make an automated review agent behave predictably instead of becoming
either a rubber stamp or an annoying nitpicker.

- **Blocking vs. non-blocking:** Which findings strictly block approval vs.
  belong under optional advice?
- **Evidence bar before commenting:** What must the reviewer inspect or verify
  (callers, surrounding invariants, tests, counterexamples) before asserting a
  defect?
- **Exception handling:** Who can accept an intentional exception? (Require an
  external witness — never let the authoring agent self-approve its own
  exception.)
- **Small vs. substantial improvements:** How does the person weigh tiny
  no-risk improvements vs. large architectural refactors during a PR review?
- **Silence vs. reporting:** What should the reviewer output when zero blocking
  issues are found (scope reviewed, checks executed, remaining uncertainty)?

## 3. Forced-choice and real-PR probes

When answers feel too abstract, stop asking conceptual questions and present a
**concrete forced choice**:

- Show two plausible implementations of the same change (for example, a small
  inline runtime check vs. introducing a new constrained type across four
  callers) and ask which one they would request in a PR and why.
- Pull a real past PR from their repo where they left substantive review
  comments and ask: *"If an agent had only your drafted skill, which of these
  comments would it have missed, and which extra ones would have annoyed you?"*
- Every mismatch immediately reveals a missing distinction for Layer 2, 3, or 4.
