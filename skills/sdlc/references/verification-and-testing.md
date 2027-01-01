# Verification Ladder, Testing Techniques, and Gates

Concrete verification techniques and workflows that operationalize
[DAAS](../../daas/SKILL.md)'s assurance principles. Every layer below catches a
distinct class of defects; overlap across scopes is intentional defense in
depth, while stronger layers retire redundant runtime checks only when they
fully discharge the obligation. Scale these targets to criticality, maturity
(`provisional` vs. `publishable`), and adopted repository tooling; treat Rust
and tool examples as illustrations to translate into the target stack.

## 1. The five-rung shift-left ladder (`Types → Proofs → Lints → Tests → Prose`)

When designing a new feature, reviewing a PR, fixing a bug, or graduating a
recurring preference, push guarantees as far left as practical along one
unified five-rung ladder:

1. **Types (construction and representation)** — make invalid states
   unrepresentable via closed enums, sealed visibility, typestates, tightest
   integer / `NonZero*` types, and smart constructors.
2. **Proofs (local formal verification)** — prove universal semantic
   invariants, pre/postconditions, and cross-field laws directly beside the
   code (plus sparing external models at subtle cross-cutting seams).
3. **Lints (static structural checks)** — reject clean syntactic,
   architectural, and API-misuse patterns across all current and future code
   before tests run (built-in compiler/ecosystem lints, banned-API rules, and
   lightweight native AST checks). Structural and API-misuse classes skip
   Proofs and land directly on Types or Lints. Keep lints focused on crisp
   structural patterns rather than fragile semantic AST re-implementations;
   unlike Types and Proofs, a syntactic lint complements rather than replaces
   runtime behavioral tests, and retires once promoted leftward to Types or
   Proofs.
4. **Tests (dynamic behavioral verification)** — verify remaining semantic
   runtime behavior and act as the invariant incubator that graduates
   discovered laws leftward: *isolated unit tests* pinning exact boundary
   transitions (`before`, `at`, `after`) with zero incidental coverage;
   *property-based tests* with independent boundary-biased generators and
   round-trip laws; *strict 4-axis execution coverage* (regions, functions,
   lines, branches) backed by **deterministic** tests before judging mutation
   sensitivity; *mutation testing* (0 surviving mutants per retained suite);
   *behavioral specs first* (Gherkin in STE bound 100% to executable tests with
   zero implementation leakage); and *Deterministic Simulation Testing (DST)*
   with independent oracles under seeded faults to discover invariants and
   graduate them leftward into Types, Proofs, or Lints.
5. **Prose (preferences, rubrics, skills, and review)** — record residual
   engineering judgments that cannot yet be mechanized. Prose is impossible to
   mechanize completely at the limit, yet still belongs on the ladder because
   it deliberately nudges humans and agents in the right direction while
   marking what has not yet graduated leftward.

## 2. Local formal proofs and constraint completeness

Keep day-to-day formal invariants close to the executable code (for example,
refinement types and inline SMT-checked specifications) rather than maintaining
a parallel manual mirror of every function in an external theorem prover.
Reserve external provers (such as Lean) sparingly for subtle cross-cutting laws
that genuinely outgrow local proofs.

- **Why it is good:** Inline proofs evolve in lockstep with the code, catch
  broken invariants at check time across the entire input domain (not just
  sampled points), and avoid the triple-maintenance drift of mirroring trivial
  glue externally.
- **Concrete techniques:**
  1. **Constructive encodings first:** Prefer representations where every
     representable bit pattern is valid (for example, `NonZeroU16` when `0` is
     forbidden). When a smart constructor enforces a narrower predicate than
     the raw field types, attach a matching **type invariant** so every
     consumer receives the constraint automatically without repeating
     preconditions.
  2. **Constraint completeness:** Specify preconditions (`requires`) whenever a
     function's accepted domain is stricter than its parameter types, and
     specify postconditions (`ensures`) whenever its output range or
     input-to-output relation (including pure boolean predicates such as
     `is_success`) is stricter than the return type. Omit clauses that merely
     restate a type or type invariant; if the same precondition repeats across
     callers, tighten the parameter type instead.
  3. **Proof-preserving unwrappers and accessors:** Modular verifiers do not
     automatically project a domain type's type invariant onto a raw primitive
     return type (`u64`, `&str`, `String`). Prefer verified generated accessors
     or explicitly expose the type invariant and full postcondition on custom
     unwrappers so callers never lose proven facts at projection boundaries.
  4. **Honest executable linkage and TCB manifest:** Record every proof claim's
     exact linkage tier (`direct executable postcondition`,
     `verified helper call`, or `abstract model + tests/DST`) and maintain a
     mechanically audited Trusted Computing Base (TCB) manifest forbidding
     unrecorded soundness escapes (`unsafe`, `admit`, `assume`, `sorry`,
     `axiom`).
  5. **Feature-split parity:** Whenever conditional compilation splits proof
     and non-proof implementations, verify identical public traits and feature
     implementations across both configurations.
