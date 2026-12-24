# Resume Protocol

## State Detection

Each mob elaboration session lives in its own sprint folder, `aidlc/sprints/{sprint}/`.

If any of `elaboration-log.md`, `status.md`, `plan.md` or `units/` exists directly
under `aidlc/`, a session in the old layout is waiting. Migrate it first (see
Migrating the Old Layout below), then continue.

On activation, find the active sprint. A sprint folder is **open** if it has an
`elaboration-log.md` and its `status.md` has no date in the `Closed` row. COMPLETE
only means the mob elaboration session finished; the `Closed` date is written when the
user closes the sprint (see Closing a Sprint in the workflow).

- **No open sprint:** Fresh session. Proceed to INIT.
- **One open sprint:** That is the active sprint. Read its log and detect the
  current phase.
- **Several open sprints:** List them (folder, intent, current phase) and ask the
  user which to resume, or whether to start a new sprint.

If the user names a sprint, use that folder. If the user asks for a new sprint,
proceed to INIT. If the user asks to close a sprint or says it is finished, follow
Closing a Sprint in the workflow instead of the resume presentation.

### Migrating the Old Layout

The old layout kept the session files directly under `aidlc/` and named spec
directories `NN-name` without a sprint prefix. Moving them takes the user's
confirmation, because branches, spec documents and notes may still refer to the
old paths.

1. Propose a sprint folder name drawn from the log's intent, and check it is free as
   INIT does.
2. List every planned move:
   - each of `aidlc/elaboration-log.md`, `aidlc/status.md`, `aidlc/plan.md` and
     `aidlc/units/` that exists → `aidlc/sprints/{sprint}/`
   - each `specs/NN-name/` or `.kiro/specs/NN-name/` where `NN-name.md` exists in
     `aidlc/units/` → `{sprint}-NN-name/` in the same parent. List any other
     `NN-*` directories there and ask whether they belong to this sprint.
3. Present the moves as a `from → to` table with the folder name, and wait for the
   user to confirm or change them.
4. Check every destination first. If any exists, stop before moving anything, name
   it, and ask the user how to proceed, since moving onto it would overwrite files.
5. Make the moves (`git mv` for tracked paths, otherwise `mv`), show the result,
   and continue with the migrated sprint.

If the user declines, leave the files where they are and continue with the sprint
folders under `aidlc/sprints/`, or INIT if none is open. Tell the user the old
session can be resumed once it is moved.

### Phase Detection Algorithm

1. Read the full content of `aidlc/sprints/{sprint}/elaboration-log.md`
2. Find the last line matching `## Phase: {PHASE_NAME}`
3. Extract the phase name and any parameters (e.g., question number)
4. Cross-reference with `aidlc/sprints/{sprint}/status.md` if it exists

### Detecting Incomplete Phases

| Condition | Interpretation |
|-----------|---------------|
| QUESTIONING but last question has no `**Answer:**` | User hasn't answered yet |
| READY_CHECK but no answer follows | User hasn't confirmed readiness |
| DECOMPOSE but `aidlc/sprints/{sprint}/units/` is empty | Decomposition was interrupted |
| HANDOFF or COMPLETE but status.md shows no work started | User hasn't started implementation |

## Resume Presentation

```markdown
## 🔄 Resuming AIDLC Session

**Sprint:** `aidlc/sprints/{sprint}/`

**Intent:** {original intent, first 2 sentences}

### Session Progress

| Metric | Value |
|--------|-------|
| Current phase | {phase} |
| Questions asked | {N} |
| Questions answered | {M} |
| Decisions recorded | {count} |
| Units generated | {count or "not yet"} |

### Key Decisions So Far

{numbered list of important decisions}

### Where We Left Off

{what was happening when interrupted}

---

> **How would you like to proceed?**
>
> 1. **Continue** from where we left off
>
> 2. **Review** decisions made so far
>
> 3. **Restart** from a specific point
>
> 4. **Skip to decomposition** (if enough context exists)
>
> 5. **Close this sprint** (when its units are built)
```

## Recovery Scenarios

### Interrupted During Questioning

1. Check if last question has an answer
2. If no answer: re-present the last question
3. If answer exists but no next question: generate the next one

### Interrupted During Decomposition

1. Check `aidlc/sprints/{sprint}/units/` for generated files
2. If partial: list what was generated and what's missing
3. Offer to regenerate all or just missing units

### Interrupted During Handoff

1. Check `aidlc/sprints/{sprint}/status.md` for progress, and the `## Outcome`
   section of each unit file for units already finished
2. Present roadmap with current status
3. Ask which unit to work on next

### Corrupted Log

1. Present what you can determine
2. Ask user to confirm current state
3. Append recovery note:

```markdown
## Recovery Note

Session resumed. Previous state: {detected}. User confirmed: {phase}.
```
