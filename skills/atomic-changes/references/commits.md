# Commit structure

The canonical commit contract. A commit is one indivisible semantic
transformation, a message that accurately names it, and a tree that
passes every gate relevant to its affected surfaces and transitive
consumers. Small, single-verb commits keep the preimage of failure tiny so
mechanical verification and `git bisect` pinpoint one cause. Coarse-grained
commits lose that capability — bisect and gates land on a tangle instead
of one cause. Putting a dependent before its dependency breaks the walk
immediately (walking the history with a build/test gate fails because a
needed component lives in a later commit). Strict dependency-first
splitting keeps every single commit buildable, testable, and verifiable
on its own.

## Action verbs (closed set)

Every commit uses **exactly one** verb from this closed set, listed in
canonical transformation-priority order:

| Priority | Verb | State-space effect | Use for |
|---:|---|---|---|
| 1 | `Remove` | Reduces | Delete unused code, files, config, docs, or dependencies |
| 2 | `Fix` | Eliminates invalid state | Repair a pre-existing bug, regression, broken invariant, or lint/format violation |
| 3 | `Move` | Preserves (path only) | Relocate files, modules, or symbols with identical names and logic |
| 4 | `Rename` | Preserves (name only) | Rename identifiers, files, keys, or flags with identical location and logic |
| 5 | `Refactor` | Preserves (shape only) | Restructure internals with zero observable change; touches code **or** tests, never both |
| 6 | `Change` | Modifies | Alter existing observable behavior, signatures, defaults, contracts, or normative rules |
| 7 | `Add` | Expands | Introduce a net-new public symbol, capability, test contract, config surface, doc section, or dependency |
| 8 | `Upgrade` | Dependency forward | Bump an existing dependency, action, or toolchain to a newer version (+ minimal required adapters) |
| 9 | `Downgrade` | Dependency rollback | Revert an existing dependency, action, or toolchain to an older version (+ minimal required adapters) |

Never invent verbs outside this set (`Update`, `Improve`, `Clean`,
`Polish`, `Tweaks`, `Docs`, `Chore`, `Misc`). If a diff needs a verb
outside this set, either classify it with the decision tree below or
split it because it combines multiple transformations.

## Verb classification decision tree

Classify **by what this commit's diff actually does**, never by the
overall ticket or PR goal (a bug-fix branch can contain `Remove`, `Move`,
`Refactor`, and `Fix` commits; a feature branch can contain `Remove`,
`Fix`, `Refactor`, `Change`, and `Add` commits).

Test the diff against steps 1–8 in order. **If the diff matches more than
one step, it is multiple commits — split it by verb first.**

1. **Deletes only unused code, files, tests, config, docs, or
   dependencies?** → **`Remove`**
2. **Bumps an existing dependency, CI action, or toolchain up or down
   (plus only minimal adapter edits required to keep gates green)?** →
   **`Upgrade`** (newer) or **`Downgrade`** (older)
3. **Repairs a pre-existing defect, regression, broken invariant, failing
   gate, or pre-existing lint/format/doc error?** → **`Fix`**
   - *Ownership check:* If an earlier commit on this same branch created
     the defect, do **not** create a standalone `Fix` — use a `fixup!`
     (under review) or fold it into the owning commit (on authorized
     normalization).
4. **Only relocates files, modules, or symbols (plus mechanical
   import/path updates) without changing names or logic?** → **`Move`**
5. **Only renames identifiers, files, keys, or flags (plus mechanical
   reference updates) without changing location or logic?** → **`Rename`**
6. **Restructures internals with zero observable or public-interface
   change, AND touches only implementation OR only tests (never both)?**
   → **`Refactor`**
7. **Modifies existing observable behavior, public signatures, defaults,
   CLI/API contracts, schemas, or normative doc/skill rules (or edits
   both code and tests together)?** → **`Change`**