- **PR review signal:** Smart constructors with no type invariant; repeated
  `requires` across callers where a tighter parameter type belongs; thin
  unwrappers erasing proven bounds; abstract model proofs cited as direct
  proofs of unverified executable code; undocumented soundness escapes.

## 3. Isolated unit tests and property-based tests

Grade every public production function independently against its own direct
unit tests and applicable property tests. Private helpers must reach full
coverage and mutation kills through their same-module public callers rather
than dedicated private test harnesses.

- **Black-box standalone test suites (preferred layout):** Place unit and
  property tests outside `src/` in standalone black-box test targets (in Rust,
  external `[[test]]` binaries such as `tests/unit` and `tests/property`,
  alongside `tests/integration/`; in Go, external `*_test` packages; in
  TypeScript/Python, separate test suites importing only the package's public
  exports) rather than inline or `#[path]`-mounted white-box modules inside
  `src/`. The compiler or package boundary then enforces public-API-only
  testing natively and deleting `src/` leaves 100% of unit, property, and
  integration tests intact. When migrating a legacy white-box codebase, bridge
  cleanly in two steps: first enforce public-API-only imports via a shrinking
  allowlist (during which the repository's documented transitional layout
  governs), then switch to standalone external test binaries once the
  project's isolated runner supports them.

### Unit test discipline (validation)

- **Why it is good:** Unit tests are fast, deterministic, minimal pins of exact
  contract edges and known regressions. Testing through integration suites
  alone creates fragile incidental coverage where breaking one function only
  fails ten layers away (or fails nowhere).
- **Concrete techniques:**
  1. **Before / At / After boundary pins:** At every min and max constraint,
     test the value just inside the valid interior, the exact valid edge, and
     the first invalid value past the edge (`min - 1`, `min`, `min + 1`,
     `max - 1`, `max`, `max + 1`). Do this even for simple rules like `>= 1`
     to catch off-by-one spec drift.
  2. **Blank-line Arrange → Act → Assert:** One behavior, one explicit act per
     test, separated by blank lines (no redundant `// Arrange` comments), no
     conditional branches or soft fallback defaults in tests, and exact output
     assertions including observable side effects (or absence of side effects).
  3. **Independent test expectations:** Hardcode expected boundaries and
     results from the domain contract rather than importing production
     constants or predicates into the test assertion, so a bug in a production
     constant cannot silently shift its own oracle.
  4. **Synthetic configuration fixtures:** Use minimal test-owned configs
     designed to trigger exact branches rather than coupling tests to live
     production config values.

### Property-based test discipline (exploration)

- **Why it is good:** Humans write obvious examples; property tests explore
  combinatorial interactions across fields, boundaries, and sequences that no
  one writes by hand.
- **Concrete techniques:**
  1. **Allowlist valid + independent invalid generators:** Valid generators
     span the entire declared valid domain; invalid generators span
     representable values outside it **without** filtering random inputs
     through the constructor under test (a `prop_filter` on constructor
     rejection is circular and mutates alongside bugs).
  2. **80/20 biased/broad composition:** Compose `*_valid` from 80%
     `*_valid_biased` (before/at boundary values) and 20% `*_valid_broad`
     (full valid range). Compose `*_invalid` from 80% `*_invalid_biased`
     (near-misses differing from a valid value in one small dimension) and 20%
     `*_invalid_broad`. Bugs cluster at boundary × boundary intersections.
  3. **Three round-trip laws for paired producers and consumers** (serde,
     parsers/emitters, `Display`/`FromStr`, codecs, wire DTOs):
     - Valid representation round trip: `repr -> consume -> produce -> repr`
       (exact equality unless the contract names a canonical normalization).
     - Structured data round trip: `data -> produce -> consume -> data`.
     - Invalid representation rejection: `invalid_repr -> consume -> error`.
  4. **Shared crate-owned generators:** Export constructive and bimodal
     generators behind the owning crate's test/proptest feature so unit
     proptests, isolated mutation checks, and DST share and strengthen one
     canonical generator family instead of drifting.
  5. **Shrink discoveries into unit tests:** When a property test finds a bug,
     reduce it to a minimal deterministic unit test as the permanent regression
     guard while the property test keeps exploring.

