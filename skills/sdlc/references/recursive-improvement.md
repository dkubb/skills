# Bug-Fix Discipline, Prioritization, and Recursive Improvement

Concrete techniques for deciding what to work on next, fixing bugs so entire
failure classes vanish, and evolving an engineering system from real execution
evidence without self-grading or process bloat.

## 1. Prevention-first prioritization hierarchy

Stabilize and harden existing foundations before extending the system with new
features. Prioritize ready work in this order:

1. **Active user-facing regressions, security or secret leaks, and data-loss or
   corruption bugs.**
2. **Feedback-loop tightening** — cheap compile-time checks, structural
   verifiers, and I/O seams first, then interleaved subsystem simulation tracks
   alongside Tier-3 hardening so each cross-checks the other.
3. **Representation and proof hardening** — tighter domain bounds, closed
   lifecycle enums, typestates, and formal invariants that eliminate whole
   classes of impossible states.
4. **Remaining confirmed bugs on current functionality** — defects not already
   eliminated by representation hardening.
5. **Refactoring and cleanup** — behavior-preserving structural improvements
   under an unchanged test oracle.
6. **New features and system extensions.**

When dependencies, severity, blocking impact, and risk are equal within a tier,
break ties using the canonical `atomic-changes` transformation-priority verb
order: `Remove`, `Fix`, `Move`, `Rename`, `Refactor`, `Change`, `Add`,
`Upgrade`, `Downgrade`.

### Strict bug definition, current-featureset-first discipline, and user-intent gate

Bug hunting, reviews, and dogfooding must never silently expand product scope:

1. **Bug vs. Missing Feature:** A **bug** (`Fix`, Tier 1 or Tier 4) is an
   **existing** feature that fails to work as intended. Every bug filing must
   cite the existing feature and the violated contract, living spec, formal
   invariant, or ratified intent. If a capability was never proposed or
   promised, its absence is **not** a bug — never file it as a bug task or let
   it jump ahead of real defects and hardening.
2. **Resist generic-system stereotypes:** Do not classify a deliberate
   architectural boundary as a bug merely because conventional systems of a
   similar category behave differently (for example, declarative workflow or
   state-machine engines intentionally disallow ad-hoc imperative shortcuts).
   Judge behavior strictly against the project's own architecture, specs, and
   ratified user intent.
3. **Current-featureset-first for end-to-end workflows:** When an end-to-end
   process hits friction or a gap, push hard to make it work cleanly with the
   **current featureset** (composition, configuration, existing flags, or
   fixing a real defect in an existing feature) before proposing any new
   feature.
4. **Concrete-use-case and explicit user-intent gate (no speculative
   features):** Never add a feature speculatively. Wait to add a new feature
   until a concrete use case genuinely blocks something the user intends to do
   and cannot be satisfied by the current featureset. Classify it honestly as a
   **Tier 6 feature proposal** (`Add`, never disguised as a bug) and require
   explicit alignment with user intent before adding it to the tracker or
   implementing it.

- **Why it is good:** Adding features on top of loose representations and slow
  feedback loops multiplies future defects, and misfiling unproposed ideas as
  "bugs" causes autonomous hunters and workers to drift away from the owner's
  architecture and inflate maintenance surface without authorization. Tightening
  the feedback loop and shrinking the state space first makes every authorized
  feature cheaper and safer.

### Four-signal defect-convergence model (frequency, severity, shift-left, and check strength)

A falling bug count only proves the system is getting stronger when all **four
convergence signals** move in the right direction together:

1. **Frequency trending down (feature-throttling rule):** Track the rate of
   newly discovered bugs across recent work. When bug discovery accelerates,
   **de-emphasize Tier 6 new features** and focus on debugging, representation
   hardening, and stabilizing existing features without expanding scope until
   the discovery rate stabilizes and falls.
2. **Severity (`S0`–`S3`) trending down:** Classify every confirmed bug on an
   explicit four-level severity scale so high-impact failures are never
   averaged together with cosmetic defects:
   `S0` (Critical: data loss, silent corruption, secret or credential leak,
   security boundary bypass, or silent gate false-pass),
   `S1` (High: broken core workflow, hang, deadlock, crash, or unworkaroundable
   contract defect on an existing feature),
   `S2` (Medium: edge-case contract defect with a practical workaround or
   bounded blast radius), and
   `S3` (Low: minor diagnostic, ergonomic, or cosmetic defect on an existing
   feature).
3. **Catch stage and fix stage trending left (record every catch, not only
   post-merge):** A task tracker that records mostly post-merge bugs hides
   pre-merge catches and distorts trend analysis. Track **every** confirmed
   defect caught during development, verification, review, CI, or after merge
   with four structured fields (kept internally in session/handoff telemetry
   until persisted in a telemetry database):
   `severity` (`S0 | S1 | S2 | S3`),
   `caught_at` (`compile_or_proof | pre_commit | pre_push | pr_review | ci | post_merge`),
   `fixed_at` (`pre_commit | pre_push | pr_review | ci | post_merge`), and
   `shift_left_candidate` (the concrete earlier rung, check, or test that could
   have caught the defect sooner, or `none` if already caught at the leftmost
   practical stage). Use this record actively inside each session to bias
   toward fewer bugs, lower severity, and earlier catches (shifting from
   `post_merge` and `pr_review` leftward to `pre_push`, `pre_commit`, and
   `compile_or_proof`).
4. **Verified check strength trending up (non-decreasing coverage +
   planted-defect canaries):** Falling bug counts are meaningless if test
   suites or gates quietly weaken. Keep deterministic unit, property, and DST
   coverage non-decreasing (never relaxing floors or silently hiding uncovered
   code) and **test the checks themselves with planted-defect canaries /
   negative controls** — in both simulation harnesses and build/coverage/CI
   gates — to prove checks detect real injected defects rather than silently
   reporting green on partial scope.

