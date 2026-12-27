# Convergence Map with `symbiote-sdlc`

Use this map while cross-checking `sdlc` (portable across repositories) against
`symbiote-sdlc` (Symbiote's repository-local SOP) so both converge cleanly and
`symbiote-sdlc` can shrink to pure Symbiote-specific bindings without losing
any invariant.

## Ownership split

| Concern | Owned by portable `sdlc` | Owned by repo-local `symbiote-sdlc` |
|---|---|---|
| **Authority order** | Default 4-tier authority hierarchy and contradiction escalation rule. | Exact file bindings (`spec/PREFERENCES.md`, `spec/GLOSSARY.md`, `spec/features/*.feature`, Verus/Lean modules). |
| **Architecture & seams** | Deep libraries + thin composition root, strict acyclic layer isolation, Sans-I/O + closed port manifest, ACL & zero primitive obsession, explicit `format_version` + golden fixtures, immutable events + `Intent -> I/O -> Result`, explicit state transitions, scoped glossary, typed errors, parsing hierarchy. | Exact crate tiers (`symbiote-petri`, `symbiote-event-log`, `symbiote-context`, etc.), `apps/symbiote` (`sym`/`symbiote` CLI), concrete port traits in `PUBLIC_TRAIT_MANIFEST`, `verin` macro conventions, `#![forbid(unsafe_code)]`, `thiserror`/`clap`/`regex-lite` crate policy, no-Python rule. |
| **Verification & testing** | Prevent-at-strongest-layer ladder, local proof constraint completeness & proof-preserving unwrappers, isolated black-box standalone unit + property suites (before/at/after, 80/20 independent generators, round trips), strict 4-axis coverage with deterministic coverage independence, 0-survivor mutation testing and isolated `rust-test-isolator` (`rti`) workflow (`--coverage --mutate`, `--function`, `--all-functions`, `--jobs`, `--fail-fast`, `--verbose`, `A..` ranges, zero-mutant accounting, exit-2 handling, and diff-scoped closure on `publishable` sibling-sweep and cluster-escalation tasks), Gherkin-first STE specs with zero symbol leakage & 100% `@TAG` binding, DST independent non-circular oracles + DST-lag gates + invariant graduation, tiered gate matrix, Gate Honesty, commit strategies. | Exact commands (`cargo xtask check/lint/verify/test/coverage/rti/rti-all/verus/dst/ci/merge-pr`), `cargo-nextest` + `verin`-compatible `RTI_BIN`/`RTI_MUTANTS` (`cargo-verus-mutants`) env vars, transitional `mod tests` before `mod proptests` + `./tests/{unit,integration,property}/` `#[path]` policy (`check_blackbox_unit_prop_imports` shrinking allowlist bridging to standalone `[[test]]` binaries under `T-REFACTOR-EXTERNAL-BLACKBOX-RTI-TESTS`), `crates/symbiote-sim` wildcard-match lint, `sym run-plan` gate-loop Petri-net compilation, `actions.lock` / Linux CI staging PR flow, `PRE_TREE == POST_TREE` normalization prior to `merge-pr`. |
| **Recursive improvement** | Prevention-first 6-tier prioritization + verb tie-breaker, sync/async bug-to-class fan-out (immediate twins + non-blocking sibling sweep with `<5 min` fast-disprove exit), `<fix-commit>~1` historical worktree backtesting, constraint provenance (`origin_task`, `enforcement_owner`, `Revisit when:`), probe-first flag-and-fix promotion (disposable `ast-grep` probe → durable flag/opt-in auto-fix with `<fix-commit>~1` rewrite proof → type/proof + retire), cluster-triggered architecture/proof escalation (`>= 2` siblings, review recurrences, or lint exclusions), verifying every artifact class, current-state-only documentation (docs describe `now`; planned state only in task tracker; Git holds history — no ADRs or historical snapshots in `main`), anti-self-grading, parent Q&A fold-back, single trailing independent reviews (ordinary surfaces) vs. dual-adversarial convergence (high-criticality `publishable` surfaces, back-to-back `CLEAN` on identical tree, `>= 2` recurrence redesign + 6-round hard pause, unshared-branch `PRE_TREE == POST_TREE` normalization), `read-back` validation, compaction/pruning. | `dag-chart` 1:1 worktree claiming and `T-SWEEP-*` / `T-ARCH-*` / `T-RATCHET-*` task templates, `plan.yaml` locking and `Task:` trailer checks (`cargo xtask commit-msg`), `dylint`-closed policy, `ast-grep` scoped strictly to one-off discovery probes (plus `cargo xtask primitive-audit`) before writing Rust `syn` checks in `cargo xtask verify` (with `cargo clippy --fix` for safe auto-fixes), exact high-criticality crates (`symbiote-petri`, `symbiote-event-log`, `symbiote-context`, `symbiote-kernel`, `symbiote-plan`, `symbiote-provider-contract`, security/process seams in `symbiote-adapter-cli` and `apps/symbiote`), concrete dual-adversarial reviewer bindings (`claude`/`codex` + fresh `research` subagent), `skills/symbiote-*` naming & `skills/README.md` parity, Symbiote live-doc inventory (`README.md`, `docs/architecture.md`, `docs/verification.md`, `spec/*`, `skills/*`) vs. `plan.yaml` vs. machine-only `docs/plan-archive.yaml`, docs/skills worktree exception. |

## Convergence procedure

1. **Cross-check on every `symbiote-sdlc` update:** When a new preference,
   technique, or ratchet lands in `symbiote-sdlc` or `spec/PREFERENCES.md`,
   classify it as either **portable** (belongs in `sdlc`, stated without
   Symbiote-only crate names) or **project-local** (stays in `symbiote-sdlc`).
2. **Promote portable rules here first:** Add the generalized technique, its
   rationale, and a concrete example to the matching `sdlc` reference file.
3. **Slim `symbiote-sdlc` to a thin overlay:** Once `sdlc` captures a rule
   faithfully (verified via `read-back` or a side-by-side audit), replace the
   duplicated prose in `symbiote-sdlc` with a reference to `sdlc` plus only
   Symbiote's exact commands, crate paths, and domain bindings.
4. **Preserve every mechanical check:** Never drop a Symbiote-local invariant
   during deduplication; confirm every removed sentence is either enforced
   identically by `sdlc` or still bound explicitly in `symbiote-sdlc`.
