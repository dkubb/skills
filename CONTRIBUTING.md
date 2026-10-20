# Contributing

## Contribution flow

1. Read the material that owns the behavior you will change and `AGENTS.md`.
1. Make the smallest coherent change, with tests or evidence for its behavior.
1. Run the relevant validation gates for the affected files.
1. Open a pull request with the repository template and keep its description
   current as the branch changes.

## Pull requests

Use conventional commit syntax for pull request titles:
`type(scope): imperative summary`.

Start with a short, point-form summary. List changes in commit order when
practical. Follow it with a brief description of what changes and why the
change is needed. Explain the outcome for users or reviewers; include how
only when an implementation detail is novel or necessary to understand a
tradeoff.

Describe the final change for a reviewer who has not seen the conversation.
Omit development history, agent review counts, and routine implementation
mechanics visible in the diff. Include relevant validation evidence and any
material limitations, without stale counts or process narration.

Include dependencies only when the pull request has real dependencies.
Include manual acceptance steps only when a complex change needs human
verification that CI cannot provide.

## Commit history

Each commit is the smallest coherent transformation that leaves the repository
valid. Split independent changes, but keep each intermediate commit functional
and passing the gates relevant to its affected surfaces. Introduce changes in
their final form where possible; fold corrections into their owning commits
when history rewriting is authorized.

Follow the [atomic-changes commit contract](skills/atomic-changes/references/commits.md).
Use its semantic action-verb subject form rather than conventional commit
prefixes. Give each distinct commit a brief body explaining what changed and
why it exists, without `What:` or `Why:` labels. Separate the body from the
subject with a blank line and wrap it at 72 columns.
