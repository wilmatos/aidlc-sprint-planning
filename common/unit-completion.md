# Unit and Sprint Completion

Records what a unit shipped in its own unit file, and at sprint end compares the
plan with what shipped. Units are often built in sessions that never load the
planning workflow, so this is how the outcome gets back to the plan.

## When to Run

- **Unit done:** the user says a unit is done or ready to merge, or a unit file's
  "Before merging this unit, run unit-completion." line or the unit's hand-over or
  issue brings you here. Run it on the unit's own branch before the merge, so the
  outcome merges with the unit.
- **Sprint done:** the user says the sprint is done or asks to close it.

A unit belongs to the sprint folder it lives in: `aidlc/sprints/{sprint}/units/{NN-name}.md`
is a unit of sprint `{sprint}`. If there is no `aidlc/sprints/*/units/` directory,
this is not an AIDLC project: say so and stop. If it is unclear which unit is
meant, ask the user which unit file it is.

## What You May Change

Whoever directed the unit's work decides what this routine may change. When the
user asked you to complete the unit, or the unit's hand-over or issue names this
skill, that covers completing the unit on its own branch: writing its outcome,
committing that on the unit's branch, and copying the outcome into the unit's PR
description. A request to finish a unit says nothing about anything else, so for
any other change (another file or branch, opening a PR, the sprint-close changes)
show the proposed change and ask before making it. If nobody is there to ask, as
in an autonomous build, leave that change out and list it under **Left open** in
the outcome.

Follow the repository's contribution workflow (its `CONTRIBUTING.md`, `AGENTS.md`
and branch rules). Commit to the default branch only when the user says so and the
project allows it. Leave the merge itself to whoever directs the unit.

## When a Unit Is Done

Add an `## Outcome` section at the end of the unit file and commit it on the
unit's own branch before the merge. The unit file is the canonical record: it
merges with the unit, survives a squash, and later sessions can read it offline on
any host. Parallel units edit different unit files, so their outcomes never
conflict. Leave the sprint's `status.md` and `plan.md` to sprint close for the same
reason.

```markdown
## Outcome

**Status:** {Done / Partly done — what is left}
**Shipped:** {what the unit delivers, in one to three lines}
**PR:** {link, or "None" for a local merge}
**Drift from the unit definition:** {stories dropped, added, or changed, and why — or "None"}
**Left open:** {changes you proposed but did not make, or "None"}
```

If the section already exists (a rerun), update it in place. If the unit has a PR
and you can edit it, copy the section into the PR description as well, so
reviewers see it there. Where there is no PR, or you cannot edit it, the unit file
alone is enough.

If the unit has already merged without an outcome, write the section on a new
branch and ask before committing, because that change is outside the unit's own
branch.

## When a Sprint Is Done

Close the sprint the user or the direction names. Otherwise use the sprint folder
whose `status.md` has no date in the `Closed` row; if there are several, ask which.

1. Read the `## Outcome` section of each unit file on the default branch (or the
   branch the units merged into) and compare it with
   `aidlc/sprints/{sprint}/plan.md`. Note units that shipped, were dropped, were
   added outside the plan, drifted from their definition, or have no outcome.
2. Present that comparison as the close summary. Propose updating the Units table
   in `aidlc/sprints/{sprint}/status.md` to match, and adding any unit built
   outside the plan to `plan.md`.
3. Close the sprint. If the planning workflow is loaded, continue with its Closing
   a Sprint steps. Otherwise write today's date (YYYY-MM-DD) to the `Closed` row of
   the sprint's `status.md` and update Last Updated; that is the same rule, which
   the next planning session reads to start a new sprint folder.

Make these changes on the branch the user or the direction names. Otherwise
propose a sprint-close branch off the default branch and ask before committing or
opening a PR. Put the close summary in the commit message, and in the PR
description if there is one.