- **PR review signal:** New public smart constructor, parser, or serializer
  missing boundary unit tests or independent valid/invalid property tests;
  `prop_filter` calling the code under test to build invalid inputs; assertions
  importing production constants as expected values; conditional branches or
  `.unwrap_or_default()` inside tests.

## 4. Strict 4-axis execution coverage (isolated per-function + deterministic)

Establish full applicable execution coverage across all four axes — **regions,
functions, lines, and branches** (plus MC/DC where supported) — before judging
mutation testing or modifying insufficiently tested code. Two complementary
rules govern coverage without contradiction:

- **Per-public-function suite isolation (zero incidental coverage):** When
  running *only* a single public function's direct unit tests, that public
  function must reach 100% coverage across all four axes on its own; likewise,
  when running *only* its applicable property tests, that public function must
  reach 100% coverage across all four axes on its own (matching RTI's
  per-function isolation convention). Do not rely on unrelated callers or
  whole-binary runs to hit branches inside a public method.
- **Deterministic coverage independence (critical rule):** Every production
  region, function, line, and branch counted by the workspace coverage gate
  **must be covered by deterministic, non-random unit or integration tests**.
  Randomized property tests (`proptest!`) must still reach 100% on their own
  during per-function isolation checks, yet must never be the *sole* witness
  keeping the workspace coverage gate at 100%, because a seed change or small
  `with_cases(N)` draw can turn a passing coverage gate flaky.
- **Why it is good:**
  1. Mutation testing on uncovered code wastes time telling you what coverage
     already tells you in seconds.
  2. Separating deterministic coverage from randomized exploration guarantees
     your coverage gate never flakes due to PRNG luck or cross-instantiation
     generic splits.
  3. Unreachable branches caught by strict 4-axis coverage often expose dead
     error paths or over-wide types that should be tightened instead of
     suppressed.
- **Concrete verification:** Audit deterministic coverage by running the
  coverage tool with property tests excluded (or reduced to 1 trivial case
  outside the deterministic coverage gate) and verifying zero missed regions,
  functions, lines, and branches. Never add coverage-suppression annotations
  (`#[coverage(off)]`) to force a green gate.
- **PR review signal:** Coverage suppression annotations; branches exercised
  only by randomized property tests; modifying poorly tested legacy code
  without a preceding characterization baseline.

## 5. Mutation testing (0 survivors per scope)

Run mutation testing locally against each changed public function's isolated
unit suite and isolated property suite (diff-scoped on every `publishable`
commit; full-workspace only in periodic drift audits). Target **0 surviving
mutants** in each applicable suite.

- **Why it is good:** 100% line and branch coverage only proves code *ran* —
  not that assertions observed its result. Mutation testing injects small
  defects (flipping `<` to `<=`, deleting statements, replacing return values,
  negating predicates) and proves your tests or types actually fail.
- **Concrete techniques:**
  1. **Treat every survivor as a design question first:** Before adding another
     assertion, ask whether the surviving mutant exposes dead logic, an
     over-complex expression that can be simplified, or a weak type that should
     reject the mutation statically.
  2. **Account honestly for outcomes:** Separate proof-rejected /
     type-rejected mutants from runtime-killed mutants, genuine equivalents,
     survivors, uncoverable code, and harness errors.
  3. **Retire redundant tests only on proof:** Every retained test should kill
     at least one relevant mutant within its scope. When a stronger type or
     proof statically eliminates an obligation, retire the obsolete runtime
     check rather than fabricating impossible internal values to keep it alive.
  4. **Never run in-place mutators concurrently** in the same checkout because
     source mutation and restoration collide.

### Isolated coverage + mutation workflow (Rust reference tool: `rust-test-isolator` / `rti`)

