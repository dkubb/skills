# Output Blueprint for a Personal Judgment Skill

Use this blueprint when synthesizing the interview output into a durable,
agent-ready skill modeled on [DAAS](../../daas/SKILL.md) and
[SDLC](../../sdlc/SKILL.md).

## 1. Recommended skill structure

Keep timeless principles separate from faster-evolving concrete techniques so
the core skill stays small while review agents still have concrete patterns and
examples to load on demand:

```text
skills/<person>-as-a-skill/
├── SKILL.md                       # Concise index, composition rules, checklist
└── references/
    ├── audit-procedure.md         # Review procedure, approval & exception rules
    ├── <principle-slug-1>.md      # One focused explanation per principle
    ├── <principle-slug-2>.md
    └── ...

skills/<person>-sdlc/ (or references/techniques/)
├── SKILL.md                       # Concrete architectures, testing & workflow index
└── references/
    ├── architectures.md           # Preferred architectures + Good/Bad examples
    ├── verification-and-testing.md# Testing ladder, coverage, mutation, simulation
    └── recursive-improvement.md   # Bug-fix gates, prioritization, ratchet rules
```

- Start with **one combined skill** (putting techniques under
  `references/techniques/`) when the author has a modest set of techniques.
- Split into a dedicated **companion `sdlc` / techniques skill** once concrete
  architectures, testing methods, and workflows grow rich enough to be loaded
  and composed across project-specific SOPs independently.

## 2. Frontmatter and section contract

Follow `skill-writing` conventions:

- Lowercase, hyphenated directory and `name`.
- Specific `description` stating what judgment the skill encodes and when to
  trigger it (no placeholders).
- `metadata.author` and versioned `metadata.version` (bump whenever governing
  meaning, ranking, or approval bars change).
- Standard section order in `SKILL.md`:
  1. `When to Activate`
  2. `When Not to Use`
  3. `Inputs`
  4. `Outputs`
  5. `Utilities`
  6. `Process`
  7. `Validation Checklist`

## 3. Authoring bar for each artifact

### Each principle file (`references/<principle-slug>.md`)

- **Core statement (1–2 sentences):** Clear, actionable rule that passes the
  sensible-opposite test and the time-travel test.
- **Why it matters:** Concrete failure mode, reasoning burden, or maintenance
  cost it prevents.
- **Qualifications and exceptions:** Explicit conditions where the rule yields
  or scales down (criticality, maturity, cost, competing principles).
- **Unresolved tensions (honesty):** If an edge case is not settled yet, mark
  it explicitly as **Unresolved** instead of fabricating certainty.

### Each concrete technique section (`architectures.md`, `verification-and-testing.md`, etc.)

- **Pattern / technique name and summary.**
- **Why it is good:** Exact defect class or risk it eliminates.
- **Concrete example:** Short *Good* vs. *Bad* illustration grounded in real
  engineering work.
- **When it is overkill:** Explicit boundary preventing dogmatic application.
- **PR review signal:** Observable diff cue telling a review agent when to
  check this technique.

### Audit procedure (`references/audit-procedure.md`)

- Step-by-step read-only review flow: establish scope → select relevant
  principles & techniques → gather concrete evidence → challenge the finding
  (read callers, seek counterexamples) → classify & prioritize → report
  actionable findings.
- Explicit **Approval rule** distinguishing:
  - blocking violations of applicable principles or adopted contracts,
  - accepted intentional exceptions (requiring an external witness, never
    self-approval by the authoring agent), and
  - optional suggestions or unadopted preferred techniques.
- Explicit **Finding format** (Observation, Assessment, Principle/Technique,
  Consequence, Improvement) and output expectation when zero findings remain
  (state scope reviewed, checks run, and remaining uncertainty).

## 4. Pre-ship quality checks

Before finalizing any extracted or calibrated skill:

1. **Progressive disclosure check:** Keep `SKILL.md` short enough to scan in
   seconds; move detailed rationales, examples, and edge cases into
   `references/`.
2. **Non-duplication check:** Compose existing focused skills (testing,
   commit hygiene, language lints) rather than copying their text.
3. **Markdown lint and link check:** Verify every relative Markdown link
   resolves and passes repository Markdown linting (such as `mado check`).
4. **`read-back` test:** Spawn a lower-power agent with only the new/updated
   skill and ask it to explain what blocks a PR vs. what is optional, which
   concrete architectures or testing flaws it would flag, and when it would
   *not* apply a rule. Fix every drift, invented rule, or missed exception the
   `read-back` exposes.
5. **Real-case spot check:** Run the skill against at least one real PR or
   design decision from the author and verify the output matches their real
   judgment closely enough to start the calibration loop.
