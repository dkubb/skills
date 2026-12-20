# Architecture review

Load this reference when changed code alters domain responsibilities,
dependencies, or state flows. Apply [core principles](core-principles.md) first.
These are Dan's architectural preferences, expressed as **SHOULD** rules with
case-specific exceptions guided by [DAAS](../../daas/SKILL.md). An exception needs
a concrete reason addressing correctness, comprehension, and maintenance cost.
Existing **MUST** requirements for invariants, admission, and contract composition
remain unchanged.

## Functional core and imperative shell

- Domain calculations and decisions **SHOULD** form a functional core: compute
  from supplied values and return values, state transitions, or explicit effect
  requests.
- The imperative shell **SHOULD** own external reads and writes, resource
  lifetimes, transactions, retries, and effect coordination. Admission and
  domain decisions still belong to their authoritative owners; a shell is not
  a second implementation of domain rules.
- Purity describes behavior, not dependency injection. Calling an interface
  that performs I/O, reads a clock, draws randomness, or mutates external state
  remains effectful. A shell coordinator may call such ports; an injected port
  does not make a calculation pure.
- When a calculation only needs an observed value, the shell **SHOULD** acquire
  and pass that value explicitly. When correctness depends on an effect and
  decision remaining atomic, their necessary coordination stays explicit rather
  than being split merely to satisfy a preferred shape.

## Ports and adapters

- Domain-facing boundary contracts **SHOULD** express the operations and
  guarantees their consumers need. Adapters **SHOULD** translate external wire
  forms, framework types, and transport errors at those boundaries. Domain
  policy **SHOULD NOT** depend on incidental adapter representation choices.
- Ports **SHOULD** preserve capabilities and semantics that are intentionally
  required, including provider-specific behavior. Removing useful guarantees
  to make providers appear interchangeable is not a sound abstraction.
- A function or module boundary can be a port. Traits, interfaces, generic
  repositories, and replaceable implementations **SHOULD NOT** be introduced
  without a concrete need. Hexagonal architecture does not require a framework
  or an interface for every helper.
- Effectful workflow coordinators **MAY** depend on ports while the domain
  calculations they invoke remain pure. Review the actual responsibility and
  dependency direction, not directory names or the mere presence of a provider
  type.
- External provider and vendor specifics (lifecycle, 1:1 wire DTOs behind smart
  constructors, capabilities, retries, moderation, and error classification)
  **SHOULD** stay encapsulated behind a uniform domain adapter boundary with an
  explicit ACL layer; they **SHOULD NOT** leak per-provider loader generics,
  per-provider init-error variants, or scattered `match provider` /
  `if model == ...` branches into shared pipeline, HTTP server, or CLI layers.

## Events and projections

- Designs **SHOULD** prefer immutable recorded events when domain history,
  provenance, or reconstruction is a required capability and the benefit
  justifies the operational cost. This is not a requirement to retrofit event
  sourcing into every system; mutable current-state storage can satisfy a
  domain with different needs.
- Where events are authoritative, projections **SHOULD** remain visibly derived
  and reproducible from the authoritative facts. Updating a projection is
  legitimate; letting it become an unexplained competing authority is not.
  Existing append-only history contracts still apply to the events themselves.
- Corrections **SHOULD** preserve the history contract, with new facts recording
  the correction where that contract requires append-only history. A mutable
  projection is not itself evidence that history was rewritten.

The [DAAS rule for derived state](../../daas/references/derived-state-must-remain-visibly-derived.md)
governs materialization costs and disagreements with authoritative data.

## Type-driven design

- Design **SHOULD** start with domain values, valid states, relationships,
  construction boundaries, and transformation contracts before implementation
  details.
- Existing [state-space and type requirements](core-principles.md#state-space-and-types-review-lens)
  and [contract composition rules](core-principles.md#contract-composition-and-constraint-propagation)
  determine which guarantees are mandatory. This preference does not reduce
  those obligations to optional modeling style.

## Domain vocabulary

- Names **SHOULD** use the domain's nouns for values and states, and its verbs
  for operations and transitions, making the concept and behavior recognizable
  without reconstructing implementation details.
- Domain meaning **SHOULD** remain distinct from provider or storage vocabulary
  where the concepts differ. Established technical names remain appropriate
  for technical operations, and similar representations do not establish one
  domain identity.
- Domain-driven design here means a shared vocabulary and faithful model.
  Entities, aggregates, repositories, services, and other named DDD patterns
  **SHOULD NOT** be added merely to satisfy the label.

## Explicit state transitions

- When permitted operations depend on the current phase, the design **SHOULD**
  make the states, allowed transitions, and rejection outcomes explicit. Avoid
  scattered flags and call-order assumptions when they obscure the lifecycle.
- Enums, typestate, or named transition functions **SHOULD** express the smallest
  useful model. A stateless transformation does not need an artificial lifecycle,
  and an explicit state machine does not require a framework.
- Review transitions against existing invariant and contract obligations,
  including permitted repetitions and combinations. A named state alone does
  not prove that its incoming transitions establish its guarantees.

## Evidence and exceptions

A finding identifies the changed responsibility, dependency, authoritative fact,
domain distinction, or transition and its concrete consequence. Missing design
documents alone do not establish a violation. Apply these preferences to the
changed boundary without requiring an unrelated architectural rewrite.

[Explicit dependencies](../../daas/references/make-real-dependencies-explicit.md),
[demonstrated abstraction needs](../../daas/references/abstract-known-meaning-generalize-from-demonstrated-variation.md),
and [intentional exceptions](../../daas/references/be-intentional-including-when-making-exceptions.md)
govern trade-offs. A documented exception can be appropriate when it preserves
the actual contract and improves comprehension or avoids unjustified machinery.