Adopt an isolated per-function coverage and mutation runner directly in the
SDLC so every changed public function is graded independently without
incidental coverage from unrelated callers. In Rust repositories, use
[rust-test-isolator](https://github.com/dkubb/rust-test-isolator) (`rti`,
paired with `cargo-mutants` for plain Rust or `cargo-verus-mutants` for Verus
workspaces); in other ecosystems, preserve the same obligation using the
strongest supported coverage axes, per-module coverage filters, and targeted
mutation runs.

- **Core commands by lifecycle trigger** (pass `--jobs <N>`, such as `--jobs 4`,
  to bound worker concurrency):
  - *Single function (optional inner loop for `publishable` work, or pre-edit
    characterization baseline):*
    `rti --jobs 4 --coverage --mutate --function <FILE> <QUALIFIED_NAME>`.
  - *Working diff or commit (`publishable` commit gate):*
    `rti --jobs 4 --coverage --mutate --verbose` (working tree vs. `HEAD` plus
    skipped-file diagnostics), or
    `rti --jobs 4 --json --coverage --mutate HEAD` /
    `rti --jobs 4 --json --coverage --mutate <A>..<B>` /
    `rti --jobs 4 --json --coverage --mutate <A>..` (machine-readable JSON
    over a commit, commit range, or open-ended base-to-working-tree diff).
  - *Workspace-wide coverage drift audit (periodic / deep audit):*
    `rti --jobs 4 --coverage --all-functions --fail-fast` (or add `--mutate`
    for full-workspace mutation sweeps).
- **Suite layout and naming contract:** Mirror each public function's module
  path under standalone external `[[test]]` binaries (`tests/unit` and
  `tests/property`) — or legacy `#[cfg(test)] mod tests` / `mod proptests`
  while migrating — so the runner discovers `<mod>::<owner>::*` (and
  `<mod>::{tests,proptests}::<owner>::*`) deterministically for both unit and
  property suites:
  - Inherent methods: `<mod>::tests::<type>::<method>` (snake_case).
  - Trait impls: `<mod>::tests::<type>::<trait>::<method>`, omitting the
    repeated segment when trait and method share a name (for example,
    `foo::default`, `foo::from::u8`); non-nominal owners use `array`, `slice`,
    `unit`, and `tuple_N`.
  - Shared test helpers: place shared fixtures inside `mod test_support`,
    never as free `#[cfg(test)] fn` items at module scope (which RTI rejects
    as unowned executables).
