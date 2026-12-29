# Traceability Conventions

Rules for stable IDs, artifact metadata, links, external tool references, and status lifecycles. Every stage follows this file.

## ID Scheme

| Prefix | Meaning | Example |
|--------|---------|---------|
| `REQ` | Requirement | `REQ-001` |
| `ARCH` | Architecture component or concern | `ARCH-001` |
| `ADR` | Architecture decision record | `ADR-001` |
| `TASK` | Implementation task | `TASK-001` |
| `TEST` | Test case or test result group | `TEST-001` |
| `DEP` | Deployment record | `DEP-001` |
| `INC` | Incident or maintenance item | `INC-001` |

Rules:

- IDs are unique within a project run and never reused or renamed.
- Use the prefix plus a three-digit number, zero-padded: `REQ-001`, `TASK-012`.
- A superseded item keeps its ID and changes status to `superseded`. A replacement gets a new ID.
- Workspace IDs are canonical. External tracker IDs, PR numbers, commit hashes, and URLs are metadata, not identifiers.

## Frontmatter

Every stage artifact starts with YAML frontmatter:

```yaml
---
id: [primary artifact ID or slug]
stage: [stage folder name]
status: draft
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
upstream: [ID list or none]
downstream: [ID list or none]
source: [user request, stage path, or conversation]
external:
  tracker: [ID or URL list, optional]
  pr: [URL list, optional]
  other: [links, optional]
---
```

ADRs use their `ADR` ID as `id`. Documents that contain many IDs use the artifact slug as `id` and list the contained IDs in the body.

## Link Chain

- Normal flow: `REQ` to `ARCH` and `ADR` to `TASK` to `TEST` to `DEP`. `INC` to `TASK` for maintenance-sourced work.
- Tiny-change flow: `REQ` directly to `TASK` with no `ARCH` or `ADR`.
- Maintenance-sourced tasks carry the upstream `INC` or triage ID and a note that they bypassed Requirements.
- Links point upstream and downstream by ID. Use file paths only inside one stage's own artifacts.
- Never edit an upstream artifact from a downstream stage. Add a note to your own artifact instead.

## External Tool IDs

- Store tracker IDs, PR numbers, CI run URLs, and other external references in frontmatter or a dedicated External IDs table.
- Keep the workspace ID visible next to every external ID.
- If an external tracker entry and a workspace task disagree, the workspace task is canonical for scope and traceability. The tracker is a mirror.

## Status Lifecycle

| Artifact or item | Allowed Statuses |
|------------------|------------------|
| Requirements | draft, in-review, approved, superseded |
| Tool setup guide | draft, approved, superseded |
| Architecture document | draft, in-review, approved, superseded |
| ADR | proposed, accepted, rejected, deprecated, superseded |
| Task list | draft, in-review, approved, superseded |
| Task item | todo, in-progress, blocked, in-review, done, dropped |
| Implementation record | draft, in-review, approved, superseded |
| Test report | draft, in-review, pass, fail, superseded |
| Deployment record | draft, in-review, deployed, failed, rolled-back |
| Maintenance log | draft, in-review, active, archived |
| Maintenance item | open, triaged, in-progress, monitoring, resolved, closed |

- Test report frontmatter uses lowercase `pass` or `fail`; the report Summary uses uppercase `PASS` or `FAIL` for the overall result.
- After Stage 03 saves the task list, downstream stages do not edit it. The implementation record is canonical for task execution status and links after implementation starts; update the tracker mirror when one is configured.

Update `updated` whenever status changes.

## Traceability Matrix

The task list includes a matrix with one row per `TASK`: TASK ID, upstream ID, downstream TEST IDs, status, and external tracker ID. The test report includes TEST ID, TASK ID, result, and evidence. Deployment records link `DEP` IDs to the `TEST` IDs that gated them. Maintenance items link `INC` IDs to patch PRs and backlog IDs.

## Audit Rule

Before saving an artifact, confirm that every ID in the body appears in the frontmatter link fields where applicable, every link resolves to a real item in the same or an upstream artifact, and no ID is duplicated or reused.
