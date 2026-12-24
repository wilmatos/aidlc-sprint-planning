# Structure Review

Instructions for an optional, independent review of the unit files and execution
order, offered after the validation report. The review reports findings only; the
user decides what to change.

## How to Run

The session that wrote the units shares their assumptions, so run this review as
the `aidlc-structure-reviewer` subagent. Pass it the active sprint folder
(`aidlc/sprints/{sprint}/`), the file paths and the validation report, not a summary
of the session. If that agent does not exist, use any fresh subagent and give it
this file's path too, so the review stays independent. If the host has no
subagents, run it inline and tell the user the review is not independent.

## Input

- All unit files from `aidlc/sprints/{sprint}/units/` and `aidlc/sprints/{sprint}/plan.md`
- The decisions in `aidlc/sprints/{sprint}/elaboration-log.md`
- The validation report, so the review can tell which findings are new
- The existing codebase, when the intent changes one

## What to Look For

Try to break the unit boundaries and execution order. Report where they fail once
someone builds them:

| Look for | Example |
| -------- | ------- |
| An assumption the system contradicts | A unit relies on results sorted by price; the search mode in use does not keep that order |
| A seam with no owner | Two units both read a data shape that neither unit defines |
| An undeclared order that blocks | Unit 03 needs a data shape that only Unit 05 creates, and its dependencies do not list Unit 05 |
| A target the structure cannot meet | An NFR that the chosen data store cannot reach |
| A boundary that will not hold | Two units that must change together on every edit, for a reason the units do not state |

Ground each finding in evidence the user can check: a unit file and line, a code
path, or a decision in the log. Label a finding backed only by preference as a
suggestion. Report only findings the validation report does not already contain. The
validator compares the units to the elaboration log, so when your own evidence
contradicts one of its results or shows an issue it missed, report that too. Leave
every file unchanged.

## Report Format

```markdown
## 🔍 Structure Review

### Findings

- **{Blocking / Worth fixing / Suggestion}** — Unit {NN}: {what breaks}
  - Evidence: {file:line, code path, or log Q{N}}
  - Smallest change: {what to change in the unit file or execution order}

### Verdict

{✅ No blocking findings / ⚠ Blocking findings require a decision before handoff}
```

## After the Review

Present the findings and ask which to apply. Apply only those the user picks:
record each as a decision in the elaboration log, regenerate the affected units or
execution order, then re-run the validator. Continue to HANDOFF once the user has
decided on each finding, whether or not they applied it.
