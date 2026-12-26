---
name: judgment-as-a-skill
description: >-
  Interview an engineer using grill-me to extract their values, timeless
  principles, concrete architectures, techniques, and review calibration into
  a personal judgment skill (like daas + sdlc), or recursively calibrate an
  existing judgment skill from real-world pull request disagreements. Use when
  externalizing engineering taste, building a personal X-as-a-skill, or
  refining daas and sdlc from real review feedback.
compatibility: Unified agent skills CLI
metadata:
  author: dkubb
  version: "2026-12-v1"
triggers:
  - "judgment as a skill"
  - "extract my principles"
  - "build my own daas"
  - "personal engineering skill"
  - "extract engineering judgment"
  - "calibrate daas"
  - "refine daas"
  - "grill me on my principles"
---

# Judgment as a Skill (`judgment-as-a-skill`)

Turn tacit engineering judgment — values, first principles, preferred
architectures, verification techniques, and code-review instincts — into a
sharp, durable agent skill modeled on [DAAS](../daas/SKILL.md) and
[SDLC](../sdlc/SKILL.md). Works in two modes: **Extract** (build a new
personal judgment skill from scratch or existing artifacts) and **Calibrate**
(evolve an existing judgment skill from real-world review disagreements so
automated reviews converge toward the person's actual judgment).

## When to Activate

- Helping an engineer externalize their values, principles, preferred
  architectures, and review standards into a reusable skill.
- Running a structured `grill-me` interview to turn vague taste into crisp,
  falsifiable distinctions with explicit exceptions and concrete examples.
- Calibrating or extending an existing judgment skill (such as `daas` or
  `sdlc`) after real PR reviews expose false positives, missed bugs, wrong
  priorities, or missing concrete techniques.
- Studying or comparing another engineer's externalized judgment skill to
  surface differing trade-offs and testable hypotheses.

## When Not to Use

- Routine mechanical edits to a single skill file where the rule is already
  fully specified (use `skill-writing`).
- Stress-testing a single feature plan or product architecture without aiming
  to extract durable personal engineering judgment (use `grill-me` directly).

## Inputs

- **Extract mode:** Target person/author name, skill name and destination
  scope, plus any existing evidence of *enacted* judgment (repositories, past
  PR review comments, `AGENTS.md`/`CLAUDE.md`, preference docs, CI/lint
  configs, or existing skills).
- **Calibrate mode:** The existing judgment skill (for example `daas` and
  `sdlc`) plus real-world feedback artifacts: PR diffs, agent review output,
  and where the human disagreed (false positives, missed defects, priority
  mismatches, invented rules, or new techniques that proved valuable).

## Outputs

- **Extract mode:**
  1. A mined hypothesis inventory distinguishing *enacted* habits from open
     tensions.
  2. Completed `grill-me` decision records covering values, timeless
     principles, concrete techniques/examples, and review calibration.
  3. A structured personal judgment skill (`SKILL.md`, per-principle
     references, `references/audit-procedure.md`, and an optional companion
     techniques/SDLC layer) verified by `read-back`.
- **Calibrate mode:**
  1. A classified disagreement log (false positive, false negative, priority
     mismatch, rationale drift, or missing concrete technique).
  2. Resolved distinctions routed to their narrowest durable owner (principle,
     technique/example, review rubric, deterministic lint/gate, or
     project-local preference).
  3. Targeted skill updates backtested against the motivating PRs and checked
     with `read-back`.

## Utilities

Compose these skills rather than re-inventing them:

- `grill-me` (Matt Pocock's relentless decision-tree interview protocol) —
  core interview engine for walking branches one concrete question at a time.
  If `grill-me` is not installed in the active environment, apply its exact
  core rules embedded in [`references/interview-tree.md`](./references/interview-tree.md).
- [daas](../daas/SKILL.md) and [sdlc](../sdlc/SKILL.md) — reference
  architecture separating timeless first principles from concrete techniques,
  architectures, and worked examples.
- `skill-writing` — skill frontmatter, section order, and formatting checks.
- `read-back` — spawn a lower-power agent to read the drafted or updated skill
  back in its own words to expose lost nuance, invented rules, or authority
  drift.

Load only the local references needed for the current phase:

- [`references/interview-tree.md`](./references/interview-tree.md) — artifact
  mining protocol, the 4-layer `grill-me` extraction tree, anti-platitude
  tests, and forced-choice probes.
- [`references/calibration-loop.md`](./references/calibration-loop.md) —
  real-world PR shadow-review measurement, disagreement triage, narrowest-owner
  routing, historical backtesting, and pruning rules.
- [`references/output-blueprint.md`](./references/output-blueprint.md) — exact
  file layout, authoring bar, and `read-back` verification checklist for the
  generated judgment skill.

## Process

### 1. Select mode and mine enacted evidence first

- Choose **Extract mode** (building a new skill) or **Calibrate mode**
  (refining an existing skill from real-world feedback).
- **Never start by asking generic questions.** Follow `grill-me`'s fact-finding
  rule: inspect the person's existing repos, PR review comments, lints, CI
  configs, `AGENTS.md`, preference docs, and existing skills first.
- Draft a concise **enacted-judgment profile** listing what their real work
  already enforces and where apparent tensions or gaps exist. Only grill on
  decisions, trade-offs, and rationale that the artifacts cannot settle.

### 2. Run the `grill-me` interview over the active mode's branches

Invoke `grill-me` (or follow its discipline in
[`references/interview-tree.md`](./references/interview-tree.md)) to walk the
unresolved branches for the selected mode:

- Ask **one concrete question at a time** with a **Recommended answer** and
  **Why it matters**.
- Walk the decision tree branch by branch, resolving prerequisites before
  downstream choices.
- Summarize each settled decision in one sentence before moving to the next
  unresolved branch.
- Push back relentlessly on platitudes, hidden contradictions, and missing
  exceptions using three mandatory filters:
  1. **Sensible-opposite test:** Would a competent engineer reasonably hold
     the opposite view? If not, it is a platitude — dig until you uncover the
     real trade-off.
  2. **Time-travel test:** Would this rule still matter if every current
     framework, language, and tool disappeared? If yes, it belongs in the
     **principles** layer (`daas`-style). If it names a concrete architecture,
     testing method, or workflow, it belongs in the **techniques** layer
     (`sdlc`-style) alongside *why it works* and concrete examples.
  3. **Exception and conflict test:** When does this rule *not* apply
     (criticality, maturity, or cost boundary), and when two principles
     collide, how do you decide?
- **Branch scope for Extract mode**
  ([`references/interview-tree.md`](./references/interview-tree.md)): walk all
  four layers in order — (1) values, failure tolerance, and criticality/maturity
  tiers; (2) timeless first principles; (3) concrete architectures, techniques,
  and worked examples; (4) review calibration and authority rules.
- **Branch scope for Calibrate mode**
  ([`references/calibration-loop.md`](./references/calibration-loop.md)):
  collect concrete PR review disagreements (prospective shadow runs or
  retrospective PR diffs), grill on *why* the human made a different call, and
  route each settled distinction to its **narrowest durable owner**
  (compiler/type/lint, project preference, concrete technique/example, review
  rubric, or first principle) rather than bloating first principles with
  one-off project quirks.
- Do not draft or edit the skill files until the critical branches reach
  consensus.

### 3. Synthesize, verify with `read-back`, and backtest

Load [`references/output-blueprint.md`](./references/output-blueprint.md):

1. Write the skill with a concise `SKILL.md` index, focused reference files,
   concrete before/after examples, and an explicit `audit-procedure.md`
   approval contract.
2. Run `read-back` with a lower-power agent to verify the skill communicates
   its intended model without invented rules, softened blockers, or inflated
   false positives.
3. Backtest against 2–3 real historical PRs or decisions: confirm the updated
   skill reproduces the human's actual calls better than before without
   regressing prior wins.
4. Prune or tighten any rule that adds context cost without changing real
   review decisions.

## Validation Checklist

- Existing artifacts were mined before grilling; questions focused on real
  trade-offs and rationale rather than facts already in the repo.
- Every retained principle passes the sensible-opposite test, the time-travel
  test, and the exception and conflict test with explicit qualifications.
- Concrete architectures, techniques, and worked examples are separated cleanly
  from timeless first principles, with explicit *why it is good* and *when it
  is overkill* guidance.
- Review approval rules clearly separate blocking violations from optional
  improvements and forbid self-approval of exceptions.
- Every refinement in Calibrate mode was routed to its narrowest durable owner
  and validated with `read-back` plus at least one concrete real-world case.