- **Why it is good:** Tracking frequency alone rewards weaker checks; tracking
  post-merge bugs alone hides how well pre-merge gates shift defects left; and
  counting checks without planted-defect canaries misses silent gate blind
  spots (such as a coverage gate reporting 100% while inspecting only part of a
  file or crate).
- **Concrete example:**
  - *Good:* A pre-commit coverage run catches an uncovered error branch
    (`S2`, `caught_at: pre_commit`, `fixed_at: pre_commit`,
    `shift_left_candidate: none`), while a PR review catches a TOCTOU race
    (`S1`, `caught_at: pr_review`, `fixed_at: pr_review`,
    `shift_left_candidate: single-command state read + unit race test`). Both
    are logged in the handoff, and a planted-defect canary verifies the CI
    preflight script fails when a bad commit subject is injected.
  - *Bad:* Celebrates zero new bugs in the task tracker after a week in which
    coverage was measured on only half the files and four pre-merge review bugs
    were silently patched without logging where they were caught or what could
    have caught them before commit.
- **PR review signal:** Adding Tier 6 features while confirmed `S0`/`S1` bug
  discovery is climbing; filing a confirmed bug without an `S0`–`S3` severity;
  claiming a gate protects a boundary without a negative-control or
  planted-defect test proving it fails when broken.

### Weakness ledger (fault-witness burn-down queue) and parallel fast-canary

Whenever a bug is found or CI fails, write the smallest executable witness that
exposes that exact failure as soon as possible. Together, active witnesses form
a **weakness ledger** — an explicit, continuously burned-down inventory of
known unprevented weaknesses in the system.

- **Five witness shapes:**
  1. **Characterization witness:** Pins current observable behavior until
     backfilled into permanent unit, property, or integration coverage.
  2. **Should-fail-but-passes / expected-failure contract:** Proves an invalid
     input, weakened invariant, or missing guard currently slips through
     (explicitly expected to fail until fixed).
  3. **Should-pass-but-fails regression witness:** Reproduces a broken contract
     that must pass.
  4. **Lint or forbidden-match witness:** A static lint that must pass or a
     structural pattern match that must be rejected.
  5. **Deterministic timing or interleaving witness:** Executes a currently
     possible bad schedule or race as a failing test until types and formal
     proofs make that interleaving unrepresentable.
- **Temporal locality and parallel fast-fail execution:** Anything that failed
  before is more likely to fail again. Bake recurring failure witnesses
  directly into the **foundation check** and early CI so they fail in seconds
  rather than after a full build:
  - Run zero-build or sub-10s witnesses (lints, forbidden matches, structural
    verifiers) in the CI preflight gate and local foundation check before heavy
    jobs start.
  - Run compiled fault-witness tests either before heavy CI or — preferably —
    in a **parallel fast-canary job** alongside longer CI and coverage jobs
    wired to **fail-fast cancellation**, preserving full fan-out speed on green
    runs while aborting slow builds within seconds when a known-recent failure
    class recurs.
- **Continuous burn-down and strict retirement rule:** Treat the active witness
  set as a burn-down queue whose size trends toward zero. **Never remove a
  witness solely because a one-off patch made it pass.** Retire a ledger entry
  only when an **automated prevention mechanism eliminates that entire class of
  problem** (types and formal proofs making the invalid state or timing
  impossible, or a permanent compiler lint, structural verifier, or full-suite
  invariant).
- **Why it is good:** Every escaped defect immediately makes the next feedback
  loop faster and turns vague "known issues" into an executable ledger that
  cannot silently rot or disappear until structurally prevented.
- **PR review signal:** Closing a bug or CI failure without adding a fast
  executable witness; deleting a characterization, expected-failure, or
  timing witness before an automated type, proof, lint, or permanent test
  prevents the entire failure class.

## 2. Bug-fix shift-left gate and async bug-to-class fan-out

Apply the unified five-rung shift-left ladder
(`Types → Proofs → Lints → Tests → Prose`, see
[`verification-and-testing.md`](./verification-and-testing.md) §1) universally:
gate both initial bug fixes and every Stage 2 review finding before patching
(see Section 8 for Stage 2 finding-to-ladder rules). Before writing code for
any bug fix, first confirm the report satisfies §1's **strict bug definition**
(an existing feature failing an established contract, spec, invariant, or
ratified intent — not an unproposed feature disguised as a bug). Then answer
two explicit questions:

1. **Shift-left question:** *Which leftmost practical rung makes this bug
   unrepresentable (Types or Proofs) or prevents recurrence workspace-wide and
   verifies behavior reliably (Lints for clean structural/API-misuse patterns,
   Tests for semantic runtime behavior, and Prose only for residual judgment
   that cannot yet be mechanized)?*
2. **Twins question:** *What twin stores, readers, parsers, serializers, or
   callers share the same invariant and could harbor sibling instances of the
   same bug class?*

Split sibling remediation cleanly across a **synchronous** and an
**asynchronous** boundary so foreground progress never stalls while whole
defect classes still get closed:

1. **Synchronous instance fix (foreground commit):** Prefer the **2-commit
   characterization-to-fix sequence**
   ([`verification-and-testing.md`](./verification-and-testing.md) §8): Commit 1
   adds passing characterization test(s) in their final test locations pinning
   exact pre-fix behavior `A` (all gates green), and Commit 2 applies the
   representation tightening (or structural fix) while flipping Commit 1's
   assertions from `A -> B` in the same diff. Mechanically prove
   `old_code + new_test => FAIL` by overlaying Commit 2's flipped tests onto
   Commit 1's pre-fix production code in an ephemeral checkout, and record
   introducing commit SHAs in commit or tracking metadata rather than building
   ancient merge rails. Update every compiler-enforced caller and any obvious
   same-file or same-module twin in the fix commit, with isolated
   per-public-function 4-axis coverage (unit suite alone and property suite
   alone) and 0-survivor mutation checking on `publishable` commits.
