# Testing Guidelines

These rules apply to tests across languages.

- When TDD workflow or commit sequencing for tests is in scope, use a TDD
  workflow skill if one is available (such as `tdd`).

## Structure

- One behavior per test, with Arrange → Act → Assert and full effect checks.
- Keep the act explicit in the test body; helpers **MUST** only arrange or
  configure.
- Separate Arrange, Act, and Assert sections with a blank line to make test
  structure obvious. Do not add section header comments like `// Arrange`,
  `// Act`, or `// Assert` — the blank-line separation and the pervasive AAA
  pattern make them redundant.
- Apply the same blank-line Arrange → Act → Assert structure to doctests.
  A doctest is executable test documentation: keep its common-path example
  readable without section-heading comments.
- Use one set up + one step per test.
- Use one check for the result value. Use more checks only for side effects or
  no side effects.
- Use tight checks. Cover all possible result values and changes from the step.
- If only assertions differ, merge into one test with all required assertions.
- Always assert the return value. If the act has observable side effects,
  assert all potential side effects for that act in every test that uses it.
- Tests **MUST** compare the exact observed output by default. Avoid substring
  checks like `contains` or `starts_with`.
- Avoid fallback accessors in tests (for example, `unwrap_or_default`,
  `unwrap_or`, `unwrap_or_else`, `map_or`, `map_or_else`,
  `get(...).unwrap_or_default()`). These can mask missing values and hide
  behavior changes. Prefer explicit `expect(...)` or assertions that fail when
  data is absent.
- Tests **MUST NOT** normalize, sort, fix, or transform inputs or outputs to
  help them pass. The observed behavior is the contract; any divergence
  **MUST** fail fast. Prefer brittle assertions (`expect`, exact matches) over defensive
  defaults.
- A test **MAY** compare under normalization or order-insensitive equivalence
  only when the domain contract explicitly defines that equivalence. The test
  **MUST** name the rule, preserve distinctions the contract still observes
  (such as duplicates), and assert canonical output exactly when the system
  defines one. Ad hoc cleanup for comparison is not a valid exception.
- Avoid conditional logic in tests and test helpers. If behavior differs by
  branch, write separate tests or helpers so each test remains linear and
  explicit. Branches in tests often hide the failure the test is meant to
  surface.
- Avoid “soft” setup in tests (fallbacks, silent defaults, normalization, or
  conditional cleanup). Tests **MUST** make missing or unexpected state fail
  immediately so divergence is obvious.
- Avoid redundant assertions implied by earlier assertions.
- Assertion messages must name the thing under test, avoid generic terms, and
  use consistent phrasing within a test.
- Prefer test helpers over production environment switches when injecting
  failures.
- Ensure tests cannot write to real stdout or stderr.

## Test classification

- Classify a test by the boundary it exercises, not its directory or filename.
  A unit test exercises one unit through in-process interfaces. An integration
  test exercises collaboration across real component, process, storage,
  network, or system boundaries.
- Language and framework references own test directory, filename, module, and
  runner conventions. Follow the repository's adopted convention when several
  ecosystems are valid for the language.
- Determine deterministic-simulation requirements from the behavior under
  test and the project's adopted requirements, not from the test's path or
  unit/integration label.

## Bug-fix testing discipline

- For bug fixes, reproduce the exact failure with a test or deterministic
  harness before changing production code. Fix only after the failure is
  reproducible; do not commit the failing intermediate state.
- Assume failures are non-deterministic until verified by re-running the seed
  before investigating. After applying the fix, run the cheapest decisive
  verification first: the focused regression test and the same seed,
  fast-forwarded to the same iteration.
- After the decisive checks pass, run every applicable verification gate whose
  result is unknown for the exact fixed state, following `SKILL.md`'s evidence
  reuse rules. Commit only after the decisive checks and all applicable gates
  pass.
- Creating a commit does not by itself invalidate exact-working-tree evidence.
  Do not rerun the seed or gates after committing unless relevant content,
  configuration, dependencies, or toolchain state changed, or the earlier
  evidence was incomplete.
