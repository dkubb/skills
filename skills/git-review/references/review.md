# Git history review

Review history at two scales: every individual commit as a standalone
deployable transformation, and the entire range as a canonically ordered
composition. Apply the **deploy-one-a-day test**: if a multi-commit branch were
deployed one commit per day, the system must continue working every day
with no breakage, no regressions, and no later commit required to
"unbreak" an earlier one. A green final tree never excuses an oversized,
misclassified, broken, regressive, or misordered intermediate commit.

## 1. Pin Target and Collect Deterministic Evidence

1. Resolve base and head; record the exact head SHA (never follow a
   moving branch).
2. Inspect every commit in `BASE..HEAD`, including `fixup!`, `squash!`,
   merge, revert, and WIP commits. For a skeleton-plus-fixup chain, audit
   from the skeleton through the newest fixup.
3. Read the aggregate diff for overall intent, then inspect **every**
   individual parent-to-commit diff (`git show <sha>`) for atomicity,
   verb accuracy, and ownership. Include working-tree changes only when
   reviewing an uncommitted candidate or when they affect claimed state.
4. Collect mechanical facts before semantic judgment:
   - Commit SHA, parent(s), subject, changed files, added/deleted line
     counts, and tree hash (`skill git-review tree-hashes`).
   - Message syntax (`skill git-review check-messages`).
   - Committer date ordering (`skill git-review check-dates`).
   - Exact-state gate evidence already recorded for each commit tree.

### Date and metadata rules

- The resolved base parent is exempt from committer date ordering: a
  rebased branch commit may predate a newer base without rewriting dates.
  For merge commits, still check every non-base parent.
- Author dates record authorship and need not be ordered.
- Prefer matching author and committer names and timestamps by retaining
  the original author identity and timestamp — never substitute the
  reviewer's identity or the current wall-clock time. Advance dates only
  by the smallest strictly later timestamp when a non-base parent
  requires it. Metadata equality is a preference, not a check failure.

### Mechanical checks are never sufficient

`check-messages` and `check-dates` check syntax and timestamps only. They
cannot verify atomicity, verb accuracy, splitting, ordering, or test
coverage. Never treat green CLI output as a clean review.

## 2. Per-Commit Audit

Run all five checks below on **every** commit in `BASE..HEAD`.

### A. Hunk-Verb Audit and Hard Split Triggers

Do not ask in the abstract "is this commit atomic?" Perform this concrete
inventory instead:

1. List every changed unit in `git show <sha>` (files, public symbols,
   private helpers, tests, lint/format edits, config, CI, docs, deps).
2. Independently classify **each unit** using the 8-step decision tree
   and surface table in `atomic-changes/references/commits.md`. Ignore
   the commit's existing subject verb while classifying.
3. Apply the **Hard Split Triggers** — any hit requires a finding plus
   the exact proposed sub-commits (verb, summary, units, gate alone):
   - **Multi-verb diff:** units map to ≥2 verbs (e.g., `Remove` dead code
     and `Refactor` helper, `Move` file and `Rename` symbol, or lint
     `Fix` and `Change`) → **Blocker**. Split by verb.
   - **Code + tests in a `Refactor`:** both implementation and tests
     changed → **Blocker** if claimed as `Refactor`. Split into two
     commuting `Refactor` commits (either order passing gates) or
     reclassify as `Change`.
   - **Independent components or splittable chain in one commit:** map
     dependency edges across all components, public symbols, endpoints,
     CLI commands, or behaviors in the commit. Split interdependencies
     apart so dependencies precede dependents, down to the smallest unit
     that does not cause breakage or a regression. **Two independent
     components must never appear in the same commit**, and any
     dependency chain whose leaves pass gates alone must be peeled
     dependency-first → **Blocker** unless proven indivisible (e.g.,
     trait + sole impl, type + smart constructor, mutually recursive
     functions, schema + generated API).
   - **Mixed pre-existing cleanup:** pre-existing lint/format fixes mixed
     with behavior changes → **Major**. Extract preceding standalone
     `Fix`.
   - **Size-signal pressure test (`>50` changed lines):** follow the
     signal bands in `atomic-changes/references/commits.md`. Explicitly
     attempt at least one dependency-closed subset split and state which
     gate or semantic invariant fails if split; if a coherent
     transformation splits cleanly with all gates green, split it.
   - **Hard do-not-split floor (tests stay with behavior):** never
     propose splitting direct tests out of an `Add`, `Change`, or `Fix`
     commit. Only `Refactor` keeps code and tests in separate commits.

