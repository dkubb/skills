# Verification, Evidence Verdicts, and Mutation Pass

Advance guarantees in ratcheted order, establish execution coverage before
mutation testing, and state every claim at the exact strength of its evidence.

## 4. Alignment, Ratcheted Gates, Tools, and Total Cost

1. **Encoding ladder and cross-artifact alignment:**
   - For each contract-breaking mutation, ask: can types make the faulty state
     or operation impossible? If it still typechecks, which proof or verified
     invariant fails? If neither can catch it in this toolchain, which test
     fails? For negative tests targeting **post-monomorphisation compile-time
     gates** (constant assertions evaluated only during instantiation or
     codegen), run full build/codegen rather than typecheck-only passes so the
     negative control cannot pass vacuously.
   - Parse and narrow at ingress into witness-bearing types, encode explicitly
     at egress, preserve witnesses across internal paths, and refresh
     time-varying facts (such as ownership or authorization) before effects.
   - Check boundaries directly (for example, for string length `1..=100` in a
     named unit, verify `1` and `100` succeed, `0` and `101` fail, and test a
     multi-byte/unit-sensitive string if unit mismatch is plausible). Choose
     **non-coincident boundary witnesses** for arithmetic formulas (avoiding
     coincidence points like `0`, `1`, or `2 + 2 == 2 * 2` where distinct
     operators or swapped operands produce identical values).
   - **Cross-check shadow denotations on edge cases:** Whenever a type has both
     a formal denotation (such as a verified schema) and a TCB auxiliary
     representation (such as a generator hint or codec fast-path), assert exact
     equality (`shadow_hint == Some(authoritative_schema)`) on vacuous, empty,
     singleton, and boundary edge cases (such as `len == 0` or empty alphabets)
     rather than checking only sample soundness or mere presence (`.is_some()`
     kills `-> None` mutants while hiding unit or semantic contradictions).
   - **Assert generator interior diversity, coupled constraints, and fast-path
     hints directly:** For edge-biased property generators, assert that
     generated samples hit strictly interior (non-edge) values and every
     distinct partition so the edge pool cannot mask broken uniform-range
     branches; when a fallback path preserves test pass/fail if an optimization
     or hint degrades to `None`, assert the fast-path hint directly so
     hint-deletion mutants die. When a constructive generator spans coupled
     constraints (such as character count, encoded byte-length bounds, element
     repertoire, and first-element restrictions), compute the exact coupled
     admissible domain across all metrics **before** applying sizing-profile
     caps (so small profile caps cannot clamp an inhabited schema below
     another metric's minimum), snap narrow profile intervals that land inside
     discrete or modular width gaps into the admissible set, and partition
     element repertoires by encoded width to decompose targets constructively
     for zero local rejections instead of rejection-filtering.
   - **Test numeric TCB axioms above target significand precision:** Whenever a
     trusted axiom or external bridge claims monotonicity or order preservation
     over a composite numeric conversion (such as casting numerator and
     denominator separately to floating-point before dividing), probe inputs
     strictly above the target significand precision (where independent casts
     can double-round and invert order); prefer a single exact integer
     conversion that can be proved directly without an ordering axiom.
   - Treat temporary runtime assertions standing in for stronger invariants as
     executable debt: pair each with a deliberate negative test that kills its
     mutant, treat unexpected triggers as stop-the-line blockers, and remove
     both assertion and test once a stronger mechanism makes the branch
     unreachable. (Intentional permanent runtime assertions remain valid where
     criticality or boundaries require them.)
   - Confirm types, theorems, tests, and docs agree without contradiction or
     redundant duplication, keeping independent defenses across separate trust
     boundaries.
2. **Independent audits:**
   - Audit prose/docs independently against code and theorems: back every doc
     claim with its type, theorem, or test, or mark evidence missing.
   - Audit security expectations encoded in types, theorems, and tests even
     when all gates are green.
   - Audit requirements themselves for contradictions, missing cases, or
     overreach.
3. **Ratcheted gate progression:** Advance in order without regressing any
   earlier gate:
   1. Broad spec (allowlist contract and observer expectations).
   2. Minimal faithful types and interface that typecheck.
   3. Behavior-by-behavior proofs or verified invariants where feasible (keeping
      earlier guarantees passing). For normalized or algebraic representations
      (such as canonical schemas or intervals), prove explicit structural
      normal-form closure (`is_canonical`) and idempotence (`op(s, s) == s`)
      alongside denotational soundness — soundness alone passes when cascading
      rewrites leave uncanonical or uninhabited composite states behind.
   4. Execution coverage (line, branch, region, function — plus MC/DC where
      supported) and behavioral tests (unit boundaries, property exploration,
      and integration boundaries) for what types and proofs leave open. Measure
      absolute uncovered counts, not percentages. Where a formal proof makes a
      branch provably dead, funnel those unreachable arms through a single
      audited helper carrying the impossibility precondition rather than
      scattering ad-hoc coverage suppressions across domain logic. Confirm
      feature-gated generic adapter impls are actually instantiated under
      unified feature combinations (uninstantiated generic impls silently
      disappear from both coverage and mutation runs), and extract branching
      logic out of generic wrappers into non-generic helpers (or replace `?` /
      `if let` on type-determined `Option`/`Result` values with combinators)
      when per-monomorphisation branch or region counters would otherwise split
      complementary arms across type parameters. When tightening a canonical
      invariant eliminates uncanonical inputs, expect full branch coverage to
      expose newly unreachable downstream defensive arms (`None`/`Err`
      fallbacks): prove unreachability and collapse the dead branch rather than
      weakening the invariant or suppressing coverage.
   5. Mutation testing (§5) over the covered scope to verify every retained
      test kills at least one relevant non-equivalent mutant.
   6. Lint.
   7. Format.
4. **Deterministic tools vs. judgment:**
   - Use deterministic tools for mechanical checks (typecheckers, proof
     checkers, linters, formatters, macro-expansion checks, static queries).
   - **Mechanical TCB and proof-hygiene gates:** For formally verified code,
     enforce TCB discipline mechanically rather than by convention: run a
     static syntax audit banning unproved assumptions, axioms, uninterpreted
     stubs, unchecked external shims, or unsafe bypasses outside an explicit
     audited allowlist; enforce lower-to-higher layer import acyclicity; and
     reject vacuous runs with zero verified project units. Pair structural
     allowlists with **bijective 1:1 TCB ledger cardinality reconciliation**
     (rejecting duplicate live sites as well as unlisted or stale entries, and
     checking every manifest symbol against the human-facing TCB inventory
     before sign-off), because structural allowlisting proves class membership
     without guaranteeing inventory completeness. Derive banned proof-escape
     entrypoints directly from the pinned verifier's full attribute,
     registered-tool, proc-macro, desugared-builtin, and successor-attribute
     surface (single-canonical-syntax narrowing) across all AST positions —
     including statements, expressions, loops, and parenthesized/grouped
     callees — normalize raw or escaped identifiers before every AST and
     token-list comparison, fail closed on unparseable conditional attributes
     (never silently skipping parse errors as compiler predicate syntax
     evolves, such as boolean literals in conditional attributes) and on opaque
     parser fallback nodes (such as AST `Verbatim` token streams when valid
     compiler syntax cannot be represented structurally), enforce structural
     body-absence checks alongside canonical TCB keywords when verifiers accept
     deprecated keywordless shorthands with non-fatal warnings, and close
     every alias-smuggling channel — parent-module renames, external-crate
     aliases, and defense-in-depth forbidden-leaf renames (retaining only
     narrow, explicitly audited single-site re-export carve-outs) — so
     alternate spellings cannot evade the static audit. Audit proof-hiding
     mechanisms by **semantic class** ("hides a body from the solver" —
     banning or ledgering opaque/closed constant-literal stubs such as
     `{ true }` / `{ false }` that disguise an un-ledgered uninterpreted
     symbol outside the TCB manifest), never equate a documented limitation
     with harmlessness, and check every trusted `external_body`/axiom
     biconditional for both spec satisfiability and agreement with positive and
     negative runtime witnesses. Prefer ledgering the entire semantic symbol
     class (such as every opaque spec function) over chasing infinite syntactic
     rewrites of constant bodies; make every syntactic AST guard fail closed on
     unmodelled nodes and pair it with a hostile-rewrite test corpus.
   - **Shrink TCB bridges via finite decidable subdomains:** When an external
     TCB predicate contains a finite, fixed subdomain that governs an algebraic
     closure law (such as 7-bit ASCII for ASCII case-folding stability over a
     larger Unicode classification table), verify that subdomain directly
     inside the formal verifier so the closure law discharges axiom-free, and
     pair it with an exhaustive unit test checking 1:1 agreement against the
     external table.
   - Inspect dependency-aware lints (for example, unused-premise warnings) to
     confirm whether premises can be dropped cleanly.
   - Reserve human and agent judgment for contract intent and trade-offs.
   - Record repeatable mechanical checks discovered in review as candidates for
     future lints or CI gates without making immediate automation mandatory.
5. **Total cost assessment:**
   - Weigh total cost of every encoding or check, including caller ergonomics,
     generic/proof plumbing, conversion churn, and maintenance.
   - Check whether decisions (such as expiry checks taking `expires_at` and
     `now`) can be tested through ordinary inputs at boundary points (`before`,
     `at`, `after`) while isolating clock reads cleanly at the boundary.
   - Let the owning type discharge repeated caller obligations once while
     keeping intentional checks at independent trust boundaries.

## Deciding what the evidence establishes

1. **Rank public claims first:** Before reading proof bodies, rank public
   claims by consequence if false, recording role, allowed observation,
   enforcing mechanism, promise kind (confidentiality, integrity, authority,
   progress, provenance, correspondence), and error-tag disclosures. After a
   confirmed defect, revisit claims sharing its definitions or boundary.
2. **Check non-vacuity and wiring:** Give a concrete witness satisfying a
   theorem's premises and exercising its conclusion, and name a contract-
   breaking implementation it rules out.
   - Verify whether witnesses call the public operation or use a stand-in, and
     what public-wiring change would be caught.
   - Check helper assumptions, unused or implicit premises, shared
     spec/implementation definitions that could agree while wrong, and whether
     weakening a public guarantee breaks a regular gate.
3. **Record exact toolchain checks:** State revision, configuration, command,
   and result. Keep model proofs, public-interface checks, runtime evidence,
   operator obligations, evaluator judgment, and known limits distinct.
4. **Smallest checkable witness:** For each finding, record violated claim,
   in-scope role, reachable observation/state, how combined inputs arise,
   witness, and impact. Use a checked theorem, compiled example, executable
   test, or hand-checkable state pair; mark unsupported concerns unresolved and
   recheck third-party evidence independently.
5. **Supported histories and conditional edits:** Specify whether compared
   observations share one history point, extend each other, or span branches;
   check retries, restarts, concurrency, batching, operation order, and
   permitted caller/installation variation. For conditional edits, hold the
   request fixed and test a concurrent writer changing one relevant fact
   (including facts omitted from the request), checking conflict rules, final
   state, and follow-on operations on detached/removed entities.
6. **Narrow assertions and diagnostics:** Check diagnostics alongside exit
   status, verify observable call arguments/counts/order/effects, and use the
   narrowest faithful matchers.
7. **Prose, commits, and ordering:** Confirm rewritten prose preserves meaning
   and commit claims match exact diff and gate evidence.
8. **Ratchet justification:** Record current measurement, what the tool
   enforces vs. an ideal check, and the remaining gap before tightening bounds.

## 5. Mutation Pass and Survivor Triage

Establish applicable execution coverage (§4 step 4) first. Mutation evidence is
the **default local bar** for retained runtime tests at publishable state;
skipping mutation testing requires an explicit, criticality- or cost-justified
exception (for example, exploratory spikes or low-criticality scripts) rather
than being an unstated default.

1. **Mutate across surfaces:** Mutate implementations, types, and theorems,
   including both admitting forbidden cases and excluding promised successes.
   - Classify each rejection as `type-protected`, `proof-protected`,
     `test-protected`, or `policy-protected` only when that mechanism actually
     excludes the violation; classify unrelated diagnostics (such as an unused
     constant) as `incidental failure` and re-test after removing the noise.
     Mark unknown links `unresolved`.
   - **Cap compiler warnings during mutation runs:** On builds that deny
     warnings (`-D warnings` / `warnings = "deny"`), body-replacement mutants
     that stop reading parameters fail compilation on unused-variable or
     dead-code lints and are silently misclassified as `unviable` before tests
     execute. Cap lints during mutation runs so tests actually run against
     viable mutants, and treat "no mutants were viable" diagnostics as an
     `incidental failure` red flag rather than assurance.
   - **Compensate for macro-blind syntactic mutators and scope formal-verifier
     mutations cleanly:** When a syntactic mutation tool skips formal-verifier
     or code-generation macro blocks, pair mutation testing over the visible
     runtime glue with explicit negative-control proof fixtures (deliberately
     weakened invariants, forged constructors, and unreachable-arm
     falsification) and, where available, a verifier-aware mutator. Separate
     module-scoped exec-body verifier mutations from whole-package contract or
     redundancy mutations (such as dropping preconditions or postconditions,
     which require checking cross-module callers to avoid false redundancy),
     inspect kill-kind metadata to confirm kills hit the intended proof
     obligation rather than an incidental diagnostic, and **never** drop a
     precondition on an unchecked external body or trusted axiom merely
     because a redundancy checker reports it redundant (verifiers do not check
     axiom bodies, so dropping an axiom precondition silently introduces
     unsoundness).
   - **Test-oracle negative controls, domain completeness, and bounded
     rejection budgets:** Treat every exported test-oracle, cross-check, or
     boundary-matrix helper as TCB: test it across **every** AST/schema variant
     in its claimed domain (so stubbed constant-`false` variants cannot
     silently panic or pass vacuously on inhabited inputs), reconcile every
     `#[derive(PartialOrd, Ord, Eq, Hash)]` on a runtime spec-shadow type
     field-by-field against the formal model's quotient predicates (such as
     rational decimals or canonicalized floats) rather than letting derived
     tuple order create a silent second semantics, and give every oracle a
     failing-witness negative test (for example, `#[should_panic]`) so
     lint-capped body-to-`()` mutations do not survive silently; bound
     property-test rejection budgets in test helpers so deleted constructive
     fast paths fail fast as `CAUGHT` instead of spinning into `TIMEOUT`. Where
     a checked multiplication loop
     scales by `BASE` and `BASE` does not divide `MAX`, place the `x > MAX`
     check once after the loop so `>` vs. `>=` does not create an equivalent
     in-loop mutant; similarly, under an earlier branch guard (such as
     `hi != 0`), prefer exact threshold predicates (`hi == 1` over `hi <= 1`),
     checked-subtraction forms, or branchless clamping
     (`a.max(b).checked_sub(b)`) that prevent equivalent boundary mutants
     structurally.
   - Mutate cross-field and cross-type relationships as well as single
     expressions; when a test catches a forbidden combination, weigh lifting
     the invariant into a type or theorem.