- Refactor either the test or the fix, but not both at once — the
  code-or-tests rule in `atomic-changes` `references/commits.md` § "Ordering".
- Use fixed unit tests for known-bad inputs and boundary crossings around
  fixed points; reserve property tests and fuzzing for exploration.

The property-test strategy — core invariants, the allowlist model,
generator construction and 80/20 bias, round-trip properties, and
exploration vs validation — is owned by `property-based-testing.md`.
This file owns test structure and the review requirements.

## Independent test expectations

- Derive test cases by reasoning from the intended domain contract. Tests **MUST**
  independently encode concrete boundaries and expected outcomes; do not obtain
  them from production constants, predicates, schemas, or generated declarations
  that also control the implementation under test. An accidental implementation
  change must not silently change its oracle too. This duplication is intentional.
- For each constraint, exercise valid edges and the smallest violations while
  keeping other constraints valid. Cover cross-constraint interactions separately.
- Test-local constants and shared test generators are permitted when their meaning
  is independently specified. Sharing those fixtures between implementations does
  not permit either implementation to define the expected result.

## Configuration fixtures

- Tests **MUST** use configuration chosen to trigger specific code behavior.
  Use minimal, test-owned fixtures and assert the resulting outputs and effects.
- Tests **MUST NOT** couple fixtures or expected results to current production
  configuration values. Do not pin deployed model selections, providers,
  endpoints, weights, or predicate assignments. Ordinary configuration edits
  **MUST NOT** require corresponding test changes.
- For example, synthetic routes weighted 70/30 can exercise weighted selection
  immediately below and at the 70% boundary. The test establishes how the router
  interprets those weights without requiring any production model to use them.
- Parser, loader, and integration tests **MUST** exercise the relevant real code
  with controlled configuration fixtures. Preserve validation, boundary, failure,
  and composition coverage without loading production configuration as the test
  fixture or deriving expectations from it.
- When replacing production-specific tests, preserve distinct code behaviors
  with suitable fixtures. Reviewers **MUST NOT** report removal of assertions
  about production configuration values as a coverage regression by itself or
  demand their restoration under integration-coverage requirements.

## Proof-first assurance and mutation economy

- Prefer construction, type invariants, and verified contracts over runtime tests
  for obligations they fully discharge. The test requirements below apply to
  remaining unproved obligations. A valid result type alone does not prove the
  correct value was computed; preserve relational and effect guarantees too.
- Continually reduce retained tests as stronger verified guarantees replace their
  complete obligations. Do not weaken specifications, exclude valid inputs, or
  delete independent boundary evidence merely to reduce test count. Proofs are
  conditional on their specification, assumptions, and trusted checking machinery.
- Aim for complete relevant mutation detection. Every retained runtime test must
  kill at least one relevant non-equivalent mutation. Prefer tests that kill more
  mutations of one coherent behavior. Minimize the test set within each assurance
  scope while retaining required contract, boundary, and regression witnesses.
- Compare per-test kill sets. Overlap across component and composition scopes can
  be intentional defense in depth; do not merge unrelated behaviors into omnibus
  tests. When available mutation operators cannot express a real defect that a
  witness detects, surface the evidence gap explicitly rather than silently
  deleting the witness or treating the exception as settled (DAAS leaves this
  evidence bar unresolved).
- Report proof-rejected mutants separately from runtime kills, equivalents,
  survivors, ordinary compilation failures, uncovered code, and harness errors.
  A compilation failure is not automatically an invariant rejection. Unsupported
  mutation operators leave an explicit evidence gap, not a fabricated success.
- Prefer trait/interface-based doubles with shared observable contracts. Where
  feasible, exercise the same independently specified examples, property
  generators, and assertions against the double and real implementation, and
  verify common invariants and pre/postconditions. A shared signature is not
  behavioral parity; sampled agreement is not a universal proof. Explicit fault
  injection and limited simulations must state their intended differences.

## Boundary transformations and property tests

- Prefer smart constructors for domain types with invariants.
- Treat constructors or public setters that can create invalid states as
  findings unless the change includes an explicit rationale.
