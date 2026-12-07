# Interview and Allowlist Contract

Use the same questions, decision process, and standard of evidence when
designing a model, writing code, preparing a commit, or reviewing a change.

## Running the interview

Begin by identifying collaborators, promised outcomes, and the facts the model
must represent. Inspect whatever evidence exists within scope. Select follow-up
questions from the model and the answers so far; the event that prompted the
interview has no bearing on which trade-offs to examine.

Ask the owner to walk through one real workflow in their own words. Which nouns
name things participants distinguish? Which verbs name decisions or changes
they can make? Carry agreed terms into types, fields, and operations. When the
story resembles a familiar domain (for example, double-entry bookkeeping), use
that vocabulary to probe gaps (which entries must balance, and when?).

Follow the workflow across domains. Check whether the same word changes meaning
between steps: physical stock, a supplier commitment, and a digital entitlement
imply different models. Find a case where the answer changes a decision and
check it against the owner's intent or an authoritative example before adding a
field, type, or rule. Record open assumptions explicitly.

Develop types and test cases together while shaping the interface. Sketch a
call from the consumer's side: which mistakes does the signature rule out, and
what inputs and observations test what the signature leaves open? For example,
ask "What makes two question IDs equal?" at every stage, recording an example
that distinguishes the rule from trimming, and check parsers and lookups
against that example.

1. **Build the prerequisite DAG:** For each field, operation, or shared
   invariant, identify what you must know before designing, implementing, or
   verifying it. Group choices that must be made together. Functional
   dependencies imply work order only where one task needs another's result.
2. **Advance independent items in parallel:** Inspect independent bounds in
   parallel (for example, interval start and end bounds), then prove cross-field
   order once both fields and their ordering contract are settled.
3. **Resolve facts from evidence, intent from the contract:** Treat comments
   and docstrings as claims to check. Bring only remaining ambiguities or
   contradictions to the owner, one question at a time, with a concrete example
   and recommended answer. Pause only dependent work until resolved.
4. **Let the rule set implementation order:** Start with one promised success
   and one violation. Try cheap counterexamples or feasibility checks early.
   Once the owning mechanism exists, trace the smallest complete
   writer-to-consumer path through its adapters, checking other supported
   writers, failures, and concurrent histories (for example, storage and
   readers must support a newly permitted value before a writer emits it).

## 1. Task, Collaborators, and Allowlist Contract

1. **Task and collaborators:** State the goal, collaborating components or
   systems, and change boundaries.
2. **Allowlist specification:** Define accepted inputs and reject inputs
   outside that set. For each input, permit only observable behavior the
   contract explicitly allows, and state where the implementation may choose
   among allowed outcomes (for example, error precedence on multiple rule
   violations).
   - Start with immutable values and pure functions. Name a promised use for
     each proposed mutation permission, specifying which operation may change
     which part under what conditions.
   - For access, ask who reads, who writes, when access ends, and how narrow
     the scope can be. Include reads of changing external state (such as the
     clock), writes, and disclosures. Grant access to the specific resource for
     the permitted action, and check what prevents extra reads or writes.
   - For each missing, unreadable, or malformed input, cite the contract for
     the caller-visible diagnosis, refusal, or fallback. Justify any silent
     default from explicit permission or proven unreachability; record
     unresolved cases.
3. **Per-observer contract:** For each observer (caller, downstream service,
   persisted store, log/metric sink, adversary role), record:
   - **Observer:** role or system boundary.
   - **Promised successes:** accepted inputs and required outcomes.
   - **Promised rejections:** invalid inputs and required error classes.
   - **Returned or stored values:** exact shapes and invariants.
   - **Side effects:** I/O, state changes, and emitted events.
   - **Allowed disclosures:** observable tags, errors, and timing channels.
4. **Characterize existing behavior and discrepancies:**
   - Record current observable behavior across declared observers, including
     undocumented behavior, and establish execution coverage before behavior
     changes where existing code is under-tested.
   - Audit every discrepancy between existing behavior and the allowlist
     contract before promoting it to the spec or intentionally changing it.
   - Check what each observer can infer from one or more observations against
     its allowed disclosures (naming the channel and inference).
   - When a caller relies on a result reachable by several histories, show two
     reachable traces with that result, identify the distinguishing fact, and
     state who decides whether it changes the next operation.
   - Check whether timing could disclose forbidden facts (for example, secret
     comparison time or account-existence timing in password resets).
5. **Atomicity and isolation:** Split separable intentional behavior changes
   into independently reviewable commits.
6. **Constraint push-down:** Determine who owns each rule and which writers and
   records it covers. Enforce the strongest constraint each layer can
   faithfully express while preserving every legitimate use, without silently
   deleting checks from independently responsible layers across trust
   boundaries.
   - Check both directions with a stored example: can each supported writer
     persist promised records, and can intended readers reconstruct them?
     Enforce global uniqueness at the authoritative store, and keep
     caller-specific restrictions at boundaries that know the caller's policy.
     For time-varying rules, name the authority and exact evaluation instant.
   - For cross-layer or multi-writer rules, record what the rule spans (scalar,
     related fields, collection, multiple records, transition, or history),
     when it must hold, which owner establishes it, what evidence it requires,
     and what check exercises that path under its actual configuration.
   - Choose the simplest native facility that covers the scope; for procedural
     enforcement, show when it runs, which writers pass through it, and how
     overlapping writes behave.
   - Prefer read-only access and serializable observations by default when the
     contract allows a choice; make weaker visibility explicit and state what
     callers may still rely on (see `./stack-examples.md` for PostgreSQL
     defaults).

At external boundaries, compare representative accepted and rejected cases with
the intended domain, and investigate causes of rejection-rate shifts before
changing the allowlist.

## Establishing what the claim requires

1. Identify the existing declaration or contract the first consumer relies on
   in the exact revision under review. Cite existing pieces when they determine
   the answer, and identify any new correspondence claim introduced by
   composing them.
2. Show the smallest example on which live alternatives give that consumer
   different results. State whether the local interface admits the example and
   whether the upstream workflow can reach it. Show two cases existing
   operations cannot distinguish when claiming a new semantic distinction, or
   explain the caller benefit when a narrower interface wraps a derivable
   answer (for example, an emptiness query that avoids disclosing a count).
3. Pick the smallest increment that exercises the new distinction with a
   positive witness. For a formal increment, isolate one new degree of freedom
   and record which claims wait for later increments.
