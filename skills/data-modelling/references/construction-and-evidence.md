# Construction, Transitions, Minimal Interface, and Evidence Flow

Verify both that valid values construct cleanly and that no alternate path
bypasses the invariant, then trace how evidence survives every transition and
external effect.

## 3. Construction Exclusivity, Post-Construction Audit, and Minimal Interface

1. **Single audited raw construction point (no bypass):**
   - For each invariant-bearing type `T`, identify the single audited raw
     construction point from raw data (intrinsic constructive shapes with no
     extra invariant do not need a smart constructor).
   - Multiple public API or wire adapters (JSON, YAML, DB, CLI, FFI) are
     permitted provided every adapter converges on that audited construction
     point.
   - **Sibling-constructor validation parity:** When one invariant-bearing
     concept has multiple constructors across layers (such as a proc-macro, a
     `const fn`, a schema constructor, and a wire adapter), diff their
     validation rules directly and replay each sibling's own negative fixtures
     against every other constructor so a looser sibling cannot accept invalid
     or uninhabited payloads as canonical.
2. **Separate the two construction verifications:**
   - **Soundness and promised successes:** Verify acceptance on the declared
     input domain, promised results, promised error cases, and the output
     invariant `I(out)` on every constructed value. Demonstrate at least one
     promised success so a vacuous constructor that rejects everything fails.
     Distinguish inputs a supported caller can supply directly from what each
     producer emits; if changing an arm breaks a check, name the guarantee and
     caller it protects.
   - **Exclusivity:** Verify no alternate path constructs `T` from raw data
     across:
     - **Expanded code** (macros and derives — inspect or verify the expansion
       rather than assuming it from an attribute name). When code-generating
       macros target both an ordinary compiler and a formal verifier, in-crate
       tests alone are insufficient: exercise every macro inside an external
       verifier-enabled consumer package that defines **no mirrored upstream
       feature names** so verifier visibility gaps (items emitted outside
       verifier blocks) and accidental consumer feature-flag leaks surface
       mechanically. When a macro emits auxiliary items (such as marker types
       or trait impls alongside a primary type or alias), forward only an
       explicit allowlist of cross-item-valid attributes (such as conditional
       compilation and lint-allowance attributes) rather than a doc-only
       denylist that breaks target-specific attributes, and verify mutually
       exclusive duplicate-name conditional definitions. Whenever a
       compile-time macro or token filter bans a token or catch-all pattern
       inside user-supplied tokens, make it recurse explicitly into delimited
       groups (`()`, `[]`, `{}`) and handle equivalent syntactic forms (such as
       `@`-bindings), pinning each form with negative compile-fail tests so
       grouping cannot smuggle a banned token past a flat token walk. Invert
       classifier polarity into an **allowlist grammar**: positively recognize
       only the known-good canonical forms and **fail closed on the terminal
       arm**, never defaulting to accept unrecognized shapes (such as
       unqualified or module-qualified struct/tuple-struct patterns).
     - **Supported configurations and dual-mode soundness** (feature flags,
       target platforms, conditional compilation, test/debug builds, and
       verifier vs. plain-compiler builds). When a codebase must remain sound
       under both a formal verifier and an ordinary compiler without the
       verifier, pair formal proof obligations with sealed compile-time gates
       (for example, a sealed trait plus a compile-time constant gate) so
       unverified builds cannot forge upcasts or bypass invariants.
     - **Trusted boundaries** (deserializers, DB mappers, FFI, unsafe blocks,
       reflection, visibility leaks, and unconditional blanket trait impls on
       wrappers such as interior-mutability leaks through `pub struct Wrap<T>`).
       Whenever a wrapper claims an incidental trait bound "structurally
       forbids" a hazard (such as `Copy` excluding interior mutability), sample
       counterexamples from the bound's real type-level quantifier (shared
       references `&T`, raw pointers, tuples/arrays, and derived wrapper
       structs) rather than only the direct unreferenced type, and verify
       negative controls cover the reference/pointer boundary.
3. **Verification scope:** State explicitly which modules, macros,
   configurations, and boundaries were verified and what remains out of scope.
