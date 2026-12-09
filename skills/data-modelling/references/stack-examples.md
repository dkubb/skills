# Non-Normative Stack Examples (PostgreSQL and Rust)

These examples illustrate the technology-neutral obligations in the core
interview modules. Preserve the underlying contract obligation when using a
different language or database.

## PostgreSQL examples

### Connection defaults and transaction scopes

- Initialize connections with `SERIALIZABLE READ ONLY` so standalone statements
  inherit read-only serializable visibility by default. Grant write privileges
  and opt into read/write mode deliberately (including for writing functions
  called through `SELECT`).
- Keep serializable isolation on write paths unless the contract explicitly
  justifies a weaker level. If a session default changes, verify what the next
  connection borrower inherits after both success and failure.
- Consider `DEFERRABLE` for long read-only operations when waiting for a safe
  snapshot is preferable to handling serialization failures.
- Remember that a standalone statement runs in its own transaction using
  connection defaults, while a single round trip or function can execute
  multiple statements. Use an explicit transaction (`BEGIN READ WRITE` on a
  read-only-by-default connection, or a dedicated read/write connection) when
  dependent writes require one atomic scope.

### Native constraints and domain pitfalls

- Prefer direct declarative constraints (domains, `CHECK`, primary/foreign keys,
  `UNIQUE`, exclusion constraints, indexes, privileges, isolation, and locking)
  over procedural triggers; use deferred constraint triggers only when scope
  requires them and trace overlapping writes.
- **UUID-role pitfall:** PostgreSQL can implicitly coerce distinct domains over
  `uuid` back to `uuid` during resolution. In probes with two `uuid` domains,
  equal values joined across roles and a repository-ID function accepted a
  snapshot-ID argument. Enforce stored ownership with explicit foreign keys
  rather than relying on domain separation alone.
- **Bounded integer domains:** For probability in integer hundredths
  (`0..=100`), use a `smallint` domain with separately named lower and upper
  `CHECK` constraints, exclude `NULL` on the column (`NOT NULL`), and test that
  both endpoints (`0` and `100`) persist and reconstruct cleanly.
- **Privileged writers on append-only tables:** Compare ordinary application
  roles (calling approved constructors) against internal roles with direct
  `INSERT` privileges; a direct insert after publication can alter a published
  snapshot's membership even under serial execution.

## Rust examples

### Role separation and bounded types

- Distinct Rust newtypes over `Uuid` prevent passing a `SnapshotId` to a
  `RepositoryId` parameter at compile time; pair them with storage foreign keys
  when ownership across persisted records is also required.
- For probability in integer hundredths (`0..=100`), a private `u8` newtype
  enforces `<= 100` at its single audited constructor while matching the
  database's `0..=100` domain.

### Physical layout and ABI (`#[repr(transparent)]`)

- Distinguish language layout guarantees from compiler-specific observations
  (for example, a struct without `#[repr(transparent)]` may still pass a size
  assertion on one compiler version without carrying a portable guarantee).
- Add `#[repr(transparent)]` on a single-field `NonZeroU8` newtype (so
  `Option<Wrapper>` carries a documented one-byte layout guarantee) only when
  a consumer or measured requirement justifies the public layout commitment —
  avoid prescribing layout attributes everywhere by default.

### Verification and mutation hygiene

- In workspaces that set `[workspace.lints.rust] warnings = "deny"`, enable
  `cap_lints = true` in `.cargo/mutants.toml` (or `RUSTFLAGS="--cap-lints warn"`)
  so `cargo-mutants` does not misclassify unused-parameter mutations as
  `unviable` before tests run.
- Because `cargo-mutants` skips `verus! { ... }` macro blocks, pair
  `cargo-mutants` over Layer 4/non-macro glue with negative-control Verus
  fixtures that inject broken postconditions, forged constructors, and dead-arm
  bypasses and confirm the verifier rejects each one.
- Exercise every declarative macro and proc-macro inside a separate downstream
  crate verified by `cargo verus verify` whose own `Cargo.toml` defines no
  mirrored upstream feature names (with `unexpected_cfgs = "deny"`), catching
  items accidentally emitted outside `verus! { ... }` and accidental
  `cfg(feature = ...)` leaks into caller crates.
- Test post-monomorphisation `const` gates (`Gate::VALID` / `E0080`) with full
  `cargo build` rather than `cargo check`, because `cargo check` does not
  monomorphise generic bodies or evaluate post-monomorphisation panics.