### B. Verb Accuracy and Message Form

Compare the commit's subject verb against the diff-derived verb(s):

- Does the subject verb match what the diff actually does (not the PR's
  overall goal)? Flag chronic misclassifications explicitly:
  - Behavior/default/contract shift mislabeled `Fix` → `Change`.
  - Dead-code deletion mislabeled `Refactor` → `Remove`.
  - Path move or symbol rename mislabeled `Refactor` → `Move` / `Rename`.
  - Public signature/visibility change or code+test edit mislabeled
    `Refactor` → `Change` (or split).
  - New dependency mislabeled `Upgrade`, or new test coverage mislabeled
    `Refactor` → `Add`.
  - Branch-introduced bug fix labeled standalone `Fix` → `fixup!` / fold
    into owning commit.
- Is the subject imperative, ≤72 chars, free of conventional prefixes,
  free of `and`/`or`, and without a trailing period?
- Does the body wrap at 72 chars, omit `What:`/`Why:`/`How:` labels,
  explain why without parroting the diff, and use canonical
  `- <Verb> <reason>.` action lines when making multiple points?

#### Fixup messages

Keep the autosquash subject `fixup! <target subject>` verbatim. Put the
correction's explanation in the body using `atomic-changes` body rules
(do not repeat the target commit's message):

```text
fixup! Add request timeout

Reject zero durations so requests cannot bypass the timeout.
```

*(Note: `skill git-review check-messages` validates final atomic commits
and rejects `fixup!` subjects until autosquashed.)*

### C. Gate Integrity

- Does the commit pass **full** relevant gates individually for all
  affected surfaces and transitive consumers, and survive the
  deploy-one-a-day test (deployable on its own with zero breakage, zero
  regressions, and no later commit needed to "unbreak" it)? Flag any
  commit that breaks behavior or gates and relies on a later commit to
  repair it as a **Blocker**.
- Does every `Add`, `Change`, and `Fix` carry direct, mutation-sensitive
  tests in the **same** commit (or satisfy a preceding exact
  expected-failure TDD Red contract)? Flag any commit that ships new or
  changed functionality with tests deferred to a later commit as a
  **Blocker** — fold those tests back into the introducing commit.
- Are required co-changes (generated files, lockfiles, policies, license
  updates) included when no green intermediate cut exists?
- Does gate evidence match this exact tree, config, dependency set, and
  toolchain?

### D. Deletion Pressure

- For each introduced syntax node or dependency-closed group, ask whether
  deleting or deferring it preserves the commit's promised behavior and
  all gates. If yes, flag it as premature.
- Treat tests and documented contracts as promises, not disposable code.
- Use mutation testing as one oracle, not a substitute for deletion
  review.

### E. Hunk Ownership and Churn

- For every hunk in commit N that edits lines introduced by an earlier
  commit M in `BASE..HEAD` (verify via `git log -S`, blame, or earlier
  diffs), decide whether it adds a distinct, independently deployable
  behavioral layer (e.g., TDD Red → Green, or staged public capability).
- If it merely completes, corrects, or cleans up commit M, flag it as
  branch-local churn and assign it to commit M (as a `fixup!` during
  review, or folded into M during authorized normalization; drop the
  empty corrective commit if nothing remains).
- A follow-up commit that only adds tests for functionality introduced
  earlier in `BASE..HEAD` is **never** a valid standalone `Add` — it
  exposes missing coverage on the introducing commit. Flag it as a
  **Blocker** and fold those tests into the owning commit. (Standalone
  test-only `Add` commits are valid only for pre-existing untested code
  or as a TDD Red contract *before* implementation.)
- Do not treat self-snapshot text/regex tests of branch-introduced config
  as justification to retain churn commits; prefer direct behavioral
  evidence.

## 3. Range Review and Canonical Order Diff

Never judge ordering by eyeballing `git log`. Perform this mechanical
check:

1. **Extract dependency edges:** for each pair of commits `(A, B)` in
   `BASE..HEAD` (or post-split candidate commits), record `A → B` only if
   `B` genuinely requires `A` to compile, pass gates, or preserve
   semantics. Do not invent edges between unrelated commits.
2. **Compute the canonical order** by sorting the DAG using the strict
   rank keys from `atomic-changes/references/commits.md`:
   1. Dependencies before dependents.
   2. Transformation priority:
      `Remove → Fix → Move → Rename → Refactor → Change → Add → Upgrade → Downgrade`.
   3. Related items together (**only** within the same verb tier among
      ready commits).
   4. Minimum churn.
   5. Alphabetical tie-break.
3. **Diff actual vs canonical order:** compare the actual commit list to
   the computed canonical list.
   - Any dependency violation → **Blocker**.
   - Any unblocked out-of-tier inversion (e.g., an independent `Remove`,
     `Fix`, `Move`, `Rename`, or `Refactor` sitting after a `Change` or
     `Add`) → **Major**, naming the exact target position.
4. **Verify range-level cleanliness:**
   - Pre-existing defects remain standalone `Fix` commits at the earliest
     dependency-valid position.
   - No `fixup!`, `squash!`, WIP, or knowingly broken commits remain in a
     merge-ready range.
   - Aggregate behavior matches intent with no dropped edits or
     unexplained tree drift.

## 4. Findings Severity

Order findings strictly by severity, naming the commit SHA, violated
contract, and smallest concrete repair:

- **Blocker:** broken or non-deployable commit, missing required gate or
  behavioral evidence, tests split into a follow-up commit after the
  functionality they test, multi-verb or under-split non-atomic commit,
  `Refactor` editing code and tests together, or dependency violation.
- **Major:** wrong verb misrepresenting the diff, out-of-tier ordering
  inversion, wrong fixup owner, un-folded branch-local churn, or
  pre-existing lint mixed into a behavior commit.
- **Minor:** message wrapping/syntax/punctuation issues or metadata
  polish that does not obscure the transformation.
- **Advice:** optional improvement within the contract.

## 5. Authorized Repair Procedure

Review is strictly read-only by default: do **not** create commits (not
even `fixup!` commits), amend, or rebase unless the user explicitly
authorizes repair. When repair is authorized, match the requested scope:

### Review-mode repair (authorized, audit-preserving)

1. Record original refs and `skill git-review tree-hashes`.
2. Create `fixup! <target subject>` commits aimed at the owning commits,
   each with a concise body explaining the correction.
3. Do not autosquash or rewrite history until requested.

### Full normalization (authorized split, reclassify, fold, reorder)

Use specialist tools (`commit-surgery`, `rebase-verify`, `git-absorb`,
`git-sequence-editor`) when available, or native Git otherwise:

1. **Snapshot safety baseline:** record original HEAD SHA and
   `skill git-review tree-hashes BASE_REF HEAD`.
2. **Stage before any index-restaging rewrite:** before `git reset --soft`
   or any file-splitting rewrite, run `git add -A`; after recommitting,
   confirm `git diff HEAD` is empty so working-tree edits are never
   silently dropped.
3. **Split oversized / multi-verb commits:** dissect each flagged commit
   into its hunk-verb sub-commits (via `git rebase -i` `edit` +
   `git reset HEAD~1` + targeted `git add` / `git add -p`, or a splitting
   tool), verifying relevant gates on each sub-commit before advancing.
4. **Fold branch-local fixups and churn:** autosquash authorized
   `fixup!` commits and fold branch-local churn hunks into their owning
   commits.
5. **Reclassify messages:** reword any misclassified commit using
   `skill git-review message VERB --summary ...` so subject verb, summary,
   and body match the diff strictly.
6. **Reorder into canonical order:** rearrange the rebase todo list to
   match the computed canonical sequence (Dependencies → Verb tier →
   Relatedness within tier → Minimum churn → Alphabetical). Preserve
   original author identities and dates explicitly (for example, via
   `git rebase --committer-date-is-author-date` or explicit
   `GIT_AUTHOR_DATE`/`GIT_COMMITTER_DATE`, advancing minimally only when
   a non-base parent requires it — never letting plain `git rebase`
   reset committer dates to current wall-clock time).
7. **Verify every retained commit:** run all relevant gates on every
   commit in the rewritten range (e.g., `rebase-verify` or
   `git rebase --exec`).
8. **Prove post-rewrite integrity:**
   - Compare final tree hash against expected tree hash (identical when
     only splitting/reordering/rewording; explain any deliberate fix
     diff).
   - Run `skill git-review check-messages` and `skill git-review check-dates`.
   - Confirm `git status` is clean.
   - Never push rewritten shared refs without explicit user authorization
     and `--force-with-lease`.
