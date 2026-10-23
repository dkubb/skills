---
name: gh-review
description: >-
  Write and publish GitHub pull-request feedback with Conventional Comments.
  Set comment intent, place inline ranges, avoid duplicate feedback, submit
  reviews, verify posted comments, and resolve addressed threads. The caller
  supplies the review rubric.
compatibility: Unified agent skills CLI
metadata:
  author: dkubb
  version: "2026-10-v1"
triggers:
  - "GitHub review"
  - "leave PR comments"
  - "post review comments"
  - "publish review findings"
  - "Conventional Comments"
---

# GitHub review comments

This skill covers how to comment on a pull request, not what to look for.
The caller supplies the rubric, scope, and blocking decisions.

## Comment prefixes

Use the caller's or repository's conventions when given. Otherwise:

| Prefix | Intent |
|---|---|
| `__suggestion:__` | A judged blocking correction |
| `__suggestion: (nitpick)__` | A nonblocking improvement |
| `__comment:__` | An observation |
| `__question:__` | A question or uncertainty |

- Use these prefixes exactly.
- Do not make every finding blocking. A question is not automatically a blocker.
- One concern per comment. Explain the consequence when it is not obvious.
- Ask a question when the concern is not established. Do not state uncertainty
  as a finding.

## Writing for readers

Write for humans first, while preserving the technical detail an LLM needs to
resolve the issue. Make feedback readable and scannable:

- Lead with the requested change or question. Bold only the type label, not
  the whole first line.
- Explain the consequence in a short paragraph before supporting details.
- Use blank lines, grouped bullets, and bold labels to separate evidence,
  affected cases, and requested validation. Use sections for longer comments.
- Preserve exact symbols, locations, inputs, limits, expected behavior, and
  verification caveats. Improve their presentation rather than deleting them.
- Keep related evidence together; avoid dense paragraphs of semicolon-separated
  findings. Scale the structure to the comment instead of adding ceremony to
  a simple observation.
- When editing published feedback, preserve its intent and uncertainty unless
  new evidence justifies changing them.
- Write from the perspective of the account publishing the feedback. Use first
  person for that author's judgments and decisions; do not refer to the author
  by name in the third person. Keep evidence attribution accurate: do not imply
  the account owner personally ran a probe or performed work done by an agent.

## Placement

Use the smallest scope that covers the concern:

1. Line: one affected line.
2. Line range: the full contiguous affected range.
3. File: a per-file comment for a concern that applies to the entire file.
4. PR: a PR-wide comment or review body for concerns that span files or the
   overall change.

Do not invent an inline location to make the API accept a comment.

## Process

1. If the PR has no assignee, ask the user whether to assign the author.
   If the PR is a draft, ask whether to mark it ready for review.
   Change neither without an answer.
2. Check the target repository's contributing guide (including root
   `CONTRIBUTING.md` or `.github/CONTRIBUTING.md`) and pull request template.
   Repository guidance takes precedence. For either document that is absent,
   use the skills repository's [contributing guide](../../CONTRIBUTING.md) or
   [PR template](../../.github/pull_request_template.md) as the corresponding
   default. Resolve these links from this skill's source checkout; if a default
   is unavailable, report the missing guidance rather than inventing it.
   Apply defaults only where they do not conflict with the target repository's
   instructions. Do not copy the fallback files into that repository unless
   asked. Cross-check the PR title and summary against the actual diff, and
   flag unsupported claims or omitted changes.
3. Read existing inline threads, review bodies, and PR comments first. Do not
   duplicate a concern that is already flagged; reply to its thread instead.
4. Honor publication authority. A request to post comments authorizes them;
   do not ask again. Without it, draft locally. If asked to show drafts first,
   do so.
5. Recheck the PR head before posting. If it moved, revalidate findings and
   coordinates.
6. Submit `REQUEST_CHANGES` when the review has a judged blocking
   `__suggestion:__`, and `COMMENT` otherwise. `APPROVE` needs explicit
   authority.
7. Read back what GitHub actually published. If a request fails or times out,
   inspect existing reviews and comments before retrying.
8. Report the comment URLs, the reviewed revision, and anything not posted.

## Later passes

On a subsequent review pass, resolve an older thread once the current code
shows its concern is addressed. Do not ask for confirmation first. Leave
disputed or unfixed threads open. A merge alone is not evidence of a fix.
