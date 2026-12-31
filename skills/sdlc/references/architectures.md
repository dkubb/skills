# Preferred Architectures and Design Techniques

Concrete architectures and design patterns that operationalize
[DAAS](../../daas/SKILL.md). Each section states the pattern, why it earns its
cost, concrete examples, when it is overkill, and what a reviewer should look
for in a pull request. Language-specific examples (such as Rust types or
attributes) are illustrative; apply the equivalent mechanism in the target
language.

## 1. Framework of deep libraries and thin composition root

Structure an application as independently useful, deep library modules (the
**functional core**) assembled by a thin executable or entry-point shell (the
**imperative shell** and **composition root**).

- **Why it is good:** Deep libraries hide complexity behind narrow, testable
  contracts with zero CLI, HTTP, or process-lifecycle coupling. Domain logic
  stays reusable across CLIs, services, simulators, and tests, while the
  composition root owns only argument parsing, output formatting, concrete
  dependency wiring, and top-level orchestration policy.
- **Concrete example:**
  - *Good:* A scheduler library accepts an immutable snapshot and returns a
    typed decision (`Dispatch(JobId)` or `Wait`). The binary's composition root
    loads the snapshot, calls the scheduler, invokes the OS worker adapter, and
    persists the outcome.
  - *Bad:* A CLI command handler reads files, computes scheduling priority
    inline, spawns subprocesses, and prints formatted status lines in one
    500-line function.
- **When it is overkill:** A one-off 40-line build helper with no reusable
  domain logic.
- **PR review signal:** Domain rules creeping into CLI/HTTP handlers, or
  library modules importing CLI flags, terminal formatting, or process-exit
  calls.

## 2. Strict acyclic layer isolation

Organize libraries into explicit dependency tiers where foundational Tier 0
primitives remain mutually independent and completely free of higher-layer
application vocabulary.

- **Why it is good:** A low-level data structure or engine (such as a Petri
  net, append-only event log, or immutable context store) stays small,
  understandable in isolation, and reusable without pulling in runtime,
  adapter, or workflow concepts. Vocabulary leaks are an early warning of
  entangled responsibilities.
- **Concrete example:**
  - *Good:* A generic graph/net crate talks only about `Place`, `Transition`,
    `Token`, and `Marking` — zero references to `Agent`, `Prompt`, `Worker`,
    or `Plan`. A higher-level compiler crate maps `PlanTask` onto the net.
  - *Bad:* Adding `is_llm_retry: bool` or `agent_prompt_hash` directly onto a
    core graph node type because the current caller happens to be an agent
    runner.
- **When it is overkill:** Projects too small to justify multiple libraries,
  though the same discipline still applies between internal modules.
- **PR review signal:** New dependency edge crossing upward or sideways across
  foundation tiers, or domain-specific terminology appearing in a generic core
  module.

## 3. Sans-I/O and injectable ports with composition-root isolation

Keep core and coordination logic pure and Sans-I/O. Put every external effect
(clock, sleep, randomness, temp IDs, filesystem, network, subprocesses, OS
control primitives) behind narrow **port** interfaces whose concrete real-world
implementations are constructed **only** at explicit composition roots.

- **Why it is good:**
  1. Deterministic Simulation Testing (DST) runs the exact production kernel
     and coordinator under seeded clocks, fault injection, and hostile races
     with zero `#[cfg(test)]` hacks or flaky sleeps.
  2. Real dependencies become visible in every function and constructor
     signature instead of hiding behind global singletons (`SystemTime::now()`,
     `thread::sleep()`, `std::env::var()`).
  3. Maintaining a **closed port manifest** ensures every new effectful trait
     gets a simulator implementation and stays wired through the composition
     root.
- **Concrete example:**
  - *Good:* A retry coordinator takes `&dyn ClockPort` and computes wait
    deadlines via `clock.now()`. Production injects `SystemClock` in `main`;
    DST injects `SimulatedClock` that advances deterministically and injects
    clock skew.
  - *Bad:* Calling `Instant::now()` or `std::thread::sleep()` inside a library
    module, or scattering `#[cfg(test)]` conditional branches to bypass real
    I/O.
