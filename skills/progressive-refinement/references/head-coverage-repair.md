# HEAD coverage repair

Start with coverage at HEAD. When earlier code has a coverage gap, confirm
the gap at its owning commit, add the tests there, finish the rebase, and
repeat until HEAD passes.

## Scope and success

Select the branch, accepted base, modified code, tests, and coverage criteria.
Check the code added or changed by the selected work. Do not expand this to
the entire repository unless its gate contract makes that necessary.
Keep the coverage thresholds and exclusions unchanged.

The loop is complete when the coverage gate accepts HEAD after the full
rebase. Mutation testing follows coverage; a coverage result does not show
that mutation testing passed.

The normal final target is 100% coverage and zero surviving mutants for the
modified code at HEAD. The user can choose to apply these two requirements
to every commit. Without that choice, do not add an intermediate-commit
coverage or mutation sweep. Each kept commit still needs its normal fast
gates and applicable review.

## Algorithm

1. **Check HEAD.** Do the selected coverage gate on the exact HEAD commit.
   Keep its result and inputs. If it accepts HEAD, this repair loop is done.
2. **Find one owning commit.** For an uncovered part of the modified code,
   find the commit that introduced it. Preserve a recoverable copy of the
   branch and the failing coverage evidence before changing history.
3. **Confirm at the owner.** Stop an interactive rebase at that commit and
   do its applicable coverage gate. Confirm the specific missing coverage
   before adding tests. If the gap does not occur there, find the later
   change that caused it. Do not assign the repair to an unrelated commit.
4. **Backfill at the owner.** Add tests that exercise the missing behavior
   and check its result. Put those tests into the owning commit. Keep the
   intended behavior and the commit's applicable gates correct. Do not
   suppress coverage or weaken its criteria to get an accepted result.
5. **Finish the rebase.** Replay all dependent commits and resolve related
   conflicts. Obtain the applicable gates and review for changed work.
   Reuse earlier evidence only when its relevant inputs and conditions
   still support the claim.
6. **Check HEAD again.** Do coverage on the resulting HEAD. If another gap
   exists, return to step 2. Continue until the HEAD coverage gate accepts.

Use the session's existing history and publication authorization. After an
authorized rewrite, synchronize the published branch with the exact recorded
lease and verify the remote result. Preserve separately owned branches.

## Evidence and limits

Keep the failing HEAD result, the confirmed owner result, the test repair,
and the accepted result after the rebase. Identify the exact commits and
coverage scope. Reuse existing reports instead of duplicating their content.
A harness error, incomplete run, or missing report is not an accepted gate.

This loop repairs coverage at the semantic owner. It does not replace the
selected slice's fast gates, review, or integrated qualification. Complete
coverage at the chosen scope before mutation testing. A failed or incomplete
mutation run does not establish zero surviving mutants.
