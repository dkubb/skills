---
name: git-review
description: >-
  Review commit ranges, branches, and fixup chains against the canonical
  atomic-changes contract, and execute authorized history repairs (splitting
  oversized commits, reclassifying verbs, folding fixups, and reordering into
  transformation-priority order). Uses deterministic Git evidence plus
  mandatory hunk-verb and canonical-order audits.
compatibility: Unified agent skills CLI
metadata:
  author: dkubb
  version: "2026-12-v1"
triggers:
  - "git review"
  - "review commits"
  - "review commit history"
  - "review the branch history"
  - "review this commit range"
  - "review the fixup chain"
  - "audit commits"
  - "audit git history"
  - "are these commits atomic"
  - "normalize commit history"
  - "rearrange commit history"
  - "check commit order"
---

# Git Review

Audit a commit range as individually deployable transformations and as
one canonically ordered history, then repair it only when authorized.
Apply the **deploy-one-a-day test** to every commit: if a multi-commit
branch were deployed one commit per day, every commit must pass full
relevant gates individually with zero breakage, zero regressions, and no
reliance on a later commit to "unbreak" it.

**Mandatory references:** Load `atomic-changes` and its
`references/commits.md` completely before every review, along with this
skill's `references/review.md`. `atomic-changes/references/commits.md` is
the sole authority for verbs, classification, splitting rules, canonical
ordering, and message format.

**Do not suffer automation bias:** `skill git-review check-messages` and
`check-dates` verify **syntax and timestamps only**. Passing them proves
nothing about whether a commit is atomic, whether its verb matches its
diff, whether a diff should be split, or whether commits are in canonical
order.

## When to Activate

- Auditing a commit, commit range, branch, or `fixup!` chain.
- Checking whether commits need splitting, verb reclassification,
  rewording, fixup folding, or reordering into canonical order.
- Verifying that every retained commit passes its relevant gates on its
  own.
- Executing an authorized history normalization with before-and-after
  tree evidence.

## When Not to Use

- Reviewing code quality without auditing commit history (use
  `code-review`).
- Planning and creating new atomic commits from scratch (use
  `atomic-changes`).
- Drafting a pull-request title or body.

## Inputs

- Repository path.
- Base and head refs, or `--root` for all reachable commits.
- Affected surfaces and their relevant gate commands.
- Exact-state gate evidence already available for individual commits.
- Authorization scope: read-only review (default) vs authorized repair
  (fixups, splitting, rewording, reordering, autosquash).

## Outputs

Emit results in this exact order:

1. **Findings ordered by severity** (`Blocker`, `Major`, `Minor`,
   `Advice`) with commit SHAs, file references, violated contract rule,
   and smallest concrete repair.
2. **Open questions or missing evidence.**
3. **Per-commit hunk-verb audit table:**

   | SHA | Claimed verb | Diff-derived verb(s) | Diff size | Split needed? | Depends on | Gates | Result |
   |---|---|---|---|---|---|---|---|

   For any commit with `Split needed? = Yes`, list the exact proposed
   sub-commits (verb, summary, files/symbols, and why each passes alone).
4. **Canonical order diff:** Actual commit sequence vs computed canonical
   sequence (Dependencies → Verb tier → Relatedness within tier →
   Minimum churn → Alphabetical), explicitly flagging every out-of-tier
   inversion without a dependency edge, plus fixup ownership, date check,
   and tree-hash state.
5. **Concrete repair plan** (when repair is requested or findings require
   one): exact splits, reclassifications, fixup targets, and target
   commit order.

## Utilities

Deterministic `skill git-review` CLI commands:

- `skill git-review resolve-base [BASE_REF]` — emits an explicit base,
  current PR base, default branch, or `main` as `{"base_ref": "..."}`.
- `skill git-review resolve-targets BASE_REF [BRANCH_REF] [REF...]` —
  selects commits in dependency-safe Git topological order as JSONL.
- `skill git-review tree-hashes BASE_REF [BRANCH_REF]` — emits commit and
  tree SHAs as JSONL for before/after rewrite proof (supports
  `--commits-file PATH`).
