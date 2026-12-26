# Run Flags and Pipeline Rules

Per-run gates and flow rules shared by all stages. Run flags are conditional flags, not placeholders. They are supplied at run start and apply from the entry stage onward.

## Entry Modes

- **Full pipeline:** start at Stage 01 and run forward through the applicable stages.
- **Start at Stage X:** supply upstream inputs from the user or load existing prior outputs. The same gates, checkpoints, and conditional rules apply from the entry stage onward.

## Run Flags

| Flag | Rule |
|------|------|
| `IS_PROTOTYPE` | Makes Testing and Deployment optional and skipped by default. A prototype that opts into Deployment must record a smoke check. |
| `IS_TINY_CHANGE` | Skips Architecture. Traceability allows a direct `REQ` to `TASK` link with no `ARCH`. Mutually exclusive with `IS_LARGE_EFFORT`. |
| `IS_LARGE_EFFORT` | Enables the optional Wayfinder track in Stages 01 and 02. Mutually exclusive with `IS_TINY_CHANGE`. |
| `IS_DEPLOYED` | True when a deployment exists or is produced by this run. Enables Maintenance. |

## Stage Conditions

| Stage | Condition |
|-------|-----------|
| 01 Requirements | Always runs, or is the start point |
| 02 Architecture | Skipped when `IS_TINY_CHANGE` is true |
| 03 Tasks | Always runs |
| 04 Implementation | Always runs |
| 05 Testing | Optional when `IS_PROTOTYPE` is true; skipped by default |
| 06 Deployment | Optional when `IS_PROTOTYPE` is true. Non-prototype requires a Stage 05 report with overall result `PASS` (frontmatter status `pass`). Prototype deploy requires a recorded smoke check. Production deploy requires explicit human approval |
| 07 Maintenance and Support | Runs only when `IS_DEPLOYED` is true |

## Checkpoint Meanings

- **Approve:** accept the artifact and continue.
- **Revise:** rework the artifact before continuing.
- **Skip:** skip the next optional stage only. Required stages cannot be skipped.
- Stopping the pipeline is a separate explicit action.

Stage 04 uses its own checkpoints: implementation plan before coding, and PR review before merge.

## Gates and Loops

- **Deployment gate:** a non-prototype cannot deploy without a Stage 05 test report with overall result `PASS` and frontmatter status `pass`.
- **Prototype gate:** a prototype that opts into Deployment must record a smoke check in its deployment record.
- **Test failures:** low severity or complexity means the agent fixes the issue and reruns tests within the Stage 05 loop. High severity or complexity means human escalation.
- **Maintenance to backlog:** bugs and feature requests go to the tracker or are listed by ID in the maintenance log. Stage 03 reads them in a later run as alternate input; Stage 07 never references Stage 03 files.
- **Maintenance-sourced tasks:** record the upstream incident or triage ID and note that the task bypassed Requirements.
- **Loop limits and escalation:** governed by `agent-escalation-policy.md`.