- Pair `cargo-mutants` (non-`verus!` Rust glue and proc-macros) with
  `cargo-verus-mutants` (`verus! { ... }` exec bodies via module-scoped
  `cargo verus focus`, and contract/redundancy operators such as `dead-refusal`
  via whole-package verification), cleaning `target/verus-partial` per mutant
  so Cargo does not serve stale cached verification results. Never treat a
  `drop-requires` hit on a `#[verifier::external_body]` axiom as safe to
  remove: Verus skips axiom bodies, so dropping an axiom's precondition
  silently introduces unsoundness.
- Never trust an `external_body` monotonicity axiom over `(num as f64) / (den as f64)`
  or `(num as f32) / (den as f32)` for wide `i64` inputs: above
  `2^24` (`f32`) or `2^53` (`f64`), separate casts double-round and invert
  exact rational order. Use single-rounding integer `u128` shift-and-divide
  with sticky bit and prove monotonicity directly.
- Enforce a single canonical verifier syntax in AST auditors: ban alternate
  attribute forms (`#[verifier(...)]`, `#[verus::...]`), sibling entrypoints
  from `vstd::prelude` / `verus_builtin_macros` across all macro positions
  (including `Stmt::Macro`), and all alias-smuggling channels — parent-module
  `UseTree::Rename` (`use vstd::prelude as p;`), `Item::ExternCrate` aliasing
  (`extern crate vstd as v;`), and forbidden leaf renames (with only narrow,
  explicitly audited single-site re-export carve-outs such as top-level
  `pub use vstd as __vstd;`). Normalize raw identifiers (`r#...`) across every
  AST and token-list comparison (including `#[coverage(r#off)]` and
  `#[r#cfg_attr(...)]`), peel `Expr::Paren`/`Expr::Group` around callees,
  enforce unconditional attribute bans inside `visit_attribute` (catching
  expression/loop-level `#[verifier::assume_termination]`), and derive banned
  desugared builtins and escape attributes from pinned `verus_builtin` and
  `rust_verify --no-cheating` (`assume_`, `no_unwind`, `no_unwind_when`,
  `inline_air_stmt`, `assume_termination`, `assume_unsupported_attributes`,
  `external_trait_extension`). Parse `#[cfg_attr(...)]` with a dedicated
  fail-closed predicate parser supporting Rust 1.88+ `cfg_boolean_literals`
  (`true`, `false`, `not(false)`, `any(true, ...)`) and emit a violation on
  parse errors instead of skipping silently. Fail closed on all `*::Verbatim`
  AST fallback variants (`Item`, `ImplItem`, `TraitItem`, `ForeignItem`,
  `Expr`) and reject bodyless `Item::Fn`/`ImplItem::Fn` (`semi_token.is_some()`)
  without `Publish::Uninterp`.
- In `verus!` exec code, bind pure getters before short-circuiting `&&`/`||`
  branches (`let lo1 = *l1.lo(); let lo2 = *l2.lo();`) so Z3 keeps both
  getters' postconditions available on the `else` branch without extra runtime
  or branch-coverage cost.
- In multi-item declarative macros (such as `define_pattern!` emitting a type
  alias plus a hidden marker struct and trait impls), forward only an explicit
  allowlist (`#[cfg]`, `#[allow]`) onto auxiliary items rather than every
  non-`doc` attribute, which breaks alias-only `#[expect(...)]` under
  `-D warnings`, and test mutually exclusive duplicate-name `#[cfg]` arms.

### Foreign-carrier boundary pitfalls

- **Named `MAX` vs. constructible supremum:** `chrono::DateTime::<Utc>::MAX_UTC`
  ends at `.999_999_999` sub-second nanos, yet `DateTime::from_timestamp` can
  construct leap-second instants up to `1_999_999_999` nanos on seconds where
  `secs.rem_euclid(60) == 59`. Pin both endpoint representability and
  `endpoint ± 1` rejection with compile-time `const _: () = assert!(...)`.
- **Quotient `Eq`/`Ord` vs. representation `Model`:** `rust_decimal::Decimal`
  treats `1.0 == 1.00` under `PartialEq`/`Ord`, while scale/precision rules
  observe `(mantissa, scale)`. Keep the model representation-faithful while
  omitting injective model-equality/order traits that would disagree with
  `Decimal::eq`/`cmp`.
- **Fail-closed `#[non_exhaustive]` foreign enums:** Match
  `unicode_general_category::GeneralCategory` with an explicit positive
  `matches!` allowlist rather than `!matches!` so future variants fail closed
  and LLVM branch coverage has no unreachable wildcard arm.