4. **Post-construction audit:**
   - Distinguish valid stored states from permitted transitions over time: for
     every transition, name the triggering event, prior state, next state,
     preconditions, forbidden conflicting facts, and observable refusal.
   - Group dependent steps that require a consistent view or atomic outcome
     (for example, pinning one revision across related reads or swapping a
     complete state atomically), and give independent steps separate scopes
     (see `./stack-examples.md` for PostgreSQL transaction scope examples).
   - Identify whether status is stored or computed. For computed status, check
     overlapping conditions, omitted phases, read failures, whether a reported
     status can disappear and recur, and what makes a state terminal.
   - Audit every post-construction mutation path (setters, mutable accessors,
     interior mutability, aliased mutable buffers) and compare all supported
     writers (including internal or privileged writers on append-only tables).
   - Audit domain-to-domain operations producing `T` from existing `T` (such as
     arithmetic overflow or collection removal).
   - Audit exported observers/eliminators (`Debug`, `Display`, `Serialize`,
     `Eq`, `Hash`, `Ord`, recursors) against per-observer disclosures. When a
     carrier's standard equality or ordering compares a quotient (for example,
     rational equivalence `1.0 == 1.00`) while rules observe finer stored
     representation coordinates (such as `(mantissa, scale)`), do not implement
     injective model-equality or model-order traits that contradict the
     carrier's standard traits.
   - Separate timeless value invariants (format, length) from time-varying
     facts (existence, authorization, expiry). Treat DB existence at a past
     time as historical evidence only (`checked_at` when collaborators need
     that distinction). Re-check expiry and current authorization before
     effects (including queued work unless intent-time authority is explicitly
     binding). For single-use tokens, check all redemption predicates and
     consume atomically.
   - Audit copy/move semantics for `T`.
   - State resource obligations language-independently (counted event, identity
     across copied handles, cardinality bounds, and when each bound holds),
     then choose the best local and global enforcement and document any
     unchecked remainder.
5. **Minimal interface:**
   - Check laws callers need (uniqueness, bounds, order) through the public
     interface; record separately any evidence that depends on private access.
   - Match internal data structures to actual consumer access patterns without
     exposing representation details that invite coupling or invariant bypass.
   - Expose only the minimal, least-power operations and views consumers need.

## Following evidence through an operation

1. **Preservation across conversions:** Trace what evidence of validity or
   identity survives each conversion and which consumer needs it. For
   model-to-runtime claims, state the correspondence link and check whether an
   incorrect translation could still satisfy the model theorem.
   - For each alternative that asserts a result (including empty-payload
     variants), verify what observation or authority entitles the producer to
     choose it, and retain that observation when a consumer needs it later.
   - Trace each downstream law to evidence in the converted value, a separately
     retained input, or the transition itself.
   - **Combinator-closure and default-method preservation:** Whenever a
     capability or pre-parse DoS guard relies on opt-in capability flags
     (`false`-default) or overriding a weak default trait method (such as plain
     `T::deserialize`), diff the doc-enumerated capability set against actual
     overrides, build the `impl × capability-flag × combinator-wrapper` matrix,
     and trace an adversarial input through every wrapper (`MapErr`, `LiftErr`,
     `And`, `All`, `Or`, `Any`) to confirm the guard neither silently drops to
     the weak default nor moves *after* the expensive parse. Whenever a new
     capability unit is introduced (such as a string byte cap alongside
     sequence/map caps), audit the `(enforces_cap, preserves_bound)` pair
     across every sibling family and flag any rule whose governing constraint
     is an exact bound in that unit yet still leaves `enforces_cap = None`.
   - **Proof-carrying rejection witnesses:** Evidence does not belong only on
     the `Ok` path. When error mappers or downstream handlers assume a
     rejection came from an actual failed refinement, bind the error payload
     to a proof witness of the rejected input (`!admits(raw)` and
     `err == spec_error(raw)`) via an internal constructor so callers cannot
     pass forged rejections into partial error mappers. When one error type
     spans both a parsed-carrier refinement and a raw wire parser, wire-only
     parse failures can lie outside the parsed carrier's proved error image:
     never reuse a proved-dead unwrap or forge a rejection witness on wire-only
     errors — preserve a non-panicking fallback for wire residuals.
2. **Shared interfaces:** Show which concrete instance re-establishes the
   original law and demonstrate a downstream consumer using it through the
   shared interface (including distinct-object cases when promised).
3. **Effect, provenance, and replay boundaries (`Intent -> I/O -> Result`):**
   - Follow every returned field through acceptance, refusal, recorded events,
     state changes, next input positions, and retries where supported. Retain
     non-secret provenance (such as provider identity) whenever historical
     readers must distinguish routes; report older unrecorded provenance as
     unknown rather than guessing a default.
   - For consequential external or distributed effects, record persisted
     **intent** and observed **result** separately. Treat an intent without a
     recorded result as **outcome unknown** (establishing neither success, nor
     failure, nor non-attempt), stop unsafe dependent progression until
     reconciliation gathers external evidence, and avoid silent automatic
     retries for non-idempotent effects.
4. **Reusable facts vs. consumable resources:** For consumable resources, trace
   who may create, split, spend, or retire units, checking totals across owners
   and combined invariants. Trace zero, one, and two uses of each capability:
   distinguish discardable (affine) permits from must-consume (linear) handles,
   state any eventual-progress promise, and verify what connects handle use to
   durable effects.