2. **Asynchronous bug-to-class fan-out (non-blocking task):** Immediately
   register a decoupled sibling-sweep task in the task tracker for **every
   confirmed production bug**, under the default presumption that siblings
   exist elsewhere in the codebase until disproven.
3. **Structural sweep and fast-disprove exit:** A parallel worker claims the
   sweep task, writes a disposable structural probe (such as `ast-grep`)
   targeting the underlying mechanism or boundary seam, backtests it at
   `<fix-commit>~1` (see Section 3) to prove it catches the original defect,
   and scans the repository.
4. **Fast-disprove exit (`<5 min`) or sibling remediation:** If the backtested
   structural query finds zero remaining matches within ~5 minutes, close the
   sweep task cleanly with the query and `<fix-commit>~1` witness recorded as
   evidence. Otherwise, build minimal reproducers for confirmed siblings, fix
   them in clean atomic commits (or queue per-sibling tasks), and pass
   diff-scoped isolated per-public-function 100% 4-axis coverage (unit suite
   alone and applicable property suite alone, zero incidental coverage) and
   0-survivor mutation testing before closing any `publishable` sweep task.

- **Why it is good:** Tightening the type eliminates the defect class for
  direct callers at compile time, while decoupling the repo-wide structural
  sweep into an async lane catches cross-module siblings without stalling
  foreground flow.
- **Concrete example:**
  - *Good:* A budget check fails when a zero-limit config slips past validation
    and causes a flood. Replace `limit: u32` with `MaxConcurrentRuns`
    (`NonZeroU16`), fix the parser and immediate same-module twin loader in the
    same atomic commit, and queue an async sibling-sweep task that probes the
    rest of the workspace for other raw `u32` concurrency limits.
  - *Bad:* Add `if limit == 0 { return Ok(()); }` inside one scheduler loop
    while leaving `limit: u32` in the struct, ignoring sibling loaders, and
    never checking whether other limits share the same bug class.
- **When it is overkill:** Pure cosmetic typos or test-only fixes that do not
  reflect a production defect class.
- **PR review signal:** A bug-fix PR that adds a defensive `if` guard deep
  inside a consumer while leaving the loose primitive type untouched, or closes
  a confirmed production bug with neither a twin audit nor a queued sibling
  sweep.

## 3. Historical worktree backtesting at `<fix-commit>~1`

After fixing an escaped bug, ask what earlier detection technique (property
generator shape, DST fault/oracle, formal invariant, compiler lint, AST rule,
or structural verifier) could have caught that failure class before it shipped
— then **test that hypothesis empirically** instead of trusting hindsight:

1. Create a temporary detached worktree at the commit immediately prior to the
   fix (`git worktree add --detach <tmp-wt> <fix-commit>~1`), before the new
   regression test and fix existed.
2. Apply **only** the candidate earlier-detection technique inside `<tmp-wt>`
   and run it against the historical defective state.
3. Record the exact observed failure witness (or negative result) and remove
   the temporary worktree.
4. Promote the technique only if it catches the historical defect cleanly
   without contrived hindsight. If it fails to catch the bug, refine or discard
   the hypothesis rather than adding ceremonial checks.

- **Why it is good:** Most post-mortem "we should add a lint/check for this"
  proposals never get tested against the bug they claim to prevent. Empirical
  backtesting proves causal detection power before you pay the permanent
  maintenance cost of a new gate.

## 4. Recorded preferences with constraint provenance

Capture recurring engineering judgments in a durable project preferences file
rather than leaving them buried in chat threads or PR comments. Give every
ratified preference, custom verifier check, and shrinking allowlist explicit
**constraint provenance**:

- **Name and rule** — concise, unambiguous statement.
- **Work Stratum (`stratum`)** — `L4 Governance`,
  `L3 Architecture and Boundaries`, `L2 Contracts and Data Models`, or
  `L1 Concrete Execution and Triage`.
- **Origin (`origin_task`)** — motivating task, incident, or commit.
- **Distinction and expected outcome** — what defect or bad pattern it prevents
  or what property it preserves.
- **Enforcement owner and status** — aligned with the five-rung ladder
  (`type`, `proof`, `linter`/`verifier`/`ast-grep`, `test`, or `prose/rubric`),
  explicitly tagged `active` or `planned (<TASK-ID>)`.
- **Revisit condition (`Revisit when:`)** — concrete evidence or changed
  condition that justifies revising or retiring the rule.

- **Why it is good:** Rules without provenance fossilize into cargo cult after
  the original limitation disappears. Recording `origin_task` and `Revisit when:`
  lets future humans and agents safely retire rules whose assumptions no longer
  hold.
- **Convention-preserving refactor gate:** Whenever a refactoring establishes a
  reusable library, tooling, or structural convention (for example, moving from
  hand-rolled string scanners to a structured parser or compiled regex), record
  it with provenance or a mechanical check before closing the task so fresh
  agents do not regress to the replaced pattern.
- **Work Strata (`L4`–`L1`), stratified context loading, and the full
  preferences prose union:** Classify every preference and rubric into one of
  four Work Strata so fresh workers load only their active stratum (plus one
  adjacent stratum when crossing a boundary) and always-on compact hard
  constraints (authority order, handoff schema, and non-negotiable safety or
  verification bans) instead of reading the entire SOP wholesale:
  1. **`L4` Governance:** Planning, prioritization, merge topology, and SDLC
     evolution.
  2. **`L3` Architecture and Boundaries:** Layering, ports, tooling baseline,
     and supply-chain boundaries.
  3. **`L2` Contracts and Data Models:** Domain types, behavioral specs,
     formal proofs, glossary terms, and oracle contracts.
  4. **`L1` Concrete Execution and Triage:** Local code hygiene, test suites,
     lint hygiene, and implementation mechanics.

  Keep a single human-readable **preferences prose union**
  (`Deterministic Tools ∪ Residual Prose`) generated from tool descriptors plus
  residual prose entries. Once a preference is 100% mechanically enforced with
  readable prose metadata inside its enforcing tool, graduate it out of
  residual prose to shrink worker context while auditing the complete union
  periodically for contradictions and value trade-offs.

