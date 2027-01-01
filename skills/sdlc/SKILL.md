---
name: sdlc
description: >-
  Apply Dan Kubb's concrete software architectures, verification ladder,
  testing and mutation techniques, lockstep specification workflow, and
  recursive SDLC improvement ratchet. Use when designing systems, reviewing
  pull requests alongside daas, setting up verification gates, or building a
  project-specific SDLC overlay such as symbiote-sdlc.
compatibility: Unified agent skills CLI
metadata:
  author: dkubb
  version: "2026-12-v16"
triggers:
  - "sdlc"
  - "dan's sdlc"
  - "dkubb sdlc"
  - "daas techniques"
  - "preferred architectures"
  - "verification ladder"
  - "recursive sdlc"
  - "engineering techniques"
---

# Software Development Lifecycle (`sdlc`)

Concrete companion to [DAAS](../daas/SKILL.md). `daas` owns timeless first
principles; `sdlc` owns the concrete architectures, verification techniques,
workflows, and worked examples that put those principles into practice across
projects. Project-specific SOPs (such as `symbiote-sdlc`) compose this skill
and supply only repository-local bindings, tool invocations, and domain crates.

## When to Activate

- Designing software architecture, module boundaries, trust seams, or data
  lifecycles.
- Reviewing a pull request or diff alongside `daas` and `code-review` to check
  concrete architectural patterns, test rigor, and bug-fix quality.
- Setting up or tightening verification gates (unit tests, property tests,
  coverage, mutation testing, formal proofs, Gherkin specs, or deterministic
  simulation).
- Diagnosing a bug fix, prioritizing engineering work, or running a recursive
  improvement ratchet on a project's SDLC.
- Extracting or converging a repo-specific SDLC overlay on top of portable
  practices.

## When Not to Use

- Purely cosmetic formatting or editorial edits with no architectural,
  verification, or process impact.
- Tasks that only require timeless principle trade-offs without concrete
  techniques (load `daas` directly).
- Standalone Git history rewriting unrelated to lifecycle gates (load
  `atomic-changes` or `git-review`).

## Inputs

- The system, architecture, pull request, bug fix, or SDLC setup under design
  or review.
- Declared maturity (`provisional` exploration vs. `publishable` change) and
  criticality of the affected surface.
- Repository constraints, adopted tooling, and recorded project preferences.

## Outputs

- Concrete architectural recommendations, verification plans, or review
  findings grounded in the applicable techniques, explicit trade-offs, and
  concrete examples.
- Verification evidence matched to the lifecycle trigger, separating active
  checks from planned or unavailable checks.
- Candidate improvements routed to their narrowest durable owner (type, proof,
  lint/verifier, test, preference, or skill) rather than left in ephemeral
  chat.

## Utilities

Compose focused skills for their owned methods instead of duplicating them:

- [daas](../daas/SKILL.md) — governing first principles, trade-off discipline,
  and audit approval rules.
- [data-modelling](../data-modelling/SKILL.md) — domain allowlists,
  state-space reduction, construction points, and evidence flow.
- [state-space-minimization](../state-space-minimization/SKILL.md) and
  [state-space-minimization-formal](../state-space-minimization-formal/SKILL.md)
  — shrinking representable and reachable invalid states and proving
  boundary preservation.
- [formal-design](../formal-design/SKILL.md) and
  [find-and-prove](../find-and-prove/SKILL.md) — pre-flight formal design and
  adversarial witness review.
- [code-review](../code-review/SKILL.md) — BCP 14 diff-review protocol and
  per-language rules.
- [gh-review](../gh-review/SKILL.md) — inline pull-request review comments,
  Conventional Comments formatting, thread replies, and thread resolution.
- [atomic-changes](../atomic-changes/SKILL.md),
  [git-review](../git-review/SKILL.md), and
  [progressive-refinement](../progressive-refinement/SKILL.md) — single-verb
  atomic commits, transformation-priority order, and continuous extraction.
- [trailblazer](../trailblazer/SKILL.md) — pipelined parallel worktree lanes
  separating fast foreground exploration from trailing verification and fold
  lanes.
