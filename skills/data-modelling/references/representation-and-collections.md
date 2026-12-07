# Representation, Normalization, Collections, and Replacement

Model domain meaning first before optimizing physical layout. Keep
authoritative storage, domain representations, and use-specific projections
distinct so one consumer's access pattern does not distort every layer.

## 2. Domain Facts, Normalization, and Minimal Representation

1. **Domain facts and functional dependencies:**
   - Enumerate all legitimate domain facts (atoms) before choosing a
     representation. Actively inspect single fields, pairs, and larger field
     subsets for genuine predicates; record independence explicitly when fields
     truly vary independently.
   - Map functional dependencies (`X -> Y`) and candidate keys, choose one
     authoritative representation per fact, and remove redundant or derivable
     copies from the base representation.
   - When the authoritative set changes, trace every downstream reader that
     projects or filters it across every lifecycle phase (for example, an
     export including a job before capacity accounting counts it).
2. **Retained efficiency structures:** For any cache, index, or denormalized
   view kept for a demonstrated requirement, record:
   - the efficiency structure,
   - its single authoritative representation, and
   - the coherence obligation and enforcement preventing drift (distinguishing
     a missing derived value, which recomputes, from a contradictory derived
     value, which signals a broken invariant).
3. **Wire decoding vs. raw construction of invariant-bearing types:**
   - Decode wire formats (JSON, YAML, DB rows, CLI, HTTP) into the boundary's
     raw input `r` first, then convert into the domain type.
   - Scope raw construction rules to invariant-bearing types `T` (intrinsic
     constructive shapes without extra invariants do not need smart
     constructors), distinguishing the **admissible raw input set `adm(R)`**
     (inputs accepted at the boundary) from the **canonical carried set
     `carried(R) <= adm(R)`** (the output image held by the constructed value).
     For pure filters, `carried(R) == adm(R)`; for canonicalizing parsers,
     `carried(R)` is the fixed-point subset under canonicalization.
   - When composing rules or offering zero-cost subtyping upcasts (`R1 -> R2`),
     verify whole-pipeline idempotence, **target rule well-formedness for the
     carrier's representable width**, and fixed-point preservation
     (`carried(R1) <= carried(R2)` and `canon_R2(x) == x` for all `x` in
     `carried(R1)`) so an upcast never smuggles an uncanonical value into `R2`
     or produces a target rule with invalid/overflowing parameters.
   - Validate raw spellings strictly by default; normalize only when the field
     contract or governing standard explicitly permits equivalent spellings
     (for example, RFC 5321 §2.4 lowercasing ASCII DNS domains while preserving
     SMTP local-part case). Name the boundary that owns normalization and the
     raw inputs it must still reject.
   - Within a canonical scope, map two accepted inputs to the same canonical
     value if and only if they are contract-equivalent, and retain original
     spelling whenever spelling is itself a domain fact. For persisted handles,
     specify namespace, replay obligations, resolved value, and identified
     event separately.
4. **Round-trip guarantees:** Define `N(x) = encode(parse(x))` for accepted
   inputs `x`:
   - Require exact preservation (`N(x) = x`) where promised; otherwise require
     that `N(x)` preserves contract meaning, passes `parse`, and is idempotent
     (`N(N(x)) = N(x)`, byte-for-byte if canonical bytes are promised).
   - For every representable value `v`, require `parse(encode(v))` to succeed
     and match `v` under contract equivalence.
   - Never treat idempotence alone as proof of correctness; verify meaning
     preservation against the spec.

## Defining a collection's contract

1. **Cardinality and bounds:** Define what counts as one item (entry, entity
   ID, or label), whether bounds apply per collection or across a group, min
   and max cardinality (expected workload vs. hard bounds), and behavior when
   empty or full.
2. **Duplicates and identity scope:** Specify whether duplicates are allowed or
   forbidden, by what domain equivalence (distinct from object identity), and
   over what scope and lifetime.
3. **Observable order:** Specify whether order is observable and which order
   applies (insertion, sorted key, priority) per operation (iteration, removal,
   equality, serialization). Work backward from consumers to construct their
   needed grouping and order at the earliest point with sufficient facts; if
   callers disagree, let callers sort locally or offer an explicitly ordered
   operation; leave order unspecified where no guarantee is needed.
4. **Deciding trace (unique FIFO example):** On `enqueue A, B, A`, specify
   whether duplicate `A` is rejected, ignored preserving position,
   repositioned, or updated, and whether `A` may re-enter after dequeue
   (currently-present uniqueness vs. lifetime deduplication).

## Choosing a layout for a collection

1. **Access patterns, writes, cardinality, and budget:** Identify hot vs. cold
   fields, write patterns (insert, update, delete, reorder), expected
   cardinalities, and memory budgets.
2. **Candidate layout (AoS vs. SoA):** Choose Array-of-Structs, Struct-of-
   Arrays, or a hot/cold split only when preserving all domain invariants and
   answering workload requirements.
3. **SoA integrity under mutation:** If choosing SoA or parallel arrays, show
   how equal lengths and cross-field element association hold across inserts,
   removals, reorders, and partial failures.
4. **Workload validation:** Name the material performance assumptions and how
   they will be measured on representative workloads.