## 5. Moving rules leftward along the unified ladder (probe-first flag-and-fix ratchet)

Both bug prevention and preference graduation follow the **same** unified
five-rung shift-left ladder (`Types → Proofs → Lints → Tests → Prose`).
Whenever a preference, bug class, or review correction recurs, move it leftward
to the strongest practical rung that earns its cost:

1. **Types** — compiler-enforced domain types, closed sets, module visibility,
   and typestates (strongest; zero extra scanner maintenance).
2. **Proofs** — local formal proofs discharging universal semantic invariants
   over values, arithmetic, and state transitions.
3. **Lints** — built-in compiler/ecosystem lints (preferring safe opt-in
   auto-fix) and lightweight native AST verifiers for clean structural,
   architectural, or API-misuse patterns (skipping Proofs when the rule is
   structural rather than a value proof; never duplicating compiler visibility
   with brittle AST heuristics).
4. **Tests** — isolated unit tests, property tests, mutation checks, and DST
   oracles verifying semantic runtime behavior and incubating new invariants to
   graduate leftward.
5. **Prose** — recorded preferences, skills, rubrics, and review checklists.
   Prose is impossible to mechanize completely at the limit, yet keeping it on
   the ladder makes the boundary explicit: it nudges humans and agents in the
   right direction until a leftward rung can own the rule (at which point
   graduate it out of residual prose).

### Adopt immediately ("as-if" the tool exists), then automate from dogfood friction

The moment a sound engineering practice is identified, start practicing it
immediately at the Prose or manual rung **as if its supporting automation
already existed**. Never wait for a script, lint, or workflow tool to be built
before gaining the benefit of a better habit.

1. **Practice first at the Prose/manual rung:** Apply the discipline right away
   on live pull requests using existing manual steps and clear checklists.
   Preserve Gate Honesty while doing so: practice the habit manually while
   marking any unbuilt supporting automation explicitly as `planned` rather
   than documenting it as active.
2. **Refine the real specification from dogfood friction:** Observe where
   manual execution breaks down, creates friction, or exposes edge cases across
   real PRs. Let that lived evidence sharpen the tool's true contract before
   writing automation.
3. **Shift leftward once validated:** Promote the battle-tested practice
   leftward into deterministic tools, lints, proofs, or types so the check
   becomes effortless and impossible to forget.

- **Why it is good:** Practicing immediately delivers engineering gains from
  day one and prevents building speculative automation around untested
  assumptions. Dogfooding across live PRs reveals the minimal mechanism that
  actually earns its maintenance cost.
- **PR review signal:** Deferring an agreed engineering discipline "until the
  automation exists", or building custom workflow tooling before exercising the
  practice manually across real PRs.

### Probe-first flag-and-fix promotion pipeline

Do not invest upfront engineering effort building a permanent custom AST
scanner only to discover a pattern never recurs, and do not leave recurring
mechanical fixes for humans or LLMs to retype by hand. Promote patterns along
four explicit stages:

| Stage | Artifact | Behavior | When to choose |
| --- | --- | --- | --- |
| **Stage 0: Disposable Probe** | One-off `ast-grep` structural query | Tests `<fix-commit>~1` catch power and checks whether real siblings exist across the repo. | Always run first during a sibling sweep before writing native AST verifier code (such as a Rust `syn` check). |
| **Tier 1: Durable Flag** | Built-in linter, native AST verifier, or `ast-grep` rule (in stacks adopting it as a CI linter) | Deterministically detects and blocks recurrence in lint/CI without mutating working trees. | Minimum permanent floor once a probe proves recurrence or high risk, and the fix requires context-sensitive judgment. |
| **Tier 2: Flag + Opt-in Auto-Fix** | Deterministic rewrite (`--fix` / autofix command) paired with Tier 1 blocking check | Lint/CI runs check-only; developers and fixup lanes invoke the opt-in autofix command first before LLM edits and verify the diff through normal gates. | Preferred whenever a semantics-preserving, syntax-safe rewrite exists. |
| **Tier 3: Make Unrepresentable / Prove** | Tighter type, closed enum/typestate, direct parser, or formal proof | Eliminates the bad state at compile/verify time and **retires** superseded Tier 1/2 rules via `Revisit when:`. | Triggered immediately on clear type wins or by Section 6 (Cluster Escalation). |

- **Staged adoption and auto-fix safety contract:**
  1. **Probe and backtest:** Prove the pattern hits the defect at
     `<fix-commit>~1` and check false positives in **advisory** mode across the
     codebase before investing in permanent verifier code.
  2. **Mandatory auto-fix safety proof (Tier 2):** Before shipping any auto-fix
     rewrite template, apply it to `<fix-commit>~1` (or a synthetic defective
     fixture) and verify that the rewritten code compiles cleanly, passes
     lints, and passes the regression test. Never wire silently mutating
     auto-fixes into CI or pre-commit hooks.
  3. **Clean baseline:** Fix existing violations or record an explicit finite
     allowlist (never a silent blanket bypass).
  4. **Atomic promotion commit:** Enable the durable check or auto-fix as
     **blocking** in its own atomic tooling commit with full constraint
     provenance (`origin_task`, `enforcement_owner`, `Revisit when:`), separate
     from product feature or bug-fix commits.
