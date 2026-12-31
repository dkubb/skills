# Real-World Calibration Loop and Recursive Refinement

Extracting a judgment skill once is only v1. A personal judgment skill gets
genuinely accurate only through a measured feedback loop against real pull
requests, designs, and bugs.

## 1. The shadow-review and retrospective measurement loop

To measure whether the skill actually matches how the person reviews code, use
either **prospective shadow reviews** (on active PRs before human review) or
**retrospective replays** (on historical PRs with recorded human comments):

1. **Run the skill on real PRs:** Have a review agent evaluate the PR in a
   fresh context using the judgment skill (plus any companion techniques skill)
   and record its findings, severity, blocking verdict, and rationale.
2. **Compare against human judgment:** Review independently as the human (for
   prospective PRs) or inspect the recorded human review comments (for
   retrospective PRs), comparing what each side flagged, accepted, or pushed
   back on.
3. **Classify every disagreement** into one of five buckets:

| Bucket | Meaning | Typical root cause |
|---|---|---|
| **False negative (missed issue)** | Human flagged a real bug, architectural smell, or missing test that the agent missed. | Missing concrete technique, missing PR review signal, or principle stated too abstractly to trigger. |
| **False positive (wrong blocker / noise)** | Agent blocked or complained about something the human intentionally accepts. | Missing qualification/exception, missing criticality/maturity boundary, or conflated preferred technique with mandatory contract. |
| **Priority / blocking mismatch** | Both noticed the issue, but disagreed on whether it blocks approval or how urgent it is. | Unclear Layer 4 approval bar or missing criticality/cost weighting. |
| **Rationale mismatch** | Same verdict, wrong reason (fragile coincidence that will break on the next PR). | Missing distinction behind the preference; agent guessed a generic textbook reason. |
| **Invented rule / scope creep** | Agent demanded an unrelated rewrite or invented a rule not in the skill. | Ambiguous authority/scope rules or vague wording exposed by `read-back`. |

## 2. Grilling the disagreement (`grill-me` in Calibrate mode)

Do not jump straight to editing `SKILL.md` after a single comment. Grill the
human on the disagreement one branch at a time:

1. **Isolate the exact distinction:** *"What concrete property made PR A
   unacceptable while similar code in PR B was fine?"*
2. **Test recurrence vs. one-off:** *"Is this a general pattern you want
   enforced across repos, a project-local preference, or a one-off contextual
   call?"* Usually observe a judgment recur before promoting it to a global
   first principle (unless the failure consequence is severe).
3. **Check whether a deterministic tool beats prose:** *"Could a compiler
   type, linter, AST rule, or repo verifier enforce this mechanically instead
   of relying on LLM review attention?"*
4. **Name the revisit condition:** *"What new evidence or tooling change would
   make you revise or drop this rule?"*

## 3. Route to the narrowest durable owner

Place every settled lesson in the **narrowest** layer that faithfully holds it
— never dump everything into the first-principles file:

1. **Type, compiler check, or formal proof** — strongest; eliminates the issue
   from review altogether.
2. **Linter, `ast-grep`, or repository verifier** — deterministic and fast;
   removes mechanical checking from prompt context.
3. **Project-local preferences or repo SDLC overlay** (such as
   `spec/PREFERENCES.md` or `symbiote-sdlc`) — repo-specific crate choices,
   commands, and local conventions.
4. **Concrete techniques and architectures skill** (`sdlc`-style) — portable
   architectures, testing/verification patterns, worked examples, and PR review
   signals.
5. **Code-review rubric** (`code-review`-style) — language-specific rules and
   diff-review procedures.
6. **Timeless first principles** (`daas`-style) — highest admission bar: only
   when the rule contributes genuinely independent judgment that passes the
   time-travel test and sensible-opposite test.

## 4. Empirical backtesting and convergence check

Before keeping an edit to the judgment skill:

1. **Replay against the motivating PR(s):** Re-run the review agent (in a fresh
   context with no chat history) on the historical PR where the disagreement
   occurred. Confirm the false negative is now caught — or the false positive
   is now suppressed — for the **right** reason.
2. **Regression-check prior wins:** Re-run on at least one earlier PR where
   the skill already matched the human's judgment, confirming the new wording
   did not introduce regressions or over-triggering.
3. **Run `read-back`:** Have a lower-power agent summarize the changed rules
   and exceptions in its own words to confirm zero authority confusion or
   invented constraints.
4. **Track convergence metrics over time:** Monitor whether human review time
   per PR drops, escaped defects drop, and disagreement counts trend downward.
   If a rule increases noise without catching real bugs, tighten or revert it.

## 5. Pruning and cross-learning

- **Prune what stops paying rent:** Every word in a judgment skill spends
  attention budget. Periodically remove rules now enforced mechanically by
  linters/types, merge overlapping examples, and retire preferences whose
  `Revisit when:` condition fired.
- **Learn from other engineers' skills:** When reading another person's
  `*-as-a-skill`, look for places where their sensible opposite conflicts with
  yours. Treat conflicts as **competing hypotheses** to test against real
  projects rather than mere matters of taste — adopt what demonstrably
  improves outcomes and record why.