- [rust-test-isolator](https://github.com/dkubb/rust-test-isolator) (`rti`,
  when adopted in Rust repositories) — isolated per-public-function 4-axis
  coverage and mutation runner
  (`rti --coverage --mutate`, `--function`, `--all-functions`) over standalone
  black-box unit and property suites.

Load only the local references needed for the task:

- [`references/architectures.md`](./references/architectures.md) — preferred
  architectures, boundary isolation, zero primitive obsession, explicit
  versioning, state transitions, error handling, parsing hierarchy, polling-first
  external signal plugins (CI, forge, telemetry) with the three-tier
  service-tooling gradient, and CI staging-artifact telemetry archiving
  (`commit_sha` + `tree_hash`), concrete examples, and why they work.
- [`references/verification-and-testing.md`](./references/verification-and-testing.md)
  — prevent-at-strongest-layer ladder, local proofs, isolated black-box unit
  and property tests, deterministic 4-axis coverage, 0-survivor mutation
  testing, isolated coverage + mutation workflow (`rust-test-isolator` /
  `rti`), Gherkin-first STE specs, deterministic simulation testing (DST) with
  planted-defect canaries and standing-hunter authority gates, clean-room
  specification rebuild drills, tiered gates, Discovery Mode, commit
  strategies (including the 2-commit characterization-to-fix sequence with
  mechanical `old_code + new_test => FAIL` hybrid checks), and minimal-DAG
  merge topology with ancestor-gated CI.
- [`references/recursive-improvement.md`](./references/recursive-improvement.md)
  — prevention-first prioritization, four-signal defect-convergence tracking
  (frequency, `S0`–`S3` severity, `caught_at`/`fixed_at` shift-left telemetry,
  and non-decreasing verified check strength with planted-defect gate
  canaries), the weakness ledger (fault-witness burn-down queue) and parallel
  fast-canary execution, universal finding-to-ladder gating across bug fixes
  and Stage 2 reviews, sync/async bug-to-class fan-out,
  `<fix-commit>~1` backtesting, constraint provenance, Work Strata (`L4`–`L1`)
  and the full preferences prose union, immediate "as-if" manual practice
  before dogfood-driven automation, probe-first flag-and-fix promotion,
  cluster-triggered architecture/proof escalation, verifying every artifact
  class, current-state-only documentation (no ADRs or historical snapshots in
  `main`), externalized Draft-PR, CI-first, and inline `gh-review` thread
  workflows with humans-first PR writing, dual-adversarial convergence, and
  anti-self-grading loops.
- [`references/symbiote-convergence.md`](./references/symbiote-convergence.md)
  — mapping between this portable skill and project-specific `symbiote-sdlc`
  bindings to guide convergence without losing invariants.

## Process

### 1. Respect authority and proportionality

- Resolve conflicts using this default authority order unless the project
  ratifies a different one, escalating contradictions instead of choosing
  silently:
  1. The owner's newest explicit intent and ratified policy or preferences.
  2. Living behavioral specifications and canonical glossary.
  3. Formal boundary laws and proofs.
  4. Implementation, types, tests, and recorded execution evidence.
- Scale rigor to criticality, declared maturity (`provisional` exploration
  such as an unshared spike, `[WIP]` checkpoint, or exploratory draft PR vs.
  `publishable` code ready for Stage 2 review, merge, or release), and adopted
  project tooling. When using a
  `provisional` **Discovery Mode** spike, extract its discovered contracts,
  invariants, and tests and regenerate the `publishable` implementation cleanly
  rather than letting spike shortcuts harden into `main`. Apply preferred
  techniques where they earn their cost, and name explicit exceptions rather
  than silently skipping them.
- Treat language and tooling examples in this skill's references (such as Rust
  `NonZero*`, `proptest!`, `#[expect]`, or `xtask`) as concrete illustrations;
  preserve the underlying obligation using the equivalent mechanism in the
  target language and ecosystem.

### 2. Architect and model before implementing

Load [`references/architectures.md`](./references/architectures.md) when
designing or reviewing boundaries, types, or responsibilities:

- Structure systems as a **framework of deep libraries** (functional core,
  pure and Sans-I/O) assembled by a thin imperative shell and composition root.
- Keep low-level foundation layers strictly acyclic and free of higher-layer
  domain vocabulary.
- Confine raw primitives to outer boundaries; parse untrusted input once into
  constrained domain witnesses (tightest backing types, smart constructors,
  closed sets) and carry those witnesses inward.
- Put explicit `format_version` discriminators and golden compatibility
  fixtures on persisted files and machine-readable CLI outputs.
- Make lifecycle phases explicit (closed enums, typestates, or state machines),
  keep derived state visibly derived from authoritative events, and name
  concepts from one layer-scoped canonical glossary.
- Decouple external CI, forge, and runtime telemetry listeners from specific
  vendors behind canonical ACL signal plugins (in-process ports, plus
  out-of-process NDJSON plugins when external sources are needed), relying on
  durable cursor-based polling for consistency and treating optional webhooks
  strictly as a latency accelerator; equip workflow agents along a three-tier
  tooling gradient (standardized deterministic service tools → verified
  system-learned workflow tools → guarded read-only ad-hoc API access).

### 3. Develop in lockstep across three surfaces

For `publishable` behavioral boundaries, keep three surfaces aligned so each
catches failure classes the others miss:

1. **Glossary + Gherkin-first behavioral specs** (in Simplified Technical
   English, describing only observable boundary behavior with zero
   implementation or test-double symbols, bound 100% by `@TAG` to executable
   tests).
2. **Local formal specifications and proofs** (refinement types, type
   invariants, and inline pre/postconditions close to code; sparing external
   models only for cross-cutting laws that outgrow local proofs).
3. **Executable implementation + tests** (strong types, clear docstrings in
   glossary vocabulary, and isolated tests).

Treat disagreement between surfaces as high-value signal: stop and resolve
which surface is wrong instead of silently bending one to match another.

### 4. Verify along the five-rung shift-left ladder (`Types → Proofs → Lints → Tests → Prose`)

Load [`references/verification-and-testing.md`](./references/verification-and-testing.md)
and push every invariant, bug fix, and recurring rule as far left as practical
along one unified five-rung ladder:

1. **Types:** Eliminate impossible states by construction (domain types, closed
   enums, sealed visibility, typestates, and smart constructors).
2. **Proofs:** Discharge universal semantic invariants over values, arithmetic,
   and state transitions with **local proofs** where practical, recording
   honest executable linkage tiers and explicit TCB manifests.
3. **Lints:** Reject clean structural, architectural, and API-misuse patterns
   workspace-wide before tests run (built-in compiler/ecosystem lints and
   lightweight native AST verifiers). Structural and API-misuse classes skip
   Proofs and land directly on Types or Lints; never substitute brittle AST
   heuristics for semantic verification, and retire lints once promoted to
   Types or Proofs.
4. **Tests:** Verify remaining semantic runtime behavior locally with
   **isolated unit tests** (pinning before/at/after boundaries) and
   **property-based tests** (independent 80/20 biased/broad valid and invalid
   generators, plus round-trip laws), enforce **strict 4-axis execution
   coverage** (regions, functions, lines, branches) backed by **deterministic
   non-random tests**, run **isolated coverage and mutation testing** (in Rust,
   via `rust-test-isolator` / `rti --coverage --mutate`, targeting 100% 4-axis
   coverage and 0 surviving mutants per suite independently over standalone
   black-box unit and property suites), and use **Deterministic Simulation
   Testing (DST)** with independent non-circular oracles and seeded faults to
   discover invariants and graduate them leftward into Types, Proofs, or Lints.
5. **Prose:** Record residual preferences, rubrics, skills, and review rules
   that cannot yet be mechanized. Prose is impossible to mechanize completely
   at the limit, but keeping it on the ladder makes the boundary honest: it
   nudges humans and agents in the right direction while marking what has not
   yet graduated leftward.

