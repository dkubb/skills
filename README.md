# agents

> The agent skills I reach for most — kept sharp, and shared. Fewer, better
> tools for thinking through hard problems, not a process framework to adopt.

A *skill* is durable operating guidance: a way of approaching a problem, written
down once so an agent (or a person) can load it on demand. Most here are pure
guidance — a `SKILL.md` you read and apply. `code-review` and `git-review` also
ship runnable CLI subcommands, `trailblazer` ships a rebase-todo validator, and
`state-space-minimization-formal` includes a Lean claim checker.

## Skills

| Skill | Kind | What it gives you |
|---|---|---|
| [`daas`](skills/daas/SKILL.md) | guidance | Dan Kubb's core engineering principles, trade-off rules, and audit procedure that other skills align with. |
| [`sdlc`](skills/sdlc/SKILL.md) | guidance | Concrete architectures, prevent-at-strongest-layer verification techniques, testing/mutation/DST patterns, and recursive SDLC improvement practices extending `daas`. |
| [`judgment-as-a-skill`](skills/judgment-as-a-skill/SKILL.md) | guidance | `grill-me`-driven interview and real-world PR calibration loop to extract or refine personal engineering judgment skills like `daas` and `sdlc`. |
| [`data-modelling`](skills/data-modelling/SKILL.md) | guidance | Structured interview and contract-design workflow for strict data models, permitted transitions, observable outcomes, and verification. |
| [`state-space-minimization`](skills/state-space-minimization/SKILL.md) | guidance | Make invalid states unrepresentable. Shrink what a program *can* express until whole classes of bugs have nowhere to live. |
| [`state-space-minimization-formal`](skills/state-space-minimization-formal/SKILL.md) | guidance + Lean | The same idea as a compact formal calculus: domains, ranges, invariants, morphisms, normal forms, and proof-preserving boundaries. |
| [`formal-design`](skills/formal-design/SKILL.md) | guidance | Pre-flight decision procedures run before authoring a formal slice or rung (identities, carriers, primitives, seams, effects, proof hygiene). |
| [`find-and-prove`](skills/find-and-prove/SKILL.md) | guidance | Adversarial oracle-hunt review for formal and high-stakes artifacts — rank public observations, attack with witnesses, and classify enforcement strength. |
| [`atomic-changes`](skills/atomic-changes/SKILL.md) | guidance | Break work into the smallest steps that each leave the system valid or better — foundation first, ordered so partial progress is never a regression. |
| [`progressive-refinement`](skills/progressive-refinement/SKILL.md) | guidance | Keep passing checkpoints, refine work through reviews, and extract standalone slices into atomic Git history. |
| [`code-review`](skills/code-review/SKILL.md) | guidance + CLI | A clear, cross-language code-review discipline — and the rules for changing the rules. Ships a bundled lint suite you can run with `skill code-review lint`. |
| [`git-review`](skills/git-review/SKILL.md) | guidance + CLI | Review commit ranges against the atomic-changes contract using deterministic Git evidence. |
| [`gh-review`](skills/gh-review/SKILL.md) | guidance | Write GitHub PR reviews and respond to feedback with Conventional Comments, precise inline ranges, and verified submission. |
| [`trailblazer`](skills/trailblazer/SKILL.md) | guidance + script | Pipelined parallel-worktree development separating fast exploratory lanes from per-commit verification, fixup, and fold lanes. |

## Use them

Each skill is a directory with a `SKILL.md` — that document *is* the skill.
Point your agent's skills directory at the ones you want (symlink rather than
copy, so updates flow straight through):

```sh
git clone https://github.com/dkubb/skills
ln -s "$PWD/skills/skills/state-space-minimization" \
  ~/.claude/skills/state-space-minimization    # exact path depends on your agent
```

For the skills with executable behavior, a unified `skill` CLI ties them
together:

```sh
cargo run --package skill                    # see what's available
cargo run --package skill code-review lint   # run the bundled lints here
```

`code-review lint` runs a bundled [Dylint](https://github.com/trailofbits/dylint)
suite; the first run bootstraps Dylint (clone, build the driver, compile the
lints) and later runs reuse the cache. The workspace pins a nightly in
`rust-toolchain.toml`, and the `just` recipes wrap cargo so you stay on it.
