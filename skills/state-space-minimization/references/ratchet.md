# The ratchet

The project's threshold configuration is a state space, and the
ratcheting process is the state-space-minimization process applied
to that state space. Same vocabulary from `principles.md`, same
six operations, same audit questions — applied at the level of
project tooling configuration rather than at the level of types or
runtime behavior.

The rest of this module is the operational specifics derived from
that frame: how to set thresholds, how to ratchet them, how to use
tooling as the forcing function, and how to handle the new-project
and existing-project starting positions.

The ratchet pairs with `perfect-tool.md`: that file is the
*generative* move (imagine the perfect enforcer, design code and
tests as if it existed); this one is the *preservative* move (lock
in what the imperfect enforcer catches so the codebase only
tightens). The perfect tool defines the target; the ratchet keeps
the gains.

## Vocabulary at this level

| Term | Meaning when the codomain is the project's tooling configuration |
|---|---|
| Domain | Configurations the ratchet accepts as input — codebases passing the current enforced bounds |
| Codomain | Configurations the ratchet permits as output — codebases passing tightened bounds |
| Range | The configurations the project actually occupies over its trajectory |
| Preimage of failure | The set of changes that could have caused a regression when CI trips |
| Type signature | The threshold set; the project's declared invariants |

## The bilateral goal applied here

1. **Shrink the domain.** Only narrowing changes pass through the
   ratchet. CI rejects anything that would weaken a current bound.
2. **Close the codomain-range gap.** The enforced bound sits at the exact
   edge of current state — what the project actually achieves
   today. The aspirational target names where the codomain is
   heading; new code aims for that target so the range can tighten
   and the bound follows.

## The other operations applied here

- **Shrink the input domain.** The ratchet rejects regressions;
  only narrowing changes are accepted at all. Same move as
  narrowing a function parameter to forbid invalid inputs.
- **Bound cardinality.** Each change is atomic and from the closed
  transformation set (see `commits.md`). One narrowing per commit.
  Each commit passes every relevant gate.
- **Shrink the codomain.** Each threshold defines exactly what the
  project permits at that metric. As the codebase narrows, the
  threshold's codomain follows.
- **Remove invalid intermediate representations.** Every commit
  passes every relevant gate; no half-ratcheted state is
  representable in the history.

## Direction and the dual threshold

First identify the metric's enforcement direction. Never infer strictness from
the word "threshold" alone:

- A **ceiling** admits `actual <= ceiling`; lowering it is tighter. Examples
  include uncovered items, surviving mutants, complexity, and dependency count.
- A **floor** admits `actual >= floor`; raising it is tighter. Examples include
  assertion density and static-check strictness levels.
- A non-numeric setting still has an explicit strength order. For example,
  enabling another compatible lint is tighter than leaving it disabled.

Every metric carries a required **enforced bound** (plus provenance: artifact,
environment, measurement scope, and limits) and an optional **aspirational
bound**:

- **Enforced bound** — the value CI currently enforces, set at the *exact edge
  of measured state* so accidental regression trips the check immediately. For
  example, setting an uncovered-branch ceiling to 10 when the current count is
  4 permits 6 branches of silent backsliding.
- **Aspirational bound** (optional) — a target tighter than the enforced bound
  when burning down toward a known destination. New code aims here; existing
  code burns down toward it over time until the enforced bound reaches it.

For an existing project, the enforced bound starts at the exact current value.
A stricter community baseline is an aspirational bound until the code reaches
it; it cannot be enforced while current code violates it. A looser community
baseline is irrelevant because adopting it would weaken the project. For a new
project, enforce the strongest applicable community baseline or deliberate
project target from the first change.

## Maintaining the ratchet

The ratchet is what turns state-space minimization from a one-time
audit into a continuous process. Without it, drift is the default —
the same lesson `documentation.md` draws about prose claims,
applied to project configuration.

- Capture the current value and enforcement direction of each metric. The
  current value is its enforced bound.
- The enforced bound only ever tightens. Improvements update it; regressions
  cannot pass CI.
- Keep the bound at the exact edge of current state — not loose,
  not arbitrary — so any backslide trips the check immediately.
- As individual hotspots are addressed and the range narrows, the
  bound tightens in lockstep. A PR that burns uncovered lines down from 14 to 6
  lowers the uncovered-line ceiling to 6. A PR that eliminates surviving
  mutants from 5 to 2 lowers the live-mutant ceiling to 2.
- Aspirational targets, when declared, are promoted to enforced bounds as the
  codebase reaches them.

The mental model: the bound protects demonstrated improvements against
accidental regression. Hotspots get burned down and locked in by tightening the
bound, while deliberate reversal remains possible with sufficient contrary
evidence and an explicit decision (see § "Weakening a threshold").

## What to threshold

Every metric that measures a real quality axis — not a proxy that harms local
understanding — is a candidate. The discipline is to **measure each metric in
isolation** so each axis can be optimized and ratcheted independently.
Multidimensional tradeoffs become tractable when each dimension has its own
number.

Common metrics worth tracking:

- Cyclomatic and cognitive complexity (not raw function line count — function
  length alone does not decide whether to extract, and ratcheting line counts
  downward incentivizes passthrough sprawl)
