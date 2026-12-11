---
name: atomic-changes
description: >-
  Break work into the smallest gated atomic commits, classify every commit
  with the closed nine-verb set, and sort commits into canonical
  transformation-priority order. Covers both planning new changes from Step 0
  and splitting or reordering existing diffs and unshared branches. Owns the
  canonical atomic commit form in references/commits.md.
compatibility: Unified agent skills CLI
metadata:
  author: dkubb
  version: "2026-12-v1"
triggers:
  - "atomic changes"
  - "atomic steps"
  - "smallest step"
  - "break down the problem"
  - "break it into steps"
  - "decompose the task"
  - "split this commit"
  - "break apart commits"
  - "rearrange commits"
  - "reorder commits"
  - "one change at a time"
  - "step 0"
  - "foundation check"
  - "verify the foundation"
  - "are we green"
  - "known good state"
  - "partial progress"
  - "leave it better"
  - "monotonic progress"
  - "safe ordering"
  - "order the steps"
  - "reversible steps"
  - "incremental change"
  - "small preimage of failure"
  - "commit structure"
  - "commit message"
  - "atomic commit"
  - "atomic commits"
  - "fixup commit"
  - "transformation priority"
  - "commit ordering"
  - "action lines"
---

# Atomic Changes

Move the system from one verified valid state to the next through the
smallest coherent, gated transformations. Every single commit must pass
full relevant gates individually and be safe to deploy on its own —
never requiring a later commit to finish or "unbreak" it.

**Mental model (deploy one commit a day):** If you deployed a
multi-commit branch one commit per day, the system must continue working
every day with zero breakage or regressions.

**Mandatory reference:** Read `references/commits.md` before classifying,
splitting, ordering, or writing commits. It is the sole normative
authority for the closed verb set, verb classification decision tree,
splitting rules, commit ordering, message syntax, TDD Red/Green contract,
and anti-patterns.

## Core Contract (Quick Reference)

- **Deploy-one-a-day standard:** Every commit passes full relevant gates
  individually and ships without breaking anything, causing a regression,
  or relying on a later commit to "unbreak" it.
- **Closed verb set (in canonical priority order):**
  `Remove → Fix → Move → Rename → Refactor → Change → Add → Upgrade → Downgrade`
- **One verb per commit:** Tag every hunk with a verb from
  `references/commits.md`. If a candidate diff spans two verbs, split it.
- **Maximal splitting (dependencies first, no bundled independents):**
  Map component dependencies, split interdependencies apart so
  dependencies precede dependents, and **never put two independent
  components in the same commit**. Split down to the smallest unit that
  does not cause breakage or a regression. Splitting independent gated
  changes never needs justification; combining always does. "One feature"
  or "related" orders commits adjacent — it never merges them.
- **Never split tests from the behavior under test:** Every `Fix`,
  `Change`, and `Add` commit MUST ship with its direct tests in the
  **same** commit. Never introduce or change functionality in one commit
  and add its tests in a follow-up commit. (Standalone test commits are
  only for pre-existing untested code, or a gate-passing TDD Red contract
  *before* implementation — never *after*.)
- **Verb-aware grain:**
   - `Add`: one public symbol or independent behavior plus its direct
     tests. Fold private helpers into their first tested caller.
   - `Fix` / `Change`: the fix or behavior change plus its direct
     regression or behavioral tests in the same commit.
   - `Refactor`: touches code **or** tests, never both (the untouched half
     is the oracle). Editing both is a `Change` or two commuting `Refactor`
     commits.
   - `Move` / `Rename`: symbol plus its mechanical reference updates.
   - Pre-existing lint/format violations in touched files go in a
     preceding standalone `Fix` commit before behavior changes.
- **Canonical commit order (strict rank):**
   1. Dependencies before dependents (never invent fake dependencies
      between independent chains).
   2. Transformation priority (`Remove` through `Downgrade`).
   3. Relatedness — **only** to break ties among ready commits in the
      **same** verb tier.
   4. Minimum churn (fold branch-local corrections into their owner during
      authorized normalization).
   5. Alphabetical tie-break.
- **Message form:** `<Verb> <imperative summary>` (≤72 chars, no
  conventional-commit prefixes, no `and`/`or`, no trailing period). Wrap
  body at 72 chars; no `What:`/`Why:`/`How:` labels; use `- <Verb> <reason>.`
  action lines for multi-point bodies.

## When to Activate

- Planning or implementing any task requiring more than one change.
- Splitting a large working tree, spike, or oversized commit into atomic
  commits.
- Classifying commits or reordering an unshared branch into canonical
  transformation-priority order.
- Sequencing risky or parallelizable work so partial progress stays valid
  or better.
- Verifying a foundation before changing an unconfirmed system.

## When Not to Use

