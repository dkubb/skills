# CLI Review Guidance

- When a command has a meaningful streaming result, stdout **MUST** use JSONL.
- When a command has a meaningful single result, stdout **MUST** use JSON.
- Use clear exit codes so automation can detect failures reliably.
- Prefer machine-readable output so `jq` can parse results.
- For JSONL streams, emit one JSON object per line and avoid interleaving
  human-readable text with machine output.
- When running `gh` or similar CLIs behind a proxy, prefer unsetting proxy
  env vars (for example `env -u HTTP_PROXY -u HTTPS_PROXY -u ALL_PROXY`)
  to avoid proxy interference.
- When Clap applies, help and doc strings **MUST** start with a lowercase letter
  and end with a period.
- Prefer long-form CLI options in docs and examples; avoid single-letter flags
  (reserve them for repeated interactive use).

## Subcommand output contract

- Assume any program may be embedded in another command; structure output to
  communicate maximally.
- Every subcommand either prints context-specific help when given no
  actionable command, or executes with warnings and errors on stderr, exit 0
  on success, and non-zero on error. Emit a meaningful result on stdout when
  one exists. A successful command with no result may emit nothing; do not
  fabricate placeholder output merely to make stdout non-empty.
- Give errors that callers must handle differently their own distinct exit
  codes, so an embedding script can branch on the failure mode.

## Downstream request budgets

- A CLI that preflights downstream limits **MUST** distinguish their units and
  scope from local resource caps and include every contributing input and
  protocol overhead. A byte cap alone does not establish a token limit.
- When exact measurement is unavailable, an explicitly chosen conservative
  rejection policy **MAY** use a documented conversion and headroom. It **MUST**
  identify itself as an estimate, acknowledge rejected otherwise valid requests,
  and be tested with content of differing density. Do not present a threshold
  measured on one input as a universal bound. Reject with actionable scope or
  batching guidance rather than silently truncating content required by the
  command's contract.

## Preflight, filesystem, and cancellation safety

- CLI argument parsing and synchronous input preparation (`prepare()`) **MUST**
  run before opening cloud, database, or credential clients, pinned by a
  regression test.
- Failed CLI argument parsing (`Display` and `Debug`) **MUST NOT** echo
  untrusted or secret inputs (including unknown or misspelled flags, attached
  `--flag=secret` values, stray positionals, and non-UTF-8 arguments); pin
  every redaction path with sentinel tests.
- Streaming and stdin reads **MUST** cap input without consuming unbounded
  trailing data (pinned by an early-stop test such as `Cursor::position()`),
  and generic writers **MUST** call `.flush()` with flush-failure tests.
- File output targets **MUST** be inspected without following symlinks (for
  example, `symlink_metadata` / `lstat`) before authorization or external
  spend, rejecting directories, live or dangling symlinks, and non-regular
  files (such as FIFOs). Stage writes in the target directory and check
  cancellation after upstream work and immediately before atomic persist.
