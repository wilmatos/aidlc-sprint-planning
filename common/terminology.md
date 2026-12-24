# Terminology

Use these terms consistently across all phases and output.

| Term | Meaning | Example usage |
|------|---------|---------------|
| **mob elaboration** | The questioning technique | "Apply the mob elaboration technique" |
| **sprint planning** | The context where the technique is applied | "During sprint planning, we use mob elaboration" |
| **elaboration log** | The session artifact (`aidlc/sprints/{sprint}/elaboration-log.md`) | "Record the answer in the elaboration log" |
| **sprint folder** | `aidlc/sprints/{sprint}/` — one per mob elaboration session. `{sprint}` is a short kebab-case name set at INIT | "Write units into the sprint folder" |
| **old layout** | Session files directly under `aidlc/` and spec directories without a sprint prefix, from before sprint folders | "Migrate the old layout" |
| **mob elaboration session** | A complete run of the technique | "Resume the mob elaboration session" |
| **spec elaboration** | Per-unit questioning before writing specs (HANDOFF phase) | "Run spec elaboration for Unit 02" |
| **unit** | A bounded implementation chunk produced by decomposition | "Unit 01: Foundation" |
| **bolt** | A sub-chunk of work within a unit | "Bolt 1: Database schema" |
| **hand-over** | The message or issue that tells a build session which unit to build and which skills to use; it can come from a person, a conductor or a software factory | "The hand-over names unit-completion" |
| **outcome** | The `## Outcome` section at the end of a unit file: what the unit shipped and how it differed from its definition, written on the unit's branch before it merges | "Record the outcome in Unit 02's file" |
| **lesson candidate** | A correction, lasting rule or review comment recorded in a unit's outcome, followed or weighed for the rest of the sprint, and kept as a lesson only once the user confirms it | "Unit 01 recorded a lesson candidate" |
| **lesson** | A lesson candidate the user confirmed, one line in `aidlc/lessons.md` at the `aidlc/` root, because lessons span sprints. A rule found only in a closed sprint's files is history, not a lesson | "Read `aidlc/lessons.md` before planning" |
| **open sprint** | A sprint folder whose `status.md` has no date in the `Closed` row | "Read the open sprint's unit files" |
| **review mark** | `(accepted YYYY-MM-DD)`, `(edited YYYY-MM-DD)` or `(rejected YYYY-MM-DD)` after a lesson candidate the user reviewed | "This candidate has no review mark" |
| **autonomous run** | A session whose hand-over says no person will answer, such as a build run by a conductor or a software factory. Any other session has a person present, even when it runs non-interactively or the person chose Autonomous Mode during planning | "In an autonomous run, record candidates only" |
| **AIDLC Sprint Planning** | The tool/product name | Title and headings only |