- **When it is overkill:** One-off defects whose async `<5 min` structural
  probe from Section 2 returns zero siblings and carries low recurrence risk
  (stop after closing the sweep task with zero-hit evidence), or rules whose
  fix depends on non-local semantic judgment (stay at Tier 1 Flag instead of
  adding a brittle auto-fix).
- **PR review signal:** Building a permanent custom AST checker with no probe
  evidence; shipping an auto-fix without a `<fix-commit>~1` compile-and-test
  safety witness; silently mutating files inside CI or check-only commands.
- **Suppression hygiene:** Prefer compiler-checked expected-suppression
  attributes with explicit reasons (such as Rust
  `#[expect(..., reason = "...")]`) over bare `#[allow(...)]` so stale
  suppressions fail automatically once fixed. Distinguish permanent
  **applicability exceptions** (kept beside the code with rationale) from
  temporary **quarantines** (explicit deadline that mechanically restores hard
  failure).

## 6. Cluster-triggered architecture and proof escalation (circuit breaker)

Track sibling and recurrence counts per bug class. Stop playing whack-a-mole
with point patches or brittle lint exclusions as soon as **any** of the
following multi-signal thresholds triggers:

1. **`>= 2` confirmed siblings** discovered for the same bug class, OR
2. **Recurrence across `>= 2` review rounds** in the same bug class or helper,
   OR
3. **A lint or verifier rule accumulating `>= 2` ad-hoc exclusion or
   suppression clauses.**

When the circuit breaker trips, spawn a dedicated **Architecture / Proof
Escalation** task that explicitly evaluates three questions before writing
another point fix:

1. **Representation redesign:** Can a tighter representation (closed enum or
   typestate, state-space minimization, single authoritative parser) make the
   entire failure class unrepresentable?
2. **Formal discharge:** Can a local formal proof discharge the invariant
   universally across the input domain?
3. **Hardened residual surface:** For any runtime surface that genuinely must
   remain, lock it down with a durable flag/auto-fix check plus diff-scoped
   isolated per-public-function 100% 4-axis coverage (unit suite alone and
   applicable property suite alone) and 0-survivor mutation testing before
   closing the escalation task.

- **Retirement and coincidence exit:** When the structural upgrade lands,
  **retire** superseded Tier 1/2 lint rules and defensive runtime checks whose
  `Revisit when:` condition is now satisfied. If the flagged occurrences turn
  out to be genuinely unrelated coincidences with no structural simplification,
  close the escalation task with an explicit recorded rationale rather than
  inventing a speculative abstraction.
- **Why it is good:** Check-style point patches frequently breed secondary bugs
  and exponential edge-case combinations. Escalating as soon as a bug class
  crosses the `>= 2` threshold forces a small, clean representation change
  before technical debt compounds.
- **Concrete example:**
  - *Good:* Two review rounds expose lookahead bugs inside a 4-boolean parser
    state struct (`16` representable states, `11` illegal). Escalate and
    replace the booleans with a 5-variant closed `BarPhase` enum plus a forward
    scanner, deleting the dead defensive branches exposed by 4-axis coverage.
  - *Bad:* Add a fifth boolean flag and a third `if !special_case` guard while
    adding two more `#[expect]` exclusions to keep the linter quiet.
- **PR review signal:** A third consecutive point-patch commit touching the
  same parser or state-machine helper without a representation redesign or
  recorded coincidence rationale.

## 7. Verify every artifact class (zero unowned invariants)

Apply the same verification discipline to non-code artifacts — specs,
glossaries, skills, docs, CI workflows, and configs — as to production code.
Whenever adding or modifying an artifact class, ask: *"How do we verify this
deterministically?"*

- **Zero unowned invariants:** Every important structural rule belongs in
  either:
  1. A **fast deterministic verifier** (link integrity, frontmatter schema,
     index parity, glossary uniqueness and scope checks, `@TAG` test bindings,
     documented command parity, crate/port manifest sync, CI action lockfiles),
     OR
  2. An explicitly documented **pre-context** (loaded before execution) and/or
     **post-context** (checked during diff review or `read-back`) review rule
     with its `Revisit when:` condition.
- **Verifier honesty:** Name every automated check after the exact scope it
  actually inspects. Never label a substring scan an "AST check" or a
  file-existence check a "manifest audit."