8. **Introduces a net-new public symbol, capability, test coverage,
   characterization test, TDD Red contract, CI check, dependency, or doc
   section without altering existing contracts?** → **`Add`**

### Disambiguating common misclassification pairs

| Temptation | Actual classification | Rule |
|---|---|---|
| Calling a behavior/default tweak `Fix` ("Fix timeout to 30s") | **`Change`** (unless old value violated an existing contract/bug) | `Fix` removes an invalid state under the existing contract; `Change` shifts the desired contract. |
| Calling dead-code deletion `Refactor` | **`Remove`** | Deleting unused items reduces state space; always `Remove`, never `Refactor`. |
| Calling a file move or symbol rename `Refactor` | **`Move`** or **`Rename`** | Mechanical compiler-checked path/name changes outrank `Refactor`. Moving AND renaming is two commits (`Move`, then `Rename`). |
| Calling a code+test edit `Refactor` | **`Change`** or **two `Refactor` commits** | Editing both destroys the untouched oracle. Split into back-to-back code and test `Refactor` commits (must commute), or classify as `Change`. |
| Calling a public signature or visibility change `Refactor` | **`Change`** | `Refactor` keeps public interfaces and code/test boundaries unchanged. |
| Calling a brand-new dependency `Upgrade` | **`Add`** | `Upgrade` bumps an *existing* dependency; introducing a new one is `Add`. |
| Calling new tests for existing code `Refactor` | **`Add`** (only if testing pre-existing code) | New coverage for *pre-existing* untested code is `Add`; tests for *new/changed* branch behavior belong inside that `Add`/`Change`/`Fix` commit, never in a follow-up commit. |
| Splitting tests into a follow-up commit ("Add X", then "Add tests for X") | **Single commit (`Add X`)** | Tests MUST ship in the same commit as the behavior under test (or before it in a valid TDD Red contract, never after). |
| Calling a branch-local bug fix a standalone `Fix` | **`fixup!`** (review) or **fold into owner** (normalization) | Only defects that predate the branch remain standalone `Fix` commits. |
| Calling every commit in a bug-fix PR `Fix` (or feature PR `Add`) | **Classify each commit by its own diff** | A PR's goal does not dictate every commit's verb. |
| Using `Update` for docs, config, CI, or deps | **Map via the surface table below** | `Update` is outside the closed set and hides whether you fixed, changed, added, or upgraded. |

### Non-code surface mapping

| Surface | `Remove` | `Fix` | `Move` / `Rename` | `Refactor` | `Change` | `Add` | `Upgrade` / `Downgrade` |
|---|---|---|---|---|---|---|---|
| **Tests** | Delete obsolete/redundant test | Repair broken/flaky test or wrong assertion (or regression test inside the `Fix`) | Relocate / rename test file or helper | Restructure tests with code untouched | Update test expectations for changed behavior (ships inside the `Change`) | New tests for *pre-existing* untested code, characterization tests, or TDD Red contract *before* code (never trailing tests after new code) | — |
| **Lint / Format** | Remove obsolete rule or allow | Repair pre-existing lint/format failure | — | — | Modify lint/format policy | Enable new lint/format rule | Bump linter/formatter version |
| **Docs / Skills** | Delete obsolete doc/section | Fix broken link, typo, or factually wrong claim | Move / rename doc file or heading | Reorganize prose without changing rules | Alter normative rules, workflows, or contracts | Add new doc, section, or example | — |
| **CI / Config / Build** | Delete unused job/setting | Repair broken CI job or invalid config | Move / rename workflow or key | Restructure job/build with identical behavior | Modify existing triggers, thresholds, or defaults | Add new CI check, job, or config option | Bump action, runner, or toolchain version |
| **Dependencies** | Remove unused dependency | — | — | — | Change feature flags or source of existing dep | Add new dependency | Bump or revert dependency version |

## Atomicity and splitting rules

- **One transformation per commit:** one semantic verb. If you need "and"
  or "or" to describe it, it is at least two commits.
