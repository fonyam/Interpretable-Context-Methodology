# Task List Format

Every Stage 03 output file follows this structure. Save as `output/[slug]-tasks.md`.

## Frontmatter

```yaml
---
id: [project-slug]-tasks
stage: 03-tasks
status: draft
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
upstream: [ARCH, REQ, or INC IDs]
downstream: []
source: [path to architecture, requirements, or maintenance log]
external: {}
---
```

## Body Sections

### 1. Input Path

State which input path this run used:

- Architecture with ADRs
- Requirements only because `IS_TINY_CHANGE` is true
- Maintenance backlog items from the tracker or a prior-run maintenance log

### 2. Tasks

Use one block per task. Keep blocks in dependency order when possible.

```markdown
### TASK-001: [Short imperative title]

- **Status:** todo
- **Upstream:** ARCH-001, REQ-002
- **Downstream:** [TEST IDs once created, or none]
- **External tracker:** [tracker ID or URL, or none]
- **Depends on:** [TASK IDs or none]
- **Done criteria:**
  - [ ] [Observable condition that proves completion]
  - [ ] [Test or check that proves it]
- **Notes:** [constraints, references, or "none"]
```

For a maintenance-sourced task, add:

```markdown
- **Bypassed requirements:** yes
- **Upstream incident or triage ID:** INC-003
```

For a tiny-change run, the upstream is a `REQ` ID and there is no `ARCH` or `ADR` link.

### 3. Traceability Matrix

| TASK | Upstream | Downstream | Status | External tracker |
|------|----------|------------|--------|------------------|
| TASK-001 | REQ-002, ARCH-001 | none yet | todo | [ID or none] |

The matrix must include every task exactly once and match the task blocks.

### 4. Open Questions

List unresolved questions with an owner, or write "none".

## Rules

- A task is small enough to finish and review in one branch and pull request. Split work that cannot be verified as one unit.
- Done criteria describe observable behavior or checks, not effort.
- Do not include implementation steps or file names in the task unless they are constraints from architecture or requirements.
- Workspace `TASK` IDs are canonical. External tracker IDs live in the task block and matrix.
- Maintenance-sourced tasks never link to Requirements. Record the incident or triage ID and the bypass note.
- When mirroring to a tracker, keep the workspace `TASK` ID in the tracker item title or description so the link is recoverable.