- **Current-state documentation (docs describe `now`; Git holds history):**
  Operationalizes `daas`'s *Preservation is separate from exposure* principle
  for checked-in prose on `main`. Every checked-in narrative or specification
  document on `main` (`README.md`, architecture/verification docs, living
  specs, preferences, skills) must describe **only the current state today**
  (temporary exploratory notes belong on `provisional` branches or scratch
  artifacts, not on `main`).
  - **Planned state belongs in one place:** Track planned or future work
    exclusively in the repository's single authoritative task tracker, never
    duplicated across prose docs as "future phases" or open audit backlogs.
  - **No ADRs or historical snapshots on `main`:** Do not commit append-only
    ADR directories (`docs/adr/`), dated audit snapshots, or resolved
    feature-request or migration logs into `main`. Git history (commits,
    diffs, tags, PR records) and task-tracker decision entries preserve how
    the system evolved. Short provenance tags (`origin_task`, `Revisit when:`)
    on live rules and active N-1→N upgrade guides for currently supported
    compatibility windows are current-state facts, not historical snapshots.
  - **Delete on resolution:** When a legacy audit, migration note, or
    upstream-request tracker is resolved or replaced by a live mechanical
    check, **delete the document** (and any historical-snapshot allowlist
    shielding its broken links) rather than keeping it with a "Historical
    snapshot" disclaimer banner. Distill any still-active invariants into live
    specs, preferences, types, or deterministic verifiers first.
  - **Enforcement boundary:** Enforce `now`-only prose through PR review and
    deletion of historical-snapshot allowlists — do not build brittle regex
    linters that reject dates or past-tense verbs in normal technical prose.
  - *Why it is good:* Humans and especially LLM agents read working-tree
    documents on `main` as authoritative present truth. Keeping historical
    snapshots or superseded ADRs on `main` poisons retrieval and causes wrong
    or suboptimal decisions — while adding maintenance drag to keep dead
    references allowlisted.
  - *Concrete example:*
    - *Good:* Delete a dated `docs/primitive-audit.md` once its blocking static
      verifier replaces it, and delete `docs/upstream-requests.md` once every
      request ships upstream; record live guarantees in current architecture or
      verification docs and rely on `git log` for archaeology.
    - *Bad:* Retain `docs/primitive-audit.md` behind a `> Historical snapshot`
      banner and add a `HISTORICAL_SNAPSHOT_ALLOWLIST` entry in the
      doc-reference checker so its stale paths stop breaking CI, or keep
      `docs/adr/0012-old-queue.md` on `main` after replacing the queue.
  - *When it is overkill / explicit exceptions:* (1) Public release notes
    (`CHANGELOG.md`) for versioned releases consumed by external users; (2)
    dedicated knowledge or evidence-archive repositories (or explicitly
    isolated raw-archive directories clearly excluded from active working
    context when ratified by the owner); and (3) machine-validated ledgers
    consumed by active repository tooling (such as commit-trailer task-ID
    registries), kept clearly distinct from narrative prose.
  - *PR review signal:* Adding a new ADR directory, adding a "Historical
    snapshot" or "Historical context" disclaimer banner to a stale prose doc
    instead of updating or deleting it, or leaving a resolved audit or request
    file checked into `docs/`.

## 8. Anti-self-grading, dual-adversarial convergence, and recursive ratcheting

Treat the SDLC itself as an engineered system that must earn its context and
maintenance cost:

- **Operationalized SDLC as a recursive flywheel:** When a harness externalizes
  and runs its own SDLC, every workflow step, verifier, or learned service tool
  graduated from prose into deterministic machinery improves the quality,
  speed, and scope of the system that builds and measures the next iteration.
  Keep this flywheel strictly bounded by external witnesses, historical
  backtesting, and owner ratification of policy or goal changes so increased
  autonomy compounds real engineering quality rather than drift.
- **Product vs. policy separation:** Keep product commits strictly separate
  from SDLC, SOP, skill, or gate commits. A worker executing a product task
  never self-approves a policy change, lint relaxation, or narrowed acceptance
  criterion; an external witness (the owner or independent reviewer) ratifies
  policy changes.