2. **Caller-impact question:** For each survivor, ask *which caller
   distinguishes the outcomes or loses a proof capability?* Give a
   distinguishing input or history and evaluate against **all supported
   external clients**, not just current in-repo call sites. Layer stricter
   application newtypes over a published base type rather than breaking its
   published contract.
3. **Triage every surviving mutant:**
   - **Missing check:** Observable difference or lost proof capability violates
     the allowlist spec -> enforce via type, proof, or test (highest feasible
     rung).
   - **Allowed variation:** Observer distinguishes outcomes and contract
     explicitly permits both -> preserve allowed choice and assert the shared
     constraint both outcomes must satisfy.
   - **Wrong behavior:** Mutant exposes a defect or unpromised behavior -> fix
     behavior or deliberately revise spec (never silently weaken).
   - **Unreachable code:** No valid execution can reach the path -> remove dead
     code or record why type/flow narrowing eliminated it.
   - **Equivalent:** Original and mutant agree on contracted behavior and
     actual public observations -> adopt only a proven narrower, least-power
     operation directly expressing intent (for example, anchored literal
     `gsub` -> `sub` -> `delete_prefix` after verifying literal semantics and
     case sensitivity).
   - **Unresolved:** Intent, equivalence, or caller impact cannot yet be
     established (including gaps where current mutation operators cannot
     express a real defect) -> record explicitly as open; do not fabricate a
     verdict.
4. **Iterate:** After each fix or adopted simplification, re-run §4 ratcheted
   gates, examine whether a narrower primitive directly expresses intent even
   without a generated mutant, and repeat until no actionable survivors remain.

## 6. Standards and Local Sibling Procedures

A narrower application type may restrict a governing standard's accepted set
while keeping the base type's published acceptance guarantees and rejecting
values outside the standard.

When deeper domain-specific methods are needed in this repository, delegate to
the owning sibling skills:

- Core engineering principles and audit approval rules:
  [`../../daas/SKILL.md`](../../daas/SKILL.md)
- Detailed type/boundary patterns, matchers, ratchets, and language modules:
  [`../../state-space-minimization/SKILL.md`](../../state-space-minimization/SKILL.md)
- Formal state-space calculus and optional Lean checker:
  [`../../state-space-minimization-formal/SKILL.md`](../../state-space-minimization-formal/SKILL.md)
- Formal slice pre-flight design question sets:
  [`../../formal-design/SKILL.md`](../../formal-design/SKILL.md)
- Adversarial oracle-hunt review rubric and witness checks:
  [`../../find-and-prove/SKILL.md`](../../find-and-prove/SKILL.md)
