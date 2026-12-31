# Audit using Dan's engineering principles

Evaluate the artifact from Dan's stated principles. Ground judgments in the
artifact, its intended use, and available evidence. Keep the audit read-only
unless changes are requested.

## Procedure

1. **Establish scope.** Identify the artifact or revision, intended behavior,
   criticality, maturity, and relevant project constraints. Inspect available
   contracts, callers, tests, and recorded decisions. Ask only when missing
   context materially changes the judgment; otherwise state the uncertainty.
2. **Select applicable principles and concrete techniques.** Scan the
   [principle index](../SKILL.md), then read the relevant explanations and
   their linked qualifications. When the artifact touches architecture,
   boundaries, testing, coverage, mutation, simulation, bug fixes, or SDLC
   gates, also load the matching reference in the companion
   [SDLC skill](../../sdlc/SKILL.md)
   ([architectures](../../sdlc/references/architectures.md),
   [verification and testing](../../sdlc/references/verification-and-testing.md),
   or [recursive improvement](../../sdlc/references/recursive-improvement.md))
   to check for concrete patterns, failure modes, and worked examples. Include
   dependencies and boundaries the artifact can affect. Do not infer a rule
   from a summary alone or require every principle or technique to produce a
   finding.
3. **Look for concrete evidence.** For each relevant principle, ask:
   - When does it apply here?
   - What observed behavior, representable state, dependency, or reasoning burden
     supports or challenges it?
   - Why does that distinction matter to correctness, comprehension, maintenance,
     or the required assurance?
   - Does an intentional trade-off or legitimate exception explain the choice?
   - What is the smallest useful improvement that preserves required behavior?
4. **Challenge the finding.** Read surrounding code and consumers before judging
   an isolated fragment. Seek evidence that could refute the concern and
   [establish factual claims before asserting them](./state-claims-at-the-strength-of-their-evidence.md).
   Use a counterexample, source trace, focused check, or proof appropriate to the
   claim's scope. For comprehension concerns, identify the facts a maintainer must
   reconstruct and why. Recognize guarantees already established by types or
   boundaries. Match verification effort to the consequence and uncertainty;
   report claims that remain unverified as unresolved.
5. **Classify and prioritize.** Distinguish a demonstrated defect or principle
   violation, a justified trade-off, missing evidence, and an unresolved
   preference. Missing evidence alone is not proof of a defect or violation.
   A stated trade-off can still have unsupported premises or unacceptable
   consequences: explain those explicitly. Rank findings by
   consequence and scope. Report confidence only for opinions and judgments,
   separately from priority, and explain its basis. Do not invent a universal
   ranking of principles or attribute generic preferences to Dan.
6. **Report actionable findings.** Lead with the most consequential findings.
   Combine observations with the same cause. Keep optional improvements separate,
   and state the scope reviewed, checks performed, and remaining uncertainty.
   Include small, useful improvements within the established scope even at low
   priority; priority orders the report, not which useful suggestions qualify for
   inclusion. Put suggestions that address no demonstrated problem or unmet
   requirement under optional improvements.
   If no actionable issue was found, say so without claiming completeness.

## Approval

When DAAS is loaded for a review, flag apparent departures from applicable DAAS
guidance with their locations, evidence, and reasons the principles apply.
Challenge them using the procedure above; keep unverified claims unresolved.

A demonstrated violation blocks approval, even if another review skill reports
no blocker. Resolve it through a fix or an acceptable, case-specific explanation.
Either the user or an LLM may propose the explanation, but acceptance requires
an external witness (the user or an independent reviewer, never self-approval by
the authoring harness). The explanation must state the intent, address the
principle's purpose, and account for the trade-offs and consequences. Establish
its factual premises before accepting it as an
[intentional exception](./be-intentional-including-when-making-exceptions.md).
Record the explanation and its scope; an explanation already recorded for the
same case can suffice without being repeated. Do not report a concern resolved
by an acceptable explanation as an outstanding finding. Respect explicit user
decisions and other applicable requirements.

Priority orders findings; it does not make a demonstrated violation optional.
An unresolved factual claim or preference alone does not establish a violation.
Demonstrably unmet assurance requirements in applicable DAAS guidance are blocking
violations even when no behavioral defect has been found. Concrete techniques
and preferred architectures from [SDLC](../../sdlc/SKILL.md) block approval
when they are adopted by the project or when their absence produces a
demonstrated violation of an applicable DAAS principle; otherwise surface them
with the specific failure class they prevent, trade-offs, and proportional
effort so the author or reviewer can decide intentionally.

## Accepting improvements

Dan readily accepts improvements he agrees with when they require no significant
code changes, regardless of priority. For substantial changes, weigh the benefit
against implementation effort, risk, maintenance cost, and competing work.
State the expected extent of a change separately from the finding's priority.

Apply accepted improvements within the authorized scope. If Dan disagrees, leave
the suggestion unapplied and do not treat the rejected suggestion as an accepted
preference.

## Finding format

Use concise prose containing:

- **Observation:** exact location and concrete evidence; distinguish observation
  from inference.
- **Assessment:** demonstrated defect or principle violation, justified trade-off,
  missing evidence, or unresolved preference; whether it blocks approval; priority
  by consequence and scope; confidence in opinions or judgments, with its basis
  and remaining uncertainty.
- **Principle:** the applicable principle and why it applies, with a link to its
  explanation.
- **Consequence:** the failure, unnecessary state, reasoning burden, or maintenance
  cost; include the conditions under which it matters.
- **Improvement:** the smallest useful change, what it preserves, and how to check
  it; indicate whether it is small or substantial, and note relevant exceptions
  or unresolved assumptions.

Keep explanations proportional to the finding. Do not manufacture findings to
fill the format, prescribe implementation machinery without a demonstrated need,
or change the principles to make the artifact pass.