Match gates to the exact lifecycle trigger across four clean stages:
(1) fast inner loop + test-only `rti --fast` on unshared `[WIP]`/`fixup!`
checkpoints so unit/property tests stay green while code evolves without
premature atomic-commit carving or mutation sweeps; (2) focused single-skill
pre-finalization adversarial cross-model review using the **other two model
families** (scaled by criticality) until the code tree converges; (3) history
shaping (`atomic-changes` + `git-review`, asserting `PRE_TREE == POST_TREE`)
immediately before publishing; and (4) full per-commit diff-scoped isolated
4-axis coverage (100% per suite alone) and 0-survivor mutation
(`rti --coverage --mutate`) **after** `atomic-changes` and `git-review` pass,
followed by full bounded `HEAD` gates and opt-in deep sweeps for drift audits.

### 5. Enforce bug-fix, history, and recursive-ratchet discipline

Load [`references/recursive-improvement.md`](./references/recursive-improvement.md):

- Prioritize work prevention-first (regressions/security/data-loss →
  feedback-loop tightening → representation and proof hardening → remaining
  bugs → refactoring → new features), breaking ties with `atomic-changes` verb
  order. Enforce a strict **Bug vs. Missing Feature** boundary: a **bug** is an
  **existing** feature that fails to work as intended (against an established
  spec, contract, invariant, or ratified intent). Missing unproposed
  capabilities — or differences from an agent's stereotype of how another
  system works — are **never** bugs and must not enter Tier 1/4 bug queues or
  silently inflate scope. Work hard to make end-to-end workflows succeed with
  the **current featureset** first; never add features speculatively — wait
  until a concrete use case blocks intended work, then classify it honestly as
  a Tier 6 `Add` proposal aligned with explicit user intent before adding or
  implementing it.
- Track **four defect-convergence signals** together so quality actually
  improves instead of merely hiding failures: (1) **defect frequency** trending
  down (throttle Tier 6 features and focus on stabilizing the existing
  featureset without expanding scope whenever bug discovery accelerates),
  (2) **severity (`S0`–`S3`)** trending down, (3) **catch and fix stages**
  trending left (`post_merge` → `ci` → `pr_review` → `pre_push` → `pre_commit`
  → `compile_or_proof`), logging `severity`, `caught_at`, `fixed_at`, and
  `shift_left_candidate` for **every** defect caught (both pre-merge in session
  handoffs and post-merge in the task tracker) to bias work leftward and
  prepare structured telemetry, and (4) **verified check strength** trending up
  (non-decreasing unit, property, and DST coverage plus planted-defect canaries
  proving gates and simulators actually detect injected defects).
- Maintain a **weakness ledger (fault-witness burn-down queue)** across bugs
  and CI failures: write the narrowest executable witness ASAP (characterization,
  should-fail-but-passes / expected-failure contract, should-pass-but-fails
  regression, lint/forbidden-match, or deterministic timing/interleaving
  witness), run recent-failure witnesses early in foundation checks and in a
  parallel fast-canary CI job wired to fail-fast cancellation, and retire a
  ledger entry **only** when an automated type, proof, lint, or permanent check
  prevents the entire failure class.
- Gate every bug fix **and every Stage 2 review finding** on the unified
  five-rung shift-left ladder (`Types → Proofs → Lints → Tests → Prose`) before
  editing: require structured review findings
  `(file, line or scope, provenance [diff-introduced | inherited], consequence, leftmost prevention rung, structural fix)`
  rather than `"minimal fix"`, run an offensive shift-left
  audit lens bounded by a **pure-vs-boundary guardrail** (invariant-bearing
  types/proofs only for pure domain invariants, state transitions, parsers, and
  cross-field contracts, never formal proofs over raw
  OS/filesystem/subprocess/network I/O or external untyped ASTs), record a
  one-line **Ladder Decision** in the review thread reply whenever a code or
  invariant fix lands right of Types/Proofs, enforce the **Second-Patch
  Leftward Jump** (forbidding a second local `if`-branch in a state machine,
  parser, or guard patched in an earlier round), and defer mechanical
  test-mutant grinding to Stage 4 isolated tools. Answer
  two questions before editing any bug fix: *Which leftmost practical rung
  makes this bug unrepresentable (Types or Proofs) or blocks it workspace-wide
  and reliably catches it (Lints, Tests, or residual Prose)?* and *What twin
  stores, readers, or callers share the same invariant?* Prefer the **2-commit
  characterization-to-fix sequence** (Commit 1 adds passing characterization
  tests in final locations pinning pre-fix behavior `A`, Commit 2 applies the
  fix and flips `A -> B` in one diff, a mechanical hybrid check proves
  `old_code + new_test => FAIL` in an ephemeral checkout, and introducing SHAs
  live in commit or tracking metadata rather than ancient merge rails). Fix
  compiler-enforced callers and obvious same-module twins synchronously with
  the instance fix, and immediately queue a decoupled async sibling-sweep task
  for every confirmed production bug (with a fast `<5 min` structural disprove
  exit) so foreground work never stalls.
