# Implementation Plan Template

Present this plan at the first Stage 04 checkpoint before writing code. Keep it short enough to review in one pass.

## Plan Structure

```markdown
# Implementation Plan: [Project Slug]

## Scope
- Tasks covered: [TASK IDs]
- Branches planned: [branch names]
- PR plan: [one PR per task or grouping]

## Approach per Task
### TASK-001: [title]
- Files or modules likely to change: [paths or areas]
- Approach: [a few sentences]
- Risks: [risk and mitigation]
- Verification: [tests or checks to run]

## Dependencies and Ordering
[Which tasks must land before others and why]

## Test Strategy
- Unit tests: [what to cover]
- Integration or end-to-end tests: [what to cover]
- Manual checks: [what to check]

## Security and Data Notes
[Controls touched, migrations, secrets, or "none"]

## Rollback
[How to revert each branch or change]

## Open Questions
[Questions for the human or "none"]
```

## Rules

- Do not write code before the human approves the plan.
- Name every task covered. Do not add tasks that are missing from the task list; propose a task-list revision instead.
- Keep the plan at the level of approach and verification. Detailed code design belongs in the implementation.
- Re-present the plan if scope changes materially during implementation.
