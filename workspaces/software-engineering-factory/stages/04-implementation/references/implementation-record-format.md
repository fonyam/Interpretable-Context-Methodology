# Implementation Record Format

Every Stage 04 output file follows this structure. Save as `output/[slug]-implementation-record.md`.

## Frontmatter

```yaml
---
id: [project-slug]-implementation
stage: 04-implementation
status: draft
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
upstream: [TASK IDs]
downstream: []
source: [path to task list]
external:
  pr: [PR URLs]
  tracker: [tracker IDs]
---
```

## Body Sections

### 1. Repository and Branches

| Field | Value |
|-------|-------|
| Repository | [URL or path] |
| Default branch | [branch] |
| Base commit | [hash] |
| Implementation branches | [branch names and task IDs] |

### 2. Plan Approval

Record the plan checkpoint: date, plan summary, and the human decision. Note any revisions requested before coding started.

### 3. Tasks Implemented

| TASK | Status | Branch | PR | Commits | Notes |
|------|--------|--------|----|---------|-------|
| TASK-001 | done | feat/... | [link] | [hash list] | [deviation or none] |

Use the allowed task-item statuses from `shared/traceability-conventions.md`. The implementation record is the canonical record of task execution status after implementation starts. Do not edit the Stage 03 task list; update the configured tracker mirror when one exists.

### 4. Verification

List every check run locally with the command and result. Distinguish checks run by the agent from checks the human must run.

### 5. Review and Merge Gate

Record the PR review checklist outcome, review comments, changes requested, and final human approval for each PR.

### 6. Deviations and Escalations

List changes from the approved plan or task scope, why they happened, and who approved them. Record escalations with severity, trigger, and decision. Write "none" when empty.

### 7. AI Disclosure

Record the disclosure text used in commits and PRs, per `defaults/person.md` and `shared/repo-conventions.md`.

### 8. Handoff Notes for Testing

Summarize what changed, what to test first, known risks, and any test data needed. Link `TASK` IDs to the areas testers should cover.

## Rules

- Record actual commands and outcomes. Do not mark a check as passed unless it was run.
- Do not edit upstream task or architecture artifacts. Record status and link updates in this record and, when a tracker is configured, in its mirror.
- Keep PR links and commit hashes in the record and frontmatter external fields.
- Never include secrets or credentials in the record.
