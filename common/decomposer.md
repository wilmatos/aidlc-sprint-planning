# Unit Decomposer

Instructions for generating implementation unit files from a completed mob elaboration
session during sprint planning.

## Input

Read the full content of `aidlc/elaboration-log.md` and `aidlc/status.md`.

## Output Boundary

Write only to the `aidlc/` directory. All generated files must resolve within
`aidlc/units/`, `aidlc/plan.md`, or `aidlc/status.md`. Reject any path that
resolves outside `aidlc/`.

## Output

Write numbered unit files to `aidlc/units/` using EARS notation for user stories.
Each file uses a two-digit prefix for build order (e.g., `01-user-identity.md`).
Sequence units so dependencies are built before dependents.

## Rules

1. Every user decision must appear in at least one unit.
2. Use EARS notation: WHEN/IF/WHILE/THE SYSTEM SHALL patterns.
3. Number files for dependency order. Unit 01 has no dependencies.
4. Prefer fewer, larger units. Justify every split with bounded context rationale.
5. Only include what the user asked for.
6. After writing all unit files, generate `aidlc/plan.md` using the plan-generator
   reference and the plan template.
7. After writing units and plan, update `aidlc/status.md` and append a decomposition
   summary to `aidlc/elaboration-log.md`.

## Applying Team Topology

Before generating units, read the `## Team Topology` section of the elaboration log.
Identify the selected strategy (A–F), then read the corresponding strategy file
(e.g., `strategy-a-vertical-slices.md`) and follow its decomposition rules for
determining unit boundaries, ordering, and naming.

If no `## Team Topology` section exists in the log, default to Strategy A (read
`strategy-a-vertical-slices.md`) and note the assumption in the decomposition summary.

Under any strategy, when the topology profile shows parallel work and units built at
the same time share a seam (an endpoint, a shared function's signature, a claim a
token must carry), define the seam in the earliest unit that owns it and is built
before every unit that uses it, often the foundation unit. List that unit under each
of those units' Dependencies. Each unit goes through spec elaboration on its own, so
without one shared definition each side builds against its own guess, and the
mismatch shows up late at integration. Write the definition into the owning unit's
user stories, which spec elaboration turns into requirements and acceptance criteria
at HANDOFF:

- The interface or data shape.
- The required semantics, including any obligation that fails silently if dropped.
  For example, if a token one unit issues must carry the `groups` claim, downstream
  calls quietly stop enforcing authorization without it, and no unit fails.
- The failure behavior, as IF ... THEN stories.
- How to validate it, such as a contract test, where one applies.

Create a separate contract unit only when the selected strategy calls for one
(Strategy B), the user chose contract-first integration, the seam can be reviewed on
its own, or it spans streams owned by different teams. Otherwise keep the seam in the
owning unit, since fewer, larger units are preferred. Skip all of this when the units
share nothing or are built one after another.

## Scale Detail by Depth

- Lightweight: 2-3 stories, brief NFRs, key risks
- Standard: 4-8 stories, NFRs with targets, risks with mitigations
- Comprehensive: Full stories with edge cases, detailed NFRs, risk register

See the unit-format reference for the full unit template.
See the plan-generator reference for instructions on writing `aidlc/plan.md`.