- **Enforcement preference:** Prefer compiler visibility and private
  constructors first (for intra-crate concrete ports) before adding AST
  composition-root checks (needed only where the language lacks cross-crate
  friend visibility).
- **When it is overkill:** Do not wrap pure calculations or internal helpers in
  traits "for future flexibility." A port must represent a real effect boundary
  or demonstrated variation.
- **PR review signal:** Direct OS clock, sleep, random, env, filesystem, or
  network calls inside non-root library code; new port traits without
  simulator doubles; concrete adapters constructed deep inside business logic.

## 4. Anti-Corruption Layer and zero primitive obsession inside inner layers

Confine raw primitives (`String`, bare integers, booleans, untyped paths, raw
bytes, external wire JSON/Protobuf structs) to outer system boundaries
(ingress/egress DTOs, CLI parsing, FFI/syscalls). Parse valid inputs
immediately into constrained domain types and carry those typed witnesses
throughout the inner system without unwrapping until egress.

- **Why it is good:**
  1. Every inner function receives proven values instead of repeating
     defensive checks or silently tolerating invalid combinations.
  2. Swapping two arguments of the same primitive type (such as
     `timeout_ms: u64` and `max_bytes: u64`, or `session_id: String` and
     `task_id: String`) becomes a compile-time error.
  3. Picking the **tightest backing type** (for example, `u16` for `0..=65_535`,
     and `NonZeroU16`/`NonZeroU64` whenever `0` is excluded) shrinks the
     representable state space directly and removes wasted representation space
     (such as `Option<NonZeroU64>` niche optimization).
  4. Isolating 1:1 external wire DTOs in an adapter Anti-Corruption Layer (ACL)
     prevents vendor quirks, per-provider error shapes, and `match provider`
     branches from leaking into core logic.
- **Concrete example:**
  - *Good:* CLI/wire input parses `"3"` into `MaxTaskTries` (`NonZeroU8`
    bounded to `1..=8` via a smart constructor). Every downstream function
    accepts `MaxTaskTries` and never re-checks `tries == 0` or `tries > 8`.
  - *Bad:* Passing `max_tries: usize` across six layers, checking
    `if max_tries == 0` in two of them, and silently defaulting to `3` in a
    third.
- **When it is overkill:** Local arithmetic temporaries or private loop
  indices inside a single cohesive function where the invariant never crosses
  a boundary.
- **PR review signal:** Public inner functions taking raw `String`, `bool`, or
  unconstrained integers for domain concepts; repeated validation of the same
  rule across callers; external provider DTOs or `match provider` logic leaking
  past the adapter boundary; integer domain types wider than their range or
  allowing `0` when the domain starts at `1`.

## 5. Explicit compatibility versioning at persisted and CLI output boundaries

Give every persisted on-disk file (logs, snapshots, state files, caches) and
every machine-readable CLI or API output (`--json`, NDJSON streams) an explicit
`format_version` discriminator paired with checked-in golden compatibility
fixtures.

- **Why it is good:** Schema evolution stays explicit and auditable. Guessing
  legacy versions from omitted optional fields or silent defaults
  (`#[serde(default)]`) conflates "old schema version" with "corrupt or
  truncated modern payload," hiding data loss instead of failing closed.
- **Concrete example:**
  - *Good:* `{"format_version": 1, "status": "running", ...}` backed by a
    checked-in `v1_status.json` golden fixture tested against the current
    deserializer/serializer. An unknown `format_version: 2` fails closed with a
    clear compatibility error.
  - *Bad:* Adding a new required field with `#[serde(default)]` so old files
    load silently with zeroed or invented semantics and no version tag.
- **Narrow exemption:** Per-request schema-negotiated wire DTOs (for example,
  structured responses whose JSON Schema is negotiated dynamically per request)
  do not need a separate persistent `format_version`.