- A single trivial, already-atomic change on a verified green base.
- A read-only history audit (use `git-review`, which loads this skill as
  its normative contract).
- A pure information request with no repository change.

## Inputs

- The goal state, or the existing diff / unshared commits to decompose.
- The gate commands for affected surfaces and their transitive consumers
  (build, lint, format, test, coverage). A Rust-only change does not need
  unrelated CSS lint, but shared schemas, generators, or build configs
  make both surfaces relevant.
- Whether history is local/unshared (reordering and splitting allowed) or
  shared/under review (use `fixup!` commits; rewrite only when authorized).

## Outputs

Emit in this order when planning or decomposing work:

1. **Step 0 result:** the foundation verify command and whether it passed
   or was repaired.
2. **Atom decomposition table** (before committing, or after extracting
   from a spike):

   | # | Verb | Atom (unit + direct tests) | Depends on | Gate alone | Why not split further |
   |---:|---|---|---|---|---|

   An empty or hand-wavy "Why not split further" cell means the atom is
   still too big — split it again.
3. **Canonical commit sequence:** the dependency DAG sorted by
   `Dependencies → Verb tier → Relatedness (within tier) → Alphabetical`,
   marking independent parallel chains explicitly. Record it in the
   harness task/plan tracker when one exists.
4. **Verified commits:** each commit's gate evidence and the valid revert
   point it leaves behind.

## Utilities

- `references/commits.md` — **normative contract** for verbs,
  classification decision tree, disambiguation, non-code surfaces,
  splitting rules, diff-size signals, ordering, message format, TDD
  Red/Green exception, and history-rewrite guards.
- Use the harness's built-in todo, task, or plan tracker to hold the DAG
  (dependency edges if supported, else topologically sorted steps naming
  blockers) and update statuses as each step verifies.
- Related skills:
   - `git-review` — read-only audit of commit ranges, hunk-verb splits,
     canonical order diffs, and authorized repair verification.
   - `state-space-minimization` (`references/commits.md`,
     `references/normalization.md`) — state-space derivation and
     gate-trailer machinery.
   - `code-review` — semantic code verification per step.
- Match adjacent roles by capability, not name: narrative-ordering tools
  own sequence readability; autosquash tools fold audited `fixup!`
  commits; TDD/WIP skills specialize the gate loop.

## Process

### 1. Verify the Foundation (Step 0)

- Run the relevant verify commands on the current state before making any
  change. Never treat cached results as a verified foundation.
- If the base is broken, stop and repair or surface it before building on
  top of it.

### 2. Discover the Full Change Set (Spike When Uncertain)

- When the right atoms are not yet obvious, run a cheap reversible spike
  until the gates pass; the functional floor applies to kept commits, not
  scratch work.
- Never ship the spike. Extract clean atomic commits from the working
  whole, then discard the scratch state.

### 3. Split to the Maximal Set of Atoms

Run this mechanical decomposition pass on your planned work, working tree,
or existing oversized commit — never accept a coarse lump as given:

1. **Inventory every unit:** list each changed file, symbol, behavior,
   schema, config surface, doc claim, and test.
2. **Tag each unit with one verb** using the decision tree in
   `references/commits.md`.
3. **Split by verb first:** separate every `Remove`, pre-existing `Fix`,
   `Move`, `Rename`, `Refactor`, `Change`, `Add`, `Upgrade`, and
   `Downgrade` into distinct candidate commits.
   - Repair pre-existing lint/format issues in touched files in a
     preceding standalone `Fix` commit (keep lint + format together if
     splitting breaks either; keep repairs for new code with that code;
     never expand to unrelated repo-wide cleanup).
4. **Split `Refactor` code from `Refactor` tests:** a `Refactor` touches
   code or tests, never both. Split into two commuting `Refactor` commits
   or reclassify as `Change`.
5. **Peel dependency-closed leaves (never bundle independent
   components):** map the dependency graph across all remaining
   components and split interdependencies apart so dependencies precede
   dependents — **two independent components must never appear in the
   same commit**. Split down to the smallest unit that does not cause
   breakage or a regression. Apply the subset test: *can any
   dependency-closed subset stand alone and pass its relevant gates?* If
   yes, split it.
   - `Add`, `Change`, and `Fix` ALWAYS keep their direct tests in the
     same commit — never split functionality into one commit and its
     tests into a follow-up commit. Only `Refactor` separates code and
     tests (unchanged behavior), and only a valid TDD Red/Green pair
     places an expected-failure test *before* (never *after*) code.
   - Operate as if full mutation testing were always on: every added or
     changed behavior needs direct tests in the same commit; private
     helpers with no caller fold into the atom introducing their first
     tested caller.
   - Combine only when indivisible or when splitting turns a gate red
     (trait + sole impl, type + smart constructor, mutually recursive
     functions, schema + generated API, or a TDD Red/Green pair per
     `references/commits.md`).