- Before building permanent native AST checkers, run a quick disposable
  structural probe (such as `ast-grep`) backtested at `<fix-commit>~1` to
  confirm real siblings exist. Run durable rules check-only (blocking) in
  lint/CI, prefer explicit opt-in auto-fix commands in dev/fixup lanes after
  proving `<fix-commit>~1` compile + lint + test safety, and retire rules once
  promoted to types or proofs.
- Trip a cluster-escalation circuit breaker at `>= 2` confirmed siblings,
  `>= 2` review-round recurrences in the same bug class/helper, or `>= 2`
  ad-hoc lint exclusions: stop point-patching and spawn an Architecture / Proof
  Escalation task.
- Require **pre-finalization adversarial cross-model review** on all but the
  most trivial changes before finalizing or merging a `publishable` PR, always
  pairing the **other two model families** relative to the PR author and
  running **focused single-skill passes** (parallel fork for independent code,
  spec/proof, and scope lenses; sequential `git-review` + `atomic-changes`
  history pass only once code converges, immediately before full per-commit
  `rti --coverage --mutate`):
  - *Everyday substantive `publishable` PRs:* Pair an everyday-tier external
    cross-model reviewer alongside a fresh everyday-tier internal reviewer on
    the revision-pinned diff (`<base>..<head>`), applying the active review
    rubrics (`code-review`, `git-review`, `atomic-changes`, `daas`, `sdlc`,
    and project preferences/glossary) and fixing confirmed findings before
    merge.
  - *High-criticality `publishable` surfaces* (parsers, proc-macros,
    TCB/kernel seams, concurrency/state machines, persistence/wire formats,
    security boundaries): Escalate both reviewers to high-risk/high-effort
    frontier models and require back-to-back dual-adversarial `VERDICT: CLEAN`
    convergence on the exact same unchanged tree (capped by the `>= 2`
    recurrence redesign trigger and a 6-round hard operator pause, followed by
    tree-preserving normalization on unshared branches asserting
    `PRE_TREE == POST_TREE` across the autosquash/rewrite).
  - *Trivial exemptions:* Tracker-only task registrations, self-evidencing
    bug-hunter reproducer + task PRs, purely mechanical typo fixes, and
    `provisional` spikes rely on mechanical gates rather than adversarial
    review.
- Open a **Draft PR early** with a humans-first storytelling description
  (linear narrative: problem before, then change, then key design trade-offs,
  with zero ephemeral session leakage and without duplicating metadata already
  tracked in VCS commits, CI checks, or task ledgers) so remote CI runs in
  parallel with Stage 2 cross-model review. Publish deduplicated review
  findings inline via `gh-review` (`Conventional Comments`, uniform `Round N`
  summaries, `COMMENT` fallback on self-authored PRs), address findings in
  follow-up commits during review to preserve thread anchors, reply with each
  fix commit SHA, resolve all addressed threads, cancel superseded CI runs on
  local blockers, and normalize to clean atomic commits in Stage 3 while
  preserving the full PR conversation audit trail.
- Keep every checked-in prose document on `main` describing **only current
  state (`now`)** and confine planned work solely to the authoritative task
  tracker; never keep ADRs, dated audit snapshots, or resolved migration or
  request logs on `main` (Git history preserves past states). Delete legacy
  audit docs once their invariants live in code, specs, or verifiers.