- **When it is overkill:** Ephemeral single-run scratch files or purely
  human-readable terminal prose with no persisted or machine-parsed contract.
- **PR review signal:** New persisted file or `--json`/NDJSON output without
  an explicit version field or golden fixture; `#[serde(default)]` used to paper
  over missing required fields on persisted data.

## 6. Immutable event logs, visibly derived projections, and `Intent -> I/O -> Result`

When history, auditability, crash recovery, or deterministic replay matters,
record immutable append-only domain facts as the authoritative log and compute
current views as **visibly derived projections**. For consequential external
work, separate recorded **Intent**, external **I/O**, and observed **Result**
(including an explicit uncertain/in-doubt state when a crash interrupts I/O).

- **Why it is good:**
  1. Replaying the log reproduces any historical state deterministically,
     making post-mortem debugging and crash recovery exact.
  2. Separating Intent from Result prevents lying about external side effects
     after a crash: you know an action was started even when you do not yet
     know whether the remote system completed it.
  3. Keeping projections visibly derived prevents caches or materialized views
     from turning into unexplained competing sources of truth.
- **Concrete example:**
  - *Good:* Append `JobDispatched` (Intent) before spawning an external worker;
    append `JobCompleted` or `JobFailed` (Result) after observation. On restart
    with `JobDispatched` and no terminal event, reconciliation explicitly marks
    the work `InDoubt` rather than guessing `Failed` or re-running blindly.
  - *Bad:* Mutating a single `status` column in place after the external call
    finishes, losing whether the call was ever attempted if the process crashes
    mid-flight.
- **When it is overkill:** Simple CRUD domains with no replay, audit, or
  crash-reconciliation requirement; mutable current-state storage is fine when
  history is not part of the contract.
- **PR review signal:** Mutating state in place when replay or crash recovery
  is promised; collapsing `NeverAttempted`, `InDoubt`, and `Failed` into one
  state; derived caches mutated independently of their authoritative source.

## 7. Explicit state transitions over scattered flags

When valid operations depend on an entity's lifecycle phase, encode states,
allowed transitions, and rejection outcomes explicitly via closed enums,
typestates, or finite-state / Petri-net models rather than combinations of
booleans and optional fields.

- **Why it is good:** Four independent booleans create 16 representable states
  when only 4 lifecycle phases are valid, leaving 12 impossible combinations
  for every caller to worry about. A closed enum or typestate collapses the
  representation to the exact valid phases and makes illegal transitions
  compile-time errors (typestate) or exhaustive, single-place rejections.
- **Concrete example:**
  - *Good:*
    `enum SessionState { Active { lease }, Draining { reason }, Closed { summary } }`
    — `summary` exists if and only if closed; `lease` exists only while active.
  - *Bad:*
    `struct Session { is_draining: bool, is_closed: bool, lease: Option<Lease>, summary: Option<Summary> }`
    with informal comments saying "`summary` is always `Some` when `is_closed`
    is true."
- **When it is overkill:** Stateless pure transformations; never invent an
  artificial lifecycle or state-machine framework where a single pure function
  suffices.
- **PR review signal:** Structs accumulating paired `Option<T>` fields and
  boolean status flags whose valid combinations are enforced only by comments
  or runtime assertions.

## 8. Layer-scoped canonical domain glossary

Maintain one canonical glossary defining each domain concept's name, role,
architectural scope, concise definition, and forbidden synonyms. Reuse the
exact same noun or verb across specifications, formal models, code types, and
docstrings within that scope.

- **Why it is good:** Silent synonyms (`job` vs. `task` vs. `step` vs. `run`
  for the same concept) cause humans and agents to build subtly incompatible
  mental models and duplicate abstractions. Scoping entries to architectural
  layers lets mechanical checks ban forbidden synonyms without false positives
  at external protocol adapters.
