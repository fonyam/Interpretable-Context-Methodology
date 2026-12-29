# Stage 04: Implementation

Implement the task list through branches, pull requests, and two human checkpoints: plan before coding, review before merge.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 03 | `../03-tasks/output/[slug]-tasks.md` | Full file | Work to implement and done criteria |
| User or repo | Working repository and branches | Current code state | The codebase being changed |
| Reference | `../../shared/coding-standards.md` | Full file | Style, error handling, typing, testing, comments, AI diff rules |
| Reference | `../../shared/repo-conventions.md` | Full file | Branching, commits, PR template, definition of done |
| Reference | `../../shared/security-baseline.md` | Full file | Security controls to implement |
| Reference | `../../shared/agent-escalation-policy.md` | Full file | Autonomous fix criteria, escalation, loop limits |
| Reference | `../../shared/traceability-conventions.md` | "Frontmatter", "Link Chain" | Record task and PR links |
| Reference | `references/implementation-plan-template.md` | Full file | Plan presented before coding |
| Reference | `references/pr-review-checklist.md` | Full file | Review gate before merge |
| Reference | `references/implementation-record-format.md` | Full file | Required output structure |
| Tool guides | `../../shared/tool-setup/CONTEXT.md` and `../01-requirements/output/tool-setup/` | Guides for runtime, package manager, linter, test runner, git host, CI | Verify tools and access |
| Skills | `../../skills/implement/SKILL.md`, `../../skills/implement-spec/SKILL.md`, `../../skills/tdd/SKILL.md`, `../../skills/code-review/SKILL.md`, `../../skills/pr/SKILL.md`, `../../skills/diagnosing-bugs/SKILL.md`, `../../skills/wizard/SKILL.md`, `../../skills/writing-for-agents/SKILL.md`, `../../skills/appmap-review/SKILL.md` | `SKILL.md` and needed rules | Implement, review, debug, and record work |
| Skills (optional) | `../../skills/prototype/SKILL.md`, `../../skills/handoff/SKILL.md` | Only when requested or useful | Throwaway exploration and session handoff |

## Process

1. Verify required tools and access. Read the task list and the shared standards.
2. **[Checkpoint: plan before coding]** Present the implementation plan using the plan template: approach per task, branch and PR plan, and verification plan. The human approves or requests revision before code is written.
3. Implement tasks on branches following coding, repo, and security conventions. Run local checks and tests as you go. Use the prototype skill only when the human requests a throwaway exploration.
4. When defects appear, diagnose with the debugging skill and apply the escalation policy. Fix autonomously only when criteria are met and within loop limits. Otherwise escalate with the escalation package. Record each attempt.
5. **[Checkpoint: review before merge]** Present the PR diff and review findings using the PR review checklist. The human approves the merge or requests changes. Merge only after human approval.
6. Record repository, branches, PRs, task IDs, deviations, task execution status, test links, and AI disclosure in the implementation record. Update the configured tracker mirror when one exists. Do not edit the Stage 03 task list.
7. Run the audit. If any check fails, revise before saving.
8. Save `output/[slug]-implementation-record.md`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 2 | Implementation plan for tasks, branches, PRs, and verification | Approve the plan or request revision before coding |
| 5 | PR diff and review findings against the checklist | Approve the merge or request changes |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Plan approval | The implementation plan was approved before coding started |
| Task coverage | Every implemented task has a `TASK` ID and a linked commit or PR |
| Verification | Listed local checks and tests ran and their results are recorded |
| Review gate | The PR review checklist is complete and human merge approval is recorded |
| Standards | No secrets, dead code, or drive-by changes; coding and repo conventions followed |
| Record completeness | Repository, branches, PRs, task IDs, deviations, and AI disclosure are recorded |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Implemented code | Repository | Committed changes on branches or PRs per `shared/repo-conventions.md` |
| Implementation record | `output/[slug]-implementation-record.md` | Per `references/implementation-record-format.md` |
