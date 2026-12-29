# Stage 03: Tasks

Turn architecture, requirements, or maintenance backlog items into a traceable task list that is mirrored to a tracker when configured.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 02 | `../02-architecture/output/[slug]-architecture.md` and `../02-architecture/output/[slug]-adr-*.md` | Full files, when Architecture was not skipped | Primary breakdown source |
| Stage 01 (tiny change) | `../01-requirements/output/[slug]-requirements.md` | Full file, only when `IS_TINY_CHANGE` skipped Architecture | Direct `REQ` to `TASK` breakdown |
| Prior-run maintenance | `../07-maintenance/output/[slug]-maintenance-log.md` or configured tracker | Backlog item IDs and intake notes, when present | Maintenance-sourced tasks |
| Run flags | `../../shared/run-flags.md` | "Run Flags", "Stage Conditions" | Input path and maintenance rules |
| Reference | `../../shared/traceability-conventions.md` | Full file | `TASK` IDs, frontmatter, link rules, status lifecycle |
| Reference | `references/task-format.md` | Full file | Required task list structure |
| Tool guides | `../../shared/tool-setup/CONTEXT.md` and `../01-requirements/output/tool-setup/` | Tracker and related tool guides | Verify tracker access |
| Skills | `../../skills/to-tickets/SKILL.md`, `../../skills/triage/SKILL.md`, `../../skills/writing-for-agents/SKILL.md` | `SKILL.md` and needed rules | Turn upstream docs into implementable tasks |

## Process

1. Verify required tools and tracker access. Stop with the install pointer if missing.
2. Choose the input path: architecture with ADR files, requirements only for `IS_TINY_CHANGE`, or maintenance backlog items from the tracker or prior-run log.
3. Decompose the work into tasks with `TASK` IDs and testable done criteria. Link each task to its upstream `ARCH` or `REQ`. For `IS_TINY_CHANGE`, link `REQ` directly to `TASK` with no `ARCH`. For maintenance-sourced tasks, record the upstream `INC` or triage ID and note that the task bypassed Requirements.
4. Write `output/[slug]-tasks.md` using the task format.
5. If a tracker is configured, mirror each task as a tracker item and store the external ID in the task frontmatter or fields. Workspace `TASK` IDs remain canonical.
6. **[Checkpoint]** Present the task list for approve, revise, or skip.
7. Run the audit. If any check fails, revise before saving.
8. Save the task list and confirm tracker mirror entries.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 6 | Task list with IDs, done criteria, upstream links, and tracker mirror status | Approve, request revisions, or skip the next optional stage |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Upstream link | Every `TASK` has at least one valid upstream `ARCH`, `REQ`, or `INC` link |
| Done criteria | Every `TASK` has testable done criteria |
| Tiny-change rule | No `ARCH` is invented when `IS_TINY_CHANGE` skipped Architecture |
| Maintenance rule | Every maintenance-sourced task records its upstream incident or triage ID and the bypass note |
| Tracker mirror | Every mirrored task has its external ID recorded; workspace IDs are unchanged |
| Traceability | Frontmatter and the traceability matrix are complete and match `shared/traceability-conventions.md` |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Task list | `output/[slug]-tasks.md` | Per `references/task-format.md`, with `TASK` IDs and traceability matrix |
| Tracker mirror | Configured task tracker | One tracker item per task when configured, carrying the workspace `TASK` ID |