- **Concrete example:**
  - *Good:* Standard established terminology (such as Petri net `Place`,
    `Transition`, `Token` in the core; `PlanTask` in the plan compiler) with
    explicit scope boundaries.
  - *Bad:* Calling the same entity `WorkItem` in the spec, `Job` in the
    scheduler, and `TaskPayload` in the CLI without stating they are distinct
    concepts.
- **When it is overkill:** A tiny single-module script with only a handful of
  self-evident terms; still keep names consistent locally without building a
  separate glossary document.
- **PR review signal:** New synonym introduced for an existing concept, or
  bespoke jargon invented where standard domain vocabulary exists.

## 9. Explicit typed errors and zero silent fallback swallowing

Model failure modes as explicit, exhaustive typed error enums (never opaque
stringly errors in libraries or core domain layers), and never swallow a
fallible `Result` with `.unwrap_or_default()`, `.unwrap_or(dummy)`, or
`.ok().unwrap_or(...)` to bypass error-handling lints.

- **Why it is good:** Callers can match exhaustively on real failure modes,
  and invalid states fail loudly instead of silently turning a corrupt disk
  load or failed constructor into an empty default value.
- **Important distinction (`Result` vs. `Option`):** Defaulting an `Option`
  when absence is a legitimate domain state (such as an optional CLI flag,
  optional config field, or expected cache miss) is valid — provided the
  `Option` did not come from discarding a `Result` error via `.ok()`.
- **Concrete example:**
  - *Good:* `let snapshot = store.load_snapshot()?;` — corrupt or unreadable
    storage propagates a typed error immediately.
  - *Bad:* `let snapshot = store.load_snapshot().unwrap_or_default();` — a
    corrupt log silently looks like a brand-new empty session and overwrites
    real history.
- **When it is overkill:** Top-level CLI entry points or one-off scripts where
  errors are only rendered to a human and never matched programmatically by a
  caller (still never swallow fallible errors into silent defaults).
- **PR review signal:** `.unwrap_or_default()`, `.unwrap_or(...)`, or `.ok()`
  applied to a fallible `Result` in production code or tests; catch-all opaque
  errors hiding actionable failure variants.

## 10. Narrowest-tool parsing hierarchy

Choose the narrowest proper parsing mechanism for the grammar being parsed:

1. **Structured formats** (code ASTs, JSON, YAML, TOML, CLI arguments, SQL):
   use a real parser library — never parse nested syntax with regular
   expressions or hand-rolled substring loops (document rare `#![no_std]` or
   zero-dependency exceptions explicitly).
2. **Regular token, line, or pattern extraction** (in tooling and verifiers):
   use a lightweight compiled regex (compiled once) with explicit ASCII
   character classes (`[0-9]`, `[A-Za-z0-9_]`), anchored full-match validators
   (`^...$`), and bounded quantifiers (`{min,max}`) instead of fragile
   multi-branch `chars()`/`find()`/`split()` loops.
3. **Trivial predicates or verified runtime parsers:** use simple byte/char
   checks (`starts_with`, `strip_prefix`, `bytes().all`) or verified parsers
   when keeping core runtime crates free of regex dependencies.

- **Why it is good:** Hand-rolled string scanners accumulate off-by-one bugs
  and unreadable state flags, while regexes on nested syntax silently break on
  quoting, comments, or nesting. Picking the right tier keeps parsers concise,
  total, and maintainable.
- **When it is overkill:** Pulling in a heavy parser crate for a fixed two-part
  delimiter split or trivial prefix check where tier 3 is already total and
  obvious.
- **PR review signal:** Regex parsing JSON/YAML/Rust code; multi-branch
  hand-rolled string scanning loops in tooling where a real parser or simple
  anchored regex would be clearer and safer; unanchored or unbounded regexes
  in validators.

## 11. Polling-first external signal plugins and three-tier service tooling