- **Reproducible property seeds and honest outcomes:** Pin the property PRNG
  seed during `--coverage` (`PROPTEST_RNG_SEED=0`, RTI's default) while
  keeping deterministic unit tests solely responsible for 100% workspace
  coverage independence. Record zero-mutant functions explicitly rather than
  ignoring them, inspect each survivor's `file:line:column` and
  `original => replacement` diff (`SURVIVED file:line:col [suite] ...`), land
  pre-existing coverage backfills in a separate prior commit, and finish all
  file edits before invoking `rti` (wait for it to exit before editing again).
- **Exit semantics and failure reporting:** Always preserve the real exit code
  (never pipe `rti` through `head` or `tee` without `set -o pipefail`):
  - Exit `0` = all selected coverage and mutation obligations passed.
  - Exit `1` = completed, but at least one function is uncovered or at least
    one mutant survived.
  - Exit `2` = invalid invocation, incomplete run, or superseded by a
    concurrent edit — never treat exit `2` as pass; read the error and
    `events.jsonl` log. When adding a new struct or enum to a macro-using file
    and RTI requests parent compiler evidence, capture
    `parent_receipt=$(rti --capture-parent)` in the clean parent checkout
    before editing and pass `RTI_PARENT_EVIDENCE="$parent_receipt"` when
    checking the change. If the runner itself hits a bug or unexpected
    friction, never work around it silently — record the exact command, exit
    code, commit/tree hash, error output, and `events.jsonl` path for the
    maintainer.
- **When it is overkill:** Throwaway `provisional` spikes, intermediate
  `[WIP]` / `fixup!` checkpoints, purely editorial doc edits, and thin
  non-logic glue where isolated mutation adds noise without signal.

- **PR review signal:** Tests that exercise code without asserting return
  values or side effects; high coverage with weak substring assertions
  (`contains`) where exact assertions would kill mutants; surviving mutants
  dismissed as "equivalent" without verifying the full input domain.

## 6. Behavioral specs first (Gherkin in Simplified Technical English)

At every component and public behavioral boundary, write `Given / When / Then`
scenarios **before** implementation code using approved glossary terms, unique
`@TAG` identifiers, and Simplified Technical English (active voice, short
single-idea sentences, one word per meaning, preserving safety qualifiers and
modality).

- **Why it is good:** Writing behavioral specs before code exposes ambiguous
  contracts, missing rejection paths, and vague vocabulary while changes are
  cheap. Binding 100% of `@TAG` scenarios to executable tests keeps the spec
  living instead of rotting into stale prose.
- **Concrete rules:**
  1. **Zero symbol leakage:** Gherkin steps describe only observable boundary
     inputs, transitions, and outputs in domain nouns. Never put code symbols
     (`Type::method`), internal helper names, or test-double names (`Fake*`,
     `InMemory*`, `Scripted*`) in `.feature` step lines; put code bindings in
     the executable test next to its `@TAG`.
  2. **Right granularity:** Keep Gherkin at public behavioral boundaries, not
     per private helper. Use concise docstrings for type- and function-level
     contracts.
  3. **Lockstep commits:** Iterate spec and code until they agree at the
     specificity proper to each medium, and commit them together — never defer
     specs to a trailing wrap-up commit.
  4. **Simplified Technical English (STE) modes:** Use **Strict** STE (active
     voice, short single-idea sentences, no semicolons, one word per meaning,
     approved glossary terms) for behavioral specs, docstrings, error
     messages, and inter-agent instructions. Use **STE-flavored** prose
     (relaxed sentence-length and vocabulary limits while keeping active voice
     and glossary clarity) for READMEs and PR descriptions. Always preserve
     safety qualifiers, negations, and modal precision (`must`, `must not`,
     `may`).
  5. **Reverse spec-completeness audit (code → specs):** Forward `@TAG`
     parity only proves every written scenario has a test; it does not catch
     new behavior or bug fixes that sharpen observable rules silently in code
     and tests alone. On every non-refactor behavior change or bug fix,
     explicitly ask: *"If `src/` and its tests were deleted and reconstructed
     strictly from living behavioral specs, the glossary, and architecture
     docs, would this new or sharpened observable boundary distinction
     (rejection condition, precedence, ordering, state transition, or failure
     mode) be lost?"* If yes, capture the observable boundary rule in
     `.feature` / glossary in the same commit (keeping rule 2's boundary
     granularity — private helpers and fine-grained internal invariants stay
     in docstrings, proofs, and unit/property tests). If the change is purely
     internal or already specified, note why in the PR description or review
     summary.
  6. **Clean-room specification rebuild drill (rolling periodic audit):**
     Schedule periodic drills as high-churn mid- and outer-tier crates
     stabilize (for example after external black-box test migration or a
     Sans-I/O architecture pass). Export a history-free snapshot
     (`git archive`), delete `src/`, and rebuild strictly from living
     behavioral specs, glossary, architecture docs, and external black-box
     tests (**Phase A**), then compile downstream consumers against the
     rebuilt module (**Phase B**). File every missing contract detail or
     implicit coupling back into living specs, black-box tests, or the task
     tracker rather than preserving a narrative drill log in prose docs.
- **Concrete example:**
  - *Good:* A bug fix establishes that malformed YAML errors take precedence
    over YAML-comment preservation rejections across all input roles; the
    author adds the regression test and updates the `.feature` boundary
    scenario in lockstep so clean-room reconstruction preserves that
    precedence.
  - *Bad:* A bug fix changes observable error precedence or edge rejection
    rules and adds only a Rust test while leaving the `.feature` file silent,
    so a clean-room rebuild from specs picks the opposite precedence.
- **When it is overkill:** Purely internal refactors with zero observable
  boundary change, private helper details that belong in code comments or
  internal proofs rather than `.feature` steps, and `provisional` spikes.
- **PR review signal:** New public behavior or a bug fix sharpening an
  observable boundary rule with no reverse spec-completeness check; Gherkin
  leaking Rust/TypeScript symbol names or test-double names; `@TAG` referenced
  only in a bare comment rather than an executable test.

## 7. Deterministic Simulation Testing (DST) and invariant graduation

Run the real production core and coordinator inside a single-threaded
deterministic simulator with seeded PRNGs, virtual time, fault injection
(delays, crashes, partial writes, reorderings, timeouts, hostile peers), and
independent invariant oracles.

- **Why it is good:** Concurrency bugs, crash-recovery corruption, and subtle
  multi-step state divergence rarely appear in unit tests and flake
  maddeningly in live integration tests. DST makes rare multi-fault failures
  100% reproducible from one seed.
- **Concrete techniques:**
  1. **Independent, non-circular oracles:** Never validate a component by
     calling its own production decision function (for example, sharing a
     production ranker or comparator inside the oracle), and never call
     `.sort()` or ad-hoc normalizers inside a confluence oracle to mask
     arrival-order divergence. Compare materialized public views and persisted
     side-channel state (metadata, cursors) directly against independent
     reference expectations, and prove each oracle works with
     **negative-control tests** where injected defects trigger failure.
  2. **DST-lag prevention gates (fast commit-time checks):** Catch simulator
     drift without running slow sweeps on every commit:
     - Ban wildcard enum match arms in simulator generators, fault injectors,
       and oracles so adding a product enum variant fails simulator
       compilation until generators and oracles handle it.
     - Enforce port parity (every declared injectable port has a simulator
       implementation) and composition-root isolation.
     - Tag DST-governed behavioral scenarios with `@DST` alongside `@TAG` and
       mechanically verify every `@DST` tag is referenced in the simulator.
  3. **Exploration vs. regression:** DST is for exploration. When a seed finds
     a bug, shrink the failure to the narrowest fast deterministic regression
     test, fix the bug, replay the original seed to confirm diagnosis, and keep
     the seed as provenance rather than accumulating slow full simulations in
     ordinary unit suites.
  4. **DST-to-invariant graduation loop:** Treat DST as an **invariant
     discovery engine**. When a runtime DST oracle holds across thousands of
     seeds and expresses a true system law, promote that invariant upward into
     a tighter type, closed enum, typestate, or formal proof. Keep a cheap
     compile-time or construction-time witness as the graduation check, and
     retire the runtime oracle assertion only once mutation testing proves the
     type or proof makes it redundant.
  5. **Planted-defect canary and standing-hunter authority gate:** A silent
     continuous hunter is indistinguishable from a broken one. Before trusting
     any unattended continuous DST or randomized-testing fleet, run a
     **planted-defect canary pre-flight** that injects known bugs and proves
     the hunter detects them and writes byte-verified receipts (digest
     checked against artifact bytes). Require versioned execution receipts
     (`format_version`, revision, seed window, and outcome) on both pass and
     failure before advancing seed cursors (never credit a bare zero exit
     code), and require explicit per-launch owner instruction before starting
     long-running background exploration loops.
- **PR review signal:** Oracle reusing production logic to compute expected
  outcomes; `.sort()` masking ordering bugs in replay/confluence checks; new
  product enum variant swallowed by a wildcard `_ =>` arm in the simulator;
  fault-injection logic lacking a negative-control test; standing exploration
  loop advancing seed cursors without verified execution receipts.

## 8. Tiered verification cadence, gate honesty, and commit strategies

Match verification depth to the lifecycle trigger so inner loops stay fast
(seconds) while published work never skips deeper assurance:

| Lifecycle trigger | Required verification | Keep out of this tier |
|---|---|---|
| **Inner edit loop** | Narrowest compile check, targeted unit/doc tests, or single-function isolated coverage + mutation check (`rti --coverage --mutate --function ...`). | Full CI, full coverage, full-workspace mutation, deep DST sweeps. |
| **`provisional` / `[WIP]` / convergence `fixup!` checkpoint** (unshared branch) | Fast dev loop: format check, compile check, lints, targeted tests, doc lint (if docs changed), plus test-only `rti --fast` so intermediate states never fail unit/property tests. | Full coverage, mutation sweeps, deep DST sweeps. |
| **`publishable` atomic commit / hardening closure (Stage 4 — after `atomic-changes` + `git-review` pass)** | Fast dev loop + structural verifiers + applicable local formal checks + fast diff-scoped isolated per-public-function 100% 4-axis coverage (unit suite alone and applicable property suite alone) and 0-survivor mutation check (`rti --coverage --mutate` in Rust; run per rewritten atomic commit after history shaping, and required before closing any `publishable` sibling-sweep or cluster-escalation task/commit where function-scoped mutation tooling is adopted). | Full-workspace mutation sweeps, heavy mutation without fast diff-scoped tooling, long DST sweeps, heavy fuzzing. |
| **Pre-push / PR / milestone `HEAD` gate** | Four-stage convergence sequence: (1) converged tree passing `rti --fast`, (2) focused single-skill cross-model review using the **other two model families** (standard tier for ordinary changes, frontier-tier identical-tree dual-adversarial `CLEAN` convergence per [`recursive-improvement.md`](./recursive-improvement.md) §8 on high-criticality surfaces; exempting tracker-only, cut-and-dry reproducer + task, typo-only, and `provisional` PRs), (3) unshared-branch `PRE_TREE == POST_TREE` history shaping (`atomic-changes` + focused `git-review`, zero `[WIP]`/`fixup!` commits), and (4) full per-commit `rti --coverage --mutate` followed by full bounded CI (exporting Zstd-compressed per-test and per-step timing telemetry with per-suite slow budgets where adopted), strict 4-axis deterministic coverage (100% where adopted), doc build, dependency/license audit, formal checks, and commit-message/plan reconciliation. | Unbounded fuzzing or full-workspace mutation sweeps inside standard CI. |
| **Periodic / explicit deep audit** | Full-workspace isolated coverage and mutation audit (`rti --coverage --all-functions --jobs N` / `--mutate`), multi-seed DST sweep, DST coverage plateau audit, DST oracle mutation check, primitive-obsession burn-down. | Never wire into everyday edit loop or `pre-push`. |

- **Gate Honesty rules:**
  1. A command is a gate only when it exits non-zero on threshold violation by
     default (requiring an explicit opt-in flag for any ratified relaxation).
  2. Never document unimplemented commands, lints, or gates in present tense —
     label them explicitly as `planned (<TASK-ID>)` until mechanically active.
  3. Pin explicit versions and lockfiles for toolchains, runners, and CI
     actions (never floating `latest` / `@main` tags).
  4. If a required tool is unavailable, report the exact missing tool and
     unverified scope instead of claiming the gate passed.
  5. Prove gate strength with **planted-defect canaries / negative controls**
     (not only in DST harnesses, but also in coverage, lint, and CI preflight
     gates) so blind spots such as partial-file coverage or skipped required
     checks fail loudly instead of silently reporting green.
- **Commit strategies for unshared task branches** (published `main` always
  meets the `publishable` bar):
  1. **Direct Atomic:** Commit single-verb `atomic-changes` commits as each
     diff-scoped check passes.
  2. **`[WIP]`-to-Atomic Reconstruction:** Record fast `[WIP]` checkpoints on
     an unshared branch, pass full `HEAD` gates, rewrite into canonical
     single-verb atomic commits with a byte-identical final tree, and verify
     every rewritten commit passes diff-scoped gates.
  3. **Pipelined Lanes (`trailblazer`):** Run a fast foreground trailblazer
     lane for feature shapes while trailing lanes handle independent review,
     coverage/mutation backfill (`fixup!`), atomic fold, and integration onto
     the true branch.
  4. **Discovery Mode lane (high-uncertainty exploration):** For genuinely
     uncertain designs, run a bounded `provisional` spike to discover real
     constraints, **extract** the resulting behavioral specs, types,
     invariants, and black-box tests, and **clean-room regenerate** the
     `publishable` implementation from those artifacts rather than polishing
     spike shortcuts into `main`.
- **2-commit characterization-to-fix sequence and mechanical hybrid proof
  (`old_code + new_test => FAIL`):** For bug fixes, prefer a clean two-commit
  sequence that keeps every commit gate-green while proving the fix changes
  observable behavior:
  1. **Commit 1 (`Add` characterization):** Add passing characterization
     test(s) in their final test locations pinning the exact current pre-fix
     behavior `A`. Commit 1 must pass all applicable gates on its own.
  2. **Commit 2 (`Fix` + assertion flip):** Apply the fix and flip Commit 1's
     assertions from `A -> B` inside the same commit diff so the behavioral
     transition is explicit in one diff.
  3. **Mechanical hybrid check (`old_code + new_test => FAIL`):** Prove the
     flipped tests genuinely detect the defect by checking out Commit 1's
     pre-fix production code in an ephemeral checkout, overlaying Commit 2's
     flipped characterization tests onto it, and verifying those tests fail
     before Commit 2's fix is applied. For Type-tightening fixes (Rung 1), a
     compile error under that overlay counts as a valid `FAIL` witness (or
     verify rejection of the invalid input at the outer boundary constructor).
  4. **Genealogy in metadata, not ancient merge rails:** Record introducing
     commit SHA(s) in commit or task-tracking metadata rather than constructing
     ancient merge rails back to historical commits.
- **Minimal-DAG merge topology and ancestor-gated pipelined CI:** Keep shared
  history clean and parallelizable across arbitrary base branches
  (`main -> child -> grandchild`):
  1. **Zero redundant merges:** Fast-forward directly with no merge commit
     when `origin/<base>` has not moved; fail closed on any merge whose
     parents are ancestor-comparable.
  2. **Single target-base merge at `HEAD` (canonical parent order):** When
     `origin/<base>` and the feature branch diverge, keep at most **one**
     target-integration merge commit at `HEAD` with exact parent order
     `[target_oid, feature_head]` (`parent_1 == origin/<base>`, never a GitHub
     UI merge/squash/rebase button or reversed foxtrot merge; land by
     fast-forwarding the locally verified exact SHA). If `origin/<base>`
     advances during CI, reset to the new `target_oid` and re-merge
     `feature_head` rather than accumulating a merge-on-merge staircase at
     `HEAD`. Merges that pull **other branches** (prerequisite or sibling
     branches) into the feature branch remain valid DAG joins and are not
     counted as repeated target-base merges.
  3. **Speculative merge queue:** When `PR1` already has
     `Q1 = [origin/<base>, F1]` queued for CI, `PR2` may set its single `HEAD`
     merge to `Q2 = [Q1, F2]` (and `PR3` to `Q3 = [Q2, F3]`) so all queued PRs
     build in parallel. Never fast-forward `PR2` until `origin/<base> == Q1`
     (`Q2.parent_1 == origin/<base>`). When all pass, each lands in order with
     zero re-merge or extra CI build. If an upstream queued PR fails or is
     evicted, drop the single disposable `HEAD` merge on downstream PRs and
     re-merge their unchanged feature tips onto the surviving predecessor.
  4. **Published vs. unshared history:** Never rewrite already-published
     shared history (`main` or shared base branches). Rebasing an unmerged PR
     branch is explicitly permitted to fold a CI fix into the owning commit
     (never piling fix-up commits on top of a failing commit), reduce diff
     size, or normalize `[WIP]`/`fixup!` checkpoints into atomic commits.
     Prevent unnormalized `[WIP]`, `fixup!`, `squash!`, or `amend!` commits
     from wasting ready-for-review CI builds with layered fast guards: a
     millisecond local `pre-push` hook and push-tool check before anything
     leaves the machine on non-draft pushes, backed by a fast zero-build CI
     `preflight` job (`needs: preflight`) that fails in seconds before spinning
     up heavy test or coverage runners (Stage 2 Draft PRs use regular follow-up
     commits to preserve forge thread anchors while running remote CI in
     parallel, then normalize into atomic commits in Stage 3 before marking the
     PR ready for review).
     Pair preflight with the **weakness ledger and parallel fast-canary**
     ([`recursive-improvement.md`](./recursive-improvement.md) §1): bake
     witnesses of recent bugs and CI failures into early foundation checks and
     a parallel fast-canary job wired to fail-fast cancellation so recurring
     failure classes abort slow builds in seconds without giving up fan-out on
     green runs, retiring each witness only when an automated type, proof,
     lint, or permanent check eliminates the whole class.
  5. **Ancestor-gated pipelined CI:** Forbid pushing new commits while a
     parent commit's build (an earlier commit on the branch or an unmerged
     upstream base) is failing; permit pushing while a parent build is still
     running (letting CI cancel the superseded run). Never treat `cancelled`
     as passed on its own — accept a cancelled ancestor strictly inside
     `base..HEAD` only when a later commit containing it passed all required
     checks — and block merging on any failing or still-running ancestor
     commit (including an unmerged stacked base).