6. **Pressure-test large diffs:** any commit over 50 changed lines (see
   size-signal bands in `references/commits.md`) triggers an explicit
   search for another valid split before keeping it.

### 4. Classify and Sort into Canonical Order

Keep **execution order** distinct from **commit-history order**:

- **Execution order** (how you build safely):
   1. Dependencies before dependents (run independent chains in parallel
      when the harness allows).
   2. Unblock the current largest bottleneck or highest-learning step
      first (use a reversible spike if high-learning is also high-risk).
   3. Clear lower-risk prep (`Remove`, `Fix`, `Move`, `Rename`, `Refactor`)
      before riskier work (`Change`, `Add`, `Upgrade`, `Downgrade`).
- **Commit-history order** (how finished commits MUST be arranged):
   1. **Dependencies before dependents** (hard constraint; keep
      independent chains independent so they can split into separate PRs).
   2. **Transformation priority:** `Remove → Fix → Move → Rename → Refactor → Change → Add → Upgrade → Downgrade`.
   3. **Related items together** — tie-breaker *within* the same verb tier
      only. Do not let relatedness pull an `Add` ahead of an independent
      `Remove`, `Fix`, `Move`, `Rename`, or `Refactor`.
   4. **Minimum churn** — fold branch-local corrections into their owning
      commit during authorized normalization rather than leaving trailing
      repairs.
   5. **Alphabetical** — deterministic final tie-break.

### 5. Execute, Verify, and Commit Atomically

1. Record the DAG in the harness task/plan tracker when available.
2. Execute one step at a time (or independent branches in parallel),
   re-evaluating the largest runnable bottleneck each iteration.
3. If blocked on operator decisions, treat open questions as a DAG: ask
   the single largest blocker first, never batched; group remaining
   questions by theme; keep running unblocked steps meanwhile.
4. Run the relevant gates for each commit before creating it. Mark a
   tracker step complete only after its gates pass.
5. If a step fails, revert that step alone; keep earlier verified commits
   intact and split sub-steps if needed.
6. Write the commit message strictly per `references/commits.md` (use
   `skill git-review message` when available).

### 6. Rearrange, Fix Up, and Normalize History Safely

Choose the history operation that matches the branch's state:

- **Unshared local branch (shaping or authorized normalization):**
  Rearrange commits into canonical commit-history order, split oversized
  commits, and fold branch-local corrections into the commit that
  introduced the defect. Re-run relevant gates on every rewritten commit.
   - **Index-staging guard:** Before `git reset --soft <base>` + recommit
     (or any file-splitting rewrite), `git add` working-tree edits first;
     afterward verify `git diff HEAD` is empty so unstaged edits are not
     silently dropped.
- **Under review (before autosquash is requested):** Do **not** `--amend`
  content changes. Create a `fixup! <target subject>` commit with a body
  explaining what it corrects and why. (Metadata-only gate-trailer amends
  on unshared commits are exempt.)
- **Pre-existing vs branch-introduced defects:**
   - Branch-introduced defect → `fixup!` during review, folded into owner
     during authorized normalization.
   - Pre-existing defect → standalone `Fix` at the earliest
     dependency-valid position (normally before `Change`/`Add`).
   - `Add` genuinely enabling a distinct `Fix` → retain `Add` then `Fix`
     only when both stand alone with separate reasons to exist.
   - Fix small in-scope `Remove`/`Fix`/`Move`/`Rename`/`Refactor` findings
     when they surface instead of deferring them by memory.
- **Shared / published history:** Never amend or rebase without explicit
  authorization.

## Validation Checklist

- `references/commits.md` was read and followed as the sole commit
  contract.
- Step 0 ran and passed before any edits began.
- Every candidate diff was inventoried by hunk and tagged using the verb
  decision tree; no commit mixes two verbs or bundles independent gated
  units.
- Every `Refactor` kept either code or tests untouched as its oracle.
- Every `Add`, `Change`, and `Fix` carries its direct,
  mutation-sensitive tests in the same commit (no trailing follow-up
  test commits for branch-introduced behavior; only a valid gate-passing
  TDD Red contract may precede implementation).
- Pre-existing lint/format repairs landed in a preceding standalone `Fix`
  commit.
- Independent chains stayed independent (presentation order invented no
  dependencies).
- Final commit history follows Dependencies → Verb tier → Relatedness
  (within tier) → Minimum churn → Alphabetical; unshared branches were
  reordered to match.
- Every commit passed all relevant gates on its own and has a canonical
  message.
- Branch-local fixes were created as `fixup!` (under review) or folded
  into their owning commit (on authorized normalization); pre-existing
  bugs remained standalone `Fix` commits.
- Index-restaging rewrites staged working-tree edits first and confirmed
  `git diff HEAD` was empty afterward.