- **Pre-finalization adversarial cross-model review (all non-trivial
  `publishable` PRs):** Require independent second and third opinions **before
  finalizing or merging** every non-trivial `publishable` PR — not merely as
  optional trailing background review after moving on. Keep every reviewer
  strictly read-only on the target checkout and branch (any scratch reproducer
  runs in an isolated temporary directory, never modifying the reviewed
  checkout), revision-pinned to `<base>..<head>`, always pairing the **other
  two model families** relative to the PR author (for example, when Model
  Family A writes the change, Families B and C review it). Prefer **focused
  single-skill review passes** (parallel fork for independent lenses such as
  code/design `code-review` + `daas`, behavioral/formal specs `.feature`
  reverse spec-completeness + proofs, and scope/preferences compliance,
  followed sequentially by `git-review` + `atomic-changes` only once code
  converges) rather than loading every rubric into one diluted prompt. On every
  non-refactor behavior change or bug fix, the spec lens explicitly runs the
  **reverse spec-completeness / reconstructability check**
  ([`verification-and-testing.md`](verification-and-testing.md) §6): verify
  that any new or sharpened observable boundary distinction is captured in
  living behavioral specs and glossary rather than trapped only in `src/` or
  implementation tests. Follow a clean **four-stage convergence sequence** on
  unshared branches:
  1. **Iterate to final code state (`rti --fast`):** Keep the unshared branch
     in `[WIP]`/`fixup!` checkpoints checked with fast dev gates and test-only
     `rti --fast` (so intermediate states do not break unit or property tests,
     without burning full coverage/mutation cycles or carving atomic commits
     prematurely).
  2. **Focused code/spec/scope review + parallel independent checks ("other two"
     model families):** Run every Stage 2 review through the **Universal
     Finding-to-Ladder Gate** below so review findings eliminate whole failure
     classes rather than accumulating point patches. Start every independent
     check (`rti --coverage` without
     `--mutate`, end-to-end probes, DST seed windows) as soon as its input
     commit exists, **in parallel** with the focused single-skill read-only LLM
     review lenses on the exact same pinned revision — local machine load is no
     reason to hold independent signal back. Scope Stage 2 `rti --coverage` as
     one range pass across all unverified commits under review
     (`<last-verified>..<reviewed-head>`, rather than re-checking intermediate
     `[WIP]`/`fixup!` commits one by one or re-running commits whose exact SHA
     already passed). Run `rti --coverage` in the active worktree while waiting
     for reviewers so it reuses the warm build cache, and avoid editing files
     until it finishes (editing mid-run triggers a `superseded` exit `2`; only
     use a separate pinned checkout when you specifically want to edit
     concurrently and accept the extra cold-build cost). Fold both results into the same `fixup!` round in strict
     order — **fix review findings first, then close only the coverage gaps
     that still exist afterward** (a review finding often deletes or rewrites
     the uncovered code). Treat exit `1` as real coverage gaps and exit `2`
     (`incomplete` or `superseded`) as non-pass: retry it, or measure unit and
     property suites separately with the language coverage tool (such as
     `cargo llvm-cov`) and record the substitute explicitly in evidence
     (measuring skipped standalone packages the same way). Re-run affected
     lenses and coverage on the new commit after any fix — an old result never
     counts for changed code. **Clean-prefix peel-off (`progressive-refinement`):**
     when reviewers report findings only in trailing commits and an earlier
     atomic prefix has zero findings, is independently shippable (passes its
     own Stage 4 gates and CI without the trailing commits), and stays
     unchanged during the split, peel that clean prefix off into its own PR and
     land it immediately **without re-reviewing it** while iterating on the
     smaller remaining tail (if splitting requires non-trivial edits inside the
     prefix, re-verify the affected lenses on those edits first).
  3. **History shaping (`atomic-changes` + `git-review`):** Immediately before
     publishing, carve the converged tree into canonical atomic commits,
     assert `PRE_TREE == POST_TREE`, and run the focused `git-review` +
     `atomic-changes` pass.
  4. **Full per-commit RTI (`--coverage --mutate`) + `HEAD` gates:** Only
     *after* `atomic-changes` and `git-review` pass, run intensive per-commit
     coverage and 0-survivor mutation checking on every commit in the PR range
     whose exact SHA has not already been verified to pass (skipping already-
     verified untouched commits), followed by full bounded `HEAD` gates before
     pushing and merging.

  Scale reviewer effort and convergence depth by criticality:
  - **Everyday substantive `publishable` PRs (standard tier):** Run
    everyday-tier reviewers from the **other two model families** in parallel
    across focused single-skill lenses before finalizing. Fix confirmed
    findings prior to merge (recording explicit rationale for any rejected
    finding and re-verifying the fix with the reporting reviewer, plus
    capturing out-of-scope confirmed bugs in the durable task tracker).
    Trailing background reviews can still run during fast foreground
    `trailblazer` iteration, but do not replace the pre-finalization pass.
  - **High-criticality `publishable` surfaces (high-risk / frontier tier —
    dual-adversarial convergence):** For **parsers, proc-macros, TCB/kernel
    seams, concurrency and state machines, persistence/wire formats, and
    security/trust boundaries**, escalate reviewers from the **other two model
    families** to high-effort / frontier-tier models and run an asymmetric
    two-method convergence loop:
    1. **Adversary A (Generative / Empirical Oracle — fresh frontier external
       model):** Builds scratch differential fuzzers, AST/model-erasing
       oracles, cross-product probes, and asymptotic scaling benchmarks in an
       isolated temp directory against the reference implementation or spec,
       reporting only verified concrete reproducers alongside rubric findings.
    2. **Adversary B (Analytical / Grammar & Sibling Auditor — fresh frontier
       reviewer from the second non-author family):** Audits line-by-line
       against the formal grammar or spec, checks state-space invariants and
       termination monotonicity, sweeps sibling files, and verifies
       `code-review`, `daas`, and repository preference hygiene (with
       `git-review` + `atomic-changes` audited in Stage 3 once code converges).
    3. **Identical-tree `CLEAN` stopping rule and strict phase separation:**
       Fix every agreed finding on the unshared branch by accumulating `fixup!`
       commits while intermediate rounds stay on fast gates + `rti --fast`.
       **Do not mix commit-stack splitting, reordering, or history rewriting
       into intermediate review rounds** — during intermediate `fixup!` rounds,
       reviewers evaluate tree correctness and rubric hygiene on the combined
       diff (deferring `fixup!` squash, commit-granularity audits, and full
       per-commit `rti --coverage --mutate` until Stages 3–4). Exit code review
       **only** when both Adversary A and Adversary B (run consecutively or in
       parallel on the **exact same unchanged tree**) return `VERDICT: CLEAN`.
       Any code edit resets both verdicts.
    4. **Dual circuit breaker and upfront convergence hygiene:** Target
       `<= 1,000` LOC of production changes per PR as a soft vertical-slice
       budget so reviews converge in 1–2 rounds instead of compounding across
       multi-feature diffs; never duplicate an existing domain or graph oracle
       (extend the authoritative engine directly); and run an upfront domain
       edge-case pre-flight checklist before coding on OS, filesystem, Git, or
       trust-boundary surfaces (case-folding, symlinks/hard-links, non-UTF-8
       paths, cross-platform locking/fsync, ignored/untracked guards, and
       explicit bare-repo config). During review, (a) if the same bug class or
       helper recurs across `>= 2` rounds, trip Section 6 (*Cluster-triggered
       architecture and proof escalation*) immediately (stop patching and
       redesign); (b) enforce a **hard operator escalation pause at 6 total
       rounds** without convergence so the owner decides whether to redesign or
       authorize additional rounds rather than grinding indefinitely.
    5. **Single tree-preserving unshared history normalization:** Once — and
       only once — after dual-`CLEAN` code convergence (strictly on unshared
       branches, never rewriting already-published shared history), autosquash
       accumulated `fixup!` commits into their owning atomic commits, assert
       byte-identical tree hash between the converged pre-rewrite `HEAD`
       (`PRE_TREE`) and post-rewrite `HEAD` (`POST_TREE`,
       `PRE_TREE == POST_TREE`), and pass per-commit diff-scoped gates
       (including isolated per-public-function 4-axis coverage and 0-survivor
       mutation testing). Pure tree-preserving commit-boundary adjustments
       (`PRE_TREE == POST_TREE`) do not reset code-correctness `VERDICT: CLEAN`.
  - *Explicit trivial exemptions (when adversarial review is overkill):*
    Tracker-only task-registration PRs, cut-and-dry bug-hunter reproducer +
    task PRs (where a deterministic failing reproducer already proves the
    claim), purely mechanical typo fixes, and `provisional` spikes rely on
    mechanical gates rather than adversarial review.
  - *PR review signal:* Merging a substantive product or policy PR with only
    author self-review; omitting `code-review` / `git-review` /
    `atomic-changes` rubrics from the review prompt; or declaring a parser,
    proc-macro, or kernel-seam rewrite complete without both empirical
    counterexample probing and formal grammar/sibling parity.
