# Verification Ladder, Testing Techniques, and Gates

Concrete verification techniques and workflows that operationalize
[DAAS](../../daas/SKILL.md)'s assurance principles. Every layer below catches a
distinct class of defects; overlap across scopes is intentional defense in
depth, while stronger layers retire redundant runtime checks only when they
fully discharge the obligation. Scale these targets to criticality, maturity
(`provisional` vs. `publishable`), and adopted repository tooling; treat Rust
and tool examples as illustrations to translate into the target stack.

## 1. The prevent-at-strongest-layer ladder

When designing a new feature, reviewing a PR, or fixing a bug, ask which
strongest practical layer should kill the failure class:

1. **Construction and representation** — make invalid states unrepresentable
   via closed enums, typestates, tightest integer / `NonZero*` types, and smart
   constructors.
2. **Local formal proofs** — prove universal invariants, pre/postconditions,
   and cross-field laws directly beside the code (plus sparing external models
   at subtle cross-cutting seams).
3. **Isolated unit tests** — pin exact boundary transitions (`before`, `at`,
   `after`), deterministic edge cases, and concrete regressions with zero
   incidental coverage.
4. **Property-based tests** — explore the full valid and invalid input domains
   with independent, boundary-biased generators and round-trip laws.
5. **Strict 4-axis execution coverage** — prove every region, function, line,
   and branch is exercised by **deterministic** tests before judging mutation
   sensitivity.
6. **Mutation testing** — prove every retained suite kills all relevant
   non-equivalent mutants (0 survivors).
7. **Behavioral specs first (Gherkin in STE)** — bind observable boundary
   contracts 100% to executable tests with zero implementation leakage.
8. **Deterministic Simulation Testing (DST)** — explore composed multi-step
   executions under seeded faults with independent oracles, then graduate
   discovered invariants back up to layers 1 and 2.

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
- **PR review signal:** New public behavior with no behavioral spec; Gherkin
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
- **PR review signal:** Oracle reusing production logic to compute expected
  outcomes; `.sort()` masking ordering bugs in replay/confluence checks; new
  product enum variant swallowed by a wildcard `_ =>` arm in the simulator;
  fault-injection logic lacking a negative-control test.

## 8. Tiered verification cadence, gate honesty, and commit strategies

Match verification depth to the lifecycle trigger so inner loops stay fast
(seconds) while published work never skips deeper assurance:

| Lifecycle trigger | Required verification | Keep out of this tier |
|---|---|---|
| **Inner edit loop** | Narrowest compile check, targeted unit/doc tests, or single-function coverage + mutation check. | Full CI, full coverage, full-workspace mutation, deep DST sweeps. |
| **`provisional` / `[WIP]` / convergence `fixup!` checkpoint** (unshared branch) | Fast dev loop: format check, compile check, lints, targeted tests, doc lint (if docs changed). | Full coverage, mutation sweeps, deep DST sweeps. |
| **`publishable` atomic commit / hardening closure** | Fast dev loop + structural verifiers + applicable local formal checks + fast diff-scoped isolated per-public-function 100% 4-axis coverage (unit suite alone and applicable property suite alone) and 0-survivor mutation check (required before closing any `publishable` sibling-sweep or cluster-escalation task/commit where function-scoped mutation tooling is adopted). | Full-workspace mutation sweeps, heavy mutation without fast diff-scoped tooling, long DST sweeps, heavy fuzzing. |
| **Pre-push / PR / milestone `HEAD` gate** | Full bounded CI, strict 4-axis deterministic coverage (100% where adopted), doc build, dependency/license audit, formal checks, zero `[WIP]`/`fixup!` commits, commit-message and plan reconciliation, and dual-adversarial `CLEAN` convergence with unshared-branch `PRE_TREE == POST_TREE` normalization (pre-rewrite converged `HEAD` vs. post-rewrite `HEAD`, see [`recursive-improvement.md`](./recursive-improvement.md) §8) on high-criticality `publishable` surfaces. | Unbounded fuzzing or full-workspace mutation sweeps inside standard CI. |
| **Periodic / explicit deep audit** | Full-workspace mutation audit, multi-seed DST sweep, DST coverage plateau audit, DST oracle mutation check, primitive-obsession burn-down. | Never wire into everyday edit loop or `pre-push`. |

- **Gate Honesty rules:**
  1. A command is a gate only when it exits non-zero on threshold violation by
     default (requiring an explicit opt-in flag for any ratified relaxation).
  2. Never document unimplemented commands, lints, or gates in present tense —
     label them explicitly as `planned (<TASK-ID>)` until mechanically active.
  3. Pin explicit versions and lockfiles for toolchains, runners, and CI
     actions (never floating `latest` / `@main` tags).
  4. If a required tool is unavailable, report the exact missing tool and
     unverified scope instead of claiming the gate passed.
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