- **Every commit passes full gates and stands alone (deploy one a day):**
  Every single commit must pass all gates relevant to its affected
  surfaces and transitive consumers individually, and be safely
  deployable on its own with zero breakage or regressions. If you
  deployed a multi-commit branch one commit per day, the system must keep
  working every day — never rely on a later commit to finish, test, or
  "unbreak" an earlier one. Select gates from affected surfaces and
  transitive consumers, not unrelated file types.
- **No broken intermediate states:** build valid commits at write time;
  never leave knowingly broken or regressive commits in history.
- **Burden of proof runs one way:** splitting independent gated changes
  never needs justification; combining always does. "It's one feature",
  "they're related", and "it's cleaner together" are never valid reasons
  to merge commits.
- **Subset test & component independence (maximal splitting):** map the
  dependencies among all components in a change, split interdependencies
  apart so dependencies come before dependents, and **never place two
  independent components in the same commit**. Split down to the smallest
  unit that does not cause breakage or a regression: if any
  dependency-closed subset of a commit can stand alone and pass its
  relevant gates, the commit is under-split — split it.
- **Never split tests from the functionality under test:** Every `Add`,
  `Change`, and `Fix` MUST include its direct tests in the **same**
  commit. Never add or modify functionality in one commit and add its
  tests in a follow-up commit. A standalone `Add ... tests` commit is
  valid **only** for pre-existing untested code (characterization tests)
  or as a gate-passing TDD Red contract *preceding* its implementation.
  `Refactor` is the sole verb that separates code from tests, because
  behavior does not change and the untouched half is the oracle.
- **Verb-aware default grain:**
   - `Add`: one public symbol or independent behavior plus its direct
     tests. Introducing N independent public symbols is N commits, never
     one.
   - `Fix` / `Change`: the repair or behavior change plus its direct
     tests in the same commit.
   - `Refactor`: code **or** tests, never both.
   - `Move` / `Rename`: the relocated/renamed symbol plus its mechanical
     reference updates.
- **Valid indivisibility exceptions (when combining is justified):**
  splitting would turn a relevant gate red or break functional integrity
  — e.g., a trait and its sole impl, a type and its smart constructor,
  mutually recursive functions, a schema and its generated API, a
  protocol version and its adapter, or a test that cannot exist without
  its sibling.
- **Virtual full mutation testing:** act as if mutation testing were
  always enabled for the affected scope. Never add behavior that no
  direct test would kill a mutant of. Every public atom carries direct
  tests (not incidental coverage), and a private helper with no caller
  is never a standalone atom — fold it into the atom introducing its
  first tested caller.
- **Pre-existing lint/format prep:** before changing a file's behavior,
  repair pre-existing lint/format failures in that file in a preceding
  standalone `Fix` commit (keep lint + format together if splitting
  leaves either failing; keep repairs for newly written code with that
  code; never expand into unrelated repo-wide cleanup).

### Diff-size review signals

Functional and semantic integrity — not line count — defines an atom, but
diff size is a superlinear review-risk signal:

| Changed lines | Review signal | Required action |
|---:|---|---|
| 0–50 | Normal | Standard verb + subset check |
| 51–100 | Noticeable | Explicitly check for multi-verb or multi-symbol splits |
| 101–250 | Strong | Inventory hunks and prove why no dependency-closed subset splits cleanly |
| 251–500 | Very strong | Aggressively decompose; require strong indivisibility evidence |
| 501–1,000 | Exceptional | Treat as non-atomic until proven mechanical, generated, or strictly indivisible |
| More than 1,000 | Extreme | Same as Exceptional, with explicit justification in the commit body |

### TDD contract/capability exception

A TDD workflow may split one new behavior into two adjacent,
dependency-linked commits only when Red is independently valid and green
against every gate:

1. `Add <behavior> contract` — the final behavioral test runs under an
   exact expected-failure contract, and any declaration needed for static
   compilation fails closed without providing the capability.