- Keep product changes and SDLC/policy changes in separate atomic commits.
  Never allow a worker to self-approve policy relaxations or weaken gates.
- Give every ratified preference, custom check, and allowlist explicit
  constraint provenance (`stratum`, `origin_task`, `enforcement_owner`, active
  vs. `planned`, and `Revisit when:`), stratify worker context by Work Stratum
  (`L4`–`L1`) while keeping the full preferences prose union
  (`Deterministic Tools ∪ Residual Prose`) human-auditable, adopt newly
  identified sound practices immediately at the Prose/manual rung ("as-if" the
  tool exists) and use real dogfooding friction across live PRs to refine the
  specification before shifting them leftward into deterministic tools, lints,
  and types, promote recurring rules up the enforcement ladder through staged
  adoption, verify every artifact class, and prune rules that stop paying rent.

## Validation Checklist

- Architectural choices match criticality and isolate pure core logic,
  injectable ports, and composition roots cleanly.
- Raw primitives stop at outer trust boundaries; persisted and machine-readable
  outputs carry explicit compatibility versions and golden fixtures.
- Behavioral specs, formal laws (where applicable), and code agree, with zero
  implementation leakage in Gherkin and 100% `@TAG` executable test binding.
- Verification matches the trigger tier honestly: active gates fail non-zero by
  default, planned checks are labeled `planned`, and deterministic tests alone
  reach full execution coverage before mutation testing.
- Every filed bug cites an existing feature and violated contract/intent
  (missing unproposed capabilities were never disguised as bugs; end-to-end
  gaps exhausted the current featureset first and aligned any new feature with
  explicit user intent).
- Defect-convergence signals stayed honest: bug discovery spikes throttled
  Tier 6 feature expansion, every caught defect recorded `severity` (`S0`–`S3`),
  `caught_at`, `fixed_at`, and `shift_left_candidate` (pre-merge catches in
  handoffs, post-merge bugs in the task tracker), unit/property/DST coverage
  plus planted-defect gate canaries did not weaken, and every bug or CI failure
  entered the weakness ledger as a fast executable witness retired only once an
  automated mechanism prevents the entire class.
- Every confirmed production bug fix and every Stage 2 review finding passed
  the Universal Finding-to-Ladder Gate before patching (recording a one-line
  Ladder Decision when landing right of Types/Proofs, respecting the
  pure-vs-boundary guardrail, and obeying the Second-Patch Leftward Jump).
  Confirmed production bug fixes preferred the 2-commit characterization-to-fix
  sequence (`A -> B` flip with mechanical `old_code + new_test => FAIL` check
  and introducing-SHA genealogy in metadata), updated compiler-enforced callers
  and obvious same-module twins synchronously, and queued an async sibling-sweep
  task (or closed it with fast-disprove structural query evidence). Candidate
  checks and auto-fixes were empirically backtested at `<fix-commit>~1` before
  promotion.
- Recurring bug clusters (`>= 2` siblings, review-round recurrences, or lint
  exclusions) triggered architecture/proof escalation rather than continued
  point-patching; all non-trivial `publishable` PRs passed pre-finalization
  adversarial cross-model rubric review (everyday tier for ordinary changes;
  frontier-tier back-to-back dual-adversarial `CLEAN` convergence with
  unshared-branch `PRE_TREE == POST_TREE` normalization for high-criticality
  surfaces), externalizing cross-model review into an early Draft PR with a
  humans-first storytelling description, parallel CI (cancelling superseded runs
  on local blockers), inline `gh-review` threads, fix-SHA replies, and
  resolution of all addressed threads before Stage 3 normalization.
- Product commits and SDLC/policy commits remain separate, checked-in docs
  describe only current state (with planned state only in the task tracker
  and history in Git — no ADRs or stale historical snapshots), newly adopted
  sound practices start immediately at the Prose/manual rung ("as-if" the tool
  exists) before dogfood-driven automation, and every promoted rule carries
  provenance, an enforcement owner, and a revisit condition.