- Argument count, indentation depth
- Uncovered item counts (statement, line, region, branch, MCDC — prefer
  absolute uncovered counts over percentages)
- Surviving mutant count
- Assertion density
- Dependency count and depth
- Type-system strictness flags (e.g., `noImplicitAny`,
  `strictNullChecks`, `clippy::pedantic`)
- Public-API surface area

This module does not name specific numeric defaults. The right
number depends on language ecosystem and project domain. When
numeric anchors are useful, they belong in `languages/*.md` files
where the ecosystem context is explicit.

Commit diff size is deliberately excluded from ratcheted thresholds.
Line count is a superlinear review signal, but it cannot determine
whether a transformation is semantically indivisible. Use the signal
bands in `commits.md` to intensify the search for coherent splits;
do not reject a genuinely indivisible commit at a numeric cutoff.

## Tooling as the forcing function

Every threshold worth enforcing needs a tool that fires when the
threshold is crossed. The forcing function is what makes the
ratchet operational; without one, drift is the default and the
threshold becomes prose that decays.

Where automated tooling exists, use it:

- Static analysis (linters, type checkers, complexity tools)
- Mutation testing
- Property-based testing
- Coverage tools with diff-coverage modes
- Pre-commit hooks and CI gates

Where automated tooling does not exist for a metric, the threshold
still lives in a project document — a `THRESHOLDS.md`, a
`CLAUDE.md`, or equivalent — so the LLM has a frame of reference
and human reviewers have an audit checklist. A written threshold
without a forcing function will drift; the discipline is to write
the threshold down anyway so the gap is visible and a forcing
function can be built later.

## Weakening a threshold

Not encouraged. Acceptable only on explicit user request — the LLM
never relaxes a threshold on its own initiative. If a threshold
blocks legitimate work, surface the conflict and let the user
decide.

When a weakening or exception is approved, record its reason, scope, and
category rather than collapsing all exceptions into one bucket:

- **Permanent applicability exception** — the rule genuinely does not fit this
  case; document why (no routine expiry).
- **Temporary quarantine** — a contained blocker warrants temporary relief;
  attach a mechanical deadline that automatically restores hard failure.
- **Shrinking allow-list** — inherited migration debt tracked as a finite
  enumerated list that may only shrink.

Ratchet demonstrated improvements, not immutable conclusions: sufficient
contrary evidence and an explicit decision justify revising or reversing a
threshold.

This is the project-tooling instance of the weaken-before-
strengthen asymmetry in `principles.md` § "Weaken before
strengthen": a too-strong threshold is refuted directly (CI fails
on a legitimate change); the weakening that lets the change pass
is correction of a refuted hypothesis, not regression. A too-weak
threshold admits invalid configurations silently; strengthening it
later requires auditing every state that slipped through under the
loose value.

## Estimated bounds: the ratchet's mirror

A bound chosen without a spec (`principles.md` § "Bound ranges and
cardinality": a plausible limit rounded up to the nearest power of
two) runs the ratchet in reverse. Start strict, then widen on
evidence: a rejection at an estimated bound is signal about the
real domain, and widening is contract-preserving — every previously
accepted value stays accepted. This is the same
weaken-before-strengthen asymmetry as above, applied to a bound
whose true value is unknown rather than a threshold whose value is
chosen.

Provenance decides which regime a bound is in. A spec-derived bound
is fixed: it never ratchets and never widens. An estimated bound is
provisional in both directions: widen it when real valid traffic
hits it; tighten it (ordinary ratchet direction) when evidence
shows the estimate was too generous. Widening an estimated bound on
concrete evidence is correction of a refuted estimate, not a
regression — record the evidence and the new value where the bound
is enforced.

## New project vs existing project

- **New project.** Set the enforced bound at the strongest available value
  from day one — community baseline, or stronger. Set the
  aspirational target tighter still. Write all code to the
  aspirational target. There is no legacy to migrate; the ratchet
  starts at the destination.
- **Existing project.** Measure the current state and direction per metric.
  Enforce the exact current value so there is no regression slack. Choose a
  stricter aspirational target, often the community baseline when it is
  stricter than current state, and ratchet from current toward it over time.

In both cases the enforced bound sits at the edge of what the codebase
already achieves; the aspirational target names the next narrowing
the project is committed to reaching.

## Cross-references

- `principles.md` § "Burndown priority: infinities first" — the
  burndown-priority sieve is the type-tier instance of the ratchet
  this module describes at the project level.
- `commits.md` § "Atomicity" — explains why commit diff size is a
  superlinear review signal rather than a ratcheted threshold.
- `testing.md` § "Coverage is structural; biasing is the draw
  distribution" — zero uncovered items in the applicable scope is the
  destination; the project's current uncovered count is the enforced bound.
- `documentation.md` § "The dominant failure mode is drift" — the
  same forcing-function thread, applied to prose claims rather
  than tooling configuration.
- `defensive-code.md` — once a static or compile-time check eliminates an
  invariant violation within the same trust boundary, redundant intra-boundary
  defensive code becomes deletable; CI thresholds do not remove runtime trust
  boundaries.
