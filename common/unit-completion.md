# Unit and Sprint Completion

Records what a unit shipped in its own unit file, and at sprint end compares the
plan with what shipped. Units are often built in sessions that never load the
planning workflow, so this is how the outcome gets back to the plan.

## When to Run

- **Unit done:** the user says a unit is done or ready to merge, or the unit's
  hand-over, issue or unit file says to run unit-completion. Run it on the unit's
  own branch before the merge, and before requesting review where the unit has a
  PR, so the outcome merges with the unit and reviewers see it.
- **Sprint done:** the user says the sprint is done or asks to close it, or a
  hand-over says to close it.

A unit belongs to the sprint folder it lives in: `aidlc/sprints/{sprint}/units/{NN-name}.md`
is a unit of sprint `{sprint}`. Find the unit from the hand-over or issue, or from
the current branch name (`feature/{sprint}-{NN-name}`). Ask the user only when
neither identifies one unit file. If there is no `aidlc/sprints/*/units/`
directory, this is not an AIDLC project: say so and stop.

## What You May Change

Whoever directed the unit's work decides what this routine may change. When the
user asked you to complete the unit, or the unit's hand-over or issue names this
skill, that covers completing the unit on its own branch: writing its outcome,
committing that on the unit's branch, and copying the outcome into the unit's PR
description. In the same way, a request to close the sprint covers the close
itself (see When a Sprint Is Done). Neither request says anything about other
changes, so for any other change (another file or branch, pushing, opening a PR)
show the proposed change and ask before making it.

Treat a session as an autonomous run only when its hand-over says no person will
answer, as a conductor's or software factory's hand-over does. Any other session
has a person who reads your reply, even when it runs scripted or non-interactively,
so ask them. In an autonomous run, make only the changes the direction covers. Put
each change you would otherwise propose under **Left open** in the outcome, or in
your final report when there is no outcome to write it in (a sprint close, or a unit
that already merged).

Follow the repository's contribution workflow (its `CONTRIBUTING.md`, `AGENTS.md`
and branch rules). Commit to the default branch only when the user says so and the
project allows it. Leave the merge itself to whoever directs the unit.

## When a Unit Is Done

Add an `## Outcome` section at the end of the unit file and commit it on the
unit's own branch before the merge. The unit file is the canonical record: it
merges with the unit, survives a squash, and later sessions can read it offline on
any host. Parallel units edit different unit files, so their outcomes do not
conflict with each other. Leave the sprint's `status.md` and `plan.md` to sprint
close for the same reason.

```markdown
## Outcome

**Status:** {Done / Partly done — what is left}
**Shipped:** {what the unit delivers, in one to three lines}
**PR:** {link, "Not opened yet", or "None" for a local merge}
**Drift from the unit definition:** {stories dropped, added, or changed, and why — or "None"}
**Left open:** {changes you proposed but did not make, or "None"}
```

If the section already exists (a rerun), update it in place, including the PR
link once there is one. If the unit has a PR and you can edit it, copy the section
into the PR description as well. Where there is no PR, or you cannot edit it, the
unit file alone is enough.

If the unit has already merged without an outcome, propose writing the section on
a new branch and ask before committing, because that change is outside the unit's
own branch.

## When a Sprint Is Done

Use the sprint the user or the hand-over names. Otherwise use the sprint folder
whose `status.md` has no date in the `Closed` row; if there are several, ask which.

1. Read the `## Outcome` section of each unit file on the branch the units merged
   into (usually the default branch) and compare it with
   `aidlc/sprints/{sprint}/plan.md`. Note units that shipped, were dropped, were
   added outside the plan, drifted from their definition, or have no outcome.
2. Present that comparison. Update the Units table in
   `aidlc/sprints/{sprint}/status.md` to match, and add any unit built outside the
   plan to `plan.md`.
3. Close the sprint by the planning workflow's Closing a Sprint rule: confirm the
   sprint folder with the user (a hand-over that names the sprint already does),
   then write today's date (YYYY-MM-DD) to the `Closed` row of its `status.md` (add
   a `| Closed | |` row under Last Updated if it has none) and update Last Updated.
   The next planning session reads that date to start a new sprint folder.

A request to close the sprint is direction to commit the close, so commit these
changes on the branch the user or the hand-over names, or otherwise on a new
`sprint-close/{sprint}` branch off the default branch. Put the comparison in the
commit message. The request does not cover pushing the branch or opening a PR, so
ask before either, and put the comparison in the PR description if you open one.