- **Universal Finding-to-Ladder Gate (every Stage 2 review finding):** Apply
  the five-rung shift-left ladder (`Types → Proofs → Lints → Tests → Prose`)
  not only to initial bug fixes, but to every Stage 2 review finding before
  patching:
  1. **Structured finding shape (replace `"minimal fix"`):** Every Stage 2
     reviewer finding must report
     `(file, line or scope, provenance [diff-introduced | inherited], consequence, leftmost prevention rung [Types → Proofs → Lints → Tests → Prose], structural fix)`
     instead of proposing a `"minimal fix"`. Never fabricate an inline line
     number for a file-level or PR-wide concern, and route out-of-scope
     `inherited` findings to the task tracker (fixing them in-PR only when
     directly coupled to the changed surface).
  2. **Offensive shift-left audit lens with pure-vs-boundary guardrail:**
     Alongside hunting defects, actively audit new or modified structs, enums,
     `bool` and `Option` pairs, raw primitives, cross-field runtime `if`
     checks, and pure helpers for invariants that can promote leftward into
     Types or Proofs. Enforce a mandatory **pure-vs-boundary guardrail**: keep
     wrapping untrusted outer inputs into boundary Types, and propose
     invariant-bearing Types or Proofs only for pure domain invariants, state
     transitions, parsers, and cross-field contracts. Never demand formal
     proofs over raw OS, filesystem, subprocess, or network I/O, or over
     external untyped ASTs.
  3. **One-line Ladder Decision (burden of proof on rightward rungs):** Before
     patching any finding class, record a one-line **Ladder Decision** in the
     review thread reply (or review handoff when reviewing locally). For code,
     behavioral, and invariant finding classes that do not land at Types or
     Proofs, state in one sentence why Types or Proofs cannot eliminate that
     failure class without regressions (purely structural or API-misuse classes
     skip Proofs to land on Types or Lints, and doc-only findings remain at
     Prose).
  4. **Second-Patch Leftward Jump:** A second defect in the same state machine,
     parser, or guard already patched in an earlier round forbids adding
     another local `if`-branch. Move at least one rung leftward on the ladder
     or trip Section 6 escalation immediately.
  5. **Stage 2 design focus vs. Stage 4 mechanical grinding:** Keep Stage 2
     review focused on design, invariants, and whole-class elimination. Defer
     mechanical test-mutant grinding to Stage 4 isolated coverage and mutation
     tools.
- **Externalized Draft-PR, CI-first, and inline `gh-review` thread workflow:**
  Keep cross-model review visible and run remote CI in parallel with Stage 2
  instead of hiding review rounds in local chat:
  1. **Early Draft PR and humans-first storytelling description:** Open a Draft
     PR early and keep it in Draft throughout Stage 2 so remote CI executes in
     parallel with cross-model review without signaling readiness for merge.
     Write the PR description for humans first and agents second as a clean
     linear narrative: problem before, then what changed, then key design
     trade-offs. Exclude ephemeral session leakage (never mention `Choice 1`,
     `Option B`, third-person references to the PR author, or unpushed draft
     notes) and avoid duplicating metadata already tracked in VCS commits, CI
     checks, or task ledgers unless it directly helps a human reader.
  2. **Deduplicated inline `gh-review` threads:** Deduplicate cross-model
     review findings and publish them inline via
     [gh-review](../../gh-review/SKILL.md) using `Conventional Comments`. Title
     review-round summaries uniformly as `Round N` without redundant prefix
     labels. When the forge rejects `REQUEST_CHANGES` on self-authored PRs
     (until dedicated reviewer accounts exist), fall back to the `COMMENT`
     review event.
  3. **Anchor-preserving remediation, thread resolution, and CI cancellation:**
     Address Stage 2 findings in follow-up commits during review (avoiding
     mid-review force-pushes and avoiding `[WIP]`/`fixup!` subject prefixes on
     pushed Draft-PR commits when CI preflight blocks them) so forge thread
     anchors stay intact while remote CI keeps running. Reply on every
     addressed thread with the fix commit SHA and resolve all addressed threads
     (backed by repository conversation-resolution rules). Cancel superseded CI
     runs immediately whenever a local blocker invalidates an in-flight build.
  4. **Stage 3 atomic normalization with intact audit trail:** Once code
     converges, normalize the unshared branch into clean atomic commits in
     Stage 3 (`PRE_TREE == POST_TREE`) before marking the PR ready for review.
     Pre-normalization fix SHAs on resolved Stage 2 threads remain valid review
     audit history alongside the Stage 3 `PRE_TREE == POST_TREE` record.
- **Parent Q&A as a durable-context sensor:** Whenever a fresh subagent must
  ask a clarifying question to proceed, answer concisely to unblock **and**
  fold the missing invariant, glossary term, or decision back into durable
  repository artifacts before closing the task so the next fresh worker never
  hits the same gap.
- **Reasoning provenance vs. retrospective inference:** Keep current intended
  behavior (specs/proofs), current implemented behavior (code/tests), and
  recorded rationale (commit messages, PR records, and task-tracker decision
  entries — not checked-in ADR prose on `main`) distinct. When reconstructing
  unrecorded past intent, label it explicitly as `inferred` with its supporting
  evidence.
- **Post-milestone ratchet and compaction:** Schedule explicit ratchet passes
  after milestones to promote recurring friction, validate updated skills and
  SOPs with `read-back` (confirming a fresh lower-power agent interprets them
  faithfully without inventing rules), bump `metadata.version` on governing
  changes, and **deliberately prune and compact** rules, lints, duplicate
  types, and abstractions that stop paying rent.