When an orchestration system builds software **and** learns from it in
production — reacting to CI status, VCS/forge lifecycle events (PR opened,
synchronized, reviewed, merged, base moved), and runtime telemetry or
observability signals (Datadog, New Relic, GCP Cloud Logging, AWS CloudWatch
Logs, error trackers, latency/SLO alerts) — decouple workflow logic from every
specific vendor across seven strict seams:

1. **Vendor-neutral canonical signal contract (pure domain):** Define closed,
   provider-agnostic signal families — such as CI events (check/suite lifecycle
   and closed status), forge events (PR, review, comment, and branch-ref
   lifecycle), and telemetry signals (error spikes, latency/perf regressions,
   structured log anomalies, SLO alerts) — inside an explicitly versioned,
   provenance-stamped envelope (`format_version`, `source`, `delivery_id`,
   `canonical_key`, `observed_at`, `raw_payload_digest`, and optional
   `artifact_digest`). Keep raw GitHub, Buildkite, Datadog, New Relic, GCP, or
   AWS DTOs strictly inside outer Anti-Corruption Layer (ACL) adapters.
2. **Hybrid plugin attachment:** Expose an in-process port trait for
   first-party adapters alongside a versioned out-of-process NDJSON plugin wire
   protocol so custom internal CI runners, telemetry sources, or third-party
   services attach without recompiling the orchestrator.
3. **Polling-first consistency; push/webhooks strictly as a latency
   accelerator:** Build durable cursor-based polling with idempotent delivery
   deduplication first as the **authoritative consistency foundation**. Layer
   optional webhooks or push streams on top **solely to reduce latency** —
   enforcing fail-closed cryptographic signature verification and bounded
   payload sizes at ingress, normalizing through the exact same ACL, and
   reconciling via `canonical_key` rather than relying on webhook-only delivery
   UUIDs. Direct push notifications must **never** advance the durable poll
   cursor past unseen intermediate events. If push notifications drop packets,
   disconnect across sleep/restarts, or stop working completely, the system
   must still converge identically through polling; when a cursor expires past
   the provider's retention window or auth/rate limits fail unrecoverably, run
   a deterministic snapshot resync or fail closed (`InDoubt`) rather than
   silently skipping missed signals.
4. **Top-level signal triggers:** Match canonical `(signal_kind, filter)` rules
   to spawn workflows keyed idempotently by `(trigger_id, entity, revision)`
   (for example, launching an adversarial cross-model review when a PR opens,
   or a triage workflow when a production latency alert fires). Ignore
   out-of-order late signals for already-superseded revisions, and make
   stale-revision cancellation an explicit per-trigger policy (cancel
   in-flight code reviews on force-push; keep merge/close or post-deploy
   measurement hooks running).
5. **Mid-workflow native wait steps:** Model waiting for external CI, forge, or
   post-deploy telemetry inside a running workflow as a native suspendable wait
   step (consuming zero LLM inference tokens while suspended), pinned to the
   target entity/revision, resuming with a closed outcome set covering domain
   outcomes plus `TimedOut` and `AdapterError` alongside bounded diagnostic
   context.
6. **Three-tier service-tooling gradient (closed-loop learning ratchet):**
   Equip workflow agents interacting with live services along three graduated
   tiers — always preferring lower-numbered tiers (`Tier 3 → Tier 2 → Tier 1`)
   and graduating repeated investigations toward deterministic tools through
   the same anti-self-grading verification gate used for code: **Tier 1
   (standardized deterministic service tools)** — provider-agnostic,
   read-only-by-default ACL tools fetching normalized data (CI logs, PR diffs,
   structured logs, metrics, traces, deploy markers) with bounded payloads and
   isolated credentials (any write action requires a dedicated, explicitly
   authorized Tier-1 command); **Tier 2 (system-learned workflow tools)** —
   deterministic zero-LLM-token queries, probes, and workflow blocks the system
   discovers and authors around this repository's recurring workflows and
   failure modes, promoted only after historical backtesting and external
   verification, versioned, and retired when superseded; **Tier 3 (guarded
   read-only ad-hoc service API access)** — bounded, strictly read-only,
   credential-scoped ad-hoc query access to underlying service APIs so agents
   can investigate unfamiliar production bugs, measure before/after performance
   improvements, and graduate repeated ad-hoc queries into Tier 2 learned tools
   (and Tier 1 reusable schemas when portable across services).