5. **Abstract numerics vs. finite execution:** Where the spec uses unbounded
   numbers or counts, identify the finite runtime representation and contracted
   behavior on overflow, underflow, or resource exhaustion.

## Choosing a type for each field

1. **Exact valid domain and carrier excess:** State the exact valid domain
   (units and bounds) and the out-of-domain values the chosen carrier admits
   (for example, `u8` for `1..=100` admits `0` and `101..=255`).
   - When wrapping a foreign carrier type, never assume its named `MIN`/`MAX`
     constants equal the infimum/supremum of all constructible values; audit
     the actual smart-constructor admissibility domain and assert both endpoint
     representability and non-representability of `endpoint ± 1` at compile
     time where the toolchain permits.
   - When wrapping a non-exhaustive third-party classification enum, prefer an
     explicit positive allowlist over a negative denylist so future unknown
     variants fail closed and branch-coverage gates avoid unreachable wildcard
     arms.
   - When modeling an external sum type whose variants carry distinct fields,
     mirror the disjoint sum 1:1 in the specification model instead of
     flattening to a product with sentinel zeros; this eliminates both
     unrepresentable spec states and cross-field TCB coupling axioms while
     keeping model equality and ordering aligned with the host type's standard
     `Eq`/`Ord`.
2. **Tighter type preservation:** Check whether a tighter type (closed enum,
   distinct role newtype, or private bounded type) removes excess values while
   preserving every promised value and operation. Verify wrong-role rejections
   at each layer (see `./stack-examples.md` for UUID-role and domain probes).
3. **Residual-state exclusion:** Show how remaining carrier excess is excluded
   via the single audited construction point and matching storage constraints
   (including non-null enforcement at storage boundaries).
4. **Physical layout and ABI:** First choose the tightest faithful domain
   model. Distinguish zero-cost domain-equivalent representation choices from
   layout or ABI commitments (such as explicit representation attributes):
   - Among equally faithful, equally enforced candidates with no extra public
     commitment or complexity, prefer better mechanical sympathy for the actual
     workload while preserving readability and verifiability.
   - Require a demonstrated consumer or measured requirement before adding
     public layout or ABI commitments (distinguishing language guarantees from
     compiler-specific measurements; see `./stack-examples.md`).
   - When consumers rely on indexed operations, verify required operators,
     laws, and query plans on representative data; measure speed separately.
5. **Variable-size bounds:** Treat unexplained unbounded strings, byte arrays,
   or collections as probable bugs under finite memory. State maximums, exact
   units (UTF-8 bytes, Unicode scalars, elements), source of each bound, how
   enforcement runs before unbounded buffering, and the outcome on excess. Keep
   domain/protocol limits distinct from operational resource budgets (using
   streaming or explicit resource failures when no domain maximum exists), and
   test at and immediately beyond every bound.
   - **Monotone work progress measure:** For any streaming or bounded-work DoS
     cap, separate the domain cardinality budget (such as distinct map keys)
     from the loop's termination/progress variable. A cap holds only when its
     progress measure increases monotonically with consumed wire input rather
     than a duplicate-immune set cardinality; always replay the cheapest
     idempotent adversary action (such as repeating one key) against every
     bounded streaming loop.
6. **Text fields:** Specify text kind, allowed repertoire, wire and storage
   encoding, min/max length and unit (bytes, scalars, or grapheme clusters),
   and derived encoded payload byte bounds (grapheme count alone gives no
   finite byte cap without an explicit byte or scalar bound), plus container
   metadata/capacity for memory budgets.

## Comparing candidate representations

1. State which states each candidate represents, which are valid under the same
   contract, and which each construction boundary can produce. Compare sets by
   inclusion on a common representation with concrete witnesses (counts alone
   cannot prove inclusion).
2. Identify invalid states still representable or reachable, the paths covered
   by enforcement, and what callers may assume. Justify any validator swap that
   admits the exact same states through the same paths.
3. Check which intermediate values have independent contractual use, which
   output variants can occur, totality on admitted inputs, exhaustive closed
   matching, and shared-variant provenance (can observers tell which producer
   guaranteed which property?).
4. For matching or replay keys, verify whether distinct inputs can collide or
   identical logical facts can diverge across callers, encoding versions, or
   reordered independent events; record what must agree (key, resolved value,
   or provenance).
5. When multiple rewrites can overlap on one input, check whether different
   orders reach the same normal form (confluence) separately from checking
   idempotence (`norm(norm(x)) = norm(x)`).

## Replacing an existing model

1. Sketch the target from domain rules, supported callers, and promised
   outcomes before inspecting the old representation.
2. Map valid old records and histories to the target, applying supported
   operations on both sides to compare results, refusals, effects, and
   successor states. When an old test pins an undocumented runtime detail,
   trace it to a supported caller, published promise, or retained record before
   treating it as a permanent obligation.
3. Use the mapping as an incremental migration plan with safe-to-pause
   intermediate states: classify direct mappings, records needing repair, and
   ambiguous cases requiring owner decisions. Record concrete witnesses for a
   removed invalid state and a preserved success, state what remains unproved,
   and trace coexistence or rollback paths across old and new readers/writers.