- Every smart constructor, serializer, emitter, output generator,
  deserializer, and parser **MUST** have both:
  - Focused unit tests at each lower and upper boundary, including the first
    invalid value outside each boundary when the operation can reject input.
  - Property tests whose generator support spans the boundaries and every
    representable interior state in the declared domain. Include the full
    representable invalid domain when the operation rejects input.
- Serializer and deserializer unit tests **MUST** pin round trips at the domain
  boundaries. Parser and smart-constructor unit tests **MUST** pin acceptance
  at each valid edge and rejection immediately outside it.
- Every paired producer and consumer **MUST** have unit and property round-trip
  tests: structured value to serialized, emitted, or generated representation
  and back to the same value; and accepted representation through parsing or
  deserialization and back to the same representation. Compare exactly unless
  the domain contract defines normalization, in which case compare the
  declared equivalence and assert the canonical output.
- If the database encodes the same invariant, require tests that keep the
  application and database rules aligned. A non-uniqueness DB constraint
  failure in normal execution is a bug and **MUST** trigger test backfill.
- Keep aggregates immutable and fields private by default. Publicly readable
  fields are acceptable only when the language or API prevents reassignment
  and reachable mutation, their types independently enforce every invariant,
  and the aggregate has no cross-field invariant.
- Route parser and deserializer entry points through the owning field or
  aggregate smart constructors so they preserve the same proofs. When a
  concrete requirement needs mutation, test the narrow transition operation
  across its boundaries and properties; do not add a general writable-field
  test surface.

## Coverage

- Use boundary tests and property tests for smart constructors, serializers,
  emitters, output generators, deserializers, and parsers.
  - Boundary tests use the before/at/after model at each edge:
    - Before the boundary (valid interior near edge), at the boundary
      (valid edge), after the boundary (first invalid past the edge).
    - Apply at both min and max: below min (invalid), at min (valid),
      above min (valid), below max (valid), at max (valid), above max
      (invalid).
  - Do this even for simple rules like `>= 1` to catch spec drift.
  - Property tests explore the interior of the state space; generator
    construction is owned by `property-based-testing.md`.
- Treat observable code behavior for fixed test inputs and configuration as
  contractual (Hyrum’s Law). If that behavior changes, tests **MUST** fail so the
  change is explicit. Apply the configuration-fixture rules above when
  distinguishing code behavior from production configuration choices.
- When a review finds a test issue, search for similar patterns and fix them.
- Backfill integration tests for user-visible behavior changes and I/O
  boundary contracts.
- Integration tests **MUST** assert full contracts where applicable:
  exit code, stdout, stderr, and side effects.

## Complexity thresholds (strict defaults)

Use tool output when available. Otherwise, review against the intent.

- Tests (strict):
  - Apply the strongest limits here. Tests are reminders and **MUST** stay
    small.
  - Cyclomatic complexity per test: 1.
  - Cognitive complexity per test: ≤ 2.
  - NPath complexity per test: ≤ 2.
  - ABC counts per test: A, B, C ≤ 2 each.
  - Decision density per test: ≤ 0.15.

## Discriminating evidence and valid structures

- A check credited with demonstrating a mechanism's effect **MUST** distinguish
  a concrete violation of that effect. Identify a wrong implementation that
  would pass before reporting insensitivity. Construction proofs, shape pins,
  and explicit baseline checks **MAY** establish narrower guarantees without
  redundant tests. Missing mutation logs alone do not establish failure.
- A negative control credited with protecting one refusal rule **MUST** isolate
  that rule, observe an attributable reason, or be supported by separate
  controls. An unrelated refusal can mask its removal. Multi-fault fixtures
  **MAY** test precedence and interactions, but do not alone establish each
  refusal condition.
- Structural assertions **MUST** preserve arrangements permitted by the
  governing contract, including relationship direction and completion
  obligations. Cite a concrete rejected valid arrangement. An explicit
  supported-subset policy **MAY** restrict the domain; today's passing fixture
  does not establish that policy.