- `skill git-review check-messages BASE_REF [BRANCH_REF]` — checks
  canonical subject/body syntax and emits invalid commits as JSONL
  (supports `--root [REF]` and `--commits-file PATH`).
- `skill git-review check-dates BASE_REF [BRANCH_REF]` — checks committer
  timestamps strictly follow non-base parents (author dates are not
  ordered; base parent is exempt).
- `skill git-review message VERB --summary TEXT [--body TEXT | --action TEXT...]`
  — composes a validated canonical commit message as JSON.
- `--commits-file PATH` accepts the JSONL emitted by `resolve-targets`
  (one `{"commit": "<sha>"}` object per line; rejects duplicates or
  out-of-range SHAs).

Additional tools and rules:

- Use `git log`, `git show`, `git diff`, and `git rev-list` for diff and
  blame evidence; prefer repo wrappers when they yield identical facts.
- Date preservation rule: retain original author identity and timestamp;
  prefer matching author and committer names/dates; advance minimally
  only when a non-base parent requires it — never reset dates to "now" or
  rewrite timestamps merely because the base moved.
- `references/review.md` defines the full semantic audit, hunk-verb
  splitting check, canonical-order diff, and authorized repair procedure.

## Process

1. **Load contracts:** Read `atomic-changes/SKILL.md`,
   `atomic-changes/references/commits.md`, and `references/review.md`
   completely.
2. **Pin target and gather mechanical facts:** Resolve base and exact
   head SHA (do not follow a moving ref); run `tree-hashes`,
   `check-messages`, and `check-dates`; record changed files, diff sizes,
   `fixup!`/`squash!`/merge/WIP commits, and existing exact-state gate
   evidence.
3. **Run the Per-Commit Hunk-Verb Audit (`references/review.md`):**
   Read each individual parent-to-commit diff (`git show <sha>`). Derive
   each hunk's verb from `atomic-changes/references/commits.md` — never
   take the subject verb on faith. Test all hard split triggers, deletion
   pressure, gate integrity, and hunk ownership/churn.
4. **Run the Canonical Order Diff (`references/review.md`):**
   Build the dependency edges across `BASE..HEAD`, sort commits by
   Dependencies → Verb tier → Relatedness (within tier) → Minimum churn
   → Alphabetical, and diff against the actual `git log` sequence. Flag
   every unblocked out-of-tier inversion and every branch-local churn
   hunk that belongs in an earlier owning commit.
5. **Report findings first:** Emit Outputs 1–5 in order. Stay strictly
   read-only unless repair is explicitly authorized.
6. **Execute authorized repair (`references/review.md`):**
   Record pre-rewrite refs and tree hashes; create auditable `fixup!`
   commits during review, or split, reclassify, fold branch-local fixups,
   and reorder into canonical order when normalization is authorized.
   Use specialist tools (`commit-surgery`, `rebase-verify`, `git-absorb`,
   `git-sequence-editor`) when available, or native Git otherwise.
7. **Verify post-rewrite state:** Confirm expected final tree hash, clean
   worktree, passing `check-messages` and `check-dates`, and exact-state
   project gates on every retained commit.

## Validation Checklist

- `atomic-changes/references/commits.md` was loaded and applied as the
  sole normative commit contract.
- Exact base, head SHA, and every commit in `BASE..HEAD` were pinned and
  inspected (not just the aggregate diff or latest commit).
- Every commit underwent a hunk-level verb derivation and split-trigger
  check; diffs over 50 lines explicitly tested a candidate split.
- Verb-vs-diff accuracy was verified independently of `check-messages`.
- Actual commit order was explicitly diffed against computed canonical
  order (Dependencies → Verb tier → Relatedness within tier → Minimum
  churn → Alphabetical).
- Later hunks editing branch-introduced code were traced to their owning
  commit and flagged for folding unless they add a justified independent
  layer.
- Every `Add`, `Change`, and `Fix` carries its direct tests in the same
  commit; any follow-up test-only commit for branch-introduced behavior
  was flagged as a Blocker to fold into the owning commit.
- Every retained commit has exact-state evidence for all relevant gates.
- Review stayed read-only unless repair was explicitly authorized.
- Any authorized rewrite preserved intended trees, kept original author
  metadata/dates (advancing minimally only when required), and left the
  worktree clean.