7. **CI staging artifacts, content-addressed telemetry archive, and fail-closed
   pruning:** Keep CI workflows strictly read-only toward long-term storage
   (never hand untrusted PR runs write credentials for telemetry buckets).
   Instead, emit structured per-test timings (such as nextest JUnit XML) and
   versioned per-step timings (`format_version`, `commit_sha`, `tree_hash`,
   runner metadata, durations, and exit status) into a pre-compressed Zstd
   bundle (`.tar.zst`), uploaded as a short-lived CI staging artifact with
   always-run semantics (such as `if: always()`) and zero double-compression
   (for example `compression-level: 0` in GitHub Actions). On normalized
   `CiEvent::SuiteCompleted`, a trusted external-signal consumer downloads and
   verifies the bundle's SHA-256 content digest, persists it to long-term
   object storage (for example S3 behind an injectable archive port) keyed by
   `by-commit/<commit_sha>/<run_id>/<job>.tar.zst` with a
   `by-tree/<tree_hash>/` alias/index, and **fail-closed prunes** the staging
   artifact via API only after confirmed archive persistence and SHA-256
   content-digest verification against the stored object. Aliasing by
   `tree_hash` deduplicates rebases and speculative merge-queue shifts while
   establishing same-tree runner-variance bands so deterministic analyzers
   separate noisy-neighbor CI jitter from genuine slow-test or step-time
   regressions before queuing bounded fix tasks.

- **Why it is good:** Workflows stay portable across GitHub Actions, Buildkite,
  Datadog, New Relic, GCP/AWS Logs, and custom services; deterministic
  simulation can fuzz duplicate deliveries, out-of-order signals, expired
  cursors, force-pushes, and 100% dropped webhooks in memory; local-first
  workstations work reliably behind NAT without depending on webhooks for
  correctness; and real production feedback closes the loop from incident or
  regression detection through verified fix to post-deploy measurement.
- **Concrete example:**
  - *Good:* A GitHub polling adapter and a Datadog polling adapter map raw
    provider payloads through ACLs into canonical envelopes with durable
    cursors. A PR workflow waits on normalized CI status without knowing
    whether GitHub Actions or Buildkite emitted it; a latency alert triggers a
    Petri-net triage workflow that runs Tier-1 standardized trace fetchers,
    Tier-2 learned hotspot probes, and Tier-3 read-only ad-hoc log queries,
    ships a verified optimization, measures post-deploy p95 improvement, and
    promotes the winning query into a Tier-2 tool. Dropping 100% of webhooks
    still converges identically via polling.
  - *Bad:* Workflow transitions parse raw GitHub Actions `workflow_run` or
    Datadog JSON directly, rely on webhooks with no polling reconciliation
    path, give agents unscoped write-capable production API keys for ad-hoc
    calls, or let agents self-promote unverified scripts without backtesting.
- **When it is overkill:** Single-shot CLI tools or manual scripts that never
  react asynchronously to external signals. Likewise, an async orchestrator
  with a closed first-party adapter set and no third-party or custom-runner
  plugin requirement may use the in-process port trait alone and defer the
  out-of-process NDJSON wire protocol until external plugins are needed.
- **PR review signal:** Core workflow logic importing GitHub Actions,
  Buildkite, Datadog, or cloud-provider DTOs directly; webhook-only ingestion
  with no polling reconciliation or allowing webhooks to advance the poll
  cursor blindly; unverified webhook ingress; PR/signal triggers missing
  `(trigger_id, entity, revision)` idempotency; or unscoped/mutating ad-hoc
  service API access with no read-only boundary or graduation path.