2. `Add <behavior>` — the minimal implementation adds the capability and
   removes only the expected-failure accommodation.

Red means current behavior does not yet satisfy the final assertions —
**not** that the test suite fails. No existing production path may call
the new failing declaration, and the mechanism must reject a different
failure, a skipped test, or an unexpected pass. This never permits a
broken tree, a general-purpose stub commit, or a half-wired feature.

## Ordering (transformation priority)

Sort commits by these keys in strict rank order:

1. **Dependencies before dependents** — the only hard constraint. Preserve
   independent chains; presentation order must never invent dependencies.
2. **Transformation priority (verb tier):**
   1. **Remove** — reduces state space; deleted code cannot have bugs.
   2. **Fix** — eliminates an invalid (representable-but-wrong) state.
   3. **Move** — relocates code; mechanical, compiler-checked, vocabulary
      unchanged.
   4. **Rename** — changes identifiers; mechanical, compiler-checked,
      shifts vocabulary at use sites.
   5. **Refactor** — reshapes structure while preserving behavior. Public
      interfaces and the code/test boundary remain unchanged. Touches
      code **or** tests, never both, so the untouched half is the oracle.
      Back-to-back code and test refactors commute (gates pass in either
      order); an ordering that fails exposes structure-coupled tests or a
      disguised `Change`.
   6. **Change** — shifts observable behavior; callers may break.
   7. **Add** — expands state space; largest source of new bugs.
   8. **Upgrade** — dependency bump isolated in its own commit.
   9. **Downgrade** — dependency rollback isolated in its own commit.
3. **Related items together** — tie-breaker **only** among ready commits
   in the **same** verb tier. Never pull an `Add` ahead of an independent
   `Remove`, `Fix`, `Move`, `Rename`, or `Refactor` just because it
   belongs to the same feature.
4. **Minimum churn** — prefer introducing code in its final branch-local
   form; fold branch-local corrections into their owner during authorized
   normalization.
5. **Alphabetical** — deterministic final tie-break.

### Ordering example

Suppose a branch has four independent commits written in chronological
order:

```text
1. Add export_csv command          (Add)
2. Remove unused legacy_csv helper (Remove)
3. Refactor csv_writer buffer loop (Refactor)
4. Fix empty-row panic in parser   (Fix)
```

Canonical commit-history order (no dependencies between them):

```text
1. Remove unused legacy_csv helper (Remove)
2. Fix empty-row panic in parser   (Fix)
3. Refactor csv_writer buffer loop (Refactor)
4. Add export_csv command          (Add)
```

If `Add export_csv command` depends on `Refactor csv_writer buffer loop`,
that dependency already agrees with the verb order. If `Fix` genuinely
depends on an earlier `Add` (rare), dependency order overrides verb tier.

## Subject — `<Verb> <imperative summary>`

- Start with one capitalized verb from the closed set: `Remove`, `Fix`,
  `Move`, `Rename`, `Refactor`, `Change`, `Add`, `Upgrade`, `Downgrade`.
- **No conventional-commit prefixes** (`feat:`, `fix(scope):`, `docs:`)
  in git commit subjects. Reserve conventional commits for PR titles or
  tooling that explicitly requires them.
- Concise: target ~50 characters, hard maximum 72 characters.
- Imperative present (`Add`, not `Added` or `Adds`), no trailing period.
- No `and` or `or` — a compound subject signals two transformations;
  split the commit.
- The verb must match what the diff actually does.

## Body and action lines

- One blank line after the subject; wrap every body line at 72 columns
  (trailer values in a final footer block may exceed 72 columns); no
  trailing whitespace.
- Keep it brief: explain **what** changed and **why** it exists. Include
  **how** only when the implementation is non-obvious from the diff.
- **No `What:` / `Why:` / `How:` labels.**
- A single-observation body may be plain prose.
- When the body makes multiple observations, use canonical action lines:

```text
- <Verb> <reason>.
  <optional indented how, only when load-bearing>
- <Verb> <reason>.
```

Each action bullet starts with `- <Verb>` followed by a space (verb from
the closed set) and ends with a period. (Keep each action line concise on
one line when possible so automated line-level checks like
`skill git-review check-messages` accept it cleanly.)

### Concrete message examples

Good — single-observation prose:

```text
Fix panic on empty CSV rows in parser

Reject zero-column input records instead of indexing column zero so
malformed uploads return a parse error rather than crashing.
```

Good — multi-observation action lines:

```text
Change request timeout default to 30 seconds

- Change default client timeout from 5s to 30s for slow upstreams.
- Change timeout configuration tests to assert the 30s default.
```

Bad — avoid all of these:

```text
fix(parser): fixed empty rows and cleaned up dead helper.

Why: parser crashed on empty input.
What: added bounds check and removed unused helper.
```

*(Violations: conventional prefix, past tense, compound `and`, trailing
period, mixed `Fix` + `Remove` in one commit, forbidden `Why:`/`What:`
labels.)*

## Worked example — one module, three functions

A module exposes three public functions where `B` calls `A` and `C` calls
`B` (`A ← B ← C`). That is three commits, not one:

1. `Add A` — `A` and its direct tests. A leaf with no internal caller is
   still whole: its gates pass and it is deployable alone.
2. `Add B` — `B` and its direct tests (depends on `A`).
3. `Add C` — `C` and its direct tests (depends on `B`).

Bundling `A`, `B`, and `C` into one green commit is still defective:
`git bisect` lands on three transformations at once. If `B` cannot be
honestly tested until `C` exists, keep `B` private inside `Add C` (or
fold it into `C`) rather than shipping an untested public symbol.

## Anti-patterns

- **Compound `and` / `or` subjects** — split into separate commits.
- **Bundling independent public symbols** because they are "one feature"
  or "related" — relatedness orders adjacent commits within a tier, it
  never merges them.
- **Conventional prefixes or vague subjects** (`feat:`, `chore:`, `misc`,
  `cleanup`, `update`) — use one closed verb naming the transformation.
- **Past-tense or gerund subjects** (`Fixed`, `Adding`) — use imperative.
- **Verb mismatching the diff** — e.g., `Refactor` that deletes dead code
  or alters behavior, or `Fix` that changes an existing default.
- **Chronological commit dump** — leaving independent `Remove`/`Fix`/
  `Move`/`Rename`/`Refactor` commits after `Change`/`Add` on an unshared
  branch instead of reordering them.
- **Splitting tests into a follow-up commit** — shipping an `Add`,
  `Change`, or `Fix` without its direct tests and adding tests in a
  later commit leaves the introducing commit untested and violates the
  mutation-testing floor. Keep tests in the same commit as the behavior
  they verify (or precede implementation with a valid TDD Red contract).
- **`Refactor` editing code and tests together** — destroys the oracle;
  split into two commuting `Refactor` commits or reclassify as `Change`.
- **Mixing refactor and behavior change** — invalidates behavior
  preservation; split.
- **WIP commits on shipped branches** — extract atomic commits or rewrite
  before merge.
- **`--no-verify`** — bypasses gates unconditionally; never use it.
- **`--amend` for content changes during review** — hides changes before
  audit and risks folding two transformations together. Use `fixup!`
  aimed at the owning commit; autosquash only on request. (Metadata-only
  gate-trailer amends on unshared commits are exempt.)
- **`--amend` or rebase of already-shared commits** — rewrites history
  others depend on without authorization.
- **`git reset --soft <base>` + recommit without staging first** —
  working-tree edits land unstaged, so recommitting captures the old
  index and silently drops edits while working-tree gates still pass.
  Stage (`git add -A`) before the reset and confirm `git diff HEAD` is
  empty afterward.
